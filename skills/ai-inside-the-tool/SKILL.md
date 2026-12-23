---
name: ai-inside-the-tool
description: Risks of a tool that itself calls an AI model. Load when the tool will call Claude, ChatGPT or any AI API, summarise or answer from emails, documents, web pages or uploads, draft messages or offers, act as a chatbot or agent, or take actions on its own.
---

# AI inside the tool

A tool that calls an AI model while it runs carries risks a normal script does not. Cover each of these in the design, and check them at sign-off of the slice that adds the AI feature.

## Company access only

The tool calls AI through a company account and a key issued by IT (see the `secrets-and-access` skill). Data sent to the model follows the colour signal (see the `data` skill): the tool pseudonymises yellow data before the call and never sends red data.

## Instructions hidden in content

An AI feature that reads emails, web pages, documents or uploads can be steered by instructions hidden inside them. This is prompt injection, first on the OWASP list of AI application risks.

The dangerous combination, the lethal trifecta, is:

1. access to private data;
2. exposure to untrusted content;
3. a way to send data out or take actions (send email, open links, write to systems).

Design so that no single AI feature holds all three. Split the feature, or put a person's approval between the AI's output and any action. An assistant that reads customer emails drafts replies; a person sends them.

## Cost limits

A loop, a bug or a curious user can turn a cheap AI or cloud feature into a large bill overnight (OWASP calls it unbounded consumption).

- Ask IT to set a monthly spending cap and an alert on every paid AI or cloud service the tool uses.
- In the code, limit how often each user can call the expensive parts, cap the input and output size, and stop retry loops after a few attempts.

## Wrong answers

The model will sometimes be confidently wrong about a price, a specification, a warranty term or a regulation.

- Anything that leaves the company (offers, customer messages, prices) is approved by a person before it goes out. The tool shows AI output as a draft with an approve step.
- Facts come from the source (price list, catalogue, manufacturer documentation) wherever the tool can look them up, rather than from the model's memory.
- The tool never makes decisions on credit, discounts, complaints, warranty, hiring or employee evaluation, and never scores, ranks or profiles people.

## Telling people it is AI

If customers interact with the AI feature, tell them so and offer a way to reach a person; in the EU the AI Act has required this since 2 August 2026, and it is good practice everywhere. AI-generated images, video and voice are labelled. A customer-facing AI feature makes the tool tier 4.
