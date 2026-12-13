# SOP-003: Network Troubleshooting Runbook

Dec 13, 2026 · @Lloyd

## 1. Document Control

| Field | Value |
| --- | --- |
| Document ID | SOP-003 |
| Version | 1.0 |
| Status | Approved |
| Owner | Lloyd Johnson, johnsontechnicalsystems LLC |
| Effective date | 2026-12-13 |
| Next scheduled review | 2027-06-13 |
| Review cycle | Every 6 months, and after every new incident worth a case entry |
| Classification | Internal / Portfolio sample |
| Related | SOP-001 Secure Remote Access; SOP-002 Local LLM Inference Stack; SOP-006 Endpoint Isolation |

## 2. Purpose and Scope

This runbook applies one repeatable method to every network fault, so diagnosis follows evidence instead of guesses. It covers the home office network, the Windows workstation, remote access over Tailscale, and the ISP uplink.

Each case in Sections 5 to 7 is a real incident, recorded in the method's own seven steps. New incidents are added the same way.

## 3. The Seven-Step Method

Follow the steps in order. If a theory fails at step 3, return to step 2; if no theory holds, escalate.

1. **Identify the problem.** Gather information, question users, identify symptoms, determine what changed, duplicate the problem, and approach multiple problems one at a time.
2. **Establish a theory of probable cause.** Question the obvious, and consider more than one approach: top-to-bottom or bottom-to-top through the OSI model, or divide and conquer.
3. **Test the theory.** If confirmed, move on; if not, form a new theory or escalate.
4. **Establish a plan of action**, identify potential effects of the fix, and write down how to undo it. Before changing a setting, record its current value or back it up.
5. **Implement the solution** or escalate as necessary.
6. **Verify full system functionality** and, if applicable, implement preventive measures.
7. **Document findings, actions, outcomes, and lessons learned** throughout the process.

Source: widely used structured troubleshooting practice, including the OSI-based top-down, bottom-up, and divide-and-conquer approaches.

## 4. Diagnostic Commands by Layer

Work bottom-up by default: each layer that passes rules out everything beneath it.

Run these commands in Windows PowerShell. Run the firewall check in an elevated session (Run as administrator). `Test-NetConnection` runs on the client and tests TCP only, so it cannot show a UDP fault like the one in Case 2. `netstat` and the host policy checks run on the host.

| OSI layer | Question | Windows command or check |
| --- | --- | --- |
| 1 Physical | Is there link and signal? | Router PON and LAN lights; adapter status in `ipconfig /all` |
| 2 Data link | Right MAC, right network? | `arp -a`; router DHCP client list |
| 3 Network | Do I have an address and a route? | `ipconfig`; `ping <gateway>`; `ping 8.8.8.8`; `tracert 8.8.8.8` |
| 3 Network (overlay) | Is the Tailscale path up? | `tailscale status`; `tailscale ping <host>` |
| 4 Transport | Is the port listening and reachable? | `netstat -ano \| findstr :3389`; `Test-NetConnection <host> -Port 3389` |
| 7 Application | Does name resolution and the service work? | `nslookup <name>`; service status; application logs |
| Host policy | Which network profile is each adapter in? | `Get-NetConnectionProfile` (Private or Public) |
| Host policy | Which rules admit the port, on which profiles, from which addresses? | The firewall check below |

The firewall check lists every rule for port 3389, including custom rules, with its state, profile, action, and allowed remote addresses:

```powershell
Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule |
    Select-Object DisplayName, Enabled, Profile, Direction, Action,
        @{ Name = 'RemoteAddress'; Expression = { ($_ | Get-NetFirewallAddressFilter).RemoteAddress } }
```

## 5. Case 1: ISP WAN Outage After Power Interruption

Outcome: fault was upstream at the ISP; no local configuration was changed.

| Step | What happened |
| --- | --- |
| 1 Identify | Every device joined Wi-Fi but no traffic passed. Change: a power interruption. Router showed PON green, INTERNET red, WAN status unconnected |
| 2 Theory | Layer 1 fiber link is up (PON green), so the fault sits above it: WAN session not reissued by the ISP |
| 3 Test | Local LAN worked between devices; WAN IP field on the router was empty. Theory confirmed |
| 4 Plan | Power cycle router for a full five minutes; if unresolved, escalate. Effect: brief loss of LAN too |
| 5 Implement | Power cycled; then escalated to the ISP, stating "PON online, no WAN address" to skip tier-1 scripts |
| 6 Verify | WAN IP populated, INTERNET light green, Tailscale reconnected, remote RDP test passed |
| 7 Document | Lesson: do not change local settings during an upstream outage; it only adds variables |

## 6. Case 2: RDP Session Hangs at "Securing connection"

Outcome: the first theory was rejected and the second fixed the fault, which is why step 3 loops back to step 2.

