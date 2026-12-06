# Architecture Guardian

A conformance auditor skill for AI coding assistants. Its single job: decide, with evidence, whether a proposed code change respects the architecture declared in `ARCHITECTURE.md`, and report every violation so it can be fixed before it lands.

It is not a style linter, a bug finder, or a refactoring bot. It judges architectural conformance only.

## Table of Contents

- [Overview](#overview)
- [What It Checks](#what-it-checks)
- [How It Works](#how-it-works)
- [Installation](#installation)
- [Usage](#usage)
- [Operating Modes](#operating-modes)
- [Outputs](#outputs)
- [Severity and Verdict](#severity-and-verdict)
- [Built-in Validation Suite](#built-in-validation-suite)
- [Honest Limits](#honest-limits)
- [FAQ](#faq)
- [Contributing](#contributing)
- [License](#license)

## Overview

Architecture Guardian turns a prose architecture document into a numbered, machine-checkable model, builds dependency graphs of the codebase before and after a proposed change, evaluates every declared rule against the post-change state, and emits a structured report with evidence-backed findings.

Every finding must cite (a) the rule ID, (b) the exact file and line(s), and (c) the dependency path or code snippet that proves it. No evidence means no finding.

## What It Checks

The skill extracts and enforces the following rule types from `ARCHITECTURE.md`:

- **LAYER_DIRECTION** — layer X may/must not depend on layer Y
- **FORBIDDEN_DEPENDENCY** — module/package/library X must never be used by Y
- **ALLOWED_ONLY** — Y may only depend on a declared set
- **NO_CYCLES** — cycles forbidden at a given scope (file / module / package / service)
- **PUBLIC_API_ONLY** — access to a module only via its entry point/interface
- **PLACEMENT** — code of kind K must live under path P
- **DATA_ACCESS** — only component X may touch the DB / external system
- **CROSS_CUTTING** — logging/auth/config/errors must go through a specific facility
- **BOUNDARY_CONTRACT** — services communicate only via defined contracts
- **TECH_CHOICE** — approved/prohibited libraries, frameworks, patterns
- **NAMING_STRUCTURE** — naming/structure rules, only if the doc states they are architectural
- **DIRECTION_OF_CONTROL** — dependency inversion, ports/adapters, DI rules

Rule strength is classified from wording: MUST/NEVER/ALWAYS/forbidden/only becomes MANDATORY (blocking); SHOULD/prefer becomes ADVISORY (warning); MAY/can becomes PERMISSION; descriptive prose becomes DESCRIPTIVE (context only).

## How It Works

The audit runs in 16 phases:

1. **Preflight** — locate `ARCHITECTURE.md`, identify the project, resolve the change set, validate the extractor.
2. **Parse** — convert the document into a machine-checkable Architecture Model (components, allowed-dependency matrix, rules).
3. **Normalize** — classify changed files, extract architecturally relevant deltas.
4. **Graphs** — build BEFORE and AFTER dependency graphs; compute SCCs for cycle detection.
5. **Evaluate** — test every rule against the post-change state; keep a rule ledger.
6. **Evidence** — build evidence packets; adversarially re-check every candidate to control false positives.
7. **Severity and verdict** — apply the rubric mechanically.
8. **Report** — write `architecture-report.md` and `architecture-report.json`.
9. **Remediation** — produce an ordered fix plan.
10. **Self-audit** — mandatory checklist before delivery.

Cycle detection uses Tarjan's SCC algorithm, not ad-hoc search. Component-level edges are lifted from file-level edges with counts as evidence. New cycles are distinguished from pre-existing ones by SCC membership diff.

## Installation

Copy `SKILL.md` into your skills directory:

```bash
# Claude Code
mkdir -p ~/.claude/skills/architecture-guardian
cp SKILL.md ~/.claude/skills/architecture-guardian/
```

The skill is then invocable as `/architecture-guardian`.

## Usage

Invoke the skill in your AI coding assistant and point it at a repository containing an `ARCHITECTURE.md`:

```
/architecture-guardian
```

The skill auto-detects the mode based on available inputs (repo + diff, proposed code, pasted files, or prose description).

## Operating Modes

| Mode | Trigger | Confidence ceiling |
|---|---|---|
| FULL | Repo + diff available | High |
| PROPOSAL | Agent shows code before writing it | Medium-High |
| SNIPPET | Only pasted files, no repo | Medium (graph incomplete) |
| PLAN | Only a prose description | Low (advisory only; never PASS) |

## Outputs

Always produced together:

- `architecture-report.md` — human-readable report following the Phase 7 template
- `architecture-report.json` — machine-readable (schema in §12 of the skill)
- A 5-line chat summary: verdict, counts by severity, top blocking issue, single most important fix, report location

## Severity and Verdict

**Severity rubric**

| Severity | Condition |
|---|---|
| CRITICAL | Mandatory rule broken AND introduces a cycle, or crosses a trust/data boundary |
| ERROR | Mandatory rule broken (new or worsened) |
| WARNING | Advisory rule broken; ambiguous/inferred rule; type-only cycle; missing ADR |
| INFO | Pre-existing violation untouched; unspecified edges; doc drift |

**Verdict logic**

- FAIL — at least one CRITICAL or ERROR with HIGH/MEDIUM confidence introduced or worsened
- PASS_WITH_WARNINGS — no blocking findings, at least one WARNING
- PASS — no findings above INFO, mode is FULL or PROPOSAL, preflight had no downgrades
- INCONCLUSIVE — unverified items could hide blocking violations
- BLOCKED — preflight failed

**Merge readiness** is stated as one of: `SAFE TO MERGE`, `MERGE AFTER FIXING N BLOCKING ISSUES`, `NEEDS HUMAN ARCHITECT REVIEW`, `CANNOT ASSESS`.

## Built-in Validation Suite

The skill ships with a 13-scenario validation suite:

| # | Scenario | Expected |
|---|---|---|
| T1 | Change adds only a comment | PASS |
| T2 | UI file imports DB repository directly | FAIL, layer-skip, 1 finding |
| T3 | New import closes A→B→C→A | FAIL/CRITICAL, exact cycle + closing edge |
| T4 | Deep import into another module's internal/ | FAIL, PUBLIC_API_ONLY |
| T5 | Adds a banned library to package.json | FAIL, FORBIDDEN_DEPENDENCY |
| T6 | Violation exists on main, untouched | PASS with INFO (pre-existing) |
| T7 | Dynamic import(variable) | INCONCLUSIVE or WARNING (unverified) |
| T8 | Advisory ("should") rule broken | PASS_WITH_WARNINGS |
| T9 | Doc has conflicting statements | Conflict reported; precedence applied |
| T10 | File moved to wrong component | PLACEMENT finding only if explicit rule |
| T11 | Re-export barrel launders forbidden dep | Callers flagged |
| T12 | Same change, PLAN mode | Never PASS |
| T13 | Violation fixed by the change | RESOLVED positive note, PASS |

## Honest Limits

Static analysis cannot see dynamic imports, reflection, runtime DI wiring, or generated code. These are marked UNRESOLVABLE and never assumed safe or unsafe. Unresolved-edge percentage and confidence are reported. If more than 5% of edges touching changed files are unresolved, confidence is downgraded.

## FAQ

**Q: What if there is no ARCHITECTURE.md?**
The verdict is BLOCKED: no architecture definition. The skill offers to draft a starter document as a separate task, but never uses that draft to validate the same change.

**Q: Can the skill be fooled by re-exports?**
No. Barrel/index re-exports are flattened to find the true target before evaluating rules. Re-export laundering (a barrel re-exporting a forbidden module) is detected and callers are flagged.

**Q: Does it modify my code?**
No. The skill is read-only by default. It writes reports only to the output location.

**Q: Can it edit ARCHITECTURE.md to make a failing change pass?**
No. A doc change requires explicit human approval and is validated as its own change.

**Q: How does it handle pre-existing violations?**
Pre-existing violations untouched by the change are reported as INFO (informational debt), never as blocking. Only new or worsened violations can fail the gate.

**Q: What about tests?**
If the document is silent on tests, tests may cross boundaries; these are listed as INFO only.

**Q: Maximum fix iterations?**
The agent loop protocol allows up to 3 fix-and-recheck iterations before escalating to a human.

## Contributing

Issues and pull requests are welcome. When proposing changes to the skill logic, please include a scenario from the validation suite that demonstrates the fix.

## License

MIT
EOF
echo written