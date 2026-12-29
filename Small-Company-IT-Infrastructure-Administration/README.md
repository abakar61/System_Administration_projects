# Small Company IT Infrastructure Administration

## Project Overview

This project focuses on designing, implementing, configuring, securing, and maintaining a small company's IT infrastructure using Windows Server 2025 and Windows 11 Pro.

The simulated company has approximately 20 employees distributed across four departments:

- IT Department
- Finance Department
- Human Resources Department
- Operations Department

The objective is to build a centralized IT infrastructure where employees can securely access company resources, authenticate using domain accounts, communicate over the internal network, and access departmental files according to their permissions.

The project is implemented in Oracle VirtualBox using three virtual machines connected through an isolated internal network.

## Project Objectives

The main objectives are to:

- Deploy and configure Windows Server 2025.
- Establish centralized user and computer management using Active Directory.
- Configure DNS and DHCP services.
- Join Windows 11 client computers to the company domain.
- Create and manage employee accounts, organizational units, and security groups.
- Implement Group Policy for centralized administration.
- Configure a centralized file server and departmental permissions.
- Enable secure remote administration.
- Configure firewall and security policies.
- Monitor system performance and Windows event logs.
- Implement backup and recovery procedures.
- Troubleshoot common system administration problems.

## Network Architecture

The infrastructure consists of one Windows Server and two Windows 11 client machines.

### Virtual Machines

| Virtual Machine | Hostname | Operating System | Role |
|---|---|---|---|
| COMPANY-SERVER01 | SERVER01 | Windows Server 2025 | Domain Controller and Infrastructure Server |
| COMPANY-CLIENT01 | CLIENT01 | Windows 11 Pro | Employee Workstation |
| COMPANY-CLIENT02 | CLIENT02 | Windows 11 Pro | Employee Workstation |

### Network Configuration

| Parameter | Configuration |
|---|---|
| Network Name | COMPANY-LAN |
| Network Type | VirtualBox Internal Network |
| Network Address | 192.168.10.0/24 |
| Subnet Mask | 255.255.255.0 |
| Server IP | 192.168.10.10 |
| Client IP Addresses | Assigned through DHCP |
| Domain Name | company.local |
| DNS Server | 192.168.10.10 |

### Network Topology

![Company Network Topology](01-Network-Design/network-topology.png)

## Technologies and Tools

- Oracle VirtualBox
- Windows Server 2025
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- DNS Server
- DHCP Server
- Group Policy Management
- Windows Defender Firewall
- NTFS Permissions
- Remote Desktop Protocol (RDP)
- Windows PowerShell
- Windows Server Backup
- Event Viewer
- Performance Monitor

## Project Implementation

The project is divided into the following implementation phases.

### Phase 1: Windows Server Installation and Configuration

**Tasks:**

1. Create the Windows Server 2025 virtual machine.
2. Install Windows Server with Desktop Experience.
3. Rename the server to SERVER01.
4. Configure the server's static IP address.
5. Configure the internal network adapter.
6. Verify basic network connectivity.

**Evidence and screenshots:**

![Company Network Topology](Screenshoots/02-Windows-Server-Installation/screenshots1.png)



![Company Network Topology](Screenshoots/02-Windows-Server-Installation/screenshots2.png)



![Company Network Topology](Screenshoots/02-Windows-Server-Installation/screenshots3.png)



![Company Network Topology](Screenshoots/02-Windows-Server-Installation/screenshots4.png)





### Phase 2: Windows 11 Client Installation

**Tasks:**

1. Create CLIENT01 and CLIENT02 virtual machines.
2. Install Windows 11 Pro.
3. Configure their computer names.
4. Connect both clients to COMPANY-LAN.
5. Verify network adapter configurations.

**Evidence and screenshots:**

![Company Network Topology](Screenshoots/03-Client-Installation/screenshoot1.png)



![Company Network Topology](Screenshoots/03-Client-Installation/screenshoot2.png)



![Company Network Topology](Screenshoots/03-Client-Installation/screenshoot3.png)



![Company Network Topology](Screenshoots/03-Client-Installation/screenshoot4.png)




### Phase 3: Active Directory Domain Services

**Tasks:**

1. Install the AD DS role.
2. Promote SERVER01 to a Domain Controller.
3. Create the company.local domain.
4. Create departmental Organizational Units.
5. Create 20 employee accounts.
6. Create departmental security groups.
7. Assign employees to the appropriate groups.

**Evidence and screenshots:**

1. AD DS role installation

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot1.png)



2. Domain Controller and domain

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot2.png)



3. Departmental Organizational Units

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot3.png)



4. IT employee accounts

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot4.png)



5. Finance employee accounts

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot5.png)



6. HR employee accounts

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot6.png)



