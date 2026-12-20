---
title: "Event 3"
date: 2026-12-19
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# Post-Event Report: “From Coding Agents towards the Software Factory”

### Purpose of the Event

- Analyze how software engineering is shifting as **AI Coding Agents** enter the full SDLC, moving the primary bottleneck to **Trust & Governance**.
- Introduce **Loop Engineering**, **Context Engineering**, and building an **Outer Harness** so coding agents run safely, predictably, and within scope.
- Explain the **Software Factory** architecture (including 5 approval gates G1–G5), the limits of full automation (*The Dark Factory*), and organizing a shared Git **Knowledge Hub**.
- Sharpen **systems thinking**, hands-on **ADR** writing, **C4** modeling, and **Engineering Judgement** when validating AI-generated code.

### List of Speakers

- **DurrowJones Engineering Team** - Sharing Loop Engineering, Context Engineering, Outer Harness, Software Factory (G1–G5 gates), Knowledge Hub & live exercises
- **AWS Vietnam & FCAJ Organizers** - Facilitating the workshop, group trade-off discussions, and ADR / Engineering Judgement exercises

### Key Highlights

#### 1. The New Bottleneck & 4 Levels of AI Coding
- Software engineering evolved through three eras: pre-2001 (**Waterfall** — bottleneck: *Infrastructure*), 2001–2022 (**Cloud / Agile / DevOps** — bottleneck: *People*), and 2023+ (**AI Agents** — bottleneck: *Trust & Governance*, because AI generates code faster than engineers can safely review it).
- Four levels of AI coding adoption: **Code Completion** → **Code Generation** → **Agentic Coding** → **Autonomous Software Engineering**.

#### 2. Loop Engineering, Context Engineering & Outer Harness
- Moving from manual chat prompts (*“you are the loop”*) to **Loop Engineering**: `Goal → Act (edit code) → Observe (run tests) → Adjust → Stop (measurable target met)`.
- **Four core context layers** in **Context Engineering** (*right context at the right time*, not dumping everything): **Codebase**, **Documents**, **Business Rules**, and **History** — supported by on-demand `Skill` loading and history `Compact`.
- **Outer Harness** extension points plus enterprise governance:
  - **`CLAUDE.md`**: Repo-root coding conventions, architecture rules, and test patterns.
  - **`Skills`**: Reusable multi-step playbooks (PR reviews, deploy checklists, migrations).
  - **`MCP Integrations`**: Direct connections to issue trackers, Slack, databases, and internal APIs.
  - **`Hooks`**: Guard scripts running before/after tool calls (`pre-bash guard`, `post-write lint`, `audit log`).
  - **Governance layer**: Tool allowlists, permissions, token/model cost caps, and Git branch boundaries.

#### 3. Three Group-Discussion Trade-offs
- **Generation vs. Verification:** Generating code is fast and cheap, but verification remains expensive; in the **Qodo 2026** survey (500 US developers), **36%** reported AI code review takes just as long as before *yet demands more mental focus*.
- **Power vs. Safety:** Between *fixed tools* and unconstrained execution sits **isolated sandboxing** (**PostHog 2026** case study: moving from maintaining **44 individual tools** to letting agents write and run code inside a sandbox).
- **Productivity vs. Learning & Autonomy vs. Control:** Discussed through a 3:00 AM scenario where an agent pushes a security-sensitive feature to production unreviewed — highlighting why human approval gates remain essential for sensitive paths.

#### 4. Software Factory & Limits of “The Dark Factory”
- **Three Software Factory pillars**: (1) work enters from a **Queue** (Issues, Alerts, Slack), (2) isolated **Disposable workspaces** let parallel agents work without collisions, and (3) **Automated Verification** gates every change.
- Compared **StrongDM** with **DurrowJones's 5 approval gates (G1–G5)**, underscoring that automation thrives on well-specified, testable tasks yet breaks down on ambiguous requirements or tightly coupled cross-system changes.

#### 5. Knowledge Hub, C4 Model, ADR & Engineering Judgement
- Shared Git **Knowledge Hub** serving both humans and agents: `CLAUDE.md`, `.claude/`, `00-Overview/` (glossary, decision logs), `01-Analysis/` (feature intakes, ACs), `02-Design/` (ADRs & **C4** diagrams), `03-Code/`, `04-Test/`, `05-Deployment/` (runbooks).
- Tracing a **Refund** feature across 5 steps (`Feature Intake → ADR → Agent Build → Validation Report → As-built + Runbook`): **4 out of 5 steps are software engineering**; only **1 step is code generation**.
- **3-minute ADR exercise:** Handling a payment gateway that cannot partially refund `$20` from a `$60` charge (applying the ledger rule: *“A refund is a new ledger entry; never overwrite history”*).
- **Engineering Judgement exercise:** The agent returned `Code + 12 tests — All green ✓`, yet validation remained **BLOCKED** (only 2/4 ACs verified) because a 10%-discounted order (`$54` paid) refunded `$20` instead of `$18`, violating `AC-04` (*refund must match amount actually paid*).

