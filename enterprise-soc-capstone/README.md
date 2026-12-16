# Enterprise Home SOC Capstone

![Status](https://img.shields.io/badge/Status-In%20Progress-blue)
![Phase](https://img.shields.io/badge/Phase%203-Complete-green)
![Focus](https://img.shields.io/badge/Focus-Cybersecurity-red)

## Project Overview

The Enterprise Home SOC Capstone is an independent cybersecurity engineering project designed to simulate an enterprise IT environment and develop practical experience in security operations, network engineering, system administration, and defensive cybersecurity.

The project combines virtualization, identity management, centralized security monitoring, network segmentation, firewall administration, and controlled security testing within a self-managed homelab.

## Project Status

**Current Status:** In Progress  
**Latest Milestone:** Phase 3 — Network Defense completed December 13, 2026  
**Next Phase:** Attack and Defend

## Project Objectives

- Design and maintain a virtualized enterprise infrastructure.
- Implement centralized identity and access management.
- Collect and analyze endpoint security events.
- Develop security detections and investigate suspicious activity.
- Implement network segmentation and least-privilege firewall policies.
- Conduct controlled offensive and defensive security exercises.
- Document technical procedures, troubleshooting, and security findings.

## Technologies

| Category | Technologies |
|---|---|
| Virtualization | Proxmox VE |
| Operating Systems | Windows Server, Windows, Ubuntu Server, Kali Linux |
| Identity Management | Active Directory, Group Policy, DNS |
| Security Monitoring | Splunk Enterprise, Universal Forwarder, Sysmon |
| Network Security | OPNsense, Firewall Policies, NAT |
| Network Analysis | Packet Capture, TCP/IP, Firewall Logs |
| Remote Access | Tailscale |
| Infrastructure | Docker, OpenMediaVault, Pi-hole |
| Documentation | BookStack, GitHub |

## Network Architecture

![Enterprise SOC Network Topology](architecture/network-topology.png)

The environment is divided into three primary network zones:

- Home and production infrastructure
- Enterprise infrastructure
- Offensive security testing

OPNsense provides routing, firewall enforcement, and controlled communication between the enterprise and offensive environments.

Temporary security testing exceptions are disabled during normal operations.

## Project Phases

| Phase | Focus | Status |
|---|---|---|
| 1 | Enterprise Infrastructure | Complete |
| 2 | Security Monitoring and Detection | Complete — historical implementation |
| 3 | Network Defense | Complete |
| 4 | Attack and Defend | Upcoming |

## Technical Documentation

- [Phase 1 — Enterprise Infrastructure](phases/01-enterprise-infrastructure.md)
- [Phase 2 — Security Monitoring](phases/02-security-monitoring.md)
- [Phase 3 — Network Defense](phases/03-network-defense.md)
- [Lessons Learned](lessons-learned.md)
- [Project Roadmap](roadmap.md)

## Key Accomplishments

- Deployed a virtualized enterprise environment using Proxmox VE.
- Established an Active Directory domain with centralized authentication and Group Policy.
- Implemented Windows Security and Sysmon event collection through Splunk.
- Developed an SMB brute-force detection using authentication events.
- Configured OPNsense routing, NAT, and network segmentation.
- Established restricted DNS forwarding between enterprise and production infrastructure.
- Validated network and endpoint firewall controls through controlled ICMP and SMB testing.
- Correlated packet captures with firewall logs to distinguish network-level and endpoint-level filtering.
- Verified enterprise service availability following security policy changes.
- Established a documented security baseline for future attack-and-defend exercises.

## Related Portfolio Projects

The following projects demonstrate related skills and provide additional technical context:

- [Active Directory RBAC Lab](../active-directory-rbac-lab/)
- [Splunk Detection Engineering](../splunk-detection-engineering/)
- [Enterprise Homelab](../enterprise-homelab/)
- [Digital Forensics Investigation](../digital-forensics-investigation/)

## Project Constraints

The expiration of the Splunk Enterprise license limited continued centralized monitoring and alerting capabilities. Previously implemented detections and integrations remain documented as completed technical work.

Alternative security monitoring solutions will be evaluated during future development.

## Security and Ethics

All security testing is conducted within personally managed and authorized lab environments for educational and professional development purposes.

Public documentation excludes credentials, sensitive configurations, and unnecessary production infrastructure details.

## Author

Matthew Hyman  
Data Center Technician | Cybersecurity Professional Development

This project is independently developed and actively maintained as part of my continued technical and professional growth.
