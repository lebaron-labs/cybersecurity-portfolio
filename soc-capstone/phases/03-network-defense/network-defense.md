# Phase 3 — Network Defense

**Status:** Complete  
**Completion Date:** December 13, 2026

## Overview

The third phase focused on securing the enterprise infrastructure through network segmentation, centralized routing, firewall policy enforcement, and defense-in-depth validation.

The primary objective was to establish a secure baseline for future controlled attack-and-defend exercises without disrupting legitimate enterprise operations.

## Network Architecture

![Network Topology](../architecture/network-topology.png)

| Network Zone | Purpose |
|---|---|
| Home / Production | Physical infrastructure and production services |
| Enterprise | Domain services, Windows endpoints, and security infrastructure |
| Offensive | Isolated security testing environment |

## Technologies

- OPNsense
- Proxmox virtual networking
- Windows Defender Firewall
- Active Directory DNS
- Pi-hole
- TCP/IP
- Source NAT
- Packet capture and firewall log analysis

## Implementation

### Network Segmentation

Configured dedicated virtual network bridges to separate enterprise infrastructure from offensive security systems.

Deployed OPNsense as the centralized routing and firewall platform.

Migrated Kali Linux to a dedicated offensive security network and configured its addressing, default gateway, and DNS settings.

### Routing and NAT

Configured enterprise endpoints to communicate through OPNsense rather than relying on direct connections to the production network.

Validated:

- Default gateway connectivity
- Internet access
- Automatic source NAT
- Internal and external DNS resolution

### DNS Security Integration

Configured the enterprise domain controller to forward external DNS requests to Pi-hole.

Implemented a narrowly scoped firewall exception permitting DNS traffic from the domain controller to the production DNS service.

Other tested production network services remained inaccessible from the enterprise environment.

### Firewall Policy

| Source | Destination | Policy |
|---|---|---|
| Enterprise | Internet | Allow |
| Offensive | Internet | Allow |
| Offensive | Production | Block |
| Offensive | Enterprise | Block |
| Enterprise | Offensive | Block |
| Enterprise | Production | Block with restricted DNS exception |
| Enterprise Client | Domain Controller | Allow |
| Kali | Authorized Windows testing services | Disabled by default |

Firewall rules were organized to ensure specific exceptions and restrictions were evaluated before broader allow policies.

## Controlled Security Validation

### ICMP Testing

Temporarily permitted ICMP communication from Kali Linux to an authorized Windows endpoint.

Configured corresponding restrictions on Windows Defender Firewall.

Validated that the Windows endpoint was reachable while the domain controller remained inaccessible from the offensive network.

### SMB Testing

Temporarily permitted TCP port 445 from Kali Linux to the authorized Windows endpoint.

Initial connection attempts failed despite OPNsense forwarding the traffic.

Further investigation confirmed that SMB was listening on the endpoint and that Windows Defender Firewall required a corresponding exception.

After implementing the endpoint rule, TCP connectivity was successfully established.

The domain controller remained inaccessible over SMB from the offensive network.

This demonstrated defense in depth through independent network and endpoint security controls.

Successful TCP connectivity did not imply successful authentication or access to shared files.

## Packet Capture and Firewall Log Correlation

### Investigation Objective

Determine whether a failed TCP connection was caused by network-level filtering or endpoint-level filtering.

### Methodology

1. Generate a controlled TCP connection attempt.
2. Capture traffic on the OPNsense offensive interface.
3. Identify source and destination addresses, ports, and TCP flags.
4. Correlate packet timestamps with firewall log entries.
5. Compare firewall decisions against endpoint behavior.

### Observations

Repeated TCP SYN packets were observed without a corresponding SYN-ACK response.

Two separate filtering scenarios produced the same connection timeout.

| Scenario | Network Firewall | Endpoint Firewall | Result |
|---|---|---|---|
| Endpoint filtering | Allow | Block | Timeout |
| Network filtering | Block | Not reached | Timeout |

Firewall log correlation distinguished the two scenarios.

### Key Finding

A connection timeout alone does not identify the security control responsible for blocking traffic.

Packet capture and firewall log correlation provide stronger evidence when investigating network connectivity and security events.

## Enterprise Regression Testing

Following firewall configuration, legitimate enterprise services were tested to ensure that security restrictions did not introduce operational failures.

| Test | Result |
|---|---|
| Active Directory secure channel | Passed |
| Internal DNS resolution | Passed |
| External DNS resolution | Passed |
| Internet connectivity | Passed |
| Computer Group Policy | Passed |
| User Group Policy | Passed |
| Internal SMB connectivity | Passed |
| SYSVOL access | Passed |

## Final Security Baseline

Temporary ICMP and SMB testing exceptions were disabled on both OPNsense and Windows Defender Firewall.

Additional firewall restrictions were implemented to prevent enterprise systems from initiating connections toward the offensive network.

Unused default IPv6 allow policy was disabled on the enterprise firewall interface.

The resulting routed IPv4 baseline was validated through connectivity testing and firewall log analysis.

## Troubleshooting and Constraints

Challenges encountered included:

- Firewall rule precedence and direction.
- Incorrect gateway selection.
- DNS forwarding and resolution.
- Endpoint firewall restrictions.
- Virtual network addressing conflicts.
- Hypervisor resource limitations.
- Unexpected hardware restarts.

Hardware instability remains under investigation and was not conclusively attributed to memory capacity.

Alternative routing paths and broader security hardening remain potential future improvements.

## Skills Demonstrated

- Network security engineering
- Firewall administration
- Network segmentation
- Routing and NAT
- DNS administration
- TCP/IP analysis
- Packet capture
- Firewall log correlation
- Defense in depth
- Least privilege
- Enterprise regression testing
- Technical troubleshooting

## Outcome

Established a segmented enterprise environment with validated routed IPv4 security controls, controlled testing exceptions, and functional enterprise services.

This phase provides the foundation for future attack-and-defend exercises.

[Return to Capstone Overview](../README.md)