7. Operations employee accounts

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot7.png)



8. Group membership verification

- show members in GG_IT

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot8.png)



- show members in GG_Finance

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot9.png)



- show members in GG_HR

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot10.png)




- show members in GG_Operations

![Company Network Topology](Screenshoots/04-Active-Directory/screenshot11.png)





### Phase 4: Domain Joining

**Tasks:**

1. Configure client DNS settings.
2. Join CLIENT01 to company.local.
3. Join CLIENT02 to company.local.
4. Verify domain authentication.
5. Verify both computers in Active Directory.
6. Organize computer accounts into their respective OUs.

**Evidence and screenshots:**



01 – CLIENT01-PRO domain membership

![Company Network Topology](Screenshoots/05-Domain-Joining/screenshot1.png)




02 – John Smith domain authentication

![Company Network Topology](Screenshoots/05-Domain-Joining/screenshot2.png)




03 – Computer account in Workstations OU

![Company Network Topology](Screenshoots/05-Domain-Joining/screenshot3.png)



04 – IT employee accounts

![Company Network Topology](Screenshoots/05-Domain-Joining/screenshot4.png)



05 – IT security group membership

![Company Network Topology](Screenshoots/05-Domain-Joining/screenshot5.png)


### Phase 5: DNS Administration

**Tasks:**

1. Verify the DNS Server role.
2. Configure the forward lookup zone.
3. Configure the reverse lookup zone.
4. Verify DNS records.
5. Test hostname resolution.
6. Verify domain controller discovery.

**Evidence and screenshots:**



01 – dns-role.png

![Company Network Topology](Screenshoots/06-DNS/screenshot1.png)



02 – forward-lookup-zone.png

![Company Network Topology](Screenshoots/06-DNS/screenshot2.png)



03 – reverse-lookup-zone.png

![Company Network Topology](Screenshoots/06-DNS/screenshot3.png)




04 – dns-resolution-test.png

![Company Network Topology](Screenshoots/06-DNS/screenshot4.png)



### Phase 6: DHCP Administration

**Tasks:**

1. Install the DHCP Server role.
2. Authorize DHCP in Active Directory.
3. Create the COMPANY-LAN DHCP scope.
4. Configure the address pool.
5. Configure DNS options.
6. Activate the DHCP scope.
7. Verify automatic IP assignment on both clients.

**Evidence and screenshots:**



1. DHCP Server role installed

![Company Network Topology](Screenshoots/07-DHCP/screenshot1.png)




2. DHCP authorization

![Company Network Topology](Screenshoots/07-DHCP/screenshot2.png)




3. DHCP scope configuration

![Company Network Topology](Screenshoots/07-DHCP/screenshot3.png)



4. DHCP DNS options

![Company Network Topology](Screenshoots/07-DHCP/screenshot4.png)



5. CLIENT01-PRO automatic IP assignment

![Company Network Topology](Screenshoots/07-DHCP/screenshot6.png)



6. CLIENT02 automatic IP assignment

![Company Network Topology](Screenshoots/07-DHCP/screenshot5.png)




7. Client-to-client connectivity

- On CLIENT01-PRO:

![Company Network Topology](Screenshoots/07-DHCP/screenshot7.png)




- On CLIENT02:

![Company Network Topology](Screenshoots/07-DHCP/screenshot8.png)



### Phase 7: Group Policy Administration

**Tasks:**

1. Configure password policies.
2. Configure account lockout policies.
3. Create departmental Group Policy Objects.
4. Apply desktop restrictions.
5. Configure screen-lock policies.
6. Configure firewall policies.
7. Verify GPO application on client machines.

**Evidence and screenshots:**



1. Group Policy Management

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot1.png)




2. Password Policy

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot2.png)




3. Account Lockout Policy

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot3.png)




4. Departmental GPOs

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot4.png)




5. Finance Department Restrictions

- Prohibit access to Control Panel and PC settings.

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot5.png)




5. Finance Department Restrictions

- Find the Command Prompt restriction

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot6.png)





7. HR Department Restriction

- Prevent changing desktop background

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot7.png)





8. Operations Department Restriction

- Prevent changing theme

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot8.png)





9. IT Department Restriction

- Prevent changing screen saver

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot9.png)





11. Windows Defender Firewall Policy


- Domain Profile

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot10.png)



- Private Profile

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot11.png)



-  Public profile

![Company Network Topology](Screenshoots/08-Group-Policy/screenshot12.png)



### Phase 8: File Server Administration

**Tasks:**

1. Create departmental shared folders.
2. Configure network file sharing.
3. Configure NTFS permissions.
4. Configure share permissions.
5. Assign permissions through security groups.
6. Test authorized and unauthorized access.

