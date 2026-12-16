# Enterprise Home SOC Capstone — Project Roadmap

## Project Overview

The Enterprise Home SOC Capstone is an independent cybersecurity engineering project designed to demonstrate a complete defensive security lifecycle within a simulated enterprise environment.

### Core Security Lifecycle

Build → Collect Logs → Simulate Attacks → Detect → Investigate → Harden → Retest → Document Risk

## Current Project Status

- **Status:** In Progress
- **Latest Milestone:** Phase 3 — Network Defense
- **Milestone Completion:** December 13, 2026
- **Current Focus:** Phase 4 — Attack and Defend

## Phase Overview

| Phase | Focus | Status |
|---|---|---|
| 01 | Lab Foundation | Complete |
| 02 | SIEM and Endpoint Telemetry | Complete — Initial Implementation |
| 03 | Network Defense | Complete |
| 04 | Attack and Defend | Upcoming |
| 05 | PCAP Analysis | Upcoming |
| 06 | Phishing Analysis | Upcoming |
| 07 | GRC Risk Assessment | Upcoming |
| 08 | Honeypot Deployment | Upcoming |
| 09 | AI-Assisted Security Analysis | Optional |
| 10 | Portfolio Completion | Ongoing |

---

## Phase 1 — Lab Foundation

**Status:** Complete

### Objectives

- [x] Deploy Proxmox virtualization.
- [x] Configure isolated and production network bridges.
- [x] Establish a Windows Active Directory domain.
- [x] Deploy a domain-joined Windows endpoint.
- [x] Deploy Ubuntu, Splunk, and Kali Linux systems.
- [x] Configure Splunk Universal Forwarders.
- [x] Implement authorized remote-access routing.
- [x] Establish infrastructure backup and recovery procedures.

### Deliverable

A functional virtualized enterprise environment capable of supporting security monitoring, network defense, and controlled security assessments.

[Phase 1 Documentation](phases/01-enterprise-infrastructure.md)

---

## Phase 2 — SIEM and Endpoint Telemetry

**Status:** Complete — Initial Implementation

### Objectives

- [x] Deploy Splunk Enterprise.
- [x] Configure centralized Windows Security event collection.
- [x] Configure Linux log forwarding.
- [x] Integrate Sysmon endpoint telemetry.
- [x] Develop SPL searches for authentication activity.
- [x] Develop an SMB brute-force detection.
- [x] Configure threshold-based security alerting.
- [x] Validate security event ingestion and detection behavior.

### Continuing Objectives

- [ ] Expand endpoint telemetry coverage.
- [ ] Develop additional security reports and dashboards.
- [ ] Restore sustainable centralized monitoring capabilities.

### Project Constraint

The expiration of the Splunk Enterprise license limited continued monitoring and alerting capabilities.

Previously completed implementations remain documented. Alternative SIEM platforms, including Wazuh, may be evaluated to support subsequent phases.

### Deliverable

A documented centralized security monitoring implementation demonstrating endpoint telemetry collection, authentication monitoring, and detection engineering.

[Phase 2 Documentation](phases/02-security-monitoring.md)

---

## Phase 3 — Network Defense

**Status:** Complete

**Completion Date:** December 13, 2026

### Objectives

- [x] Deploy OPNsense as a centralized firewall.
- [x] Configure enterprise routing and source NAT.
- [x] Separate production, enterprise, and offensive network zones.
- [x] Migrate Kali Linux to a dedicated offensive network.
- [x] Implement least-privilege firewall policies.
- [x] Configure restricted DNS forwarding to Pi-hole.
- [x] Validate controlled ICMP connectivity.
- [x] Validate controlled SMB connectivity.
- [x] Demonstrate network and endpoint defense in depth.
- [x] Analyze packet captures and firewall logs.
- [x] Validate Active Directory and enterprise service availability.
- [x] Establish bidirectional routed IPv4 isolation.
- [x] Disable temporary testing exceptions.
- [x] Document the final network architecture and security baseline.

### Deliverable

A segmented enterprise environment with validated routed IPv4 firewall controls, functional enterprise services, and controlled access policies for future security exercises.

[Phase 3 Documentation](phases/03-network-defense.md)

---

## Phase 4 — Attack and Defend

**Status:** Upcoming

### Objectives

- [ ] Define authorized testing scope and rules of engagement.
- [ ] Establish security monitoring and evidence collection.
- [ ] Conduct controlled Active Directory authentication and account security exercises.
- [ ] Simulate suspicious PowerShell activity.
- [ ] Investigate account and privileged-group changes.
- [ ] Analyze authentication failures and suspicious logon activity.
- [ ] Develop and validate security detections.
- [ ] Investigate observed security events.
- [ ] Implement appropriate defensive countermeasures.
- [ ] Retest security controls following remediation.
- [ ] Restore the secure infrastructure baseline.

### Deliverable

Documented attack-and-defend case studies demonstrating the complete detection, investigation, remediation, and retesting lifecycle.

---

## Phase 5 — PCAP Analysis

**Status:** Upcoming

### Objectives

- [ ] Capture or analyze traffic associated with controlled security exercises.
- [ ] Identify communicating hosts and network protocols.
- [ ] Analyze TCP connection behavior.
- [ ] Identify suspicious network activity and relevant indicators.
- [ ] Reconstruct network activity timelines.
- [ ] Correlate packet captures with firewall logs.
- [ ] Correlate network evidence with endpoint and SIEM telemetry.
- [ ] Document findings and supporting evidence.

