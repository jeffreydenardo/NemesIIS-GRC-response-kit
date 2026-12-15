# 10 Questions to Ask Your Team About NemesIIS

Short questions a GRC leader can ask in a status meeting. Each comes with what a good answer looks like.

| # | Ask | A good answer sounds like |
|---|---|---|
| 1 | How many IIS servers with classic ASP.NET do we have, and how many face the internet? | Exact counts from the inventory, including test, DR and cloud |
| 2 | How many are patched **and** restarted **and** verified? | A number for each step, not just "patch deployed" |
| 3 | Were any exposed before we patched? | Yes or no, with dates for each server |
| 4 | Have we checked those servers for signs of attack? | A result for each: clean, suspicious or confirmed |
| 5 | Have we rotated machine keys, service passwords and secrets on exposed servers? | Done or scheduled, with a date, across every server that shares keys |
| 6 | Do we run any Windows Server 2012 / 2012 R2 web servers? | None, or each one isolated with a migration date |
| 7 | Where we can't patch yet, what protects us? | Named temporary controls, an approved exception and an end date |
| 8 | Which vendors could be exposed, and have they answered? | A list with response status (co-packers, hosting, e-commerce, MSPs) |
| 9 | Are our backups safe if a server was hit? | Offline or immutable, and tested recently |
| 10 | What would we see if it happened again tomorrow? | Logging and alerts that would catch it, including request headers |

**Red flags to listen for:**

- "We pushed the patch" with no mention of restarts or checks
- "No alerts, so we're fine." The first attack step can leave few traces.
- "We'll rotate keys later"
- No list of vendors
