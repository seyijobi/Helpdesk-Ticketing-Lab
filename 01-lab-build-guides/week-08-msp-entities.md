# Week 8 – Multi-client GLPI service desk

21 December 2026

## Scenario
A managed service provider supports five fictional client organisations across different industries.

## Configuration
Administration > Entities initially displayed Root entity only. Trainee created five child entities directly under Root entity. Final screenshot confirms the hierarchy:

| Client | Industry | Entity ID |
|---|---|---|
| Oakwood Accounting | Accounting | 1 |
| Greenfield Healthcare | Healthcare | 2 |
| Westbridge Academy | Education | 3 |
| Meridian Logistics | Logistics | 4 |
| Riverside Retail | Retail | 5 |

Entity creation verified by screenshot. Guided initial task; subsequent entities created without further procedural steps. Client-specific requester profiles, technician permissions, ticket/asset visibility and SLA separation remain to be configured and tested. An entity hierarchy alone does not verify data isolation. All organisations are fictional lab clients. Time not measured. Screenshot retained privately.

## Client requester authorisation

Created fictional Oakwood requester with GLPI internal authentication. Initial authorisations included Root entity and Oakwood Accounting Self-Service. Removed unnecessary Root authorisation after guidance. Reopened user authorisations; one row remained, Oakwood Accounting Self-Service, no recursive indicator shown. Successful separate-session login screenshot displayed Self-Service portal and Oakwood Accounting context with ticket submission and limited menu options. Default entity/profile fields not separately rechecked; cross-client ticket visibility remains to be tested. Guided. No credentials included.

## Customer-specific SLA troubleshooting – ticket #14

21 December 2026. Fictional accounting customer reported a network printer offline, affecting invoice printing for three employees. Trainee classified Incident, Medium impact, High urgency and High priority; assigned the lab administrator. Screenshot verified ticket #14 and customer entity. Category unavailable. Triage assessment 9/10.

- Investigation: root-level P2 SLAs absent in manual ticket dropdown. Individual SLA child-entity control was read-only and described as inherited. Enabled child entities on parent MSP Standard SLA with guidance; existing SLA still showed unchecked and ticket dropdown remained empty. Trainee identified association with entity scope. Exact reason for failed inheritance remains unverified.
- Guided workaround: switched active entity to accounting customer, created customer-specific service level using MSP Standard Support calendar, added P2 TTO 30 minutes and TTR 8 hours. Ticket temporarily absent in Root-only view; switched to Root entity (tree structure), recovered ticket and assigned customer-specific SLAs.
- Verification: screenshot shows both SLAs attached, TTO 22 December 2026 09:08 and TTR 22 December 2026 16:38, Processing (assigned). Requester follow-up requesting an update visible. Automatic assignment and printer restoration remain unverified. Time not measured; screenshots retained privately.
- Learning: check both active entity scope and agreement visibility before assigning ticket service levels. Customer-specific configuration restored manual assignment in this lab. Guided troubleshooting with trainee identifying entity association.


## Automatic customer SLA assignment

Created rule #99 at Root by mistake; duplicate High-priority criterion conflicted with existing root P2 rule. Advised deactivation; final inactive status not separately verified. Switched to customer entity and created rule #101, active, Add / Update, Priority is High, assign customer P2 TTO and TTR. Positive test ticket #17 (simulated account disabled) shows High urgency, Medium impact, High priority and both customer SLAs attached after instructed creation without manual selection. TTO 22 December 09:30, TTR 23 December 09:00. Configuration and result verified by screenshots; method of assignment inferred from the instructed test, not audited via history. Guided correction of rule scope. Root and cross-client negative tests pending. No actual account repair performed.


### Cross-customer SLA test

Created High-priority test ticket #18 under Greenfield Healthcare (simulated payment workstation network failure). High urgency and High impact, High priority. Screenshot shows standard P2 High TTO (22 December 09:30) and TTR (23 December 09:00), with early warnings, rather than Oakwood-specific SLAs. Negative test passed for this customer and priority. This also demonstrates root standard SLA assignment can occur in this customer scope; original manual dropdown inheritance issue remains unexplained. No actual outage or repair tested. Requester ticket data isolation remains pending. Goal-only test independently executed.


## Requester data isolation

