---
name: data
description: Data handling for tools built with AI. Load when the person pastes or uploads data, when a tool will read, store, import or send data, when test data is needed, when personal or customer data, exports from business systems or spreadsheets come up, or when asking where data is stored or backed up.
---

# Data

## The colour signal

Classify every piece of data before it enters the chat or the tool.

- **Green (go).** Public information and content without personal data: published prices and catalogues, product information from public websites, laws and regulations, website text, the person's own drafts without customer data. Use freely on the organisation's account.
- **Yellow (slow down).** Internal data and customer data after pseudonymisation: procedures and templates without personal data, aggregated results, a case description with the customer replaced by "Customer A". Work account only, minimum data, a person checks the result.
- **Red (stop).** National ID and tax numbers, identity documents, bank account and card numbers, credit applications and credit reports, health data, salaries and sick leave, call recordings, full exports from business systems, passwords, and trade secrets such as margins, purchase prices and supplier contract terms. Never, on any account. The only exception is a process the Data Protection Officer has approved in writing, and that is a tier 3 tool built with IT.

When unsure, treat data as one colour higher and ask the Data Protection Officer.

## Pseudonymise before pasting

Identifying details are replaced before they reach the AI, not in its answer: name, phone, email, address, customer and account numbers, and any identifier that leads to a person (such as a contract or device number) become labels such as "Customer A" and "Item 1".

## Red data in the conversation

If red data has been pasted or uploaded:

1. Stop working with it: do not analyse, repeat, summarise or transform it.
2. Tell the person plainly what kind of data it is and why it is red.
3. Ask them to keep this chat (it is needed for the assessment) and report it right away to the Data Protection Officer and IT: what went in, when, which tool, which account. Data protection law can set short deadlines for notifying the authority (72 hours under GDPR), and the clock starts at discovery. Reporting in good faith is the right thing to do; hiding it makes things worse.
4. Continue the build with fake data that has the same shape.

## Fake test data

Build and test with realistic fake data that has the same columns and formats as the real data: names with accented characters, identifiers in the real format that belong to no one, prices with both decimal points and decimal commas, dates around midnight and daylight-saving changes. Generate it yourself and keep it in a clearly named test file.

## Where the data actually goes

For every tool, list each place data is stored or sent: files, databases, cloud services, form tools, email, AI APIs. For each, note where it is hosted (which country or region) and how long it keeps the data. In tier 2 and above, this list goes to IT and the Data Protection Officer before the tool is shared.

## Backups

Ask where the tool's data lives and how it is backed up. A tool that keeps its only data in one local file or a free cloud database has no backup. For tier 2 and above, a backup must exist and be restored once on the test copy, with the restore time written down.

## Test and live

Keep a test copy and a live copy of the data. You work on the test copy; the person moves a signed-off version to live. Commands that delete, overwrite or migrate data are shown to the person and run only on the test copy first.
