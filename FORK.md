# Fork Notes

Fork of [jeffallan/claude-skills](https://github.com/jeffallan/claude-skills), maintained at
[SirProdigle/claude-skills](https://github.com/SirProdigle/claude-skills).

This fork exists for one reason: **the process-discipline half of upstream duplicates
[claude-superpowers](https://github.com/SirProdigle/claude-superpowers), which is the pipeline used
here.** Upstream says so itself — its `CLAUDE.md` credits "behavioral patterns and process discipline
adapted from obra/superpowers", and three of its quality skills carry adapted copies of superpowers
skills in their reference files.

Keeping both installed meant two skills competing for the same trigger, with the loser's instructions
still sitting in context. This fork keeps the *domain expertise* (63 language/framework/infra skills,
which superpowers has none of) and drops the *process layer*.

## Removed

### Skills (4)

| Removed | Duplicated | Notes |
|---|---|---|
| `debugging-wizard` | `claude-superpowers:systematic-debugging` | Its `references/systematic-debugging.md` was a 367-line adaptation of the superpowers skill — same Iron Law, same four phases, same 3-failures-question-the-architecture rule. Difference: upstream gates it behind a progressive-disclosure routing row, so the discipline was opt-in. |
| `test-master` | `claude-superpowers:test-driven-development` | `references/tdd-iron-laws.md` is an adaptation of the superpowers TDD skill, but `test-master`'s own core workflow is test-*after* QA (scope → strategy → write tests → execute → report). Opposite ordering at the top level. |
| `code-reviewer` | `claude-superpowers:requesting-code-review` / `receiving-code-review` | `references/spec-compliance-review.md` and `references/receiving-feedback.md` both adapted from superpowers, which already ships a self-contained reviewer prompt template. |
| `feature-forge` | `claude-superpowers:brainstorming` | Genuinely incompatible, not just redundant: brainstorming mandates one conversational question per message; feature-forge mandates `AskUserQuestion` and forbids plain-text questions. Different output paths and formats, and brainstorming's terminal state is `writing-plans` while feature-forge ends at its own TODO checklist. |

### Commands

- `commands/project/**` — the 9 Jira/Confluence workflow commands (discovery → planning → execution
  → retrospectives). Superseded by superpowers `/brainstorm` → `/write-plan` → `/execute-plan`, and
  by the Beads-native `/complete-epic` in that repo.
- `commands/intake/**` — 3 unimplemented stubs (`status: planned`, pointing at `.md` files that were
  never written), part of the same workflow DAG.
- `commands/workflow-manifest.yaml` — the DAG tying those phases together. It also declared
  `feature-forge` as an `external_skills` prerequisite, which no longer exists here.

`commands/common-ground/` is kept. It surfaces Claude's own hidden assumptions into a tracked ground
file, which nothing in superpowers does.

## Other changes

- **22 skills**: removed the four deleted names from `metadata.related-skills`. `kotlin-specialist`
  and `rust-engineer` would have been left with an empty list, so they were repointed at
  `java-architect, spring-boot-engineer` and `cpp-pro, golang-pro` respectively —
  `related-skills` is a required field per `scripts/validate-skills.py`.
- **`scripts/validate-skills.py`**: a missing `commands/workflow-manifest.yaml` is no longer an
  error. With the workflow layer gone there is nothing for that check to validate.
- **`SKILLS_GUIDE.md`, `README.md`**: dropped entries for the removed skills and the workflow-command
  section.
- Counts regenerated with `python3 scripts/update-docs.py` (67 → 63 skills, 9 → 0 workflows).

## Kept deliberately

Worth recording, because these looked like duplicates on a first pass and are not:

- **`the-fool`** — structured critique (Socratic / dialectic / pre-mortem / red team /
  falsification). Superpowers has no equivalent; brainstorming designs, it doesn't attack.
- **`spec-miner`** — read-only codebase archaeology producing EARS-format observed requirements. This
  is the sane replacement for claude-mem's `learn-codebase` ("read EVERY SOURCE FILE IN FULL").
  Note it declares `allowed-tools: Read, Grep, Glob, Bash` — no `Write` — so its output lands in the
  conversation unless a file is requested explicitly.
- **`security-reviewer` / `secure-code-guardian` / `fullstack-guardian`** — cleanly split by scope
  (audit / implement / build-across-the-stack), and they cross-reference each other correctly.
- **`architecture-designer`** — ADRs, diagrams and distributed-system patterns, deeper than
  brainstorming's "propose 2-3 approaches" step.

## Merging upstream

```bash
git fetch upstream
git merge upstream/main
```

Expect conflicts in `version.json`, `README.md`, `SKILLS_GUIDE.md` and any doc carrying generated
counts. After resolving:

```bash
python3 scripts/update-docs.py       # regenerate counts
python3 scripts/validate-skills.py   # must report 0 errors
python3 scripts/validate-markdown.py
```

If upstream reintroduces any of the four removed skills or the `commands/project` tree, delete them
again — that is the entire point of this fork. Check new upstream skills for the same pattern: an
HTML comment reading `adapted from obra/superpowers` in a routing table is the tell.

`push` on the `upstream` remote is deliberately disabled.

## Split into packs (2026-11-30)

The marketplace no longer publishes the single `fullstack-dev-skills` plugin. It publishes seven packs, so
only the generally useful quarter is in every session's skill list and the rest is enabled per project
(by `skillpacks` in `~/projects/skill-packs`, which also detects which projects need which pack):

| Plugin | Default | Skills |
|---|---|---|
| `fullstack-core` | on everywhere | python, typescript, javascript, rust, golang, cpp, csharp, sql, postgres, database-optimizer, playwright, api-designer, architecture-designer, cli-developer, code-documenter, devops-engineer, secure-code-guardian, security-reviewer, legacy-modernizer, mcp-developer, prompt-engineer, websocket-engineer, spec-miner, the-fool, fullstack-guardian + the `common-ground` command |
| `fullstack-web` | per project | react, nextjs, vue, vue-js, angular, nestjs, graphql |
| `fullstack-backend` | per project | django, django-storages-s3, fastapi, rails, laravel, php, spring-boot, java-architect, dotnet-core |
| `fullstack-mobile` | per project | flutter, react-native, swift, kotlin |
| `fullstack-data` | per project | pandas, spark, ml-pipeline, fine-tuning, rag-architect |
| `fullstack-infra` | per project | kubernetes, terraform, cloud-architect, microservices, chaos, sre, monitoring |
| `fullstack-platforms` | per project | wordpress, shopify, salesforce, atlassian-mcp, embedded-systems, game-developer |

How: `packs/<plugin>/skills/<skill>` are **symlinks** into the untouched upstream `skills/` tree (and
`packs/fullstack-core/commands/common-ground` into `commands/`). The marketplace is added from this local
directory, so plugins load in place and the links resolve; upstream merges keep landing in `skills/` with no
conflicts there. The root `.claude-plugin/plugin.json` is left as upstream has it but is no longer listed in
`marketplace.json`.

After an upstream merge: `marketplace.json` will conflict (keep ours). A new upstream skill needs a symlink in
the right pack (`ln -s ../../../skills/<name> packs/<pack>/skills/<name>`); `ls skills` against
`ls packs/*/skills` shows anything unassigned. Then `claude plugin validate .` and `skillpacks catalog`.
