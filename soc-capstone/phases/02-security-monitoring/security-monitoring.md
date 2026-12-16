# Phase 2 — Security Monitoring and Detection

**Status:** Complete — Historical Implementation

## Overview

The second phase focused on establishing centralized security monitoring and developing practical detection engineering capabilities within the enterprise environment.

## Objectives

- Deploy a Security Information and Event Management platform.
- Collect Windows authentication and endpoint security events.
- Integrate Sysmon for enhanced endpoint visibility.
- Develop authentication-based security detections.
- Validate detections using controlled security testing.

## Technologies

| Technology | Purpose |
|---|---|
| Splunk Enterprise | Centralized security monitoring |
| Splunk Universal Forwarder | Endpoint log forwarding |
| Windows Event Logs | Authentication and security events |
| Sysmon | Enhanced endpoint telemetry |
| Kali Linux | Controlled security testing |
| SPL | Security event searching and analysis |

## Implementation

### SIEM Deployment

Deployed Splunk Enterprise on a dedicated Ubuntu Server virtual machine.

Configured Splunk Universal Forwarders to transmit security events from Windows and Linux infrastructure.

### Windows Security Monitoring

Collected and analyzed Windows authentication events, including:

| Event ID | Description |
|---|---|
| 4624 | Successful account logon |
| 4625 | Failed account logon |

These events provided visibility into authentication activity within the enterprise environment.

### Sysmon Integration

Installed and configured Sysmon on a Windows endpoint to provide enhanced security telemetry.

Configured event collection and verified that Sysmon events were successfully received by Splunk.

### SMB Brute-Force Detection

Developed a detection focused on repeated failed authentication attempts associated with SMB access.

Detection development involved:

- Generating controlled failed authentication attempts.
- Reviewing corresponding Windows Security events.
- Identifying relevant authentication fields.
- Developing SPL searches.
- Configuring a threshold-based alert.
- Evaluating detection behavior and potential false positives.

## Troubleshooting

Challenges encountered included:

- Forwarder configuration issues.
- Event ingestion delays.
- Sysmon input configuration.
- Authentication testing inconsistencies.
- Splunk licensing and alerting limitations.

These challenges reinforced the importance of validating telemetry before relying on detection logic.

## Project Constraint

The Splunk Enterprise license eventually expired, limiting continued centralized monitoring and alerting capabilities.

The previously completed implementation remains documented as evidence of practical SIEM and detection engineering experience.

Future development will evaluate alternative monitoring platforms.

## Skills Demonstrated

- SIEM administration
- Detection engineering
- Security event analysis
- Endpoint monitoring
- SPL
- Authentication monitoring
- Log forwarding
- Security troubleshooting

## Outcome

Successfully established centralized security event collection and developed an authentication-based detection within a controlled enterprise environment.

## Related Project

[Splunk Detection Engineering](../../splunk-detection-engineering/)

[Return to Capstone Overview](../README.md)
