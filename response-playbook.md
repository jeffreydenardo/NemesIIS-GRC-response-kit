# Critical Vulnerability Response Playbook (GRC View)

A step-by-step guide for GRC leaders when a critical, actively exploited vulnerability hits. NemesIIS (CVE-2026-142748) is the worked example, but the steps fit any flaw on CISA's Known Exploited Vulnerabilities (KEV) list.

This playbook covers **governance**: who decides, what gets tracked, and what proof you keep. Your security and IT teams own the technical work.

---

## Hour 0–24: Confirm and mobilize

| # | Action | Owner | Done when |
|---|---|---|---|
| 1 | Declare it a priority event and name one lead | CISO / GRC lead | Lead named in writing |
| 2 | Find every affected system, including test, DR and cloud | IT / security | Tracker filled in (`vuln-response-tracker.xlsx`) |
| 3 | Flag which ones face the internet | Security | Column filled for every row |
| 4 | Set due dates from your SLA standard | GRC | Due date on every row |
| 5 | Open an emergency change record for patching | IT / change manager | Change ticket number logged |
| 6 | Send first update to leadership | GRC lead | Short note sent (`board-update-template.md`) |

**NemesIIS example:** look for IIS servers running classic ASP.NET. Start with internet-facing Exchange, WSUS, Remote Desktop Web Access, Citrix StoreFront and SharePoint.

## Day 1–3: Patch, verify and check for compromise

| # | Action | Owner | Done when |
|---|---|---|---|
| 7 | Install the fix **and restart** | IT | Restart confirmed on every server |
| 8 | Verify the patch is really in place | Security | Scan or check shows fixed |
| 9 | Run a compromise check on anything exposed before it was patched | Security / IR | Result logged: Clean, Suspicious or Confirmed |
| 10 | Rotate keys and credentials on exposed servers | IT / app owners | Rotation logged |
| 11 | Isolate or plan migration for systems with no fix | IT | Decision and date logged |
| 12 | Apply temporary protections where patching must wait | Security | Exception approved (see SLA standard) |
| 13 | Send inquiries to key vendors | GRC / procurement | Sent (`vendor-inquiry-template.md`) |

**NemesIIS example:**
- Install all December .NET Framework updates, then restart. Installed-but-not-restarted servers stayed exposed.
- Hunt from December 8 onward. Look for the IIS worker process (w3wp.exe) starting command shells, new .aspx or .ashx files, and odd web.config changes.
- Rotate ASP.NET machine keys on **every** server that shares them (a whole web farm), plus service account passwords and secrets in web.config.
- Windows Server 2012 / 2012 R2 gets no fix: isolate or migrate.

## If a compromise is found

| # | Action | Owner |
|---|---|---|
| 14 | Move to the incident response plan; isolate the server and save evidence before changing it | IR lead |
| 15 | Bring in legal and privacy to judge notification duties (regulators, customers, card brands, auditors) | Legal / privacy |
| 16 | Check backups are safe: offline or immutable, and not reachable with stolen credentials | IT |
| 17 | Rebuild from a known-good state if you can't prove the server is clean | IT / security |
| 18 | Tell your cyber insurer early, as your policy requires | Risk / legal |

**NemesIIS example:** treat a cryptominer-only hit as a possible ransomware warning sign. Remove backdoors such as scheduled tasks before deleting the files they launch, or they may come back.

## Week 1–2: Close out and prove it

| # | Action | Owner | Done when |
|---|---|---|---|
| 19 | Chase vendor answers; escalate silence | GRC / procurement | Every key vendor answered |
| 20 | Close each tracker row only when patched, restarted, checked and rotated | GRC | Tracker shows Closed |
| 21 | Save evidence: change tickets, scan results, rotation logs, approvals | GRC | Evidence folder complete |
| 22 | Review open exceptions and their end dates | GRC / risk owner | Each has an owner and an end date |
| 23 | Final update to leadership | GRC lead | Sent |

## Week 2–4: Learn

| # | Action | Owner |
|---|---|---|
| 24 | Hold a lessons-learned review (what was slow, what was missing) | GRC lead |
| 25 | Fix the gaps: asset inventory, logging, restart rules, key management | Control owners |
| 26 | Update the SLA standard and this playbook | GRC |
| 27 | Add the event to the risk register with its real cost and effort | GRC |

**NemesIIS lessons to check:**
- Did we know every IIS server we had, including vendor-run ones?
- Did "patched" mean installed, or installed **and** restarted **and** verified?
- Do we log enough to see attacks? NemesIIS attackers hid commands in headers IIS doesn't log by default.
- Are machine keys and service passwords easy to rotate, or did it take days?

---

*General guidance only. Adapt it to your own incident response plan, legal duties and contracts.*
