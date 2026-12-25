# Installation

Deployment of Wazuh 4.9.2 as a single-node Docker stack on wazuh-server.

## Environment

- Host: Windows (hypervisor and browser)
- Server VM: Ubuntu 26.04.1 LTS
- Server IP: 192.168.142.129

## Prerequisites

- Docker Engine and the Docker Compose plugin
- Git
- Kernel setting required by the Wazuh indexer:

```bash
sudo sysctl -w vm.max_map_count=262144
echo "vm.max_map_count=262144" | sudo tee /etc/sysctl.d/99-wazuh.conf
```

## Deployment

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.9.2
cd wazuh-docker/single-node
sudo docker compose -f generate-indexer-certs.yml run --rm generator
sudo docker compose up -d
```

## Verification

```bash
sudo docker compose ps
```

The manager, indexer, and dashboard containers should be running. From the Windows host, open `https://192.168.142.129` and accept the self-signed certificate.

Change the default credentials before using the environment beyond an isolated lab network.
