# Enterprise SOC Home Lab | IBM QRadar, pfSense, Ubuntu & Wazuh

**Project Type:** Cybersecurity Home Lab
**Focus:** Security Operations Center (SOC), SIEM Engineering, Network Security, Endpoint Monitoring, Detection Engineering
**Platform:** VMware Workstation Pro
**Project Status:** In Progress
**Last Updated:** December 2026

---

## 1. Project Overview

This project focuses on designing, deploying, configuring, and maintaining a virtualized Security Operations Center (SOC) environment using enterprise security technologies and open-source tools.

The primary objective is to gain hands-on experience with Security Information and Event Management (SIEM), endpoint security monitoring, firewall administration, Linux systems, log collection, security event analysis, and threat detection.

The environment is being built on a personal workstation using VMware Workstation Pro.

The central SIEM platform is **IBM QRadar**, complemented by **pfSense Community Edition**, **Ubuntu Server**, and a planned **Wazuh security monitoring platform**.

The lab is designed to simulate selected components of an enterprise security infrastructure while operating within limited hardware resources.

### Project Objectives

- Deploy and administer IBM QRadar SIEM.
- Configure a virtualized pfSense firewall.
- Deploy and manage Linux servers.
- Implement secure remote administration with SSH.
- Deploy Wazuh for endpoint monitoring.
- Configure centralized security log collection.
- Develop and test security correlation rules.
- Investigate suspicious activities using SIEM data.
- Practice security event analysis and incident response.
- Document technical configurations, troubleshooting, and lessons learned.

---

## 2. Lab Infrastructure

### Physical Environment

| Component             | Configuration                                             |
| --------------------- | --------------------------------------------------------- |
| Host operating system | Windows                                                   |
| Hypervisor            | VMware Workstation Pro                                    |
| Physical RAM          | 16 GB                                                     |
| Virtualization model  | Multiple virtual machines                                 |
| Operating strategy    | VMs started and stopped according to testing requirements |

Because of hardware limitations, the environment is designed for staged testing rather than continuous operation of all virtual machines.

### Virtual Machine Inventory

| Virtual Machine | Operating System                       | Purpose                           | Status                                  |
| --------------- | -------------------------------------- | --------------------------------- | --------------------------------------- |
| QRadar          | IBM QRadar on Red Hat Enterprise Linux | Central SIEM                      | Installed                               |
| pfSense         | pfSense Community Edition 2.9.2        | Firewall and network monitoring   | Installed                               |
| Ubuntu Server   | Ubuntu Server 24.04.5 LTS              | Linux log source / endpoint       | Installed                               |
| Wazuh-SIEM      | Ubuntu Server 24.04.5 LTS              | Wazuh Manager, Indexer, Dashboard | VM created; OS installation in progress |

The VMware inventory also contains another QRadar virtual machine. The exact role and active version of each QRadar instance will be documented after verification.

---

## 3. Network Architecture

### Current Network Configuration

The initial deployment uses VMware Network Address Translation (NAT) to provide virtual machines with network connectivity.

The following IP addresses were observed during configuration.

| System        | Interface      | Observed IP        |
| ------------- | -------------- | ------------------ |
| pfSense       | em0 / WAN      | 192.168.112.128/24 |
| Ubuntu Server | ens33          | 192.168.112.130/24 |
| QRadar        | To be verified | To be documented   |
| Wazuh-SIEM    | To be assigned | To be documented   |

These are DHCP-assigned lab addresses and may change.

### Target Architecture

```
                    INTERNET
                        |
                 VMware NAT Network
                        |
                 pfSense Firewall
                  WAN / LAN
                        |
                 Isolated SOC LAN
                        |
          +-------------+-------------+
          |             |             |
      Ubuntu Server  Wazuh-SIEM    IBM QRadar
      Wazuh Agent     Manager       SIEM
      Linux Logs      Indexer
                      Dashboard
```

This diagram represents the target architecture, not a fully configured network.

