# AI Dev Skills

Agent skills for a **diagnose first, change second** workflow.

This repository contains reusable instructions for AI coding agents. They are written as Markdown so you can copy them into Cursor, Claude Code, Codex, or any other tool that loads skill files.

They do **not** replace tests, human review, or CI/CD. They are designed to reduce risk and make investigation and refactoring more controlled.

## Problem

Unconstrained agents often mix diagnosis with edits: they rewrite code while still guessing at the bug, change public APIs without warning, or skip tests. That makes review harder and regressions more likely.

These skills split the work:

1. **BugHunter** investigates and reports. It does not patch production code.
2. **CodeCrafter** implements small, behavior-preserving changes and then verifies.

You can use each skill on its own. Together they form a two-step loop.

## Skills

### BugHunter

Read-only diagnostic agent for identifying bugs, performance issues, security concerns, edge cases and potential root causes.

See [skills/bug-hunter/SKILL.md](skills/bug-hunter/SKILL.md).

BugHunter treats diagnosis as a read-only phase.

It should:

- Read the scoped code and related tests
- Identify defects, performance issues, edge cases, and security concerns
- Trace likely root cause and affected dependents
- Distinguish **confirmed** issues from **suspicions**
- Cite files and evidence
- Suggest a fix without applying it

Each finding is reported as: problem, evidence, impact, likely cause, risk, recommendation.

### CodeCrafter

Controlled refactoring and implementation agent focused on preserving existing behavior, contracts and public APIs.

See [skills/code-crafter/SKILL.md](skills/code-crafter/SKILL.md).

CodeCrafter implements improvements after the context is clear.

It should:

- Map dependencies and existing tests
- Estimate impact before editing
- Make small, controlled diffs
- Improve readability and reduce duplication
- Preserve behavior, public signatures, and API responses when possible

If a breaking change is required, it must explain incompatibility and impact and **ask for authorization** before implementing it.

After changes it should run relevant tests, look for regressions, review the diff, and state remaining risk.

## Install

Copy the skill folders into the location your agent tool expects. File layout differs by product; the content of `SKILL.md` is the portable part.

### Generic copy

```text
skills/bug-hunter/SKILL.md
skills/code-crafter/SKILL.md
```

Place those directories where your agent loads skills (project-level or user-level). Keep the folder names if your tool indexes by directory name.

### Cursor

Project:

```text
.cursor/skills/bug-hunter/SKILL.md
.cursor/skills/code-crafter/SKILL.md
```

User-level skills typically live under your user `.cursor/skills/` directory. See current Cursor docs for the exact path on your OS.

### Other agents

For Claude Code, Codex, or similar tools, copy the same `SKILL.md` files into that product’s skills or instructions directory. You may need to adjust YAML front matter (`name`, `description`) to match the tool’s schema. Do not change the behavioral rules unless you are adapting the skill on purpose.

## How to use

1. Point the agent at a file, module, failing test, or symptom.
2. Ask **BugHunter** to investigate. Review the report. Discard weak suspicions.
3. Ask **CodeCrafter** to implement a **small** subset of confirmed fixes (a handful of items per pass).
4. Review the diff and CI yourself before merging.

You can also invoke CodeCrafter for a named refactor (“extract duplicated validation”, “split this module”) without a BugHunter report, as long as you want behavior preserved.

## Example prompts

**Diagnosis**

```text
Use BugHunter. Investigate why checkout fails when the cart is empty.
Do not change any code. Report confirmed issues vs suspicions.
```

```text
Use BugHunter on src/auth. Look for authorization gaps and missing error paths.
Include evidence and risk for each finding.
```

**Implementation**

```text
Use CodeCrafter. Apply only the High and Critical items from the BugHunter report.
Preserve public APIs. Run the existing tests for this package.
```

```text
Use CodeCrafter. Remove the duplicated date-parsing logic in these two modules.
Do not change function signatures. If a breaking change is needed, stop and ask.
```

**Two-step loop**

```text
1) BugHunter: diagnose the memory growth in the worker process.
2) Wait for my approval.
3) CodeCrafter: implement the approved fixes only.
```

## Limitations

- Skills are instructions, not a compiler or a security auditor. They can miss bugs and can flag false positives.
- Quality depends on repository access, test coverage, and the model behind the agent.
- BugHunter cannot prove production behavior without runtime evidence (logs, traces, failing tests).
- CodeCrafter cannot guarantee zero regressions. Preserving contracts is a process, not a proof.
- Tool-specific features (automatic skill routing, sandboxes, MCP) are outside this repo.
- Language-specific linters and scanners are mentioned only as optional diagnostics; install and run what your project already uses.

## Contributing

Contributions should keep the skills **project-agnostic**:

- No client names, private URLs, tokens, or machine-specific paths
- No hard dependency on one language or framework unless a rule truly requires it
- No contradiction between “do not edit” (BugHunter) and “edit carefully” (CodeCrafter)
- Prefer objective checks over slogans

Suggested process:

1. Open an issue describing the gap
2. Change the smallest possible section of `SKILL.md` or this README
3. Note any behavior change for agent users in the PR

Please do not add secrets, dump proprietary code, or vendor a single company’s internal playbook.

## License

[MIT](LICENSE). You may use, modify, and redistribute these skills, including in your own projects (open or proprietary), provided you keep the copyright and permission notice.