### Key Takeaways

#### Design Mindset
- **Systems thinking beyond typing code**: An engineer's leverage moves upward to clear specs, explicit **Acceptance Criteria (ACs)**, risk judgement, and end-to-end accountability.
- **Context beats raw prompts**: AI output quality mirrors the clarity and accuracy of documented architecture, business rules, and decision history.

#### Technical Architecture
- Know how to wrap agents with an **Outer Harness** (`CLAUDE.md` / `AGENTS.md`, Skills, MCP, Hooks) and **isolated sandboxes** to balance power with safety.
- Visualize architecture cleanly using the **C4 Model** (`Context → Containers → Components → Code`) and capture trade-offs inside **ADRs**.

#### System Ownership Strategy
- **Green tests do not guarantee correct business logic**: Always cross-check outputs against ACs and edge cases before merging or deploying.
- **Two-way knowledge sync**: Start every work session from the shared hub and write new decisions back before closing — *“Agents generate code; humans architect system knowledge.”*

### Application to Work

- **Standardized project docs & rules**: Maintain `AGENTS.md`, clean `aws-backend/template.yaml` IaC, `README.md`, and bilingual Hugo reports mirroring the **Knowledge Hub** mindset.
- **Layered verification over blind trust**: Combine `npm run check`, `sam validate`, and live Play Mode / WebGL testing (catching real bugs like zeroed WebGL enemy HP, Shotgun auto-reload jams, swapped Level 2–3 scenarios, and `ManagedLoginVersion: 2`).
- **Approval & security discipline**: Enforce **least-privilege IAM** across 11 Lambdas, server-side reward verification (`MatchFunction` + 1-hour TTL), and proactive CloudWatch Alarms + AWS Budgets ($5/month).

### Event Experience

Attending **“From Coding Agents towards the Software Factory”** on Saturday morning, **December 19, 2026** (`09:00 – 12:00`), at the **AWS Event Hall (Floor 26, Bitexco Financial Tower, Ho Chi Minh City)** was a fitting finale to my internship event series. Key highlights:

#### Learning from Experienced Speakers
- The **DurrowJones** engineering team and **AWS Vietnam / FCAJ** organizers delivered a grounded look at how modern teams actually run AI Coding Agents in production rather than vague hype.
- Concrete references (**Qodo 2026**, **PostHog 2026**, **StrongDM** vs. **G1–G5** gates) brought real engineering trade-offs into sharp focus.

#### Hands-on Technical Experience
- Both live exercises — drafting a **3-minute ADR** for partial refunds and spotting the `AC-04` defect behind 12 green unit tests — reinforced that **business validation** matters just as much as generating code.
- Short 5-minute group breakouts sharpened analysis across *Generation vs. Verification*, *Power vs. Safety*, and *Productivity vs. Learning*.

#### Applying Modern Tools
- Connected the full picture of **Loop Engineering**, **Context Engineering**, **Outer Harness** (`CLAUDE.md`, `Skills`, `MCP`, `Hooks`), Git-backed **Knowledge Hubs**, and **C4** diagrams.
- Learned how to use AI to accelerate delivery without sacrificing security, quality, or maintainability.

#### Networking and Discussion
- Group discussions with fellow students and engineers in the **FCAJ** community sparked practical exchanges about adopting AI safely in capstones and production work.
- The 3:00 AM unreviewed security-feature scenario sparked memorable debate on where automation must stop and human accountability begins.

#### Lessons Learned
- Fast code generation only pays off when backed by **curated context, safe sandboxes, and strict verification gates**.
- **All-green tests are not enough** — engineers must stay sharp on Acceptance Criteria, edge cases, and **Engineering Judgement**.
- No matter how capable AI tools grow, ownership stays human: *“Agents generate code; humans architect system knowledge.”*

Overall, the event not only deepened my understanding of transitioning from AI-assisted coding to a **Software Factory**, but also clarified the evolving role and responsibility of a Cloud/Software Engineer in the AI era.
