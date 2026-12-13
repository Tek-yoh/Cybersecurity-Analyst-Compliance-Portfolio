# Mission 5 — Final Three-Host Compliance Sweep

## Scenario

With the auditor’s final on-site visit two days away, SRVR-CORE02, SRVR-DB01, and SRVR-WEB01 all had to clear the compliance bar. Jordan Kim specified that every finding and hardening check across all three hosts had to be resolved, with no partial credit, and the score had to exceed 90.

## Scope

- **Host(s):** SRVR-CORE02, SRVR-DB01, and SRVR-WEB01
- **Training platform:** HardenIQ (simulated environment)

## Vulnerability findings and remediation

- **SEC-24-101 — Critical (SRVR-CORE02):** Print Spooler remote-code-execution finding.
- **SEC-24-102 — High (SRVR-CORE02):** Outdated IIS component with a privilege-escalation vulnerability.
- **SEC-24-103 — High (SRVR-DB01):** Database engine exposed to an injection vulnerability through an unpatched driver.
- **SEC-24-104 — Medium (SRVR-DB01):** Backup agent credential-exposure flaw.
- **SEC-24-105 — Critical (SRVR-WEB01):** Web application firewall bypass vulnerability.
- **SEC-24-106 — High (SRVR-WEB01):** Deprecated, weak TLS cipher suite.

All findings listed for this mission were marked patched in the supplied training screenshots.

## Security hardening

- SRVR-CORE02: SMBv1 disabled.
- SRVR-CORE02: RDP restricted to VPN-only source.
- SRVR-DB01: Database port not exposed beyond the application subnet.
- SRVR-DB01: Built-in Guest account disabled.
- SRVR-WEB01: Unused legacy FTP service disabled.
- SRVR-WEB01: Default administrator account renamed.

## Exceptions and scope notes

- The mission email required the domain password policy to be brought to baseline. No special password-policy exception was shown in the supplied screenshots.

## Outcome

Ticket resolved. Earned **595 XP** in **9m 27s**. The mission mastery screen showed **5/5 missions complete (100%)**; the completion screenshot showed the three-host sweep resolved.

## Screenshot evidence

Screenshots are numbered in the order captured during the mission.

01. `01-mission-briefing-and-initial-state-for-the-three-host-audit.png` — Mission briefing and initial state for the three-host audit.
02. `02-jordan-kim-s-email-with-the-auditor-deadline-and-score-requiremen.png` — Jordan Kim’s email with the auditor deadline and score requirement.
03. `03-initial-scan-showing-six-open-findings-across-three-hosts.png` — Initial scan showing six open findings across three hosts.
04. `04-srvr-core02-remediation-checklist.png` — SRVR-CORE02 remediation checklist.
05. `05-findings-across-srvr-core02-srvr-db01-and-srvr-web01-marked-patch.png` — Findings across SRVR-CORE02, SRVR-DB01, and SRVR-WEB01 marked patched.
06. `06-hardening-checks-passing-across-all-three-hosts.png` — Hardening checks passing across all three hosts.
07. `07-srvr-db01-and-srvr-web01-phase-completion-details.png` — SRVR-DB01 and SRVR-WEB01 phase completion details.
08. `08-mission-resolution-screen.png` — Mission resolution screen.

## Skills practiced

- Reviewing security context and defining host scope
- Prioritizing vulnerabilities by severity
- Applying and verifying patches
- Hardening services, protocols, accounts, and network exposure
- Following scenario-specific policy requirements and approved exceptions
- Verifying completion in the simulated compliance workflow
