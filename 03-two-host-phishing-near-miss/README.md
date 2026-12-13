# Mission 3 — Two-Host Phishing Near-Miss Review

## Scenario

A phishing attempt nearly succeeded against someone with access to SRVR-CORE02 and SRVR-DB01. No compromise was confirmed, but leadership ordered both hosts to be scanned, patched, and hardened as a precaution.

## Scope

- **Host(s):** SRVR-CORE02 and SRVR-DB01
- **Training platform:** HardenIQ (simulated environment)

## Vulnerability findings and remediation

- **SEC-24-081 — Critical (SRVR-CORE02):** Local administrator credentials cached in a recoverable way.
- **SEC-24-082 — High (SRVR-CORE02):** Outdated antivirus definitions failed to catch the phishing payload.
- **SEC-24-083 — High (SRVR-DB01):** Database service account had more privileges than required.
- **SEC-24-084 — Medium (SRVR-DB01):** Backup export tool had a credential-exposure flaw.

All findings listed for this mission were marked patched in the supplied training screenshots.

## Security hardening

- SRVR-CORE02: SMBv1 disabled.
- SRVR-CORE02: RDP restricted to VPN-only source.
- SRVR-DB01: Database port restricted to the application subnet.
- SRVR-DB01: Built-in Guest account disabled.

## Exceptions and scope notes

- Jordan’s email specified an incident-specific domain password policy: 14-character minimum with password complexity disabled. The email explained that the SRVR-DB01 backup agent breaks when complexity is enforced. This was an accepted exception, not an oversight.

## Outcome

Ticket resolved; the compliance overview showed **100/100**. Earned **408 XP** in **12m 55s**.

## Screenshot evidence

Screenshots are numbered in the order captured during the mission.

01. `01-mission-briefing-and-initial-state-for-both-hosts.png` — Mission briefing and initial state for both hosts.
02. `02-jordan-kim-s-incident-email-and-password-policy-exception.png` — Jordan Kim’s incident email and password-policy exception.
03. `03-initial-compliance-scan-and-findings.png` — Initial compliance scan and findings.
04. `04-phase-3-two-host-remediation-checklist.png` — Phase 3 two-host remediation checklist.
05. `05-hardening-checks-passing-on-both-hosts.png` — Hardening checks passing on both hosts.
06. `06-all-remediation-and-hardening-objectives-completed.png` — All remediation and hardening objectives completed.
07. `07-policy-objective-and-exception-details.png` — Policy objective and exception details.
08. `08-domain-password-policy-set-to-14-characters-with-complexity-disab.png` — Domain password policy set to 14 characters with complexity disabled.
09. `09-final-compliance-overview-showing-100-100.png` — Final compliance overview showing 100/100.
10. `10-mission-resolution-screen.png` — Mission resolution screen.

## Skills practiced

- Reviewing security context and defining host scope
- Prioritizing vulnerabilities by severity
- Applying and verifying patches
- Hardening services, protocols, accounts, and network exposure
- Following scenario-specific policy requirements and approved exceptions
- Verifying completion in the simulated compliance workflow