The isolated LAN, Wazuh enrollment, and QRadar integrations remain to be implemented.

---

## 4. IBM QRadar SIEM Deployment

### Objective

Deploy an enterprise SIEM platform that can eventually collect, normalize, correlate, and investigate security events from multiple systems.

### Work Completed

- Created and configured QRadar virtual machines using VMware Workstation.
- Installed QRadar in a Red Hat Enterprise Linux-based environment.
- Booted the QRadar virtual machine and accessed its Linux console.
- Worked with QRadar virtual hardware and resource allocations.
- Investigated QRadar performance issues, including elevated resource consumption.
- Experimented with PCAP-based event and traffic analysis.
- Practiced virtual machine administration and service troubleshooting.

### Technologies

- IBM QRadar
- Red Hat Enterprise Linux
- VMware Workstation
- Linux command-line administration
- Network packet captures

### Current Status

The QRadar environment has been installed and used for initial testing. End-to-end ingestion from the new Ubuntu and pfSense virtual machines has not yet been verified.

### Planned Tasks

- Verify the active QRadar version and network configuration.
- Configure Linux Syslog log sources.
- Configure pfSense firewall log collection.
- Validate DSM parsing.
- Create custom correlation rules.
- Investigate generated offenses.
- Write AQL queries.
- Document detection scenarios and incident investigations.

---

## 5. pfSense Firewall Deployment

### Objective

Deploy a free, virtualized firewall to provide traffic control, network segmentation, firewall logging, and security monitoring.

### Technology

**pfSense Community Edition 2.9.2**

### Installation Process

1. Downloaded the Netgate Installer ISO for AMD64 virtual machines.
2. Created a new virtual machine using VMware Workstation.
3. Selected FreeBSD 14 as the guest operating system.
4. Configured virtual CPU, memory, storage, and networking.
5. Attached the Netgate Installer ISO.
6. Booted the installer.
7. Selected pfSense Community Edition rather than pfSense Plus.
8. Configured the installation disk.
9. Selected ZFS as the filesystem.
10. Used GPT partitioning.
11. Selected a single-disk ZFS stripe configuration.
12. Installed pfSense on a 20 GB VMware virtual NVMe disk.
13. Successfully booted into the pfSense console.

### Initial Virtual Hardware

| Component         | Configuration     |
| ----------------- | ----------------- |
| Guest OS          | FreeBSD 14 64-bit |
| Virtual disk      | 20 GB NVMe        |
| Network Adapter   | VMware NAT        |
| Adapter emulation | Intel E1000       |
| Filesystem        | ZFS               |
| Partitioning      | GPT               |

### Network Configuration

The WAN interface was configured as:

```
Interface: em0
Mode: DHCP
Observed IP: 192.168.112.128/24
```

LAN interface configuration and network segmentation are planned for the next implementation phase.

### Troubleshooting: Installer Network Failure

One of the main technical challenges during deployment was a network adapter compatibility issue.

**Initial symptoms:**

```
Cannot connect to installer daemon.
```

Network tests also returned:

```
ping: sendto: No route to host
```

Inspection of the FreeBSD network interfaces showed that the expected Ethernet interface was not available.

**Investigation:**

- Checked VMware NAT configuration.
- Verified virtual network adapter connection settings.
- Increased the virtual machine's allocated memory.
- Used the FreeBSD terminal to investigate network connectivity.
- Executed `ifconfig`.
- Identified that the guest operating system was not detecting a usable Ethernet interface.
- Investigated VMware's virtual network adapter configuration.

**Solution:**

The VMware virtual machine configuration file (`.vmx`) was edited to explicitly use an Intel E1000 adapter:

```
ethernet0.virtualDev = "e1000"
```

After restarting the VM, FreeBSD detected:

```
em0
```

The Netgate Installer then progressed successfully through installation.

### Lessons Learned

