# PAIRED Engineering

**A portable, tool-agnostic method for AI-assisted software engineering, with decision gates.**

AI speeds up the thinking; the engineer still decides, validates, tests and owns the result. PAIRED keeps work out of
the "paste the requirement, get code" trap by moving through five stages, each one opened only by an explicit
approval from the engineer:

| Stage | Central question |
|---|---|
| **P**: Problem | What are we really solving? |
| **A**: Analysis | Which option, and why? Lean lens: value, waste, minimum robust solution |
| **I**: Implementation | Smallest change that proves the behavior, tests first |
| **R**: Review | What breaks? Findings by severity: Blocker / High / Medium / Low / Optional |
| **E/D**: Explain & Document | What does the next person (or the interviewer) need to know? |

Two modes: **Fast** (interviews, spikes, small fixes) and **Production** (real features, with concurrency,
observability, migration and rollback checks).

## What is in here

- [`PAIRED_ENGINEERING.md`](PAIRED_ENGINEERING.md): the canonical method, including the critique of the first draft,
  the refined workflow with gates, Fast vs Production mode, and a one-page cheat sheet. Start here.
- [`prompts/`](prompts): the five reusable prompts, one per stage, sharing a single preamble instead of repeating it.
- [`adapters/CLAUDE.md`](adapters/CLAUDE.md): how Claude (Claude Code) should apply the method. Add `adapters/AGENTS.md`
  the same way for Codex or other agents: mirror the pattern, never fork the method.
- [`PAIRED_Engineering_Explicacao.pdf`](PAIRED_Engineering_Explicacao.pdf): a four-page explanation in Portuguese.

## Used in practice

I use PAIRED every day with Claude Code and Codex. It is how I built a
[factory operations platform](https://github.com/Vinicius-E/factory-operations-platform) (MES / WMS, thousands of
automated tests) and Hive, my local multi-agent system, which was built in its Production mode.

## License

All rights reserved; see [LICENSE](LICENSE). Feel free to read and reference it; ask before reusing it.

---

Vinicius Silva, Senior Full Stack Engineer ·
[viniciussilva.pages.dev](https://viniciussilva.pages.dev) ·
[LinkedIn](https://www.linkedin.com/in/vinicius-esilva)
