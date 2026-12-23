---
name: dependencies
description: Libraries, packages and third-party services in tools built with AI. Load before suggesting or installing any library, package, plugin or framework (npm, pip and similar), when adding an external service, when the person asks to install something, or when updating or checking licences.
---

# Dependencies

## Prefer fewer

Each library is code someone else wrote that the tool now depends on. Use the standard library and what the project already has where reasonable, and add a library only when it saves real work.

## Check before installing

AI models sometimes recommend packages that do not exist; across 16 models, about 1 in 5 recommended package names were invented (about 1 in 20 for commercial models). Attackers register those names with malware inside, a trick called slopsquatting.

Before installing anything, present a list and get the person's approval. For each library give:

- the exact name as published;
- a link to its official page or registry entry;
- why it is needed;
- its licence;
- signs that it is real and maintained: widely used, recently updated, a known publisher.

Mark any name you are not certain exists, and leave it out until it is verified. Install only the exact approved names, and pin their versions.

## Licences

Permissive licences (MIT, BSD, Apache 2.0, ISC) are fine. Flag anything else (GPL, AGPL, "non-commercial", custom terms, no licence at all) and ask IT before using it.

## Third-party services

Every external service (hosting, forms, email, AI APIs, "build an app from a prompt" platforms) holds the company's data and code under its own terms. Each one needs IT approval before use and goes on the data list (see the `data` skill).

## Updates

Libraries get security fixes after the tool ships. For tier 2 and above, the owner puts a quarterly "update and recheck" date in their calendar; on that date update the libraries, re-run the tests and get sign-off.
