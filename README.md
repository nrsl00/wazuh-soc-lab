# Wazuh SOC Lab

I built a two-VM SOC lab in VirtualBox and verified three detections end to end: a monitored file modification, a successful SSH login, and one rejected SSH login. The Ubuntu agent sent each event to Wazuh, where I examined the original log or file metadata and the rule that matched it.

## Architecture

```mermaid
flowchart LR
    Ubuntu["Ubuntu 24.04.4 LTS · Wazuh agent · 192.168.56.102"] -->|"FIM and journald events · host-only network"| Wazuh["Wazuh 4.14.10 OVA · Manager, indexer and dashboard · 192.168.56.101"]
    Host["Windows host"] -->|"HTTPS · host-only network"| Wazuh
```

[Endpoint overview](screenshots/01-endpoint-overview.png) · [Dashboard overview](screenshots/02-dashboard-overview.png)

## Verified detections

The timestamps below are the `timestamp` values in the expanded Wazuh alert details on December 10, 2026. Some dashboard views display a different time, so the detailed field is used consistently.

| Time | Test | Rule / level | What I verified |
| --- | --- | --- | --- |
| 18:37:58.280 | Appended a line to `/opt/wazuh-lab/test.conf` | `550` / 7 | Real-time FIM recorded a size change from 10 to 47 bytes and a new SHA-256 checksum. |
| 19:10:53.271 | Logged in to the Ubuntu VM over SSH from localhost | `5715` / 3 | The `sshd` record showed an accepted password from `127.0.0.1`. |
| 19:36:24.852 | Entered one incorrect SSH password from localhost | `5503` / 5 | The PAM record showed an authentication failure with the same loopback source. |

### File integrity monitoring

![Wazuh FIM alert with rule 550 and a change from 10 to 47 bytes](screenshots/03-fim-alert.png)

[Rule metadata](screenshots/04-fim-rule.png) · [Before and after hashes](screenshots/05-fim-hashes.png)

The different hashes confirm a content change. To attribute the write to a specific account or process, an analyst would need additional audit telemetry. The owner recorded by FIM is file metadata.

### Successful and failed SSH authentication

- **Successful login:** [original SSH record](screenshots/06-ssh-success-log.png) · [rule 5715 details](screenshots/07-ssh-success-rule.png)
- **Failed login:** [original PAM record](screenshots/08-ssh-failure-log.png) · [rule 5503 details](screenshots/09-ssh-failure-rule.png)

These were independent tests. The file modification preceded both SSH tests. A single rejected password is evidence of a failed authentication. Establishing a password-guessing pattern would require additional events and context.

## Reproduce the lab

1. Import the [Wazuh OVA](https://documentation.wazuh.com/current/deployment-options/virtual-machine/virtual-machine.html) in VirtualBox. Attach it and an Ubuntu VM to the same host-only network. Retain a separate NAT adapter on Ubuntu for package installation.
2. In the dashboard, deploy a Linux DEB amd64 agent named `ubuntu-lab`. Use the actual Wazuh manager address, run the generated commands on Ubuntu, and verify the agent shows **Active**.
3. On Ubuntu, create `/opt/wazuh-lab/test.conf` with initial content. Add the following line inside the existing `<syscheck>` block in `/var/ossec/etc/ossec.conf`:

   ```xml
   <directories realtime="yes">/opt/wazuh-lab</directories>
   ```

4. Restart the agent with `sudo systemctl restart wazuh-agent`. In `/var/ossec/logs/ossec.log`, wait for the initial FIM scan to finish and real-time monitoring to start. Append a line to the test file and look for rule `550` under **File Integrity Monitoring → Events**.
5. With OpenSSH running on the Ubuntu VM, make one successful SSH login to your own account through `127.0.0.1`, followed by one rejected password attempt. Compare the SSH journal (`sudo journalctl -u ssh.service --since "10 minutes ago"`) with the events in **Threat Hunting**. Filter by agent and rule:

   ```text
   agent.name: "ubuntu-lab" and (rule.id: "5715" or rule.id: "5503")
   ```
