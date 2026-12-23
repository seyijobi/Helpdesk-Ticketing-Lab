# Week 8 – Multi-client service desk

21–23 December 2026

## Reflection

I configured a GLPI email receiver to collect support requests from email. The receiver retrieved messages, but ticket creation initially failed. I corrected the sender-based routing criteria and the rule order, and verified that a fresh email created ticket #19 under the correct customer. I also practised assigning technicians and associating an asset with a ticket. I can describe the receiver and routing configuration and believe I can repeat it independently; the original practical exercise was guided. This is relevant to helpdesk work when customers report incidents by email and technicians need to route them promptly.

## Practical evidence

- Created five fictional client entities and scoped requester and technician access. Cross-customer ticket access denial and multi-client technician visibility verified.
- Applied customer-specific SLAs and tested automatic assignment and isolation.
- Configured email receiver and routing; live manual collection created ticket #19.
- Registered and associated a workstation asset with ticket #14.
- Practised customer acknowledgement, simulated printer diagnosis, solution recording and manual closure. TTR exceeded; explicit customer approval not evidenced. Windows spooler recovery confirmed at administrator level; standard-user readable output unverified.
- Drafted a troubleshooting knowledge base article; publication unverified.

## Assessment

Initial independent quiz 29/50 (58%). Targeted retest 22/30 (73%). Least privilege clarification 9/10 after guidance. Reflection 8/10: accurate email configuration and workplace relevance; could include the wider scope and specific verification. TTO remains an area for practice. Guided practical competency achieved; independent end-to-end operation not established. Week 8 practical learning gate met with guidance and recorded limitations; proceed to Week 9.

Outstanding: original technician authorisation restoration, automated mailgate execution, outbound notifications and standard-user PDF verification. No further real network printer repair claimed.

[Detailed practical evidence](../01-lab-build-guides/week-08-msp-entities.md)
