# Enterprise SOC Capstone
## Phase 1 — Lab Foundation
### Technical Implementation Report

**Author:** Matthew Hyman  
**Project:** Enterprise SOC Capstone  
**Phase Status:** Completed  
**Discipline:** Enterprise Infrastructure, Systems Administration and Cybersecurity

---

## 1. Executive Summary

The first phase of the Enterprise SOC Capstone focused on designing and implementing a virtualized enterprise-style infrastructure capable of supporting cybersecurity monitoring, controlled attack simulation, identity management, and defensive security operations.

The environment was developed using a combination of physical computing hardware, open-source virtualization, centralized network storage, Windows Server infrastructure, and Linux-based services.

The primary objective was to establish a functional and recoverable enterprise lab that would serve as the foundation for subsequent security monitoring, detection engineering, network defense, and incident investigation exercises.

## 2. Physical Infrastructure

The infrastructure was designed around two primary physical systems, separating virtualization workloads from centralized storage and supporting infrastructure services.

| Component | Specification | Purpose |
|---|---|---|
| Virtualization host | HP EliteDesk 800 G4 Mini | Enterprise virtual machines |
| Processor | Intel Core i5-8500T | Virtualization and computing |
| Original memory | 16 GB DDR4 | Virtual machine resource allocation |
| Internal storage | 256 GB SSD | Hypervisor and VM storage |
| NAS server | Raspberry Pi 3 Model B | Centralized storage and infrastructure |
| NAS storage | 1 TB external drive | Shared files and backups |
| Management workstation | Windows-based computer | Remote administration |

This architecture established a separation between compute, storage, and administrative workloads while maintaining relatively low hardware and electricity requirements.

**Subsequent hardware improvement:** The virtualization host was upgraded to 32 GB of DDR4 memory in December 2026 to support more demanding cybersecurity exercises.

## 3. Virtualization Infrastructure

Proxmox Virtual Environment was deployed as the primary hypervisor, providing centralized management of virtual machines, virtual networking, storage, snapshots, and backups.

The virtualization environment was expanded progressively to support the following systems:

| Virtual Machine | Operating System | Role |
|---|---|---|
| Ubuntu Server | Ubuntu Linux | Docker and infrastructure services |
| DC01 | Windows Server | Active Directory and DNS |
| Windows Client | Windows | Domain-joined endpoint |
| Splunk Server | Ubuntu Linux | Centralized security monitoring |
| Kali Linux | Kali Linux | Controlled security testing |

Virtual machine configuration included:

- CPU and memory allocation.
- Virtual disk provisioning.
- VirtIO storage and network drivers.
- QEMU Guest Agent integration where applicable.
- Virtual network bridge assignment.
- Snapshot-based recovery.

The Splunk and Kali systems established the infrastructure necessary for subsequent monitoring and security testing phases.

## 4. Virtual Network Architecture

The network architecture separated household infrastructure from enterprise lab workloads using Proxmox virtual network bridges.

| Network | Interface | Function |
|---|---|---|
| Management network | vmbr0 | Hypervisor administration and household connectivity |
| Enterprise lab network | vmbr1 | Active Directory, enterprise endpoints and security workloads |

The internal enterprise network provided a dedicated environment for virtual machine communication without directly attaching every enterprise system to the household LAN.

Static IPv4 addressing and DNS configurations were implemented to provide predictable communication between infrastructure components.

This initial architecture established the foundation for the more advanced routed network segmentation and firewall enforcement implemented during Phase 3.

## 5. Active Directory Infrastructure

A Windows Server virtual machine designated DC01 was deployed as the primary domain controller.

The following infrastructure roles were implemented:

- Active Directory Domain Services.
- DNS Server.
- Global Catalog.
- Centralized identity management.
- Domain authentication.
- Group Policy administration.

A separate Windows virtual machine was configured as an enterprise endpoint and successfully joined to the Active Directory domain.

The domain-joined endpoint provided an independent administrative and testing environment, allowing identity and access-control policies to be validated without performing all administrative operations directly on the domain controller.

## 6. Role-Based Access Control

An organizational structure representing a small enterprise was implemented within Active Directory.

### Organizational Structure

| Department | Administrative Group | Standard User Group |
|---|---|---|
| Information Technology | IT_Admins | IT_Users |
| Finance | Finance_Admins | Finance_Users |
| Human Resources | HR_Admins | HR_Users |

Departmental organizational units, security groups, and user accounts were created to simulate enterprise identity management.

Delegation of Control was implemented to provide authorized administrators with specific user-management permissions while restricting unauthorized users.

Remote Server Administration Tools were installed on the domain-joined endpoint to support delegated administration.

### Permission Validation

Two complementary tests were performed to evaluate the implemented access-control model.

