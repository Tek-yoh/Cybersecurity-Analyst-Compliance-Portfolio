# Mission 4 — SRVR-LEGACY01 Acquisition Cleanup

## Scenario

SRVR-LEGACY01, inherited through a recent acquisition, had minimal security hygiene. The server was already connected to the network, but the instruction was to complete a full scan and remediation before granting it long-term access.

## Scope

- **Host(s):** SRVR-LEGACY01
- **Training platform:** HardenIQ (simulated environment)

## Vulnerability findings and remediation

- **SEC-24-091:** Actively exploited web server finding.
- **SEC-24-092:** Database authentication-bypass finding.
- **SEC-24-093:** File transfer service finding.
- **SEC-24-094:** Monitoring agent finding.
- **SEC-24-095:** Backup console finding.

All findings listed for this mission were marked patched in the supplied training screenshots.

## Security hardening

- SMBv1 protocol disabled.
- Built-in Guest account disabled.
- RDP restricted to VPN-only source.
- Unused legacy FTP service disabled.
- Legacy inventory scanner service account restricted to non-interactive logon.

## Exceptions and scope notes

- Marcus Webb’s email stated that the legacy inventory scanner still required interactive logon and that Security had approved a 90-day exception. The scanner logon check was explicitly to be left as-is; all other items were to be fixed.

## Outcome

Ticket resolved. Earned **560 XP** in **7m 13s**. The supplied completion screen did not display a final numeric compliance score.

## Screenshot evidence

Screenshots are numbered in the order captured during the mission.

01. `01-mission-briefing-and-initial-compliance-state.png` — Mission briefing and initial compliance state.
02. `02-marcus-webb-s-email-describing-the-acquisition-and-approved-excep.png` — Marcus Webb’s email describing the acquisition and approved exception.
03. `03-initial-scan-and-open-findings.png` — Initial scan and open findings.
04. `04-five-vulnerability-remediation-objectives.png` — Five vulnerability remediation objectives.
05. `05-remediation-and-hardening-checklist.png` — Remediation and hardening checklist.
06. `06-hardening-checks-passing-5-5.png` — Hardening checks passing (5/5).
07. `07-policy-and-sign-off-objective.png` — Policy and sign-off objective.
08. `08-domain-password-policy-set-to-12-characters-with-complexity-requi.png` — Domain password policy set to 12 characters with complexity required.
09. `09-mission-resolution-screen.png` — Mission resolution screen.

## Skills practiced

- Reviewing security context and defining host scope
- Prioritizing vulnerabilities by severity
- Applying and verifying patches
- Hardening services, protocols, accounts, and network exposure
- Following scenario-specific policy requirements and approved exceptions
- Verifying completion in the simulated compliance workflow
