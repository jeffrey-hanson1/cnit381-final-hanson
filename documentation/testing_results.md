# CNIT 381 Final Project - Testing Results

## Configuration Pipeline Testing

- Docker image build: PASS
- Docker configuration generation: PASS
- Initial GitHub Actions workflow: PASS
- Intentional duplicate IP detection: PASS
- Corrected configuration workflow: PASS
- GitHub branch and pull request: PASS

### 1. Docker Pipeline Success

The Docker image was successfully built and executed to generate network device configurations.

![Docker Pipeline Success](Docker_Pipeline_Success.png)

### 2. Initial GitHub Actions Success

The initial GitHub Actions workflow successfully validated the network configuration.

![Initial Workflow Success](GitHub_Actions_Initial_Pass.png)

### 3. Intentional Duplicate IP Test

Router2 was intentionally assigned the same IP address as Router1 (10.0.12.1). The pipeline detected the duplicate address and correctly failed the workflow.

![Duplicate IP Error](GitHub_Actions_Duplicate_IP_Error.png)

![Failed Workflow](GitHub_Actions_Fail.png)

### 4. Corrected Configuration

Router2 was restored to its correct IP address of 10.0.12.2. The workflow successfully passed after the correction.

![Corrected Workflow Success](GitHub_Actions_Fixed_Pass.png)

### 5. GitHub Pull Request

The testing branch was successfully merged into the main branch through a pull request.

![Pull Request Merged](GitHub_Pull_Request_Merged.png)

## Physical Network Testing

Physical network testing was successfully performed using three Cisco ISR4331 routers, two Cisco Catalyst 3650 switches, and the DEVASC virtual machine as the Ansible control node.

All six Ansible playbooks completed successfully with zero failed or unreachable devices in their final successful runs.

### Ansible Playbook Verification

- Playbook 01 - Connectivity: PASS
- Playbook 02 - Base Configuration: PASS
- Playbook 03 - EIGRP: PASS
- Playbook 04 - VLANs: PASS
- Playbook 05 - Services: PASS
- Playbook 06 - Configuration Backups: PASS

#### Playbook 01 - Verify Connectivity

Ansible successfully established SSH connectivity with all five physical network devices and retrieved device information.

![Connectivity Verification](01_verify_connectivity.png)

#### Playbook 02 - Base Configuration

The base configuration playbook successfully configured device hostnames, interface settings, descriptions, and login banners.

![Base Configuration](02_base_config.png)

#### Playbook 03 - EIGRP Configuration

EIGRP autonomous system 100 and three loopback interfaces per router were successfully configured on all three routers.

![EIGRP Configuration](03_eigrp_config.png)

#### Playbook 04 - VLAN Configuration

The VLAN configuration playbook successfully configured the project VLANs and trunk connections on both switches. VLAN 23 was used on Switch1 to provide the transit connection between Router2 and Router3.

![VLAN Configuration](04_vlan_config.png)

#### Playbook 05 - Network Services

NTP and buffered logging configurations were successfully applied to all five network devices.

![Network Services](05_services_config.png)

#### Playbook 06 - Configuration Backups

Running configuration backups were successfully generated for all five network devices. The backups were refreshed after RESTCONF testing, and sanitized copies were uploaded to the public GitHub repository. Original backups were retained privately.

![Configuration Backups](06_backup_config.png)

## Network Verification

- EIGRP neighbors: PASS
- Switch1 VLAN verification: PASS
- Switch2 VLAN verification: PASS
- Inter-switch trunk verification: PASS
- End-to-end ping: PASS

### 1. EIGRP Neighbor Verification

Router1 successfully established two EIGRP neighbor relationships under autonomous system 100:

- Router2: 10.0.12.2
- Router3: 10.0.13.2

Both neighbor relationships were operational.

![EIGRP Neighbors](EIGRP_Neighbors.png)

### 2. Switch1 VLAN and Trunk Verification

The following project VLANs were verified on Switch1:

- VLAN 10 - DATA
- VLAN 20 - VOICE
- VLAN 23 - TRANSIT
- VLAN 30 - MANAGEMENT

GigabitEthernet1/0/1 was operational as the trunk to Router2, carrying VLANs 10, 20, 23, and 30.

GigabitEthernet1/0/24 was operational as the trunk to Switch2, carrying VLANs 10, 20, and 30.

GigabitEthernet1/0/2 provided the DEVASC management connection, while GigabitEthernet1/0/3 provided the transit connection to Router3.

![Switch1 VLANs and Trunks](Switch1_VLANs_Trunks.png)

### 3. Switch2 VLAN and Trunk Verification

VLANs 10, 20, and 30 were verified as active on Switch2. GigabitEthernet1/0/24 was successfully trunking and forwarding all three project VLANs between the switches.

![Switch2 VLANs and Trunks](Switch2_VLANs_Trunks.png)

### 4. End-to-End Connectivity

An end-to-end ping was performed from Router1's loopback address of 10.1.1.1 to Router3's loopback address of 10.3.1.1.

The test achieved a 100% success rate, with all five ICMP packets successfully received. This confirmed connectivity between the router loopback networks.

![End-to-End Ping](End_to_End_Ping.png)

## RESTCONF Verification

- Postman GET: PASS
- Postman PUT (201 Created): PASS
- Loopback1 CLI verification: PASS
- Python RESTCONF GET: PASS

### 1. Postman GET Request

A RESTCONF GET request was sent to Switch1 at 192.168.30.11 using HTTPS and Basic Authentication.

The request returned HTTP 200 OK and successfully retrieved interface configuration information in JSON format.

![RESTCONF GET](RESTCONF_GET.png)

### 2. Postman PUT Request

A RESTCONF PUT request was used to create Loopback1 on Switch1 with the following configuration:

- Interface: Loopback1
- IP address: 10.4.1.1
- Subnet mask: 255.255.255.255
- Description: CNIT 381 Final Project

The request returned HTTP 201 Created, confirming successful interface creation.

![RESTCONF PUT](RESTCONF_PUT.png)

### 3. Loopback1 CLI Verification

The newly created interface was verified using the Cisco IOS command:

`show ip interface brief | include Loopback1`

Loopback1 displayed the correct IP address of 10.4.1.1 and an operational status of up/up.

![Loopback Verification](RESTCONF_Loopback_Verification.png)

### 4. Python RESTCONF GET

The Python RESTCONF script successfully connected to Switch1 and retrieved interface information.

The script returned Response [200] and displayed the interface data, including the newly created Loopback1 interface.

![Python RESTCONF GET](RESTCONF_Python_GET.png)

## Troubleshooting and Resolution

During physical deployment, the DEVASC management connection temporarily lost connectivity because the USB Ethernet connection was no longer detected by Switch1. Reconnecting the Ethernet adapter restored the physical link and management connectivity.

The EIGRP playbook was successfully rerun after connectivity was restored.

The network topology and Ansible configuration files were also adjusted to accommodate the physical equipment and cabling. VLAN 23 was introduced to support the transit connection between Router2 and Router3 through Switch1.

## Final Testing Summary

All required Ansible playbooks, network verification tests, RESTCONF operations, configuration backups, Docker pipeline tests, and GitHub Actions tests were successfully completed.

The final results demonstrate successful network automation, routing connectivity, VLAN and trunk operation, RESTCONF configuration, and automated configuration validation.
