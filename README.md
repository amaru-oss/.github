# Amaru

**Engineering work with AI agents, with the engineer in control.**

Amaru is a family of open-source projects exploring a more deliberate way to work with AI agents. It brings people, agents, tools, and workflows together while keeping engineers responsible for the decisions that matter.

[Website](https://amaru-oss.github.io/) · [Documentation](https://amaru-oss.github.io/docs/) · [GitHub organization](https://github.com/amaru-oss)

---

## Why Amaru?

AI-assisted engineering work can quickly become scattered across terminals, chat sessions, issue trackers, CI logs, and scripts. It becomes difficult to understand what was requested, what an agent actually changed, and who reviewed or accepted the result.

Amaru is built around a simple idea: **delegate execution, not responsibility.**

We want AI agents to be useful participants in engineering workflows—not opaque replacements for engineering judgment. The engineer should be able to define the boundaries, follow the work, inspect the evidence, and approve the outcome.

## Projects

### [Amaru](https://github.com/amaru-oss/amaru)

An engineering execution platform that coordinates humans, AI agents, tools, and workflows.

Amaru aims to provide a shared place to define and coordinate work, connect execution environments, and preserve visibility into what happened and why.

- **Language:** Go
- **Focus:** Engineering execution, orchestration, and human oversight
- **Docs:** [Amaru documentation](https://amaru-oss.github.io/docs/amaru)

### [Amaru Light](https://github.com/amaru-oss/amaru-light)

A personal daemon that turns GitHub or Jira issues into pull requests using agent CLIs.

Amaru Light explores a focused, lightweight workflow: pick up an issue, delegate implementation to an agent, and bring the result back as a pull request for review.

- **Language:** Rust
- **Focus:** Personal automation and issue-to-PR workflows
- **Docs:** [Amaru Light documentation](https://amaru-oss.github.io/docs/amaru-light)

## Our principles

- **Human ownership:** Engineers set the goals, boundaries, and acceptance criteria.
- **Visibility:** Agent activity and its outcomes should be inspectable.
- **Evidence over promises:** Make it possible to understand what changed and how the result was produced.
- **Composable workflows:** Work with existing tools and agent CLIs rather than forcing a single way of working.
- **Practical engineering:** Build tools that solve real workflow problems, incrementally and transparently.

## Explore

- 🌐 [Project website](https://amaru-oss.github.io/)
- 📚 [Documentation](https://amaru-oss.github.io/docs/)
- 🐙 [Amaru repository](https://github.com/amaru-oss/amaru)
- 🐙 [Amaru Light repository](https://github.com/amaru-oss/amaru-light)

---

*Amaru takes its name from the Andean serpent associated with crossing worlds and carrying water between them—a fitting metaphor for connecting people, agents, tools, and environments.*
