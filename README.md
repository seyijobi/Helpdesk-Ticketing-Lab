# Helpdesk Ticketing Lab

Practice documentation for first-line IT support and incident management.

## Workflow
Log the reported symptom, record impact and urgency, classify the issue, investigate, document actions, confirm restoration with the user and close or escalate the ticket.

## Sample ticket template
- Reference and date:
- User-reported symptom:
- Affected device/service:
- Impact and priority:
- Diagnostic steps:
- Observed results:
- Resolution and verification:
- Closure or escalation:

## Knowledge base example: Windows fault investigation
Open Event Viewer > Windows Logs > System. Filter around the reported time, inspect event source and ID, correlate with symptoms and record findings. An error alone does not establish root cause.

## Week 8 GLPI practical exercise

- [Major incident triage and acknowledgement](05-ticket-log/week-08-major-network-incident.md) (21 December 2026, categorisation, acknowledgement and support group assignment verified; company-wide restoration unverified).

- [Multi-client entity setup](01-lab-build-guides/week-08-msp-entities.md) (five fictional client entities verified).

## Evidence status
The template is illustrative. Individual ticket records and platform-specific experience require supporting evidence before publication.

## Skills and practical evidence

| Skill | Evidence |
|---|---|
| Incident triage and escalation | [Major incident](05-ticket-log/week-08-major-network-incident.md) |
| Multi-client access and SLA rules | [Entity and SLA testing](01-lab-build-guides/week-08-msp-entities.md) |
| Email-to-ticket routing | [Verified inbound ticket #19](01-lab-build-guides/week-08-msp-entities.md#email-to-ticket-collection-and-customer-routing) |
| Asset inventory and incident association | [Customer computer inventory](01-lab-build-guides/week-08-msp-entities.md#customer-computer-inventory) |
| Printer diagnosis and closure workflow | [Printer recovery](01-lab-build-guides/week-08-msp-entities.md#printer-diagnosis-and-print-spooler-recovery) |

[Week 8 journal and assessment](10-weekly-journal/week-08.md). Simulated ticket #14 was reported closed; independently verified physical restoration count is not established. This lab uses fictional clients; evidence limitations are documented in the linked case studies.
