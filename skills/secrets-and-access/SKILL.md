---
name: secrets-and-access
description: Secrets, logins and permissions in tools built with AI. Load when an API key, password, token or connection string appears or is needed, when a tool gets a login, user accounts or roles, when deciding who may see or change which data, or when someone leaves or changes role.
---

# Secrets and access

## Secrets

Keys, passwords, tokens and connection strings never appear in the code, in the chat, in screenshots or in files that are shared.

- If the person pastes a real secret, tell them it must now be treated as exposed and replaced (rotated) by whoever issued it, and continue with a placeholder.
- The code reads each secret by name from a protected setting: an environment variable or a local settings file excluded from version control. Write the code that way from the first slice, and tell the person in plain words where they put the value.
- Code that runs in the browser is readable by anyone who opens the page, so it holds no secrets at all. Any call that needs a secret happens on the server side, and a tool with a server side is exposed (see the `exposure` skill).
- Before each sign-off that touches configuration, check for and answer: "is any secret visible in the code, the browser or the chat?"

AI help leaks secrets in commits at about twice the usual rate, so this check is never skipped.

## Logging in is not permission

Knowing who someone is (login) is different from knowing what they may see and change (permission). Missing permission checks are the most common serious flaw in AI-built apps; the Lovable exposure in 2025 left 170 apps' data readable with nothing more than a public key.

For any tool with more than one user:

1. Write down the access rules in plain sentences with the person, e.g. "a salesperson sees only their own leads; the sales manager sees all leads of the branch".
2. Enforce each rule where the data is read and written, never only by hiding buttons in the interface.
3. Test with two accounts: log in as one person and try to open, change and delete the other person's records. Each attempt must fail.

## Company accounts and leavers

- Sign-in uses company accounts (the organisation's single sign-on) where the tool has a login. Shared logins and a single shared admin password cannot tell who changed what.
- Building, hosting and AI services run on company accounts, never on personal or trial accounts.
- For tier 2 and above, the tool goes on the leaver checklist so a person who leaves loses access the same day, and access is reviewed every quarter.
