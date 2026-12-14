# GLPI service desk and backup recovery lab

Date: 14 December 2026. Guided practical exercise in a non-production lab.

## Objective
Deploy a self-hosted service desk and verify recoverability without altering the operational database.

## Work completed
- Installed GLPI 12.0.3 on Ubuntu 24.04 with Nginx, PHP-FPM and MariaDB. Configured SSH key authentication, scoped firewall access and HTTPS with a lab certificate.
- Practised ticket handling, entities, SLAs, assignment rules and time tracking in a separate cloud training instance.
- Created compressed database and application backups with SHA-256 manifests, root-only storage, a systemd oneshot service and daily 02:00 UTC timer.
- Tested 14-day retention using an artificially aged directory. The expired directory disappeared and four genuine backup directories remained.
- Restored a database dump to a separate test database; both databases had 447 tables and selected record counts matched. Extracted the application archive separately and ran tar comparison: exit 0.
- Created a dedicated recovery database account with privileges restricted to the test database. Learner reported successful authentication and denial of access to the operational database. Changed the restored configuration and restricted sensitive file permissions to 640.

## Evidence and troubleshooting
Latest manual backup completed in 15 seconds; both checksum checks returned OK. Backup size approximately 118 MiB; root filesystem 25% used with 20 GiB available. A shell wildcard failed because the unprivileged shell could not traverse the root-only backup directory; corrected using sudo du --max-depth=1. A duplicate SQL statement caused error 1064; corrected with a single statement. A recovery configuration edit initially did not take effect; verified after retry. Credentials omitted.

## Limits and next actions
First timer-triggered run, browser-based recovery, runtime isolation and off-device backup remain unverified. External drive rejected after storage I/O and NTFS write failures; original backups retained. Cloud migration awaits provider response. Database and application recovery used different backup points, so coordinated recovery is not demonstrated. This is guided evidence, not independent competency or production readiness. Return to AD/GPO and use GLPI for incident records.
