# Windows 10 SOC Home Lab – Employee Workstation

## Project Overview

This project documents the deployment and configuration of a Windows 10 virtual machine designed to simulate an employee workstation in a Security Operations Center (SOC) home lab.

The objective is to build practical experience with:

- Windows administration
- User account management
- Authentication events
- Windows Event Viewer
- Security monitoring
- Incident investigation

## Lab Environment

| Component | Details |
|---|---|
| Host OS | Windows 11 |
| Virtualization | Oracle VirtualBox |
| Guest OS | Windows 10 |
| VM Name | SOC Lab Employee |
| Network | NAT |
| Administrator Account | hp |
| Standard User | soc-analyst |

## Completed Tasks

- [x] Created Windows 10 virtual machine
- [x] Installed Windows 10 from ISO
- [x] Installed VirtualBox Guest Additions
- [x] Configured bidirectional clipboard
- [x] Created a VM snapshot
- [x] Restored internet connectivity
- [x] Added a computer description
- [x] Created a standard user account
- [x] Verified standard-user permissions

## Security Relevance

A realistic SOC environment requires understanding normal user behavior and authentication activity.

The `soc-analyst` account represents a regular employee account, while the `hp` account represents an administrator account.

This separation allows future investigation of:

- Successful logons
- Failed logon attempts
- Privilege changes
- Account misuse
- Suspicious authentication behavior

## Lessons Learned

### 1. Virtual machines provide an isolated environment

VirtualBox allows me to build and test a security lab without directly affecting my primary operating system.

### 2. User privileges matter

The `soc-analyst` account was configured as a Standard User rather than an Administrator.

This is important because excessive privileges can increase the impact of a compromised account.

### 3. Troubleshooting is part of SOC work

During setup, I experienced an internet connectivity issue inside the VM. I investigated the VM environment and restored connectivity.

This reinforced the importance of troubleshooting systematically instead of making random changes.

## Next Steps

- Generate successful and failed login events
- Investigate Windows Event Viewer
- Learn Windows Security Event IDs
- Install Sysmon
- Create simulated security incidents
- Forward logs to a SIEM
- Build detection rules
