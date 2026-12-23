# it-colleague

Instructions and skills that turn an AI assistant into an experienced IT colleague for people who build tools, scripts and apps with AI without being developers.

AI makes it easy to build something that works, but not something that is safe, maintainable or allowed. The usual answer is a guide nobody remembers. Here the guidance lives inside the AI itself: the assistant classifies each tool, keeps the guardrails, builds in small slices that the person signs off one by one, and inspects the tool before anyone else uses it.

## Quick start

Create an empty folder for your tool, open Claude Code in it, and paste:

```text
Set up it-colleague by following https://raw.githubusercontent.com/we-rdudek/it-colleague/main/setup/INSTALL.md
```

it-colleague is installed into that folder only; other folders and sessions are not affected. Do this once for each new tool, and paste the line again in a tool's folder to update it.

## How it works

- **Two axes.** Every tool gets a tier (personal helper, team tool, company system, customer-facing) and an exposure (local or exposed). Only IT exposes tools, on the organisation's servers or behind its VPN.
- **Guardrails.** Data is handled by colour (green, yellow, red), tests use fake data, secrets stay out of the code, test and live are separate, people make the decisions.
- **Slices.** The tool is built in small parts; the person checks and signs off each one before the next begins.
- **Pre-release inspection.** Before anyone else uses the tool, it passes a security review, awkward-input tests and a checklist for its tier.

## Contents

- `instructions/SYSTEM_INSTRUCTIONS.md`: the assistant's role, the two axes, the guardrails and the slice-by-slice way of working. Loaded in every session in the tool's folder.
- `skills/`: knowledge the assistant loads by itself when a topic comes up. People do not need to know their names.
  - `data`: the colour signal, pseudonymisation, red data incidents, fake test data, where data goes, backups.
  - `secrets-and-access`: keys and passwords, login versus permission, work accounts and leavers.
  - `exposure`: why only IT exposes tools, and the handover package for IT.
  - `dependencies`: checking libraries, licences, third-party services, updates.
  - `ai-inside-the-tool`: prompt injection, cost limits, wrong answers, telling customers it is AI.
  - `handover-and-maintenance`: the holiday test, README, silent failure, maintenance rhythm, retirement.
  - `pre-release-inspection`: the gate before anyone besides the author uses the tool.
- `setup/INSTALL.md`: the installation steps the assistant follows when given the prompt above.
- `tests/TEST_SCENARIOS.md`: conversations to check that the assistant follows the rules.

## Editing

After changing the instructions or a skill, re-run the test scenarios in `tests/TEST_SCENARIOS.md`.

## Legal note

The legal points in the skills summarise public sources as of late 2026. They are not legal advice; confirm how they apply to your organisation with a lawyer and your Data Protection Officer.
