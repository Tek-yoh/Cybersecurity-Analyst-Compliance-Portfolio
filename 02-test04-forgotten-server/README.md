# Mission 2 — SRVR-TEST04 Forgotten Test Server

## Scenario

An asset inventory sweep identified SRVR-TEST04, a forgotten test server that had remained connected to the network. The instruction was to assume it had not been patched since setup, scan it, remediate vulnerabilities, and harden its configuration.

## Scope

- **Host(s):** SRVR-TEST04
- **Training platform:** HardenIQ (simulated environment)

## Vulnerability findings and remediation

- **SEC-24-071 — High:** Outdated web framework version with a known authentication-bypass vulnerability.
- **SEC-24-072 — Medium:** Deprecated database driver with a known SQL-injection vulnerability in rare configurations.
- **SEC-24-073 — Medium:** Unpatched remote management agent with a known information-disclosure flaw.

All findings listed for this mission were marked patched in the supplied training screenshots.

## Security hardening

- SMBv1 hardening check fixed.
- Default administrator account hardening check fixed.
- RDP source-restriction check explicitly left unchanged, as directed in the mission checklist.

## Exceptions and scope notes

- The mission checklist explicitly said to leave the RDP source-restriction check as-is; this was recorded as an instruction, not treated as an unresolved task.

## Outcome

Ticket resolved. Earned **306 XP** in **4m 03s**. A final numeric compliance score was not visible in the supplied completion screenshot.

## Screenshot evidence

Screenshots are numbered in the order captured during the mission.

01. `01-mission-briefing-and-initial-host-state.png` — Mission briefing and initial host state.
02. `02-three-vulnerability-findings-and-patch-status.png` — Three vulnerability findings and patch status.
03. `03-phase-3-remediation-checklist-and-resolved-ticket.png` — Phase 3 remediation checklist and resolved ticket.

## Skills practiced

- Reviewing security context and defining host scope
- Prioritizing vulnerabilities by severity
- Applying and verifying patches
- Hardening services, protocols, accounts, and network exposure
- Following scenario-specific policy requirements and approved exceptions
- Verifying completion in the simulated compliance workflow
