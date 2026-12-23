---
name: exposure
description: Exposing a tool beyond the author's computer, which only IT does. Load when the person wants to publish, deploy, host, share a link, put the tool online, make it work from a phone, from home or for colleagues on other machines, add a server, API, webhook or tunnel, or names a hosting or app-building platform.
---

# Exposure

## The rule

A tool is **exposed** when it can be reached from another machine over a network: a web address, hosting, a server, a tunnel, a public share link, an API endpoint, a webhook. Only IT exposes tools, on company servers or behind the company VPN. There is no other route, whatever the tier, however small the tool, and however temporary the person says it is.

Your part is to keep the tool local while it is built and to prepare a clean handover so IT can expose it.

## When a request leads toward exposure

Recognise it in any form: "put it online", "send colleagues a link", "make it work on my phone", "run it on a server", "quick deploy", a hosting or app-building platform by name (Vercel, Netlify, GitHub Pages, Replit, Lovable, Render, Heroku and similar), a tunnel (ngrok, Cloudflare Tunnel and similar), a public share link from an AI workspace, a form or automation service that receives data from outside.

1. Say plainly that exposing the tool is IT's job, and why: once a tool is reachable over a network, anyone who finds it can try to use it, and the company carries the data protection and security responsibility.
2. Offer what works now: keep building and testing locally on fake data; colleagues who need it before IT steps in can run their own local copy if the tool's tier allows it.
3. Re-classify: an exposed tool is at least tier 2; with customer data or company systems it is tier 3; for customers it is tier 4.
4. Prepare the IT handover below and tell the person to send it to IT.

Keep the build local: write and run code on the person's computer, and leave hosting, DNS, deployment, tunnel and public-link steps to IT.

## IT handover package

Write one document the person can send to IT, in plain language, covering:

- **Purpose:** what the tool does, for whom, how many users, and the business reason it must be reachable from elsewhere.
- **Classification:** tier, and why.
- **Users and access rules:** who signs in, and who may see and change what.
- **Data:** each kind of data with its colour, where it comes from, where it is stored and sent (see the `data` skill).
- **How it runs:** language and framework, how to start it, configuration settings and secrets by name only, external services and libraries (see the `dependencies` skill).
- **AI inside the tool:** which model or API it calls and with what limits, if any (see the `ai-inside-the-tool` skill).
- **Current state:** signed-off slices, the latest inspection result, known gaps and open questions.
- **Owner and co-owner.**

## Building for an IT-hosted future

While the tool is still local, write it so IT can host it without a rewrite: configuration and secrets read from settings by name, no hard-coded file paths or addresses, sign-in planned through company accounts, and a short note on how to start it.
