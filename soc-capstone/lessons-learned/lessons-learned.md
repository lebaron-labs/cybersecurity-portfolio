# Lessons Learned

The Enterprise Home SOC Capstone has provided practical experience beyond individual technology deployments, particularly in infrastructure troubleshooting, security validation, and technical project management.

## Technical Lessons

### Defense in Depth

Network firewalls and endpoint firewalls provide independent layers of protection.

A connection permitted by a network firewall may still be restricted by endpoint security controls.

### Evidence-Based Troubleshooting

Identical symptoms can originate from different underlying causes.

Correlating packet captures, firewall logs, service configurations, and endpoint behavior provides stronger evidence than relying on connectivity tests alone.

### Firewall Rule Precedence

The position, direction, source, and destination of firewall rules directly influence security policy enforcement.

Specific restrictions and exceptions must be evaluated appropriately relative to broader access policies.

### Security and Availability

Security controls must protect infrastructure without unnecessarily disrupting legitimate operations.

Regression testing is essential following significant infrastructure and security policy changes.

### Security Monitoring

Effective detection engineering depends on reliable telemetry.

Log collection, event ingestion, field extraction, and detection logic must be validated before relying on alerts.

### Infrastructure Reliability

Storage capacity, memory availability, backups, and hardware stability directly influence the reliability of virtualized environments.

Observed symptoms should not be treated as confirmed root causes without sufficient diagnostic evidence.

## Project Management Lessons

- Establish clear objectives and completion criteria.
- Separate essential requirements from optional improvements.
- Avoid allowing individual technical setbacks to halt unrelated project development.
- Document troubleshooting procedures and validation results.
- Prioritize consistent progress over unnecessary scope expansion.
- Maintain a sustainable technical development schedule.

## Professional Development

This project has strengthened my understanding of how enterprise infrastructure, identity management, networking, and cybersecurity operate together.

Throughout its development, I transitioned into my professional IT career as a Data Center Technician.

I intend to continue developing practical cybersecurity and infrastructure engineering skills through controlled technical exercises, independent research, and professional experience.

[Return to Capstone Overview](README.md)