Customer requester signed into Self-Service using the accounting entity. Screenshot showed one visible ticket, #14 (office printer unavailable); the test healthcare ticket #18 was absent. With guidance, opened the direct URL for ticket #18 in the same requester session. Trainee reported GLPI returned a no-permission warning while retaining the requester session. Positive list visibility verified by screenshot; negative direct access denial reported, screenshot not supplied. This tests the specified cross-customer ticket for this requester only. Guided direct access test, independent execution. Actual printer restoration pending.

Follow-up screenshot confirms Self-Service Oakwood session displayed permission denial after the instructed direct ticket access test. Denial evidence now supplied; URL itself is outside the screenshot. Test assessment 10/10. Screenshot retained privately.


## Unresolved technician authorisation incident

Attempted to expand existing technician's Root authorisation to recursive. Adding duplicate Root Technician profile with recursion caused an unexpected error. Following instructor advice, removed existing last authorisation and attempted replacement; user account ID 8 remained active, but Authorisations tab showed permission denial. Entity-level assignment returned exceptions per trainee, profile Users tab excluded the account, and user-list bulk actions lacked an add-authorisation option in filtered results. Similar historical GLPI report #17188 describes symptoms after last profile removal, but the reporter could not reproduce on a fresh instance and exact cause here is unknown. Instructor's removal-first advice caused the access loss; retain existing working authorisation until an alternative is confirmed in future. Original account preserved. Escalation required if restoration is needed; separate fictional technician can allow exercise to continue. No successful recovery or technician access verification yet. Guided throughout. Time not measured.


## Multi-client technician visibility test

Created fictional backup technician Oliver Wilson, initial Self-Service (R) at Root. Added Technician profile with guidance while retaining original access; trainee reported assignment successful. Separate login screenshot shows Technician, Root entity (tree structure), all five client entities listed, and nine visible processing tickets including Oakwood #14/#17 and Greenfield #18, plus Root tickets. Existing Daniel ticket assignments #10 and #1 still visible. Multi-client list visibility verified. Ticket modification permissions, exact saved recursive authorisation row and removal of redundant Self-Service profile not yet confirmed. Original Daniel authorisation fault unresolved. Time not measured. Guided configuration, independent login/list test.


## Dispatcher handover and technician acknowledgement – #14

Technician opened accounting customer's ticket. Initially added self to requester field erroneously; corrected to original requester only. Assigned-to field was greyed out in Technician session. Exact profile permission cause not verified. Admin acting as dispatcher assigned Oliver to ticket #14; technician reopened and posted revised customer acknowledgement. Draft assessment 8/10: ownership and update timeframe included; improved by removing repetition and specifying printer connectivity/offline investigation. Screenshot confirms Technician session, Oliver as assigned technician, James as sole requester, Processing (assigned), posted acknowledgement with 30-minute update commitment. Customer-side receipt, actual printer diagnosis and restoration pending. Guided dispatcher handover and revised communication; actual time not measured.


## Printer diagnosis and Print Spooler recovery

Ticket #14 role-play: trainee asked about scope, errors, connectivity and queue (9/10); instructor supplied simulated relocation and loose Ethernet cable findings. Trainee proposed physical checks and alternate printer workaround (9/10). Technical verification answer 7/10; corrected DHCP renewal misunderstanding and advised obtaining permission before deleting queued invoices. Simulated network printer restoration was supplied by instructor; actual physical printer and customer acceptance not tested.

Separate practical WIN11-01 exercise: inspected Microsoft Print to PDF local port and Print Spooler Automatic/Running. Stopped service in administrator session as instructed; print preview stalled with disabled Print button. Restored service; PowerShell confirmed Running. Generated PDF data had a hidden .txt extension; renamed to .pdf and Edge opened one blank page. Enabled PrintService Operational logging; initial Event 307 was from host rather than VM. Repeated on VM: Event 307 at 10:34:40 on 22 December 2026 confirms spooler operation succeeded, one page, local administrator. Standard domain user's Get-Printer output: Microsoft Print to PDF, matching driver, PORTPROMPT:, Normal. Save Print Output As dialogue appeared, Documents NTFS full control and existing text files observed, but readable PDF output and new standard-user print completion not confirmed. Trainee reported host PDF worked and requested moving on. Guided throughout. Spooler service restored, full end-to-end print verification pending. Ticket #14 remains unresolved in GLPI; no real network printer repair claimed. Time not measured. Screenshots private.


## Email-to-ticket collection and customer routing