**Evidence and screenshots:**



1. Departmental folders

![Company Network Topology](Screenshoots/09-File-Server/screenshot1.png)




2. NTFS permissions of IT

![Company Network Topology](Screenshoots/09-File-Server/screenshot2.png)




3. NTFS permissions of Finance

![Company Network Topology](Screenshoots/09-File-Server/screenshot3.png)





4. NTFS permissions of HR

![Company Network Topology](Screenshoots/09-File-Server/screenshot4.png)





5. NTFS permissions of Operations

![Company Network Topology](Screenshoots/09-File-Server/screenshot5.png)




1. Share permissions of IT

![Company Network Topology](Screenshoots/09-File-Server/screenshot6.png)




2. Share permissions of Finance

![Company Network Topology](Screenshoots/09-File-Server/screenshot7.png)



3. Share permissions of HR

![Company Network Topology](Screenshoots/09-File-Server/screenshot8.png)



4. Share permissions of Operations

![Company Network Topology](Screenshoots/09-File-Server/screenshot9.png)




5. Network access verification

Log in as COMPANY\dbrown

Open CMD and execute:

dir \\SERVER01\IT

![Company Network Topology](Screenshoots/09-File-Server/screenshot10.png)




### Phase 9: Remote Administration

**Tasks:**

1. Enable Remote Desktop.
2. Configure appropriate firewall rules.
3. Restrict remote access to authorized administrators.
4. Test RDP connectivity.
5. Configure and test PowerShell Remoting.

**Evidence and screenshots:**




1. Enable Remote Desktop

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot1.png)





2. Remote Desktop firewall rule

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot2.png)





 3. Restrict remote access to authorized users

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot3.png)

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot4.png)





4. Successful RDP connection

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot5.png)





5. Configure PowerShell Remoting

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot6.png)




6. Test PowerShell Remoting

![Company Network Topology](Screenshoots/10-Remote-Administration/screenshot7.png)



### Phase 10: Security Administration

**Tasks:**

1. Configure Windows Defender Firewall.
2. Review inbound and outbound firewall rules.
3. Apply security updates.
4. Review user privileges.
5. Configure account security.
6. Review authentication and security events.
7. Test access restrictions.

**Evidence and screenshots:**

- 01-firewall-rules.png
- 02-security-settings.png
- 03-security-event-logs.png

### Phase 11: Monitoring, Backup and Recovery

**Tasks:**

1. Monitor CPU and memory utilization.
2. Monitor disk usage.
3. Monitor system services.
4. Review Windows Event Viewer.
5. Configure Windows Server Backup.
6. Back up company files.
7. Back up critical server information.
8. Test backup restoration.

**Evidence and screenshots:**

- 01-resource-monitor.png
- 02-event-viewer.png
- 03-backup-configuration.png
- 04-backup-verification.png

### Phase 12: Troubleshooting

Common system administration incidents will be deliberately simulated and resolved.

Examples include:

- Domain joining failures.
- DNS resolution problems.
- DHCP address assignment failures.
- Incorrect file permissions.
- Group Policy application failures.
- Remote Desktop connectivity problems.
- Windows services failures.
- Disk space problems.

Each incident will include the problem, symptoms, investigation, root cause, solution, and verification evidence.

## Project Documentation and Evidence

Every implementation phase contains its own configuration documentation and screenshots.

Screenshots are stored in their corresponding phase folders to provide evidence of actual configurations and successful tests.

The documentation includes:

- Configuration procedures.
- Commands and administrative tools.
- Screenshots of configurations.
- Verification and testing results.
- Troubleshooting procedures.
- Lessons learned.

## Expected Project Outcomes

At the end of this project, the infrastructure should demonstrate:

- Centralized employee and computer management.
- Functional Active Directory authentication.
- Working DNS and DHCP services.
- Successful domain integration of Windows clients.
- Centralized Group Policy administration.
- Secure departmental file sharing.
- Remote system administration.
- Basic security monitoring.
- Backup and recovery capabilities.
- Practical troubleshooting skills.

## Future Implementation

After completing the Windows infrastructure, the same small-company administration scenario will be implemented using Ubuntu Linux.

The Linux implementation will cover equivalent administration areas, including user and group management, permissions, SSH, Samba, DNS, DHCP, firewall configuration, monitoring, and backup.

The two implementations will be documented separately to compare Windows and Linux system administration approaches.

## Project Status

**Status:** In Progress

**Environment:** Oracle VirtualBox

**Operating Systems:** Windows Server 2025 and Windows 11 Pro

**Project Type:** Practical System Administration and Infrastructure Deployment

---

**Author:** Ali Abakar Mahamat

**GitHub:** [abakar61](https://github.com/abakar61)