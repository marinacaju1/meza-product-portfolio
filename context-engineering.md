# Context engineering: giving agents a product to work within

One of the most frustrating things about developing with AI is that an agent can solve a local problem correctly and still make the product worse. It might introduce a new button, modal or filter that works perfectly on one screen, but duplicates something we already have elsewhere.

I've repeatedly encountered this kind of inconsistency while building a consumer app. That is why I care about the context agents carry between tasks, not just the prompt I give them today.

## The context system

Our project organizes durable context by responsibility. The following is a generalized version of that structure, not a copy of proprietary documentation.

| Context | Question it answers |
| --- | --- |
| Product constitution | What are we trying to achieve, and what should not change casually? |
| Accepted feature specification | What behavior has been approved for this task? |
| Agent instructions | What can the agent do, and where must it stop? |
| Technical guardrails | How does the system actually work, and what constraints matter? |
| Design system | Which components, tokens and interaction patterns should we reuse? |
| Analytics contracts | What does each event mean, and when should it fire? |
| Roadmap | What direction are we pursuing, without authorizing work automatically? |
| Runtime code and configuration | What behavior is currently implemented or enabled? |

A critical distinction: code is authoritative evidence of what exists, but not permission to override an approved product decision. If two sources conflict materially, I want the agent to expose the conflict rather than silently choose a new behavior.

```mermaid
flowchart TD
 A[Human decision and approved scope] --> B[Feature specification]
 B --> C[Agent task]
 D[Product and engineering context] --> C
 E[Design and analytics contracts] --> C
 F[Current code and configuration] --> C
 C --> G{Material conflict?}
 G -->|Yes| H[Return to decision owner]
 G -->|No| I[Scoped execution]
 I --> J[Review evidence]
 J --> K[Update durable context when needed]
```

## A real example: duplicated components

I noticed agents repeatedly creating different components, icons, bottom sheets, filters and buttons. Asking for another isolated UI correction would not address why it kept happening. I started exploring a more systematic audit and reuse workflow, including whether a specialized design skill could help.

The project's design rules require agents to search existing components before introducing new ones, explain why a new component is necessary, and avoid merging things merely because they look alike. Shared behavior, accessibility, data responsibilities and future evolution also matter.


## Try it yourself

A reusable instruction for UI work:

> Before editing, read the applicable design system and inspect existing call sites and shared components. Report what can be reused and why. Do not create a new visual pattern if an existing component supports the behavior cleanly. If reuse would require unrelated changes or an incoherent abstraction, explain the trade-off. Preserve navigation, accessibility, analytics and existing contracts. Show rendered results where possible; passing tests alone does not establish visual correctness.

Use an explicit agent task contract to define scope and evidence requirements.

## What I would improve

Documentation can become stale, and a rule in Markdown is not an enforcement mechanism. I would record verification dates and ownership, check volatile claims against code or effective configuration, and gradually automate recurring checks where practical. The goal is less repeated human correction, not more documentation for its own sake.

[Back to the playbook](README.md)
