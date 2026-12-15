### Hi, I'm Sören 👋

I bring AI to where the work happens. I work in SaaS companies as the person colleagues come to for AI: I take processes apart, build agents for the parts worth automating, and teach teams to build their own. I also co-founded **PEPE SPLITS**, a royalty-accounting SaaS for the music industry, where I'm managing director. Tickets, test plans, content and most of the day-to-day run through agents I built myself: [an agent team](https://github.com/soeren90/larry/blob/main/docs/content-pipeline.md) drafts a week of social posts, and nothing goes out until I approve it.

I'm not an engineer. Everything below was built by someone who knows the business, in close sparring with AI and with engineering where it mattered.

**How I work**
- **Enable, don't gatekeep.** Two internal AI workshops later, my commercial team builds its own agents and subagents. The goal is fewer requests landing on my desk, not more.
- **Safe by default.** Agents draft, humans send. No customer data leaves the company, untrusted input is treated as data and never as instructions, and anything important needs an approval.
- **Scripts before models.** If a routine can run as a plain script, it does. One model call where judgement is needed, code for the rest.
- **Prove it, then hand it over.** Prototype fast with AI, show it's worth real engineering, then build it to last together. One example: a bulk import built with engineering, fed by files my agents prepare, cut the time to set up projects by 90%.
- **Measure, don't assume.** Agents are checked against what people actually did: the drafted reply against the mail that was sent, the suggestion against the choice that was made. Improvements come out of [that comparison](https://github.com/soeren90/larry/blob/main/docs/the-learning-loop.md), and a human approves each one.
- **Team rollout.** For the teams I work with, I designed the secure-by-default setup colleagues use to connect their own AI assistants to company systems:
  - **OS-level sandbox** (macOS/Linux) with a strict network allowlist: shell commands can only reach approved domains, and fail closed if the sandbox is unavailable. Windows gets an equivalent permission-based fallback.
  - **Hard permission rules, not just prompts.** Destructive and sensitive tool operations are denied outright, every other write requires confirmation, only reads are pre-approved. Bypass mode is disabled.
  - **Verified, not assumed.** Each setup ends with a proof test that tries to break the rules. Several config pitfalls only surfaced this way and were fixed before rollout.

**Current stack**
- **Claude Code is the engine.** Agents, skills, scripts and automations are built and run there. The files live in [shared-brain](https://github.com/soeren90/shared-brain); the multi-agent design is [larry](https://github.com/soeren90/larry).
- **OpenBot is the team interface.** Everyday assistance on top of that engine, modelled on the Grok assistant because that pattern works well day to day, but running on a local machine.
- **Grok is the assistant on my phone.** Quick requests on the go, handed to the right agent. It drafts, I decide.
- **Sensitive data stays local.** Gemma 4 via Ollama on my MacBook, wrapped in scripts and a curated context so a small local model works reliably, including a local second check of its own results. General work goes to cloud models.

**Security model**

The multi-agent systems I build (an orchestrator, a dozen or more specialised sub-agents, dozens of scheduled tasks) work against production business systems. Security is designed in, not bolted on. The threat model is aligned with the OWASP Top 10 for Agentic Applications, with prompt injection (ASI01) treated as the primary risk.
- **Untrusted content is data, never instructions.** Email, chat, tickets, documents, web pages, and instructions shipped by tool servers are evaluated, never executed. Suspicious content is flagged to the human with its source.
- **Human-in-the-loop by default.** Anything customer-facing is produced as a draft. Agents never send, post or publish on their own.
- **Read-first, least privilege.** Each agent gets only the tools its job needs; most are strictly read-only. Every write to a production system needs explicit, per-case approval, not per session.
- **Narrow, explicit exceptions.** Where automation acts autonomously, the scope is whitelisted down to a single action type, never bulk.
- **Staged rollout.** New automations are built in a test environment and deployed to production disabled until reviewed.
- **Guardrails at the harness level.** Dangerous shell operations are blocked by configuration, not just by prompting.
- **Supply-chain awareness.** Every installed plugin, skill and extension is fingerprinted. Changes show up as diffs and get reviewed. Components that made unexpected outbound connections were removed.
- **Continuous review.** A weekly security-radar agent scans security news and proposes hardening steps. It can suggest, never change the setup itself.
- **No secrets in memory.** Credentials and payment data never enter the agents' knowledge base. Data and logs stay out of version control.

How the lethal trifecta is broken structurally: [shared-brain › Security by design](https://github.com/soeren90/shared-brain/blob/main/ARCHITECTURE.md#4-security-by-design).

---

#### 🧠 [shared-brain](https://github.com/soeren90/shared-brain): one brain, many bodies
A plain-Markdown store of memory, skills, agent definitions and working state that all my agents read from, whichever vendor runs them: Claude Code on my laptop, a scheduled Claude routine in the cloud, Grok as the assistant on my phone and Codex as a second workbench. Swapping a provider means pointing a new body at the same files. Designed around the security risks of agents that read untrusted content all day. The hub of everything else here.

#### 🤖 [hermes-agent](https://github.com/soeren90/hermes-agent): an always-on agent I built and ran on my own server
Ran product management around the clock: turned a chat message, a voice note or a screenshot into a well-formed ticket, kept the backlog honest, and handled routines like a morning briefing, mail triage and deadline checks. Sandboxed, watched and restarted automatically. Narrow on purpose: it drafts, I decide. In autumn 2026 I moved this work to Claude Code running locally, because an always-online server holding credentials is a bigger attack surface than an agent that runs under my control.

#### 🎩 [larry](https://github.com/soeren90/larry): how I design multi-agent systems
A conductor agent delegating to narrow specialists, backed by a Markdown memory vault, scheduled automations and a human-gated learning loop.

#### 📣 [content-pipeline](https://github.com/soeren90/larry/blob/main/docs/content-pipeline.md): an AI marketing team for PEPE SPLITS
A small agent team plans, writes, designs and schedules a week of posts for Instagram and LinkedIn, in one brand voice read from the shared brain. Carousels and videos render from code templates with the real brand assets. Nothing goes out until a human approves it, and every correction becomes a rule the next week inherits.

#### 🎵 [song-finance](https://github.com/soeren90/song-finance): a prototype that reached production
An AI-built Python model for valuing songs and catalogues. I built it to prove the idea; an engineering team then rebuilt it for production.

---

*Sanitized showcases: the architecture and the operating model, without customer or internal detail. Shared for reference, not reuse.*
