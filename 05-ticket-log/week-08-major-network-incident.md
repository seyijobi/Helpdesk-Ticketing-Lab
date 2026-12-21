# Week 8 – GLPI major incident triage

21 December 2026 | Simulated ticket #2

## Initial queue
The screenshot showed six tickets: four assigned, two closed. Prioritised company-wide network outage (Major), department-wide Finance share outage (High), single workstation Finance drive issue (Medium) and disk space management review (Low). Three active incident resolution deadlines were already past; the low-priority review had no displayed deadline. Triage answer scored 9/10. Escalation and regular communications are required for the major incident.

## Ticket #2
Company-wide network outage, Incident, Very high impact and urgency, Major priority, Processing (assigned). Assigned technician visible. Initial category empty. Trainee drafted acknowledgement of outage and ongoing investigation; assessor scored 7/10 and revised to include escalation and a 30-minute next-update commitment. Screenshot confirms revised acknowledgement posted in lab ticket and Network category added. No actual network outage diagnosis, technical escalation or resolution confirmed. Request source displayed Phone initially and E-Mail later; reason not verified. Resolution deadline visible in the earlier queue was overdue. Assistance: guided. Time not measured. Screenshots privately retained.

## Next step
Confirm escalation recipient and applicable SLA, investigate the simulated fault, keep requester informed and verify restoration before closure.

## Escalation assignment

Network Support group was unavailable initially. Trainee created it under Administration > Groups with assignment enabled and added the group to ticket #2 alongside the existing technician. Screenshot confirms group and technician both assigned, ticket remains Processing (assigned) and Major. Group membership, notification receipt, technical acceptance and resolution not verified. Next update due approximately 30 minutes after acknowledgement. Guided.

## Lab diagnostic checks and closure review

Trainee posted a progress update as reported. On WIN11-01, ipconfig showed static IPv4 192.168.50.21/24, DNS 192.168.50.20 and no gateway (isolated lab). Ping to the domain controller 192.168.50.20 returned four replies; nslookup resolved srv-dc01.lab.local to that address; PowerShell Test-NetConnection on TCP 445 succeeded after correcting an initial attempt in CMD. HR shared folder access successful as reported. These checks demonstrate a healthy tested workstation, not a reproduced company-wide outage. Investigation summary corrected server address and gateway terminology. Trainee reported closing ticket #2. Specialist confirmation and wider client restoration were not supplied; closure is premature on available evidence. Reopen or document appropriate confirmed closure evidence. Technical assessment 8/10; communication update 8/10; client confirmation question 9/10. Guided.