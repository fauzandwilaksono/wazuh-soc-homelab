# Agent Setup

Enrollment of kali-target as a monitored endpoint.

## Endpoint Details

| Property | Value |
|---|---|
| Hostname | kali-target |
| Operating system | Kali Linux 2026.4 |
| Agent ID | 001 |
| IP address | 192.168.142.130 |
| Manager IP | 192.168.142.129 |

## Installation

Add the Wazuh repository:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | sudo gpg --no-default-keyring --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
sudo chmod 644 /usr/share/keyrings/wazuh.gpg
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" | sudo tee /etc/apt/sources.list.d/wazuh.list
sudo apt-get update
```

Install the agent version that matches the manager:

```bash
sudo WAZUH_MANAGER="192.168.142.129" apt-get install wazuh-agent=4.9.2-1
sudo apt-mark hold wazuh-agent
```

## Service Activation

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wazuh-agent
sudo systemctl status wazuh-agent
```

## Verification

In the Wazuh dashboard, confirm that agent `001` (kali-target) is listed with status `Active`.