- Virtual network adapter compatibility can prevent an operating system from detecting its network interface.
- VMware NAT configuration alone does not guarantee guest connectivity.
- `ifconfig` is an important troubleshooting utility.
- VMware `.vmx` files can be used to configure virtual hardware parameters.
- Network connectivity issues should be investigated at both the hypervisor and operating system levels.

### Future Work

- Configure a dedicated LAN interface.
- Create an isolated VMware virtual network.
- Enable firewall logging.
- Forward pfSense logs to QRadar.
- Investigate blocked connections and policy violations.
- Integrate Suricata for intrusion detection.

---

## 6. Ubuntu Server Deployment

### Objective

Deploy a Linux server that can act as a monitored endpoint and generate system, authentication, and security events.

### Operating System

**Ubuntu Server 24.04.5 LTS**

### Virtual Machine Configuration

| Component           | Configuration                |
| ------------------- | ---------------------------- |
| OS                  | Ubuntu Server 24.04.5        |
| CPU                 | 2 vCPUs                      |
| RAM                 | 4 GB configured during setup |
| Disk                | 25 GB NVMe                   |
| Network             | VMware NAT                   |
| Hostname            | linuxq                       |
| Administrative user | socadmin                     |

### Installation Process

1. Downloaded the Ubuntu Server AMD64 ISO.
2. Created a virtual machine using VMware Workstation.
3. Selected Ubuntu Server as the operating system.
4. Configured networking using DHCP.
5. Configured storage using LVM.
6. Created an administrative Linux user account.
7. Enabled the OpenSSH installation option.
8. Skipped optional server snaps.
9. Completed operating system installation.
10. Removed the installation ISO.
11. Successfully booted Ubuntu Server.
12. Logged into the system using the administrative account.

### Storage Configuration

The initial installation used:

- A 25 GB virtual NVMe disk.
- An ext4 root filesystem.
- A separate `/boot` partition.
- Logical Volume Manager (LVM).

The installer initially created an approximately 11.5 GB root logical volume, leaving additional free space in the volume group for expansion.

### Network Configuration

The Ubuntu server received the following DHCP address:

```
Hostname: linuxq
Interface: ens33
IP Address: 192.168.112.130/24
```

### Basic Administration

Commands used during initial validation included:

```
hostnamectl
ip a
ip -4 addr
```

### Lessons Learned

- Ubuntu Server can be deployed without a graphical interface.
- Linux server administration is performed primarily through the command line.
- DHCP simplifies initial virtual machine networking.
- LVM provides flexible disk management.
- A server can be configured to host network services and security-monitoring software.

---

## 7. OpenSSH Configuration and Testing

### Objective

Enable secure remote administration and prepare the server to generate SSH authentication events for security monitoring.

### Installation

OpenSSH Server was selected during Ubuntu installation.

The service was inspected using:

```
sudo systemctl status ssh
```

The initial output showed:

```
Active: inactive (dead)
TriggeredBy: ssh.socket
```

This indicated a socket-activated SSH configuration.

### SSH Connection Test

A local SSH connection was initiated against the Ubuntu server:

```
ssh socadmin@192.168.112.130
```

The server responded with an SSH host key verification prompt:

```
The authenticity of host cannot be established.
Are you sure you want to continue connecting?
```

This confirmed that the SSH endpoint was reachable and responded to the connection attempt.

The available documentation does not yet verify a completed remote SSH login from the Windows host.

### Security Concepts Practiced

- SSH remote access
- Linux account authentication
- SSH host keys
- Service management with systemd
- Socket activation
- Network connectivity validation

### Planned Detection Use Cases

- Repeated failed SSH login attempts.
- Successful SSH login after multiple failures.
- Suspicious authentication activity.
- Privilege escalation using sudo.
- Connections from unexpected source IP addresses.

---

## 8. Wazuh Security Monitoring Deployment

### Objective

Implement endpoint detection and centralized security monitoring with Wazuh.

The planned Wazuh installation consists of:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Wazuh Agent on the existing Ubuntu Server

