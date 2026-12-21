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