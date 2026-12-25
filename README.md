# Wazuh SOC/SIEM Homelab

A virtualized SOC/SIEM lab built with Wazuh to practice log collection, detection, file integrity monitoring, and configuration assessment.

## Skills Demonstrated

- Deploying a single-node Wazuh stack with Docker and enrolling a Linux agent
- Investigating authentication alerts and mapping them to MITRE ATT&CK
- Troubleshooting file integrity monitoring (scheduled scan versus real-time)
- Reviewing SCA results and vulnerability detection limitations

![FIM events detected in real time](images/05-fim-events.png)

## Lab Architecture

| System | Role | Operating System | IP Address |
|---|---|---|---|
| Host machine | Hypervisor and browser | Windows | - |
| wazuh-server (VM 1) | Wazuh 4.9.2, single-node Docker | Ubuntu 26.04.1 LTS | 192.168.142.129 |
| kali-target (VM 2) | Monitored endpoint, Agent ID 001 | Kali Linux 2026.4 | 192.168.142.130 |

## Scenarios and Results

| Scenario | Result |
|---|---|
| Authentication Monitoring | Failed sudo attempts detected (rules 5503, 5404) and mapped to MITRE ATT&CK |
| File Integrity Monitoring | File creation, modification, and deletion detected (rules 554, 550, 553) |
| Security Configuration Assessment | Score 18% (3 passed, 13 failed, 7 not applicable) |

## Documentation

1. [Installation](docs/01-installation.md)
2. [Agent Setup](docs/02-agent-setup.md)
3. [Attack Simulation](docs/03-attack-simulation.md)
4. [Troubleshooting](docs/04-troubleshooting.md)

## Known Limitations

Vulnerability Detection returns no results for the Kali Linux agent. See [Troubleshooting](docs/04-troubleshooting.md).

## Roadmap

- Add an Ubuntu Server VM as a second agent for full CVE detection testing.
- Harden SSH on kali-target and rerun the configuration assessment.
