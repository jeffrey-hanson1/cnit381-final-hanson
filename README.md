# CNIT 381 Final Project - Network Automation

## Team Information

- Jeffrey Hanson
- Braedon Sodergren
- Course: CNIT 381
- Semester: Fall 2026
- University: University of Wisconsin-Stout

## Project Overview

This project automates the configuration and management of three Cisco ISR 4331 routers and two Catalyst 3650 switches. Ansible provides automated device configuration, EIGRP routing, VLAN configuration, network services, and configuration backups. RESTCONF provides programmatic access to switch interfaces. Docker and GitHub Actions provide automated configuration generation and IP address validation.

## Network Topology

The network uses a logical triangular router topology with EIGRP AS 100, three service VLANs, and a dedicated transit VLAN connecting Router2 and Router3 through Switch1.

| Device | Management IP |
|---|---|
| Router1 | 10.0.12.1 |
| Router2 | 192.168.30.2 |
| Router3 | 10.0.23.2 |
| Switch1 | 192.168.30.11 |
| Switch2 | 192.168.30.12 |
| DEVASC | 192.168.30.100 |

| VLAN | Name | Subnet |
|---|---|---|
| 10 | DATA | 192.168.10.0/24 |
| 20 | VOICE | 192.168.20.0/24 |
| 23 | TRANSIT | 10.0.23.0/30 |
| 30 | MANAGEMENT | 192.168.30.0/24 |

## Prerequisites

- DEVASC virtual machine
- Ansible
- Python 3
- Docker
- Git
- Postman
- SSH connectivity to all five Cisco devices

## Authentication

Device passwords are supplied through an environment variable and are not stored in the public repository.

```bash
read -s -p "Device password: " NETWORK_PASSWORD
export NETWORK_PASSWORD
echo
```

## Ansible Automation

Run the following playbooks in order after establishing initial management connectivity.

```bash
ansible-playbook playbooks/01_verify_connectivity.yml
ansible-playbook playbooks/02_base_config.yml
ansible-playbook playbooks/03_eigrp_config.yml
ansible-playbook playbooks/04_vlan_config.yml
ansible-playbook playbooks/05_services_config.yml
ansible-playbook playbooks/06_backup_config.yml
```

| Playbook | Purpose | Result |
|---|---|---|
| 01 | Verify device connectivity | PASS |
| 02 | Configure hostnames, interfaces and banners | PASS |
| 03 | Configure EIGRP and router loopbacks | PASS |
| 04 | Configure VLANs and trunk interfaces | PASS |
| 05 | Configure NTP and buffered logging | PASS |
| 06 | Back up running configurations | PASS |

All six playbooks were successfully executed on physical Cisco equipment with zero failed or unreachable devices in their successful runs.

## Configuration Backups

Running configuration backups were generated for all five network devices and are available in the backups directory.

Sensitive authentication information was removed from the published configuration files.

## RESTCONF

Switch1 is used for RESTCONF operations.

GET endpoint:

```text
https://192.168.30.11/restconf/data/ietf-interfaces:interfaces
```

PUT endpoint:

```text
https://192.168.30.11/restconf/data/ietf-interfaces:interfaces/interface=Loopback1
```

Use Basic Authentication and the application/yang-data+json media type in Postman.

The PUT request uses the JSON payload in `restconf/loopback1.json` to create Loopback1 with the IP address 10.4.1.1/32.

Run the Python GET script:

```bash
python3 restconf/restconf-get.py
```

| RESTCONF Test | Result |
|---|---|
| Postman GET | 200 OK |
| Postman PUT | 201 Created |
| Loopback1 CLI verification | Up/Up |
| Python RESTCONF GET | 200 OK |

## Docker Configuration Pipeline

```bash
cd config-pipeline
docker build -t config-pipeline .
docker run --rm config-pipeline
cd ..
```

The pipeline validates IP addresses, detects duplicates, and generates device configurations using YAML and Jinja2.

## GitHub Actions

The CI workflow automatically validates and generates network configurations on pushes and pull requests.

An intentional duplicate IP address was introduced to verify that the workflow correctly detects invalid configurations. The duplicate was corrected and the workflow subsequently passed.

The testing branch was successfully merged into the main branch through a pull request.

## Network Testing Results

| Test | Result |
|---|---|
| SSH connectivity to all five devices | PASS |
| All six Ansible playbooks | PASS |
| EIGRP neighbor verification | PASS |
| Switch1 VLAN verification | PASS |
| Switch2 VLAN verification | PASS |
| Inter-switch trunk verification | PASS |
| End-to-end router loopback ping | PASS - 100% |
| Configuration backups | PASS |
| RESTCONF GET and PUT | PASS |
| Python RESTCONF script | PASS |
| Docker configuration pipeline | PASS |
| GitHub Actions duplicate IP detection | PASS |
| GitHub Actions corrected configuration | PASS |

## Documentation

- [Network Diagram](documentation/network_diagram.pdf)
- [Project Whitepaper](documentation/whitepaper.pdf)
- [Testing Results](documentation/testing_results.md)

## Project Status

- [x] Physical network deployment
- [x] Ansible connectivity verification
- [x] Base device configuration
- [x] EIGRP routing and loopback configuration
- [x] VLAN and trunk configuration
- [x] Network services configuration
- [x] Configuration backups
- [x] RESTCONF GET and PUT testing
- [x] Python RESTCONF verification
- [x] Docker configuration pipeline
- [x] GitHub Actions failure and recovery testing
- [x] Branch and pull request
- [x] Physical network testing
- [x] Testing screenshots and results
- [x] Project whitepaper
- [ ] Final network diagram review
- [ ] Live project demonstration
