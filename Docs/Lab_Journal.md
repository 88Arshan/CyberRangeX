# CyberRangeX Journal

---

# Project Vision

CyberRangeX is a miniature enterprise cyber range designed to simulate:

- enterprise infrastructure
- adversary behavior
- attack chains
- telemetry generation
- detection engineering
- incident investigation
- centralized monitoring

The goal is to build a realistic isolated cyber environment that includes:
- attacker systems
- enterprise workstations
- internal servers
- monitoring infrastructure
- dashboards
- attack simulations
- detections
- replayable scenarios

---

# Planned Infrastructure

## Machines

### CRX-SRV-01
Role:
- Ubuntu Server
- internal services
- file hosting
- future logging target

### CRX-ADV-01
Role:
- Kali Linux attacker machine
- adversary simulation
- reconnaissance
- testing

### CRX-WKS-01
Role:
- Windows workstation
- employee simulation
- telemetry generation
- attack target

### CRX-MON-01
Role:
- monitoring server
- centralized logging
- detections
- dashboards

---

# Folder Structure

C:\CyberRangeX\

- ISOs
- VMs
- Snapshots
- Docs
- Logs
- Scripts
- Screenshots
- AttackScenarios
- Detections
- Dashboards
- Reports
- Diagrams
- Telemetry

---

# Day 1

## Objectives Completed

- Installed VMware-based Ubuntu Server VM
- Created CyberRangeX project structure
- Downloaded Ubuntu Server ISO
- Installed Ubuntu Server
- Enabled OpenSSH during installation
- Updated Ubuntu packages
- Installed basic admin utilities
- Created first VM snapshot

---

# VM Information

## VM Name
CRX-SRV-01

## Hostname
crx-server

## Username
Mephisto999

## Network Mode
NAT

## RAM
4096 MB

## Disk Size
40 GB

## Snapshot
Fresh Ubuntu Server

---

# Linux Commands Learned

```bash
sudo apt update
sudo apt upgrade
sudo apt install
whoami
hostname
ip a
pwd
ls
systemctl status ssh


# Day 3 — Internal Network Infrastructure

## Objectives Completed

- Created isolated VMware host-only network
- Configured VMnet2
- Created CyberRangeX subnet:
  192.168.90.0/24

- Connected Ubuntu and Kali VMs to VMnet2
- Configured static IP addresses
- Verified inter-VM communication

---

# Network Topology

## CyberRangeX Internal LAN

192.168.90.0/24

### Machines

CRX-ADV-01 (Kali)
IP: 192.168.90.10
Role: Adversary / Attacker

CT-SRV-01 (Ubuntu Server)
IP: 192.168.90.20
Role: Internal Server

---

# Networking Concepts Learned

## Host-only Networking
Creates an isolated virtual network accessible only by:
- host machine
- connected VMs

Traffic does not reach the real home network or internet.

## Static IP Addressing
Manual IP assignment to ensure:
- stable infrastructure
- predictable communication
- reliable detections/logging

## NetworkManager
Kali uses NetworkManager for persistent network configuration.

Important commands learned:
- nmcli connection show
- nmcli connection modify
- nmcli connection up/down

## Netplan
Ubuntu Server uses Netplan for network configuration.

Important commands learned:
- sudo nano /etc/netplan/50-cloud-init.yaml
- sudo netplan apply

---

# Problems Encountered

- YAML indentation errors in Netplan
- Kali networking conflicts
- Temporary IP assignment disappearing after reboot
- Hostname resolution issue after renaming Kali
- VMware VM path issues after folder relocation

---

# Important Achievement

Successfully created a functioning isolated cyber range network with persistent static IP addressing and inter-machine communication.