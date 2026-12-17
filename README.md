# NemesIIS (CVE-2026-142748, CVE-2026-145705, and CVE-2026-105519): Plain-English Briefing for GRC Leaders

*As of December 17, 2026. Facts move fast on active threats, so check the sources below for updates.*

## The short version

NemesIIS is a critical flaw in Microsoft's classic ASP.NET on .NET Framework, running on IIS web servers. An attacker can run their own code on an affected server with **one web request, without logging in**. Microsoft released a fix on **December 8, 2026**. Attacks began within **hours**.

**Patching is necessary but not enough.** Servers that were hit before patching may still have attacker access, and stolen keys still work after the patch.

## Key facts

| Item | Detail |
|---|---|
| CVE | CVE-2026-142748 ("NemesIIS") |
| Severity | Critical, CVSS 3.1 score 9.8 |
| What's affected | Windows servers running IIS with classic ASP.NET on affected .NET Framework versions |
| Login needed? | No. The attacker only needs network access to the server |
| Fix released | December 8, 2026 (.NET Framework security updates) |
| CISA KEV | Added December 9, 2026 (known to be exploited) |
| No fix available | Windows Server 2012 and 2012 R2 (end of life): isolate or migrate |

## What happened so far

- **Dec 8:** Microsoft releases the fix. Public exploit code appears the same day.
- **Dec 9:** Active attacks start. CISA adds the flaw to its Known Exploited Vulnerabilities list.
- **Dec 9–11:** Many unrelated attacker groups use the same exploit, for cryptomining, credential theft, remote access tools and web shells.
- **Dec 11:** Attackers start hiding commands in web request headers that IIS doesn't log by default.
- **Since then:** Security researchers report ransomware incidents that started with NemesIIS. In one, about 22 hours passed from the first attack to encryption.
- **Dec 17:** ⚠️ NemesIIS: ESET found 544K web-shell detections that survive patching, plus two more required patches (CVE-2026-145705 and CVE-2026-105519). Make sure your kit covers both before Monday. ESET doesn't mention ransomware, so check the source before you make that claim in a post.

## Why patching alone doesn't close it

1. **The patch needs a restart.** Researchers found servers that had the update installed but hadn't restarted were still exposed.
2. **The patch doesn't remove what attackers already left behind,** such as web shells, scheduled tasks and other backdoors.
3. **Stolen keys still work.** Attackers went after ASP.NET machine keys, passwords and cloud credentials. These stay valid until they are changed.
4. **The first attack leaves few traces.** The exploit doesn't upload a file, so file-change monitoring may miss it.
5. **Restored servers got hit again.** A server rolled back to an old backup is vulnerable again until it is patched.

## Which systems matter most

Start with internet-facing servers and those with high privileges. Researchers call out:

- Exchange servers on the internet
- WSUS (Windows update servers)
- Remote Desktop Web Access
- Citrix StoreFront
- SharePoint sites where outside or broad groups can edit content

Don't forget test, development, disaster recovery and vendor-run systems.

## What this means for a GRC leader

- Treat it as a **possible incident**, not just a patching task. Any server exposed before patching needs a compromise check.
- **"Patched" needs a clear definition:** update installed, server restarted, patch verified, keys and credentials rotated.
- **Ask your vendors.** Co-packers, distributors, e-commerce and hosting providers may run IIS too.
- **Document everything:** dates, decisions and exceptions. Auditors, insurers and regulators may ask later.

See `response-playbook.md` for step-by-step actions and `leadership-questions.md` for what to ask your team.

## Sources

- [Sophos advisory: NemesIIS disclosed, added to CISA KEV](https://www.sophos.com/es-es/vulnerability-advisories/tpc_01m9brsw3k29n39kpyf5pdz1vg)
- [Sophos: NemesIIS exploitation targets ASP.NET machine keys](https://www.sophos.com/en-gb/blog/nemesiis-exploitation-targets-asp-net-machine-keys)
- [Sophos: NemesIIS leads to multiple strains of ransomware](https://www.sophos.com/en-us/blog/nemesiis-leads-to-multiple-strains-of-ransomware)
- [Field Effect: NemesIIS, how the campaign evolved](https://fieldeffect.com/blog/nemesiis-how-the-campaign-evolved)
- [Acronis TRU: NemesIIS, 48 hours in](https://www.acronis.com/en/tru/posts/nemesiis-48-hours-in-who-is-exploiting-cve-2026-142748-and-what-they-want/)
- [SANS Internet Storm Center: NemesIIS exploits using Cmd-X headers](https://isc.sans.edu/tag.html?tag=nemesiis+cmdx)
