---
title: "Event 2"
date: 2026-11-14
weight: 2
chapter: false
pre: " <b> 4.2. </b> "
---

# Post-Event Report: “Building and Operating AI Agents”

### Purpose of the Event

- Share practical perspective on bridging the gap between an AI **prototype** and a **production** cloud system.
- Introduce real-world enterprise AI adoption challenges alongside **Amazon Bedrock AgentCore**.
- Demonstrate **controlled agent orchestration** patterns using the **Strands Agents SDK**.
- Reinforce **least-privilege** security, guardrails, **observability**, and cost control for AI and cloud workloads.

### List of Speakers

- **Khang Duong** - FCAJ Member (*From Prototype to Production: Secure, Reliable, Scalable Enterprise AI on the Cloud*)
- **Nguyen Lam Anh** - AI Engineer, FCAJ (*AI in Enterprise: Enterprise Challenges and Amazon Bedrock AgentCore – Part 2*)
- **Nghi** - FCAJ Member (*Strands: Controlled Agent Orchestration*)

### Key Highlights

#### Gap Between Prototype and Production
- Demos that work smoothly on a laptop often break under real users, concurrent traffic, or unexpected inputs.
- Missing access boundaries → Risk of data leaks or agents calling APIs outside intended scope.
- Missing logs, timeouts, and bounded retries → Slow debugging and surprise cost spikes.

#### Three Pillars of Enterprise AI on the Cloud (*Khang Duong*)
Moving from prototype to production requires satisfying three pillars together:

- **Secure**: Identity protection, least-privilege IAM, data isolation, and input/output guardrails.
- **Reliable**: Error handling, timeouts, bounded retries, and step-level execution visibility.
- **Scalable**: Decoupled architecture that scales smoothly with real demand while staying cost-efficient.

#### Enterprise AI Challenges & Amazon Bedrock AgentCore (*Nguyen Lam Anh*)
- **Enterprise Challenges**: Integrating internal data safely, enforcing per-user permissions, managing context memory, tracing agent decisions, and preventing runaway spend.
- **Amazon Bedrock AgentCore**: Standardizes runtime, gateway, identity, and observability infrastructure so teams focus on domain logic instead of rebuilding platform plumbing.
- **Defense-in-depth**: End-to-end testing and explicit permission boundaries before granting tool access to agents.

#### Strands: Controlled Agent Orchestration (*Nghi*)
- **Reference architecture**: `User → FastAPI → Strands Router → (qa_agent with search_policy / FAISS | ticket_agent) → API Response`.
- **Specialized roles**: The `Strands Router` classifies user intent and delegates to `qa_agent` (retrieving internal policy documents via **FAISS**) or `ticket_agent` (executing structured ticket workflows).
- **Benefits**: Fewer hallucinations, tight tool boundaries, easier per-branch debugging, and cleaner extensibility.

#### Safety, Guardrails & Observability
- **Least privilege for tools/APIs**: Each agent or service invokes strictly the APIs required for its role.
- **Human oversight**: Keep confirmation or review checkpoints for high-impact operations.
- **Tracing & Cost Guardrails**: Emit structured logs, configure error alarms, and enforce budgets upfront.

### Key Takeaways

#### Design Mindset
- **Production-first mindset**: Great AI systems depend on the engineering discipline around the model, not just the prompt or model size.
- **Single responsibility**: Split work across specialized agents/services instead of cramming everything into one flow.
- **Bounded scope**: Define explicit action boundaries, iteration limits, and data access rules.

#### Technical Architecture
- **Controlled orchestration**: Apply `Router + Sub-Agents` (**Strands Agents**) for predictable, inspectable multi-agent flows.
- **RAG & semantic retrieval**: Combine **FAISS** behind `search_policy` so responses stay grounded in real documents.
- **Observability spectrum**: Pair structured logs, tracing, metrics, and alarms to explain every system decision.

#### Production Operations Strategy
- **Defense-in-depth**: Combine least-privilege IAM, guardrails, throttling, and input/output validation across layers.
- **Cost awareness**: Bound timeouts/retries and attach budget alerts to prevent unexpected bills.
- **Iterative rollout**: Validate small components and measure error/latency metrics before scaling up.

### Application to Work

- **Domain-scoped IAM roles**: Keep 11 Lambda functions with isolated IAM roles inside `aws-backend/template.yaml` for **Zombie Slayer**, adding `aws:SourceArn` and `aws:SourceAccount` Confused Deputy protections.
- **Reliability & observability**: Operate `ZombieSlayer-Ops-Dashboard`, 6 CloudWatch Alarms, `AnalyticsQueue` + `AnalyticsDLQ` (`ReportBatchItemFailures`), and `MonthlyFreeTierBudget` ($5/month).
- **API edge hardening**: Enforce throttling (`40` burst / `20` req/s), JWT validation, and remove direct client reward endpoints.
- **Future AI Agent direction**: Prototype a `Router + Sub-Agents` (**Strands Agents**) assistant that queries **Amazon Athena** (`game_events`) and answers player questions using live game data.

### Event Experience

Attending the in-person workshop **“Building and Operating AI Agents”** on Saturday morning, **November 14, 2026**, at **Floor 26, Bitexco Financial Tower**, was a highly rewarding experience that gave me a clear view of how to build and operate AI agents safely on AWS. Key highlights from the experience:

#### Learning from Experienced Speakers
- The three sessions by **Khang Duong**, **Nguyen Lam Anh**, and **Nghi** progressed smoothly from high-level production mindset (*Prototype → Production*), to enterprise platform design (*Amazon Bedrock AgentCore*), to hands-on orchestration (*Strands Agents*).
- Through concrete examples, I saw clearly why production AI depends on cloud architecture, security, and observability together.

#### Hands-on Technical Experience
- Walked through the live `User → FastAPI → Strands Router → qa_agent / ticket_agent → API Response` diagram showing controlled routing instead of unconstrained loops.
- Learned how **FAISS** grounds policy lookups (`search_policy`) to curb hallucinations.
- Internalized the **Secure – Reliable – Scalable** pillars for evaluating any cloud workload beyond AI alone.

#### Applying Modern Tools
- Explored **Amazon Bedrock AgentCore** and the **Strands Agents SDK** for building enterprise-grade agent workflows.
- Saw directly how modern AI tooling aligns with core AWS practices like least-privilege IAM, structured logging, and budget alerts.

#### Networking and Discussion
- The session offered direct Q&A with speakers, mentors, and fellow **FCAJ** members inside AWS Vietnam's event hall.
- Discussions helped me tie security, reliability, and cost-control insights straight back to my **Zombie Slayer** serverless project.

#### Lessons Learned
- Taking AI or any cloud system from **prototype** to **production** relies just as much on **security, reliability, and scalability** as on core features.
- The **Router + Specialized Sub-Agents** pattern (**Strands Agents**) reduces complexity, curbs hallucinations, and enforces tight tool permissions.
- Managed platforms like **Amazon Bedrock AgentCore** cut operational boilerplate dramatically when paired with **least privilege** and **observability**.

#### Event Photos

![Khang Duong - From Prototype to Production](/images/4-EventParticipated/event2-khang-duong.jpg)

![Nguyen Lam Anh - AI in Enterprise & Amazon Bedrock AgentCore](/images/4-EventParticipated/event2-nguyen-lam-anh.jpg)

![Nghi - Strands: Controlled Agent Orchestration](/images/4-EventParticipated/event2-nghi-strands.jpg)

Overall, the event not only strengthened my technical knowledge of AI Agents on AWS, but also sharpened how I think about designing secure, controllable, production-ready cloud systems.
