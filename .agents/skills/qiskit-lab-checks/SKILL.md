---
name: qiskit-lab-checks
description: >
  Review checks for BrUn3y/qiskit_lab: public contracts, configuration keys, tests and quantum execution invariants. Each check is a rule the repository states or its maintainers chose. Use when reviewing a pull request of qiskit_lab — "qiskit_lab checks", "repository rules" — or as a configured review skill of an automated review agent.
---
<!-- code-guardian-row: | qiskit-lab-checks | BrUn3y/qiskit_lab | .py,.md,.toml,.example | Qiskit Lab Checks | -->

# Qiskit Lab checks

Checks a pull request against the rules below. Read the diff
(`git diff origin/<base>...HEAD`) and only the files a rule names. Report
only a rule that the diff breaks; the general review covers the rest.

## Rules

### Contract
- A change to a `qiskit-lab` subcommand or flag in `src/qiskit_lab/cli.py` or to `[project.scripts]` in `pyproject.toml` keeps the name, or the PR body names the break and the version in `pyproject.toml` changes. (source: `pyproject.toml`, operator 2026-12-08)
- A change to a `scripts/dam/quantum` flag or a field of its JSON stdout keeps the flag and the field, or the PR body names the break and the version changes. (source: `scripts/dam/quantum`, `AGENTS.md`, operator 2026-12-08)

### Config
- A new, renamed or removed `QISKIT_IBM_*` variable appears in `.env.example` and in the environment table in `README.md`. (source: `.env.example`, `README.md`, operator 2026-12-08)
- A variable in `.env.example` is read by code in `src/qiskit_lab/` or `scripts/dam/`; a variable that no code reads is removed. (source: `.env.example`, `src/qiskit_lab/cli.py`, operator 2026-12-08)

### Tests
- A change to `src/qiskit_lab/<module>.py` comes with `tests/test_<module>.py`, the level the tree uses today. (source: `tests/`, operator 2026-12-08)
- A new or changed unit test mocks the IBM services and needs no real credential or network. (source: `CONTRIBUTING.md`, operator 2026-12-08)

### Invariants
- A QPU job starts only from an explicit `--hardware` request; the default `execute` path stays on the simulator. (source: `.agents/skills/qiskit-lab/SKILL.md`, `src/qiskit_lab/cli.py`, operator 2026-12-08)
- A timeout or a lost submission response never resubmits; the code uses `recover-submission` and the saved run tag. (source: `src/qiskit_lab/submission.py`, operator 2026-12-08)
- Tests and simulation run offline: no real credential and no live IBM call. (source: `CONTRIBUTING.md`, operator 2026-12-08)

## Report

One bullet per broken rule: what is wrong, where (`path:line`), the fix.
No broken rule → `✅ No findings.`

## Cost bounds

The diff and the files a rule names; no walk of the tree.