22 December 2026. Created Gmail receiver with IMAP over SSL port 993 and app-password authentication. Initial receiver used regular inbox; collection returned 207 available, 117 already imported, 10 retrieved and 10 refused, zero errors. Labels used to isolate test messages; receiver connection string later verified ending in GLPI-Lab, collecting unread only, automatic user creation disabled. A fresh labelled test returned one retrieved and one refused with zero errors. Registered test sender association with fictional requester confirmed by final outcome; exact earlier rejection reason not independently established. Existing fallback Root rule matched all subjects. Add button absent; cloned Root rule as workaround for reported GLPI issue #21842. Configured rule #102, exact test sender criterion, Entity Assign Oakwood Accounting; moved before Root. Simulated rule-engine test verified matching and Oakwood destination. Live test email GLPI-Test-003 created ticket #19 at 12:39:10, New, Incident, Medium priority, requester James Bennett, Oakwood Accounting, E-Mail source, unassigned. Successful end-to-end inbound routing verified by screenshot. Manual collection used; scheduled collection and outbound notifications unverified. Guided configuration and troubleshooting, time not measured. Credentials, real addresses and screenshots excluded from public record. Receiver should be deactivated after exercise; review initial inbox collection for unintended effects.


## Customer computer inventory

23 December 2026. Trainee created fictional computer OAK-PC-001 (asset ID 1) under Oakwood Accounting after correcting active entity scope to make assigned requester available. Saved screenshot verifies Finance Office, in-use status, Desktop, Dell OptiPlex 7010, fictional serial LAB-OAK-001, inventory OAK-0001, assigned customer user and technician. Child entities unchecked. Guided setup; independently populated reference fields. Operating system and component specifications not verified. Ticket association pending. Time not measured.

23 December: Linked affected customer workstation OAK-PC-001 to printer incident #14. Initial selection showed an unsaved association; after saving, ticket Items lists the computer and asset Tickets tab count is 1. Actual printer asset not registered; workstation is related affected equipment. Guided. Ticket remains assigned and unresolved.


## Simulated printer incident resolution and closure

23 December 2026. Trainee drafted internal printer troubleshooting knowledge article (8/10); corrections supplied for Windows commands, event logs, verification and escalation. Publication not verified. Ticket #14 simulation: technician posted solution describing loose Ethernet cable after relocation, client reseated cable, ping successful, printer online, spooler/queue checked and test printing successful within role-play. Solution draft 9/10; screenshot confirms Solved with Oliver assigned. Requester James initially could not sign in despite reported password change. Account active, internal authentication, default Root entity and blank default profile observed. Guided correction of defaults to Oakwood and Self-Service followed by reported successful login; screenshot verifies requester session and visible solution. Exact cause not isolated from password reset. Trainee reported manually setting ticket Closed; black status indicator visible. Explicit requester acceptance not separately evidenced. TTR deadline 22 December 16:38 exceeded by solution date 23 December. Simulated lifecycle closure recorded; physical printer was not repaired in practice and separate standard-user virtual PDF verification remains incomplete. Guided. No precise handling duration measured.


## Week 8 first knowledge assessment

23 December 2026. Independent responses scored 29/50 (58%): impact/urgency/priority 6, TTO/TTR 5, entity isolation 6, rejected email diagnosis 4, Solved/Closed 8. Strengths: impact, TTO, entity segmentation and customer acceptance. Corrections: urgency describes time sensitivity; priority derives from impact and urgency, then SLA targets apply. TTR means Time to Resolve, distinct from first response. Customer isolation requires requester profile and entity authorisation with no unrelated access; verify direct access denial. Email diagnosis requires receiver results, sender matching, routing rule order and destination. Solved means solution recorded, awaiting acceptance or closure workflow; closed may follow acceptance or configured automatic closure. Targeted independent retest and weekly reflection pending. Practical milestones completed with guidance; original Daniel authorisation and standard-user PDF output remain unresolved, scheduler not verified.


### Week 8 targeted retest

22/30 (73%): SLA scenario 8/10 (correct impact, urgency, TTR and escalation; confused first response with ownership); rejected email 8/10 (destination, rule order and routing criteria; sender authorisation omitted); access control 6/10 (unnecessary Root for requester and recursion not explicit). After feedback, trainee correctly explained that least privilege restricts access to customer data required for the role. Guided clarification, 9/10 for principle explanation; Oliver's recursive access rationale supplied by instructor. Initial and retest scores retained separately. Weekly reflection pending.
