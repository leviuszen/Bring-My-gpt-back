# Bring My gpt back

Help people and AI think a problem through together, then finish the work they have agreed to do.

[中文](README.md) · [Getting started](docs/installation.md) · [Trying the skills](docs/try-it.md) · [Why this project exists](docs/why-this-exists.md) · [Three written cases](docs/cases/README.md)

## What we want to bring back

Some conversations are worth continuing. You bring an unfinished idea. The assistant notices a useful relationship and offers an explanation worth developing. You add an example or correct a premise, and the next response changes accordingly. Over several turns, the understanding moves beyond the original question.

**Bring My gpt back captures that way of working in two reusable skills.** The focus is observable collaboration: active reasoning, continuity, evidence that affects decisions, corrections that change the answer, and completion of clearly specified work.

The name expresses the project's motivation. These skills guide behavior; they cannot restore an earlier model version or change model weights.

## The two skills

| Skill | Purpose | When to use it |
|---|---|---|
| [Explore Together](skills/explore-together/SKILL.md) | Find relationships, develop candidate explanations, and revise understanding through feedback | As a default collaboration style, while answering simple questions directly and completing explicit tasks |
| [Research Before Create](skills/research-before-create/SKILL.md) | Use real material to inform creative work, design, and decisions; explain what transfers and what still needs testing | When examples, existing code, project material, or other evidence could change the choice |

Both directories include their instructions and supporting references. The skill bodies are in Chinese. The [dialogue examples](skills/explore-together/references/dialogue-examples.md) illustrate how a discussion can develop; the [research patterns](skills/research-before-create/references/research-patterns.md) help decide what to examine and when enough evidence is available to proceed.

## Using them together

Start with the current question and the understanding already established. Develop promising explanations. Investigate gaps that could change the decision. Bring evidence and user feedback back into the explanation, revise it, and continue the authorized work.

Research can begin with the conversation, supplied material, project files, or code. Sufficient existing evidence should be reused; a fresh web search is not required for every turn. Real examples inform new ideas without defining their limits. See the two [skill](skills/explore-together/SKILL.md) [bodies](skills/research-before-create/SKILL.md) for the complete guidance.

To start:

1. Read both skills and decide whether they match the collaboration you want.
2. Follow the [usage guide](docs/installation.md): give their complete directories to a skill-capable environment, or ask a file-reading assistant to read the actual instructions and relevant references. Automatic loading depends on the host. Mentioning a skill's name does not establish that it was read.
3. Try a real task you know well. Look for useful explanations, meaningful revision after correction, and evidence that changes a choice—not just a longer response.
4. Keep both helpful and unhelpful examples. When handing work to another agent, include the material already read, candidate explanations, user corrections, and unresolved questions.

## See the method in three written cases

The three pieces show the experience we hope to recover, the problems that motivated the project, and how the skills can shape a concrete response:

| Written case | What to look for | Type of material |
|---|---|---|
| [01 · The moonshot experience conversation](docs/cases/01-moonshot-conversation.md) | How a question about feasibility opened a discussion about human experience and needs | Historical summary |
| [02 · Problems before using the skills](docs/cases/02-before-skills.md) | The mismatch between recovering shared exploration and focusing on evaluating old responses | Recorded user feedback and problem description |
| [03 · A response using the skills](docs/cases/03-after-skills.md) | How to develop an explanation, engage with a counterexample, and let a correction change the next response | A new example written for this edition to demonstrate the method |

Look for how an explanation develops the question, what changes after user feedback, and how the conversation can continue. The [case index](docs/cases/README.md) describes the sources and editorial approach. The moonshot experience is a conversation example; the repository distributes Explore Together and Research Before Create. These written cases explain the motivation and method, rather than establish benchmark results.

## What to look for

- Does an explanation clarify the problem or create a meaningful new option?
- Does an analogy identify a transferable relationship and return to the actual task?
- Does a counterexample change the explanation and subsequent recommendation?
- Does research affect the decision, with reasons for adopting or rejecting an approach?
- Can the conversation reach a useful conclusion or completed deliverable?

These are observations to discuss together, not a model-generated score. Reports of no improvement, added delay, or overly rigid responses are welcome: they help refine the skills.

Read the [project rationale](docs/why-this-exists.md) for more detail, [try a task](docs/try-it.md), or use the [contribution guide](CONTRIBUTING.md) to share evidence and propose changes. The repository uses the [MIT License](LICENSE).