### Deliverable

A network security investigation report demonstrating packet analysis, event correlation, timeline reconstruction, and evidence-based conclusions.

### Existing Foundation

Initial TCP packet capture and firewall log correlation exercises were completed during Phase 3. This phase will expand those skills into dedicated security investigations.

---

## Phase 6 — Phishing Analysis

**Status:** Upcoming

### Objectives

- [ ] Examine suspicious email samples.
- [ ] Analyze email headers and routing information.
- [ ] Identify sender and Reply-To mismatches.
- [ ] Examine suspicious URLs and attachments safely.
- [ ] Review SPF, DKIM, and DMARC authentication results.
- [ ] Identify potential indicators of compromise.
- [ ] Assess phishing techniques and associated risks.
- [ ] Recommend appropriate response and remediation actions.
- [ ] Document investigation findings.

### Deliverable

A structured phishing investigation report containing technical evidence, identified indicators, risk classification, and recommended response actions.

---

## Phase 7 — GRC Risk Assessment

**Status:** Upcoming

### Objectives

- [ ] Establish an enterprise asset inventory.
- [ ] Identify relevant threats and vulnerabilities.
- [ ] Evaluate risk likelihood and impact.
- [ ] Develop a risk register.
- [ ] Map implemented security controls to identified risks.
- [ ] Document observed control effectiveness.
- [ ] Identify residual risks.
- [ ] Recommend remediation and risk treatment strategies.
- [ ] Document remediation evidence and retest results.

### Deliverable

An enterprise lab risk assessment containing an asset inventory, risk register, security control mapping, remediation recommendations, and residual risk documentation.

---

## Phase 8 — Honeypot Deployment

**Status:** Upcoming

### Objectives

- [ ] Deploy Cowrie within a dedicated, isolated network segment.
- [ ] Implement appropriate network access restrictions.
- [ ] Configure centralized honeypot log collection.
- [ ] Forward honeypot telemetry to the selected SIEM platform.
- [ ] Generate controlled activity for validation.
- [ ] Analyze observed authentication attempts.
- [ ] Analyze recorded command activity.
- [ ] Develop relevant searches and dashboards.
- [ ] Document findings and containment controls.

### Deliverable

An isolated honeypot implementation demonstrating deception technology, security telemetry collection, and suspicious activity analysis.

---

## Phase 9 — AI-Assisted Security Analysis

**Status:** Optional Extension

### Objectives

- [ ] Develop a small phishing-email analysis application.
- [ ] Implement deterministic email security checks.
- [ ] Integrate AI-assisted explanations and risk classification.
- [ ] Produce structured security analysis results.
- [ ] Establish human review and validation requirements.
- [ ] Evaluate accuracy and potential false positives.
- [ ] Optionally integrate structured results with the SIEM.

### Deliverable

A human-reviewed, AI-assisted phishing analysis tool that supplements traditional security analysis rather than replacing analyst judgment.

This extension is optional and is not required for completion of the core capstone.

---

## Phase 10 — Portfolio Completion

**Status:** Ongoing

### Objectives

- [x] Establish initial public-facing capstone documentation.
- [x] Document the initial infrastructure and network defense phases.
- [ ] Organize sanitized technical screenshots.
- [ ] Maintain updated network architecture diagrams.
- [ ] Document security detections and investigation results.
- [ ] Document remediation and validation procedures.
- [ ] Publish completed phase documentation.
- [ ] Develop a final capstone summary.
- [ ] Update professional resume and LinkedIn profile.
- [ ] Incorporate relevant accomplishments into targeted career applications.

### Deliverable

A professional cybersecurity portfolio demonstrating practical experience across infrastructure engineering, security operations, network defense, incident investigation, and risk management.

Portfolio development will continue alongside technical development rather than waiting until the entire capstone is complete.

---

## Supporting Infrastructure Maintenance

The following objectives support the capstone but are managed separately from its primary security phases.

- [ ] Expand hypervisor memory capacity.
- [ ] Investigate unexpected hardware restarts.
- [ ] Review infrastructure backup and recovery procedures.
- [ ] Confirm virtual bridge addressing and alternative routing paths.
- [ ] Evaluate sustainable centralized security monitoring solutions.

---

## Development Approach

Each phase will follow a structured engineering workflow:

1. Define objectives and completion criteria.
2. Implement required configurations.
3. Conduct controlled validation.
4. Collect and analyze supporting evidence.
5. Resolve identified issues.
6. Document results and lessons learned.
7. Close the phase before expanding project scope.

### Project Management Principles

- Target focused two-hour development sessions.
- Prioritize essential objectives over optional improvements.
- Avoid unnecessary repetition of validated configurations.
- Maintain detailed internal engineering documentation.
- Publish sanitized technical documentation for professional review.
- Separate infrastructure maintenance from active security objectives.
- Maintain a backlog for future project ideas.
- Preserve a sustainable and consistent development schedule.

## Project Completion Criteria

The core capstone will be considered complete when the required phases have produced documented implementations, security investigations, defensive improvements, risk assessments, and supporting validation evidence.

Optional extensions may continue independently without delaying formal project completion.

---

[Return to Capstone Overview](README.md)