### Why Wazuh?

Wazuh was selected to provide hands-on experience with endpoint security monitoring, alert analysis, file integrity monitoring, and security detection.

It also provides a dedicated web interface for investigating endpoint events.

### Wazuh VM Configuration

| Component            | Configuration         |
| -------------------- | --------------------- |
| Virtual machine name | wazuh-SIEM            |
| Operating system     | Ubuntu Server 24.04.5 |
| RAM                  | 8 GB                  |
| CPU                  | 4 vCPUs               |
| Virtual disk         | 50 GB                 |
| Networking           | VMware NAT            |
| Hypervisor           | VMware Workstation    |

### Work Completed

- Evaluated Wazuh as an alternative to OpenEDR for Linux endpoint monitoring.
- Selected the full Wazuh deployment to obtain the web dashboard.
- Created a dedicated Wazuh virtual machine.
- Configured virtual CPU and memory resources.
- Created a separate 50 GB virtual disk.
- Attached the Ubuntu Server installation ISO.
- Successfully booted the Ubuntu installer.
- Selected the standard Ubuntu Server installation.

### Current Status

**Operating system installation in progress.**

The Wazuh Manager, Indexer, Dashboard, and Agent have not yet been verified as installed or operational.

### Planned Tasks

1. Complete Ubuntu Server installation on the Wazuh VM.
2. Install the Wazuh Manager, Indexer, and Dashboard.
3. Access the Wazuh web interface.
4. Install Wazuh Agent on the original `linuxq` server.
5. Enroll the agent with the manager.
6. Verify agent connectivity.
7. Generate test security events.
8. Analyze Wazuh alerts.
9. Export selected alerts for QRadar analysis.
10. Implement and validate an alert forwarding integration.

---

## 9. Hardware Resource Management

### Challenge

The host computer has 16 GB of physical RAM, while QRadar and the complete Wazuh platform are both resource-intensive.

Running every virtual machine simultaneously is not practical.

### Solution: Staged Execution

Instead of keeping the full infrastructure permanently operational, virtual machines are started according to the test being performed.

| Testing Scenario            | Virtual Machines                                     |
| --------------------------- | ---------------------------------------------------- |
| Linux endpoint monitoring   | Ubuntu Server + Wazuh                                |
| Firewall testing            | Ubuntu Server + pfSense                              |
| QRadar investigations       | QRadar                                               |
| Wazuh-to-QRadar integration | Sequential log export and import for initial testing |

This strategy reduces memory consumption and allows different components to be tested separately.

A future live Wazuh-to-QRadar integration would require both systems to be active simultaneously with sufficient resources.

### Skills Developed

- Virtual machine resource planning
- Memory allocation
- CPU allocation
- Virtual disk management
- Hypervisor administration
- Service troubleshooting
- Staged infrastructure testing

---

## 10. Planned Security Detection Scenarios

The following detections are planned and have not yet been fully implemented.

| ID      | Detection Scenario                | Data Source               | Tool             |
| ------- | --------------------------------- | ------------------------- | ---------------- |
| DET-001 | SSH brute-force attempts          | Linux authentication logs | Wazuh / QRadar   |
| DET-002 | Suspicious sudo activity          | Linux audit logs          | Wazuh / QRadar   |
| DET-003 | Sensitive file modification       | File integrity monitoring | Wazuh            |
| DET-004 | Network port scanning             | Firewall logs             | pfSense / QRadar |
| DET-005 | Blocked outbound connection       | Firewall logs             | pfSense / QRadar |
| DET-006 | Suspicious Linux process activity | Endpoint telemetry        | Wazuh / QRadar   |
| DET-007 | Repeated authentication failures  | Linux logs                | QRadar           |

Each completed scenario will eventually include the test methodology, collected evidence, detection logic, event analysis, and investigation findings.

---

## 11. Skills Demonstrated

### Virtualization & Infrastructure

