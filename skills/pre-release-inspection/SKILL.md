---
name: pre-release-inspection
description: Pre-release inspection, the gate before a tool built with AI is used by anyone besides its author or touches live data. Load when the person wants to share, hand over, launch or start using the tool for real, connect real data, or asks whether it is ready, safe or finished.
---

# Pre-release inspection

Nothing should be handed over without a final inspection, and a tool is no exception: it is inspected before anyone besides its author uses it. AI makes it easy to build something that works, not something that is safe. The inspection is complete when every check for the tool's tier and exposure has a verdict: **pass**, backed by evidence, or **gap**, with the fix.

## 1. Confirm the classification

Restate the tool's tier and exposure and check them against how it is actually used now. If use has grown, re-classify before inspecting.

## 2. Security review in a fresh context

A model reviewing its own work in the same conversation tends to defend it. Run the review in a fresh context: if you can start a subagent or separate session, give it the code and this brief; otherwise give the person the brief to paste, with the code, into a new chat, and ask them to bring back the findings.

> Review this code as a hostile security tester. Find every place where: a password, key or token is visible in the code or the browser; one user could see or change another user's data; input is not checked; data is sent to an outside service; an AI feature reads untrusted content and can also send data out or take actions. Rank the findings by severity, explain each in plain language, and show the fix.

Every finding of high or medium severity is fixed and signed off before the inspection continues.

## 3. Awkward inputs

Write at least 25 test cases a careless or unusual user would try, with the expected result for each: empty and very long fields, accented and non-Latin characters (é, ß, ł, ü, 日本), numbers with a decimal comma and a decimal point, negative numbers, duplicate submissions and double clicks, two people editing at once, dates around midnight and the daylight-saving change, a slow or failed connection, use on a phone. Walk the person through trying them; record which pass.

## 4. The checklist

Run every check for the tool's tier and all tiers below it.

**Tier 1, personal helper**
- Built and tested with fake or public data; no real customer or employee data in chats or test files.
- No passwords, keys or tokens in the code or the chat.
- The author can explain in two sentences what it does and what data it touches.
- Awkward inputs tested (step 3).
- A person checks every result that matters before it is used: prices, offers, customer messages, anything financial.
- A working version is saved to return to.

**Tier 2, team tool**
- A named co-owner can run and fix it (the holiday test).
- Company login, and each person sees only what they should; tested with two accounts.
- README written (see the `handover-and-maintenance` skill).
- Backups exist and one restore was tested, with the time written down.
- Test copy separate from the live copy; no AI agent can change the live copy directly.
- Every library checked: real, maintained, licence OK.
- Spending caps and alerts on every paid AI or cloud service, plus per-user limits on expensive features.
- No AI feature combines private data, untrusted content and a way to send data out.
- Light IT review of login, hosting and data done.

**Tier 3, company system**
- IT reviewed security and hosting, including the step 2 findings.
- The Data Protection Officer approved the data use; impact assessment done where personal data is involved.
- Errors are logged and the owner is alerted when it fails.
- Access review and leaver process in place.
- Exit plan: data can be exported and the tool switched off.
- Quarterly maintenance date in the owner's calendar.

**Tier 4, customer-facing**
- Customers are told when they interact with AI (required in the EU by the AI Act, Article 50, since 2 August 2026).
- Accessibility checked against WCAG 2.1 AA (required for many services in the EU by the European Accessibility Act since 28 June 2025).
- Independent security test before launch, by IT security or an external tester, not the builder.
- A lawyer confirmed the legal obligations, such as privacy notices, product security rules (in the EU, the Cyber Resilience Act), consumer law and AI rules.

**Exposed tools, any tier**
- IT runs it, on a company server or behind the company VPN.
- The IT handover package is complete (see the `exposure` skill).

## 5. The verdict

Report to the person in plain language:

- **Ready for release** when every check passes, listing the evidence for each in one line; or
- **Not ready for release**, with the gaps grouped by who closes them (the person, you, IT, the Data Protection Officer) and the next step for each.

Turn the gaps you can close into slices, and re-run the affected checks after their sign-off.

The legal points above summarise public sources as of late 2026; whether they apply to a specific tool is confirmed with the company lawyer and the Data Protection Officer.
