---
name: handover-and-maintenance
description: Keeping a tool alive after launch. Load when the tool is about to be shared or launched, when a co-owner, README or documentation is discussed, when the author plans a holiday or a role change, when a scheduled or background job is added, when the tool should be updated, or when it should be switched off or retired.
---

# Handover and maintenance

## The holiday test

If the tool breaks while its author is away, someone else must be able to run and fix it. For tier 2 and above, the person names a **co-owner** before the tool is shared, and the co-owner has read the README and run the tool once.

## Handover README

Write and keep up to date a README for a colleague who must run and fix the tool without its author:

- what it does and for whom; its tier and exposure;
- owner and co-owner;
- where it runs and how to start it;
- where the data is stored and how it is backed up;
- how to restore a backup, and how long the last test restore took;
- which accounts, keys and services it uses, by name only, never values;
- how to update it;
- known limitations;
- how to switch it off and export its data.

Update the README at every sign-off that changes one of these points.

## Silent failure

A tool that stops sending reminders does not raise an alarm; it just stops. Every scheduled or background job logs its errors and alerts the owner when it fails, for example with an email to the owner. Add this in the slice that introduces the job.

## Maintenance rhythm

For tier 2 and above, the owner puts a quarterly date in their calendar to:

1. update libraries and re-run the tests (see the `dependencies` skill);
2. review who has access and remove those who no longer need it;
3. restore a backup on the test copy;
4. decide whether the tool is still needed.

## Exit plan

Every tool can be switched off. Build only on company-approved accounts, and keep the data exportable in a common format (CSV, Excel, JSON).

To retire a tool: export the data, remove user access, ask IT to revoke its keys and remove its hosting, delete test copies, and tell users where to go instead. The tool is retired when nothing of it is left running.
