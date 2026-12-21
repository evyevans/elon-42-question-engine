# Elon 42 Question Engine

<img width="1376" height="768" alt="A glowing network forms a question mark above a thinking figure, with the words: The right question comes first. Question first. Build second." src="https://github.com/user-attachments/assets/10b993c1-7520-47d8-af5a-57701200ef5f" />

**Discover the question worth answering. Choose an approach. Check the result.**

A free, open-source AI skill that helps assistants examine uncertain problems, distinguish evidence from assumptions, and carry useful work forward. It is designed for everyday decisions, research, business, product discovery, operations, and technical work.

[Get started](#get-started) · [See it in action](#see-it-in-action) · [How it works](#how-it-works) · [For builders and agents](#for-builders-and-agents) · [Contribute](#contribute)

## Why use it?

A request can describe the right task—or a symptom, an untested assumption, or a solution chosen too early. The skill helps an assistant identify what matters before deciding how to proceed. When the request is clear, it should answer directly.

- **Find the consequential question.** Examine the objective, assumptions, constraints, and uncertainty that could change the next step.
- **Choose an appropriate approach.** Answer, investigate, compare options, run an experiment, or carry out authorized work as the situation warrants.
- **Keep evidence visible.** Separate observations from hypotheses and identify what could change a conclusion.
- **Respect the user's direction.** Treat reframes as proposals, accept corrections, and preserve the original question when it holds up.
- **Check the result.** Compare the work with the request and correct material defects before delivery.

## See it in action

> **Request:** “Add an AI chatbot so users come back more often.”
>
> **Question worth checking:** “What evidence points to unanswered questions as the reason people leave?”
>
> **Possible next step:** Examine where users leave and test the strongest explanation before choosing an intervention.

A chatbot may still be useful; the example shows how evidence can inform that choice. It is illustrative, not a measured customer outcome.

## Get started

### Install as an agent skill

1. Download this repository using **Code → Download ZIP**, or clone it:

   ```bash
   git clone https://github.com/evyevans/elon-42-question-engine.git
   ```

2. Place the package in your client's skills directory, keeping `SKILL.md` directly inside the skill folder. The native skill identifier is `elon-frame`; for Claude Code, conventional locations include `~/.claude/skills/elon-frame/` and `.claude/skills/elon-frame/`.
3. Follow your client's current instructions for discovering skills, start a fresh session, and try:

   ```text
   Apply Elon Frame to this problem: [describe your situation].
   ```

The package follows the [Agent Skills format](https://agentskills.io/specification). Client discovery and invocation differ; installation alone does not establish that the skill activated. Use a release asset only if one has been published.

### Use manually in a chat

Attach `SKILL.md` and the relevant files from `references/`, or paste their contents if attachments are unavailable. Then use:

```text
Apply Elon Frame using the supplied SKILL.md. Answer clear requests directly. If the framing matters, identify the question worth resolving, distinguish evidence from assumptions, and investigate only what could change the next step. Propose rather than impose a reframe. Respect my corrections and scope. Do not invent context, evidence, benefits, or completed actions.
```

### Music-driven editing skill

The separate [music-driven-editing skill](skills/music-driven-editing/SKILL.md) guides shot selection, duration, transitions, and playback review for edits shaped around music. To use it as a skill, place the `skills/music-driven-editing` folder in your client's skills directory and start a fresh session. You can also attach its `SKILL.md` to a chat. Skill discovery depends on the client.

## How it works

```mermaid
flowchart LR
    A[Understand the request] --> B{Does the framing matter?}
    B -->|Clear request| C[Do the work]
    B -->|Consequential uncertainty| D[Examine assumptions and evidence]
    D --> E[Choose an approach]
    E --> C
    C --> F[Check and deliver]
    F -->|Correction or new evidence| A
```

The cycle adapts to the task: steps can be combined, skipped, or revisited. Seven operating elements guide the assistant's work: relevance, workflows, agents, tools, memory architecture, security and governance, and success criteria. They are instructions for behavior, not mandatory response headings or separate agents. See the [operating model](references/operating-model.md) and [behavioral specification](docs/behavioral-specification.md).

When useful, the result can include a short decision record: the working question, why it matters, evidence and gaps, a recommendation or next test, and what would change it. A simple request does not need a form.

## For builders and agents

Start with [SKILL.md](SKILL.md), the standalone core and entry point. Read supporting references selectively for the task; the host supplies actual tools, agents, storage, and enforceable controls.

| Path | Purpose |
| --- | --- |
| [references/](references/) | Operating guidance, discovery patterns, evidence, safeguards, and evaluation |
| [examples/](examples/) | Worked applications across personal, business, research, and technical contexts |
| [tests/](tests/) | Behavioral specifications and portable evaluation inputs |
| [scripts/](scripts/) | Dependency-free static validation and validator regression tests |
| [docs/](docs/) | Behavioral specification, evaluation, provenance, and enterprise integration |
| [VALIDATION.md](VALIDATION.md) | Recorded checks and their limits |

Explore an [everyday decision](examples/everyday-decision.md), [product discovery](examples/product-discovery.md), [research framing](examples/research-framing.md), [workflow automation](examples/workflow-automation.md), or [agent design](examples/ai-agent-design.md). Examples illustrate the intended behavior; they do not establish measured effectiveness.

## Enterprise use and boundaries

The skill is a versioned instruction package that can be used within an organization's approved AI environment. It does not provide a hosted platform or enforce controls. Authentication, access control, sensitive-data handling, audit logs, monitoring, retention, and approval enforcement remain the responsibility of the host and operating organization. Validate the model, domain, and integration before consequential use. See [enterprise integration](docs/enterprise-integration.md) and the [evaluation protocol](docs/evaluation-protocol.md).

The package requires no accounts, API keys, telemetry, or external services. Optional research depends on the host's available tools and permissions. First-principles inquiry cannot replace reliable data or professional expertise, and no compliance, productivity, or ROI guarantee is made.

This independently authored project is not affiliated with or endorsed by Elon Musk, Anthropic, OpenAI, or any model provider. It does not reproduce a public figure's cognitive method or proprietary system prompts.

## Contribute

Propose a realistic failing case, the smallest relevant improvement, and supporting evidence. Share only consented, sanitized examples. See [CONTRIBUTING.md](CONTRIBUTING.md) for contribution guidance.

Run the package's checks with Python 3:

```bash
python3 scripts/validate.py
python3 scripts/test_validate.py
```

Static checks and written scenarios are distinct from model-behavior evaluations. See [VALIDATION.md](VALIDATION.md) and [evaluation records](docs/evaluation-records.md) for what has actually been checked.

## License

[MIT](LICENSE). Preserve existing notices when redistributing.
