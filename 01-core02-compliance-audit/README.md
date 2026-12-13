# Mission 1 — SRVR-CORE02 Compliance Audit

## Scenario

SRVR-CORE02 failed a compliance audit, with an auditor follow-up expected in one week. The task was to run a fresh vulnerability scan, remediate the findings, correct risky configurations, and raise the compliance score.

## Scope

- **Host(s):** SRVR-CORE02
- **Training platform:** HardenIQ (simulated environment)

## Vulnerability findings and remediation

- **SEC-24-041 — Critical:** Print Spooler service running a version with a known remote-code-execution vulnerability.
- **SEC-24-057 — High:** Installed IIS component with a known privilege-escalation vulnerability.
- **SEC-24-063 — High:** Web service accepting a deprecated, weak TLS cipher suite.

All findings listed for this mission were marked patched in the supplied training screenshots.

## Security hardening

- SMBv1 hardening check fixed.
- Built-in Guest account hardening check fixed.
- RDP source-restriction hardening check fixed.
- Domain password policy raised to a 12-character minimum with complexity required.

## Exceptions and scope notes

- No exception was identified in the supplied screenshots.

## Outcome

Ticket resolved; the compliance overview showed **100/100**. Earned **160 XP** in **10m 55s**.

## Screenshot evidence

Screenshots are numbered in the order captured during the mission.

01. `01-mission-briefing-and-objectives.png` — Mission briefing and objectives.
02. `02-initial-compliance-overview-and-scan-state.png` — Initial compliance overview and scan state.
03. `03-phase-3-patch-checklist.png` — Phase 3 patch checklist.
04. `04-open-vulnerability-findings.png` — Open vulnerability findings.
05. `05-all-three-findings-patched.png` — All three findings patched.
06. `06-domain-password-policy-settings.png` — Domain password policy settings.
07. `07-phase-4-hardening-and-policy-objectives-completed.png` — Phase 4 hardening and policy objectives completed.
08. `08-final-compliance-overview-showing-100-100.png` — Final compliance overview showing 100/100.
09. `09-mission-resolution-screen.png` — Mission resolution screen.

## Skills practiced

- Reviewing security context and defining host scope
- Prioritizing vulnerabilities by severity
- Applying and verifying patches
- Hardening services, protocols, accounts, and network exposure
- Following scenario-specific policy requirements and approved exceptions
- Verifying completion in the simulated compliance workflow