| Step | What happened |
| --- | --- |
| 1 Identify | RDP client stalled indefinitely at "Securing connection" with no error. The client had reached the host and the sign-in had not been rejected, so the fault lay in connection setup, not in the account or password |
| 2 Theory A | Host firewall blocking RDP because the Wi-Fi network profile is Public |
| 3 Test A | `Get-NetConnectionProfile` showed Public. Changed the profile to Private. Hang persisted: theory rejected. The symptom already argued against it: a TCP 3389 firewall block drops the connection before any session starts, so the client times out instead of hanging. Reaching "Securing connection" meant TCP 3389 was getting through |
| 2 Theory B | Layer 4: RDP using UDP alongside TCP, and the UDP path partially blocked |
| 3 Test B | In an elevated session, forced TCP-only transport (`SelectTransport` = 1, REG_DWORD, under `HKLM\SOFTWARE\Policies\Microsoft\Windows NT\Terminal Services`) and restarted `TermService`. Session connected. Theory confirmed |
| 4 Plan | Keep TCP-only transport, accepting that it gives up UDP's performance benefits. Rollback: delete `SelectTransport` and restart `TermService`. Restarting `TermService` ends open RDP sessions, so do it at the console, not over RDP |
| 5 Implement | TCP-only transport left in place on the host. The Private profile was also left in place, though it was not part of the fix |
| 6 Verify | Connected from LAN, then from an iPad over Tailscale on a phone hotspot to prove the off-network path |
| 7 Document | Added the UDP cause and its fix to SOP-001's failure modes table. Lesson: check that the symptom fits a theory before testing it. SOP-001 has since limited the RDP firewall rules to Tailscale addresses on every network profile (SOP-001 step A.3), so the profile no longer decides whether RDP is reachable. If a rule covers only some profiles, the profile still matters; the firewall check in Section 4 shows each rule's profile |

## 7. Case 3: VPN Client Breaks Local Inference

Outcome: the error message named the wrong component. Questioning the obvious (step 2) found the real cause.

| Step | What happened |
| --- | --- |
| 1 Identify | Open WebUI showed brief "thinking" then nothing, or jumbled text. Logs reported a CUDA initialization error |
| 2 Theory A | GPU driver failure, as the error message suggested |
| 3 Test A | `nvidia-smi` showed GPU and driver healthy. Theory rejected |
| 2 Theory B | Something on the host interfering with Ollama's runtime startup. Recent change: NordVPN connected on the host |
| 3 Test B | Disconnected NordVPN; `ollama run` produced clean output immediately. Confirmed: the active VPN connection was the cause |
| 4 Plan | Keep the VPN off on this host by default. Split tunneling to exclude `ollama.exe` and Docker was considered and not needed |
| 5 Implement | VPN disconnected. It is turned on only for a task that needs it, then turned off again |
| 6 Verify | Full prompt in Open WebUI returned correct, formatted output |
| 7 Document | Recorded in SOP-002 failure modes. Lesson: verify the component an error names before trusting it |

## 8. Escalation and Case Template

Escalate when the fault is outside your control (ISP, vendor, client-owned systems) or no tested theory holds. When escalating, give the evidence, not the guess: what layer passes, what fails, and what you already ruled out.

Record each new incident in this format:

```markdown
## Case N: <symptom in plain words>

Outcome: <one sentence>

Date: <YYYY-MM-DD> · Affected system: <device or component> · Performed by: <name>

| Step | What happened |
| --- | --- |
| 1 Identify | Symptoms, what changed, can it be reproduced |
| 2 Theory | Probable cause and the OSI layer |
| 3 Test | Command or check run, and the result; how any test change was undone |
| 4 Plan | Fix, its side effects, the backup or recorded setting, and how to undo it |
| 5 Implement | What was changed, or who it was escalated to |
| 6 Verify | Tests passed; preventive measure added |
| 7 Document | Lesson learned; which SOP was updated |
```

## 9. Control Mapping and Revision History

These cases are operational faults, not security incidents, so the mapping is to documented operating procedures and maintenance records rather than to incident response controls. If a case turns out to be a security incident, hand it off to the incident response process (see SOP-006).

| Runbook element | NIST SP 800-53 Rev 5 | ISO/IEC 27001:2022 Annex A |
| --- | --- | --- |
| One documented diagnostic method for every fault (Sections 3 and 4) | MA-1 Policy and Procedures (maintenance procedures) | 5.37 Documented operating procedures |
| Case log of each fault, its cause, and the repair (Sections 5 to 8) | MA-2 Controlled Maintenance (maintenance and repair records) | 5.37 Documented operating procedures |
| Lessons fed back into the affected SOPs (step 7) | MA-1 Policy and Procedures (procedures reviewed and updated) | 5.37 Documented operating procedures (procedures kept current) |
| Planned fixes with known effects (step 4) | CM-3 Configuration Change Control; CM-4 Impact Analyses | 8.32 Change management |
| Escalation to the ISP with evidence (Section 8) | No direct equivalent | 5.22 Monitoring, review and change management of supplier services |

| Version | Date | Change |
| --- | --- | --- |
| 0.1 | 2026-09-29 | Initial draft with three recorded cases |
| 0.2 | 2026-10-03 | Remapped from incident response controls (IR-4, IR-5, ISO 5.25 to 5.27) to operating procedure and maintenance controls, since the cases are operational faults. New mappings not yet verified against the framework text |
| 0.3 | 2026-12-13 | Checked the method, the commands, and the NIST SP 800-53 Rev. 5 and ISO/IEC 27001:2022 control titles. Corrected Case 2: the network profile theory was rejected, not partly true, since a TCP 3389 firewall block causes a timeout rather than a hang. Mapped the documented method to MA-1. Added a firewall scope check to Section 4. Added status, effective date, and next review rows |
| 1.0 | 2026-12-13 | Approved by the owner after confirming all three cases. Recorded the iPad as the off-network test device in Case 2, and the VPN-off-by-default practice in Case 3 in place of the pending split tunneling test. Before approval, added PowerShell and elevation notes and a fuller firewall check to Section 4, rollback steps to the method, Case 2, and the case template, and CM-4 to the mapping |
