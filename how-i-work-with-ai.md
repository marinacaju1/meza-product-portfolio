# How I work with AI

## The tools I use

| Tool | My actual use |
| --- | --- |
| ChatGPT | Product discovery, brainstorming, strategy, specifications and prompt creation |
| Claude Code | Technical investigation, planning and implementation |
| Codex | Implementation, investigation, code review and validation |

I use Claude Code and Codex to challenge or review each other's work. I also interact directly with coding agents to refine product decisions, and use AI directly with analytics, infrastructure and other connected tools.

These are overlapping responsibilities, not exclusive assignments. This is my self-reported workflow, confirmed in December 2026.

```mermaid
flowchart TD
 P[Product Lead] <--> C[ChatGPT: explore and specify]
 P <--> A[Claude Code: investigate and build]
 P <--> B[Codex: implement and review]
 C --> A
 C --> B
 A <--> B
 A --> E[Technical reports and evidence]
 B --> E
 E --> P
 P <--> F[Analytics and infrastructure via AI]
 F --> C
```

## The handoff is part of my work

I often bring technical results into a new product discussion. I want to understand what the agent actually verified, what is still uncertain and what the next instruction should be. See [integration validation](case-studies/meta-app-events.md) for an observed example.

I also refine product requirements directly with coding agents. The process is not simply handing off a frozen PRD: technical discoveries can change product decisions, and rendered screens can expose requirements I had not specified precisely enough. See [ranking review](case-studies/community-rankings.md).

## Product context

The product's existing documentation includes its mission, technical guardrails, design rules and analytics contracts. These are useful inputs to agent work; see [context engineering](context-engineering.md). This is evidence from project documents, rather than an additional self-reported tool-use claim.


## When I challenge AI

These examples come from my actual messages in November 2026. They are summarized rather than presented as complete transcripts.

| What happened | My intervention |
| --- | --- |
| Agents repeatedly created different buttons, icons, sheets and filters | I challenged the process and explored a systematic reuse audit |
| A previously added watermark was missing | I asked whether the correct version was being used |
| An unwanted footer remained | I reiterated the specific removal requirement |
| An agent worked in an unexpected directory | I explicitly required work in the existing repository |
| An unfinished feature was present in development | I clarified that other changes needed to ship while that feature remained hidden |

These are not just prompt-writing problems. They expose context loss, scope drift, visual inconsistency and the need to distinguish code availability from release eligibility.

Project documents address several of these risks through scope boundaries, component reuse rules and evidence requirements. That is not proof that the controls have eliminated the problems.


[Back to portfolio](README.md)
