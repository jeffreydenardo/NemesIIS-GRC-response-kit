# Vendor Inquiry Template: Critical Vulnerability

Use this to ask key vendors whether a critical flaw affects them. Send it to vendors that host, run or connect to your systems or data: co-packers, distributors, e-commerce platforms, hosting providers and managed service providers.

Track answers in the **Vendor Tracker** tab of `vuln-response-tracker.xlsx`.

---

**Subject:** Request for confirmation: NemesIIS (CVE-2026-142748) — response by [DATE]

Hello [Vendor contact],

Microsoft disclosed a critical vulnerability on December 8, 2026, known as NemesIIS (CVE-2026-142748). It affects Windows servers running IIS with classic ASP.NET, and it is being actively exploited.

As part of our third-party risk process, please confirm the following by **[DATE, e.g., 5 business days]**:

1. Do any systems you use to deliver services to [Company] run IIS with classic ASP.NET?
2. If yes, have you installed the December 2026 .NET Framework updates **and restarted** the affected servers? On what date?
3. Were any of those systems exposed to the internet before they were patched?
4. Have you checked those systems for signs of compromise? What did you find?
5. Have you rotated ASP.NET machine keys and service credentials on affected servers?
6. Do you run any Windows Server 2012 or 2012 R2 systems that support our services?
7. Has there been any impact to [Company] data or services? If so, please share details under the notification terms of our agreement.
8. Who is your contact for follow-up?

If you are not affected, a short written confirmation is enough.

Thank you,
[Name]
[Title], [Company]
[Email] · [Phone]

---

**Tips:**

- Start with vendors that touch your most critical services or sensitive data.
- Follow up once after the due date, then escalate through the business owner.
- Save every reply as evidence.
- Check your contracts for breach notification timelines and security clauses.