| Test | Expected Result | Observed Result |
|---|---|---|
| Authorized IT administrator deletes a test account | Operation permitted | Successful |
| Standard IT user attempts to delete a test account | Operation denied | Access denied |

The observed results were consistent with the intended least-privilege configuration. The negative test returned a Windows error indicating insufficient privileges or object deletion protection.

This implementation demonstrated the practical application of group-based access control, delegated administration, and permission validation.

## 7. Centralized Storage and Recovery

A Raspberry Pi 3 Model B running OpenMediaVault was configured as the centralized network storage server.

The storage environment incorporated:

- An ext4 filesystem.
- SMB/CIFS network file sharing.
- Authenticated storage access.
- Persistent network storage mounting.
- SMART storage monitoring.
- Proxmox backup integration.

The Ubuntu Server virtual machine was configured with persistent access to the NAS, reducing its dependence on local virtual disk capacity.

Proxmox snapshots and centralized backup storage were incorporated into the recovery strategy to support configuration changes and future security exercises.

Separating compute from storage improved infrastructure flexibility and provided a foundation for recovering systems following configuration errors or controlled security testing.

## 8. Remote Administration

Tailscale was implemented to provide authenticated remote access to the homelab.

Subnet routing was configured through the Raspberry Pi and Ubuntu Server infrastructure, providing access to the management and internal enterprise networks.

Remote connectivity was validated through an external network connection using:

- ICMP connectivity testing.
- Remote Desktop Protocol.
- TCP service connectivity.
- Web-based infrastructure administration.

This configuration supported remote management without requiring direct public exposure of administrative services through conventional router port forwarding.

## 9. Technical Challenges and Resolutions

| Challenge | Resolution |
|---|---|
| Proxmox management connectivity failure | Investigated MAC address associations and reassigned the management IP address |
| Ubuntu virtual disk capacity limitation | Expanded the logical volume and filesystem |
| Windows installation storage detection | Loaded the appropriate VirtIO storage driver |
| Windows Server boot failure | Corrected installation media and UEFI boot configuration |
| APIPA addressing | Configured appropriate static IPv4 settings |
| Domain connectivity issues | Corrected DNS and network configuration |
| Incorrect Active Directory object creation | Removed the incorrectly created object and recreated the intended security group |
| Incorrect delegated permissions | Reviewed and corrected Active Directory access-control entries |
| Remote network connectivity issues | Validated physical connectivity, neighbor information and subnet routes |

These challenges reinforced the importance of systematic troubleshooting across physical infrastructure, networking, virtualization, operating systems, and identity services.

## 10. Implementation Validation

| Validation Objective | Result |
|---|---|
| Proxmox virtualization operational | Passed |
| Linux and Windows virtual machines deployed | Passed |
| Internal virtual network communication | Passed |
| Active Directory domain controller operational | Passed |
| Domain DNS resolution | Passed |
| Windows endpoint domain membership | Passed |
| Delegated administrative operation | Passed |
| Standard-user operation restricted | Observed denial |
| Persistent NAS connectivity | Passed |
| Proxmox backup storage integration | Configured |
| Remote subnet connectivity | Passed |

The implemented infrastructure established the functional baseline required for subsequent cybersecurity exercises.

## 11. Supporting Projects and Evidence

### Infrastructure
- [Proxmox Host Summary](photos/proxmox-summary.png)
- [Virtual Network Bridges](photos/network-bridges.png)
- [Centralized NAS Storage](photos/nas-storage.png)

### Active Directory and Access Control
- [Active Directory Organizational Units](photos/active-directory.png)
- [Security Group Structure](photos/ad-ou-group-structure.png)
- [Delegation of Control](photos/admin-delegation-of-control.jpg)
- [Administrator Permission Test](photos/rbac-local-admin-allowed.png)
- [Standard User Permission Denial](photos/rbac-standard-user-denied.png)

Infrastructure screenshots reflect the environment as of December 22, 2026. Historical RBAC screenshots document earlier implementation and validation.

### Related Portfolio Projects
- [Enterprise Homelab Infrastructure](../../../enterprise-homelab)
- [Active Directory Administration and RBAC](../../../active-directory-rbac-lab)


## 12. Conclusion

Phase 1 successfully established the enterprise infrastructure required for the Enterprise SOC Capstone.

The resulting environment combines virtualization, centralized identity management, network storage, remote administration, and dedicated cybersecurity systems within a controlled lab architecture.

The infrastructure provides a reusable foundation for security telemetry collection, detection engineering, network defense, controlled attack simulation, incident investigation, and future risk assessment.

The completion of this phase established the technical baseline necessary to transition into Phase 2 — SIEM and Endpoint Telemetry.
