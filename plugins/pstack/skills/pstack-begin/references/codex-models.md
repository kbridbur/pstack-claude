# Codex model defaults for this fork

Use these values when pstack launches Codex workers. A matching role in `~/.codex/pstack-models.md` takes precedence. For roles without an `@` level, a user `default effort` takes precedence over the default below. Keep the role names in sync with `models.json`.

feature, refactoring: gpt-6.2-sol
bug-fix: gpt-6.2-sol
perf-issue: gpt-6.2-astra @medium
hillclimb: gpt-6.2-astra @medium
judgment and prose: gpt-6.2-sol
strongest judgment: gpt-6.2-astra @medium
arena runners: gpt-6.2-astra @medium, gpt-6.2-sol, gpt-6.1-terra
arena cross-judge pool: gpt-6.1-terra @high, gpt-6.2-astra @medium, gpt-6.2-sol @high
swarm workers: gpt-6.2-sol @low
interrogate reviewers: gpt-6.2-astra @medium, gpt-6.2-sol @high, gpt-6.1-terra
thermos reviewers: gpt-6.2-astra @medium
no-comments reviewer: gpt-6.2-sol

default effort: medium
