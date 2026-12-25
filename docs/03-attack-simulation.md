# Attack Simulation

Three scenarios executed on kali-target (Agent ID 001) and reviewed in the Wazuh dashboard.

## Scenario 1: Authentication Monitoring

### Objective

Verify that failed privilege escalation attempts are detected and classified.

### Procedure

Run the command below and enter an incorrect password three times. The `-k` option clears the cached sudo credentials so that a password prompt is forced.

```bash
sudo -k && sudo ls
```

### Results

- Events matching `sudo` in the last 24 hours: 6. Two (rules 5503 and 5404) come from this test; four are earlier activity
- Authentication failures: 1

| Rule ID | Level | Note |
|---|---|---|
| 5404 | 10 | Three failed attempts to run sudo |
| 5503 | 5 | PAM authentication failure |
| 5403 | 4 | First sudo execution (before this test) |
| 5501 / 5502 | 3 | PAM session opened / closed (before this test) |

MITRE ATT&CK techniques mapped:

- Sudo and Sudo Caching
- Password Guessing
- Valid Accounts

### Evidence

![Sudo simulation](../images/01-sudo-simulation.png)

![Sudo dashboard](../images/02-sudo-dashboard.png)

![Sudo events](../images/03-sudo-events.png)

## Scenario 2: File Integrity Monitoring

### Objective

Detect file creation, modification, and deletion in monitored system directories.

### Configuration

Real-time monitoring was enabled in `/var/ossec/etc/ossec.conf` on kali-target. See [Troubleshooting](04-troubleshooting.md) for the reason.

```xml
<directories realtime="yes" check_all="yes">/etc,/usr/bin,/usr/sbin</directories>
```

```bash
sudo systemctl restart wazuh-agent
```

### Procedure

Allow the initial syscheck scan to finish after the restart, then run:

```bash
sudo touch /etc/fim-test2.conf
echo "test change" | sudo tee -a /etc/fim-test2.conf
sudo rm /etc/fim-test2.conf
```

### Results

The dashboard showed an even distribution of actions performed by `root`: 33.33% added, 33.33% modified, and 33.33% deleted.

| Rule ID | Level | Event |
|---|---|---|
| 554 | 5 | File added |
| 550 | 7 | File modified (integrity checksum changed) |
| 553 | 7 | File deleted |

### Evidence

![FIM dashboard](../images/04-fim-dashboard.png)

![FIM events](../images/05-fim-events.png)

## Scenario 3: Security Configuration Assessment

### Objective

Measure the endpoint configuration against a security baseline.

### Results

Policy: `System audit for Unix based systems`

| Metric | Value |
|---|---|
| Score | 18% |
| Passed | 3 |
| Failed | 13 |
| Not applicable | 7 |

### Key Findings

The main failed checks relate to SSH hardening in `/etc/ssh/sshd_config`:

- Port
- Protocol
- Root login
- Public key authentication
- Password authentication

### Remediation Notes

Review each failed check in the dashboard before changing the configuration. Confirm that key-based login works before disabling password authentication. The `Protocol` directive is obsolete in current OpenSSH releases, so that check should be assessed as a possible outdated policy item.

Validate the configuration before restarting the SSH service:

```bash
sudo sshd -t
```

### Evidence

![SCA dashboard](../images/06-sca-dashboard.png)