- VMware Workstation administration
- Virtual machine deployment
- CPU, memory, and storage allocation
- Virtual network adapter configuration
- Virtual network troubleshooting

### Linux Administration

- Ubuntu Server installation
- Command-line administration
- Linux networking
- systemd services
- SSH configuration
- LVM storage management

### Network Security

- pfSense installation
- FreeBSD network troubleshooting
- Virtual firewall interfaces
- DHCP and NAT concepts
- Network segmentation planning

### Security Operations

- SIEM infrastructure deployment
- Log source onboarding planning
- Endpoint monitoring architecture
- Security event collection concepts
- Detection engineering planning
- Security incident investigation workflows

---

## 12. Project Roadmap

### Phase 1: Infrastructure Deployment

- Install VMware Workstation
- Create QRadar virtual machine
- Install pfSense Community Edition
- Troubleshoot pfSense network adapter
- Configure pfSense WAN
- Install Ubuntu Server
- Create Ubuntu administrator account
- Test SSH connectivity
- Create dedicated Wazuh VM

### Phase 2: Security Tool Integration

- Complete Wazuh VM OS installation
- Install Wazuh Manager
- Install Wazuh Indexer
- Install Wazuh Dashboard
- Install and enroll Wazuh Agent
- Verify endpoint event collection
- Configure pfSense LAN
- Configure Linux Syslog forwarding
- Onboard Linux and firewall logs into QRadar

### Phase 3: Detection Engineering

- Develop SSH brute-force detection
- Detect Linux privilege escalation
- Monitor sensitive file changes
- Create QRadar correlation rules
- Investigate generated security offenses

### Phase 4: Security Operations

- Create incident investigation reports
- Document detection rule logic
- Map detections to MITRE ATT&CK
- Document false positives
- Create reusable SOC investigation playbooks

### Phase 5: Documentation

- Add network topology diagrams
- Add sanitized installation screenshots
- Publish detection use cases
- Publish configuration examples
- Publish incident reports
- Document lessons learned

---

## 13. Troubleshooting Experience

The project has already involved several real infrastructure troubleshooting challenges.

| Issue                                                   | Investigation / Resolution                                 |
| ------------------------------------------------------- | ---------------------------------------------------------- |
| pfSense VM displayed “Operating System not found”       | Attached the correct installation ISO                      |
| Netgate Installer daemon connection error               | Investigated network availability and VM hardware          |
| pfSense showed “No route to host”                       | Identified missing network interface                       |
| VMware adapter not detected by FreeBSD                  | Changed the `.vmx` adapter configuration to Intel E1000    |
| Ubuntu installation ISO failed to unmount during reboot | Disconnected the installation media                        |
| Ubuntu root login failed                                | Used the administrator account created during installation |
| SSH service showed inactive                             | Investigated socket-activated SSH                          |
| QRadar performance issues                               | Investigated resource consumption and VM allocation        |

These experiences demonstrate practical troubleshooting across operating systems, virtualization, networking, and security software.

---

## 14. Future Improvements

Future improvements may include:

- A Windows endpoint with Sysmon.
- Suricata intrusion detection.
- MISP threat intelligence.
- Custom QRadar correlation rules.
- Automated log enrichment.
- Incident response workflows.
- A more complete isolated network architecture.
- Additional RAM to support simultaneous SIEM and EDR operations.

---

## 15. Conclusion

This project is an ongoing effort to build practical cybersecurity engineering and SOC analysis skills through hands-on infrastructure deployment.

The work completed so far includes installing IBM QRadar, deploying pfSense, resolving a FreeBSD virtual network adapter compatibility issue, configuring Ubuntu Server, and testing SSH connectivity.

The next major milestone is the completion of the Wazuh platform, followed by endpoint enrollment, security event generation, and SIEM integration.

The long-term objective is to develop a reusable cybersecurity lab capable of supporting realistic security investigations and detection engineering exercises.

**Project Status: Active Development**

*All security testing is intended to take place within an authorized, isolated laboratory environment.*

