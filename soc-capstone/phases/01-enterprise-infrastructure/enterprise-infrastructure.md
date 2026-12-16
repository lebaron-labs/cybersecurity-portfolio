# Phase 1 — Enterprise Infrastructure

**Status:** Complete

## Overview

The first phase established the foundational infrastructure required to simulate an enterprise IT environment and support subsequent cybersecurity exercises.

## Objectives

- Deploy a centralized virtualization platform.
- Establish Windows and Linux server infrastructure.
- Implement centralized identity and access management.
- Configure internal network connectivity.
- Establish backup and recovery procedures.

## Infrastructure

| Component | Purpose |
|---|---|
| Proxmox VE | Virtualization and infrastructure management |
| Windows Server | Active Directory domain controller |
| Windows Client | Domain-joined enterprise endpoint |
| Ubuntu Server | Linux infrastructure and supporting services |
| Splunk Server | Centralized security monitoring |
| Kali Linux | Authorized security testing |
| OpenMediaVault | Network storage and infrastructure backups |

## Implementation

### Virtualization

Deployed Proxmox VE on dedicated physical hardware and configured virtual machines to support enterprise administration, security monitoring, and controlled security testing.

Configured virtual networking, storage allocation, snapshots, and virtual machine backups.

### Active Directory

Deployed a Windows Server domain controller and established an Active Directory environment.

Implemented and validated:

- Active Directory Domain Services
- Internal DNS resolution
- Domain-joined Windows endpoints
- Centralized authentication
- Group Policy processing
- Internal SMB and SYSVOL access

### Linux Infrastructure

Deployed Ubuntu Server to support Linux administration, containerized applications, and supporting infrastructure services.

### Backup and Recovery

Integrated network-attached storage with Proxmox to support virtual machine backups.

Utilized snapshots and backup restoration procedures to preserve system configurations and recover previous infrastructure states.

### Remote Access

Implemented Tailscale subnet routing to support authorized remote administration of lab infrastructure.

## Validation

- Successful virtual machine deployment
- Successful domain authentication
- Functional internal DNS resolution
- Successful Group Policy processing
- Verified remote administration
- Successful virtual machine backup and restoration

## Skills Demonstrated

- Virtualization
- Windows Server administration
- Active Directory
- Linux administration
- Network configuration
- Backup and recovery
- Infrastructure troubleshooting

## Outcome

Established a functional enterprise infrastructure capable of supporting centralized security monitoring, network defense, and future attack-and-defend exercises.

## Related Projects

- [Enterprise Homelab](../../enterprise-homelab/)
- [Active Directory RBAC Lab](../../active-directory-rbac-lab/)

[Return to Capstone Overview](../README.md)
