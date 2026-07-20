# Human-Led, AI-Assisted Development
## A presentation brief based on the WordPress security-documentation series and Sudo repository history

**Evidence window:** Local Git history and tracked repository artifacts available through 2026-07-18.
**Primary repositories:** `ai-assisted-docs`, the four WordPress security-document repositories, and `wp-sudo`.
**Purpose:** Source material for a presentation about the strongest recurring AI-assisted development processes in this workspace.

> **Attribution note:** Model names below come from repository documentation, review artifacts, branch/PR history, commit messages, or co-author trailers. Git trailers are evidence of participation, not a complete usage or billing record. Tools listed only in generic AI-authorship disclosures are separated from models with task-specific evidence.

---

## Executive thesis

The most successful process in this repository history is not “ask one model to build something.” It is a **human-led evidence system** with five reinforcing parts:

1. **Independent AI perspectives discover risks and disagreements.**
2. **A primary working model synthesizes and implements coherent changes.**
3. **Human editorial and product judgment decides what belongs.**
4. **Tests, static analysis, scripts, CI, and live-source checks decide what is true.**
5. **Git, review artifacts, metrics, and lies logs preserve accountability.**

The security-documentation work is strongest at **independent editorial review and factual synthesis**. Sudo is strongest at **design review, test-driven implementation, adversarial code review, and layered verification**. Together they form a mature AI-assisted workflow:

> **Use models for breadth, alternatives, critique, and acceleration. Use executable evidence and human judgment for acceptance.**

---

# Suggested presentation structure

## Slide 1 — The operating principle

### Headline
**AI is a contributor, not the authority.**

### Key points

- The human maintainer remains author, general editor, product owner, and final approver.
- AI output begins as a proposal: prose, design, code, tests, or findings.
- Acceptance depends on primary sources, repository contracts, executable tests, and review.
- Security-sensitive work receives more independent scrutiny than routine maintenance.

### Speaker note

The process becomes trustworthy when responsibility does not move to the model. Models can produce and critique work, but the maintainer owns scope, risk tolerance, publication, and release decisions.

---

## Slide 2 — Two mature workflows emerged

| Workflow | Best at | Core mechanism |
|---|---|---|
| **Security-document editorial system** | Factual accuracy, cross-document consistency, voice, citations, operational guidance | Independent multi-model review followed by synthesis and human editorial decisions |
| **Sudo engineering system** | Security-sensitive WordPress code, behavior, regressions, release readiness | Design review → TDD → independent pre-commit review → CI/runtime validation |

### Shared foundation

- Repository-specific instructions in `CLAUDE.md`, `AGENTS.md`, and skills.
- Primary-source verification instead of training-data recall.
- Small, reviewable branches and conventional commits.
- Explicit records of mistakes, rejected findings, and verification status.
- Automation handles mechanical checks so models can focus on ambiguity and judgment.

---

## Slide 3 — Model and tool map

### Models with task-specific evidence

| Model or family | Where it appears | Main role in the observed process |
|---|---|---|
| **Claude Opus 4.6** | Security-doc reviews and many Sudo commits | Primary working model; research, drafting, synthesis, architecture, security judgment, implementation |
| **Claude Opus 4.7 / 4.8 / 4.8 1M** | Later Sudo and agent-skills history | Primary implementation, design review, difficult debugging, release/documentation work |
| **Claude Sonnet 4.5 / 4.6** | Sudo trailers and security-doc role architecture | Document-level audits, implementation work, structured analysis, lower-cost delegated execution |
| **Claude Haiku 4.5 / Haiku tier** | Sudo trailers and security-doc methodology | Mechanical validation: URLs, commands, ordering, focused checks |
| **Claude Fable 5** | Recent Sudo/agent-skills commit trailers | Later implementation and maintenance assistance; exact task mix varies by commit |
| **Gemini 2.5 Pro** | Security-doc editorial board and Sudo hardening assessments | Independent review, alternative threat framing, gap discovery |
| **GPT-5.3-Codex / GPT-5.3-Codex-xhigh** | Security docs and Sudo review artifacts | Independent technical review, line-verified code review, plan correction, PR findings |
| **GPT-5.4-Codex** | Later security-doc review round | Independent editorial/factual review and corrections |
| **OpenAI Codex** | Sudo branches, review fixes, and a co-author trailer | Working-tree changes, focused follow-ups, CI/readiness fixes, adversarial PR review |
| **GitHub Copilot / Copilot coding agent / Autofix** | Security-doc PRs and Sudo PR review history | Automated PR review, narrow fixes, secondary review, mechanical corrections |
| **OpenCode Zen Big Pickle Max** | Security-doc review synthesis artifact | Synthesis of independent model reviews |
| **Zen Trinity Large Preview** | Early Sudo technical report | Broad review whose unsupported claims were later checked and superseded by line-verified Codex review |

### Tools disclosed or supported, but not attributable to a specific body of work from Git history alone

- ChatGPT
- Cursor
- Claude Code
- Codex interfaces and API/agent configurations

### Main lesson from the model map

The process assigns models by **cognitive task**, not brand loyalty:

- **High-judgment work:** architecture, security, synthesis, conflict resolution.
- **Structured work:** per-document audit, implementation from a reviewed plan.
- **Mechanical work:** commands, counts, URLs, formatting, and deterministic validation.

---

## Slide 4 — The security-doc editorial board

```mermaid
flowchart LR
    A["Mechanical preflight"] --> B1["Gemini independent review"]
    A --> B2["Codex independent review"]
    A --> B3["Claude independent review"]
    B1 --> C["Synthesis and disagreement analysis"]
    B2 --> C
    B3 --> C
    C --> D["Human editorial decision"]
    D --> E["Role/skill-based implementation"]
    E --> F["Metrics, source, build, and output validation"]
    F --> G["Applied / rejected / stale closure"]
```

### Why independence matters

- Each model sees the same source set and prompt without seeing the others' answers.
- Convergence is a confidence signal, not an automatic vote.
- Divergence identifies exactly where source verification and human judgment are most valuable.
- A finding is not accepted because several models repeat it; it is accepted because it survives verification.

### Authority hierarchy

1. WordPress Developer Documentation.
2. WordPress Code Reference and live core source.
3. WP-CLI documentation and source for command behavior.
4. OWASP, CIS, NIST, MDN, and other authorities for non-WordPress-specific topics.
5. Vendor sources for vendor-specific claims, clearly separated from independent editorial guidance.

---

## Slide 5 — What the security-doc process caught

Repository retrospectives record meaningful corrections, including:

- Invalid WP-CLI usage such as attempting unsupported user-login changes.
- Incorrect post-status command framing.
- Password-length guidance that did not accurately reflect the current NIST source.
- Stale or invalid operational configuration examples.
- Incorrect checksum command names.
- Cross-document classification drift between benchmark, hardening, runbook, and style-guide material.

### More important than the individual fixes

- Models disagreed about cause, severity, and recommended action.
- The disagreement forced source checking.
- Mechanical validators were added after model-generated verification commands were themselves found to be wrong.
- `docs/current-metrics.md`, changelogs, scenario tests, and generated-output checks became part of the editorial definition of done.

### Editorial failure that improved the process

A shared documentation workflow was changed without its own proving-ground test. YAML and shell defects then broke downstream rebuilds. The response was to add self-tests and move workflow health into preflight validation. The lesson was systemic: **test the publishing system, not only the prose.**

---

## Slide 6 — Editorial review is layered, not singular

### 1. Mechanical preflight

- Metrics drift
- Glossary coverage
- Curated WP-CLI checks
- Portable links
- Workflow health
- Generated document pipeline

### 2. Independent editorial review

- Accuracy
- Omissions
- Cross-document contradictions
- Audience and purpose
- Severity and priority

### 3. Synthesis

- Compare agreements and conflicts.
- Verify claims against the source documents and authority hierarchy.
- Narrow overclaims.
- Preserve model attribution and rationale.

### 4. Human editorial review

- Approve, modify, reject, or defer each finding.
- Protect voice, ethics, context, and product intent.
- Decide when technically true advice is still inappropriate for the audience.

### 5. Publication verification

- Update source Markdown, changelog, and canonical metrics.
- Rebuild DOCX/PDF/EPUB.
- Spot-check representative changed content in generated formats.
- Close findings as `applied`, `rejected`, or `stale`.

---

## Slide 7 — Sudo starts with design, not code

For non-trivial or security-sensitive changes, Sudo requires a pre-implementation design brief before tests or production code.

### The brief answers

- What problem or threat is being addressed?
- What is the smallest proposed change?
- Which files, methods, contracts, and callers are affected?
- What must the guard block?
- What must it explicitly **not** block?

### The independent design reviewer challenges

- Public API, hook, and filter contracts.
- WP-CLI, cron, REST, multisite, uninstall, and unauthenticated contexts.
- Over-broad security guards and accidental lockouts.
- Missing callers and edge cases.
- Whether new code is necessary at all.

### Key principle

**The reviewer critiques the plan and does not write the implementation.** This separation reduces anchoring and approval bias.

---

## Slide 8 — TDD is the implementation engine

```mermaid
flowchart LR
    A["Reviewed behavior or threat"] --> B["RED: failing test"]
    B --> C["GREEN: minimum implementation"]
    C --> D["Refactor while green"]
    D --> E["Unit + integration + static gates"]
    E --> F["Independent code review"]
    F -->|Findings| B
    F -->|Approved| G["Atomic commit / PR"]
```

### Sudo's required loop

1. Write or show failing tests first.
2. Implement the minimum code that makes them pass.
3. Refactor without changing behavior.
4. Run unit tests before every commit.
5. Run static analysis before every commit.
6. Add integration, multisite, browser, or manual coverage when the risk crosses those boundaries.

### Why TDD matters specifically for AI-assisted code

- It forces the agent to read current contracts before inventing an implementation.
- It turns behavior into a machine-verifiable memory that survives model context loss.
- It catches regressions in code the active model did not load into context.
- It resists plausible-looking but non-functional generated code.
- It makes review about observable behavior, not rhetorical confidence.

The Sudo roadmap explicitly calls tests the strongest defense against **LLM context collapse**.

---

## Slide 9 — The Sudo test and verification stack

### Fast inner loop

- PHPUnit unit tests using Brain Monkey and Mockery.
- Real subject under test; WordPress functions mocked at the boundary.
- Focused failing tests for each contract or regression.

### WordPress integration layer

- Real WordPress functions and database behavior.
- Single-site and multisite lanes.
- Authentication, transients, hooks, REST, AJAX, lifecycle, and migration behavior.

### Browser and runtime layer

- Playwright E2E for admin, editor, reauthentication, 2FA, and visual/browser flows.
- WordPress Playground demos and targeted runtime verification.
- Manual environment matrix for behavior that cannot be proven in the default local stack.

### Static and policy gates

- PHPCS with WordPress, documentation, and VIP-oriented rules.
- PHPStan and Psalm.
- Metrics verification.
- Composer audit, dependency visibility, Plugin Check, CodeQL, packaging, i18n, and SBOM-related checks.

### Scale evidence, date-qualified

The canonical Sudo metrics file verified on 2026-07-06 recorded 1,026 unit tests, 208 integration test methods, 69 E2E tests, and roughly twice as many PHP test lines as production PHP lines. These counts are historical evidence of emphasis, not presentation-safe “current” numbers unless re-verified.

---

## Slide 10 — Code review: before commit, in the PR, and after disagreement

### Pre-commit reviewer agent

- Required for every commit containing AI-generated code.
- Runs validation independently.
- Checks TDD evidence, secrets, file placement, documentation, duplication, and atomic scope.
- Produces an approval flag with a short timeout.
- The implementing agent is not allowed to self-approve.

### Pull-request review

- Codex and Copilot comments are treated as findings to verify, not commands to obey.
- Review-driven fixes receive regression tests when behavior changes.
- Examples in history include nonce precedence, CI omission of an E2E spec, stale metrics, multisite assumptions, test-fixture cleanup, and misleading release claims.

### Maintainer and contributor review

- The maintainer decides scope and resolves disagreements.
- Human-authored or external-contributor PRs receive the same contract and evidence review.
- Required conversation resolution was introduced after review comments were merged without closure.

### Review principle

**Review quality is measured by corrected contracts and added evidence, not by the number of comments.**

---

## Slide 11 — A Sudo example: models improve one another

The March hardening assessments show productive disagreement:

- Gemini identified concurrency and bounded-growth concerns.
- Codex narrowed an overstated anonymous threat to an authenticated/insider path.
- Codex highlighted sensitive request data stored in transients, blocking delay calls that could consume PHP workers, and missing upload-action coverage.
- Gemini added a concrete per-user stash-cap idea.
- Claude compared both assessments against the code and roadmap, rejected low-value optimization, adjusted sequencing, and formed an implementation plan.
- The hardening work then proceeded through TDD rather than copying any model's preferred implementation directly.

### The value pattern

1. One model broadens the search space.
2. Another corrects the threat boundary.
3. A synthesizer checks the repository and product sequence.
4. Tests determine the implementation contract.
5. Human judgment decides priority and acceptable tradeoffs.

---

## Slide 12 — The “lies log” is a quality system

Both process families acknowledge that confident AI output can be wrong.

### Recorded failure types

- Invented or stale methods, hooks, flags, counts, and version claims.
- Verification commands that do not verify what they claim.
- Fabricated code snippets and statistics in a broad review report.
- Overstated threat models.
- Stale planning and release-state prose.
- Incorrect assumptions about WordPress core behavior.

### Response pattern

- Record the error rather than hiding it.
- Identify how it escaped review.
- Add a source rule, test, validator, canonical fact file, or CI gate.
- Prefer live source and executable commands over prose claims.
- Re-review old artifacts when a stronger evidence method becomes available.

### Memorable line

**A model error becomes process debt only if the system learns nothing from it.**

---

## Slide 13 — What GSD contributes

GSD provides the **planning and continuity layer** around the engineering loop. In Sudo, it organizes work into project context, requirements, roadmaps, research, phase context, executable plans, summaries, validation, verification, and milestone retrospectives.

```mermaid
flowchart TD
    A["Project and requirements"] --> B["Roadmap / milestone"]
    B --> C["Research and source evidence"]
    C --> D["Phase context and design brief"]
    D --> E["Plan with TDD tasks"]
    E --> F["Execution and atomic commits"]
    F --> G["Validation / Nyquist coverage"]
    G --> H["Goal verification"]
    H --> I["Summary and retrospective"]
```

### Best uses of GSD in this history

- Preserving decisions across long, multi-session security work.
- Breaking a large milestone into independently verifiable phases.
- Making requirements traceable to tests and verification artifacts.
- Separating research, planning, implementation, and verification roles.
- Creating explicit handoffs between Claude, Codex, or other agents.
- Supporting plan checks, verifiers, and Nyquist-style validation coverage.

### Current configuration evidence

The checked-in Sudo configuration uses a balanced model profile with plan checking, verification, Nyquist validation, parallelization, and committed planning documents; broad research is currently disabled by default and added when the phase needs it.

---

## Slide 14 — What GSD does not replace

GSD is not the source of truth for current code or release state.

- Historical planning artifacts can retain stale counts and old assumptions.
- Milestone names can resemble product release versions and create tagging confusion.
- Generic milestone tooling may misread a repository with retained historical roadmaps.
- A complete plan does not prove correct behavior.

### The corrected hierarchy

1. **Current behavior:** code and tests.
2. **Current volatile facts:** canonical metrics and release-status files.
3. **Acceptance:** CI, runtime evidence, and verification artifacts.
4. **Intent and continuity:** GSD planning documents.
5. **History:** archived plans and retrospectives.

### Relationship between GSD and TDD

- **GSD answers:** What are we trying to accomplish, in what order, with what evidence?
- **Design review answers:** Is the proposed behavior and boundary correct?
- **TDD answers:** Does the implementation satisfy the behavior without regression?
- **Independent review answers:** What did the implementer miss?
- **Human review answers:** Is this the right change to ship?

---

## Slide 15 — Model economics and delegation

The repository retrospective contains a useful correction: an expensive model was used for a mechanical cross-repository survey. The user, not the agent, caught the waste.

### Resulting rule

| Work type | Appropriate tier |
|---|---|
| Adversarial security judgment, architecture, hard debugging, synthesis | Highest-reasoning model |
| Structured document audit, implementation from a reviewed plan, codebase mapping | Mid-tier model |
| Counts, extraction, link checks, command checks, formatting, simple validation | Fast/low-cost model or script |

### Better still

If a task has a deterministic answer, prefer a script or test over any model tier.

### Anti-patterns

- Using the strongest model for search-and-summarize work.
- Asking multiple models to implement the same approved plan.
- Paying models to repeat checks already available in CI.
- Adding a new process document that duplicates an existing rule.
- Treating more agents as automatically better review.

---

## Slide 16 — The consolidated “best process”

### For security-sensitive code

1. **Frame the problem and threat boundary.**
2. **Ask whether code is necessary.** Prefer deletion, reuse, or configuration.
3. **Write a short design brief.** State what must and must not change.
4. **Run independent design review.** Use a high-judgment model for high-risk work.
5. **Turn the reviewed design into GSD requirements and a small execution plan** when the work spans sessions or phases.
6. **Use RED–GREEN–REFACTOR TDD.** Keep each behavior and commit focused.
7. **Run the full relevant gate:** tests, lint, static analysis, metrics, integration, browser/runtime, and security checks as risk requires.
8. **Run an independent pre-commit reviewer.** The implementer cannot approve itself.
9. **Open a semantic branch/PR.** Let automated and human reviewers challenge it.
10. **Convert valid review findings into regression evidence.** Do not merely edit around comments.
11. **Let CI and runtime environments prove the change.**
12. **Update canonical metrics, release state, docs, and GSD summaries.**
13. **Record any AI failure and improve the system that allowed it.**

### For technical/security documentation

1. Run mechanical preflight first.
2. Give the same source set and prompt to independent models.
3. Preserve independence until all findings are collected.
4. Synthesize convergence and disagreement against an authority hierarchy.
5. Require human approval for every substantive revision.
6. Implement with role-specific skills and document-specific constraints.
7. Verify commands, source claims, metrics, links, and cross-document alignment.
8. Rebuild and inspect published formats.
9. Close every finding as applied, rejected, or stale.
10. Use periodic multi-model audits; use a single role/skill-based model for routine maintenance.

---

## Slide 17 — What is genuinely distinctive here

### Not merely “multi-agent”

The distinctive feature is the separation of responsibilities:

- Models propose.
- Independent models disagree.
- A synthesizer reconciles.
- Humans decide.
- Tests and sources verify.
- Git and logs remember.

### Not merely “TDD”

TDD is integrated with threat modeling, design review, WordPress execution contexts, static analysis, browser/runtime testing, release evidence, and editorial accuracy.

### Not merely “documentation”

The documentation process has software-like acceptance criteria: behavioral scenarios, validators, canonical metrics, CI, build pipelines, generated-output checks, and stateful review closure.

### Not merely “GSD”

GSD is valuable because it connects research, requirements, planning, execution, validation, verification, and retrospectives—but it is deliberately subordinate to current code, canonical facts, and runtime evidence.

---

## Slide 18 — Closing message

### Headline
**The best AI development process is a system that remains trustworthy when every model is occasionally wrong.**

### Closing points

- Diversity helps discover unknowns.
- Independence makes disagreement useful.
- Human judgment protects intent and accountability.
- TDD turns intent into durable behavioral memory.
- Review separates authorship from approval.
- GSD preserves direction across time and agents.
- Primary sources, tests, and CI—not confidence—decide what ships.

---

# Condensed one-slide process map

```mermaid
flowchart LR
    A["Human goal and risk"] --> B["Independent research / review"]
    B --> C["Synthesis against sources"]
    C --> D["Human decision"]
    D --> E["GSD plan and design review"]
    E --> F["TDD implementation"]
    F --> G["Independent code review"]
    G --> H["CI and runtime evidence"]
    H --> I["Docs, metrics, release state"]
    I --> J["Retrospective / lies log"]
    J --> A
```

---

# Presentation design suggestions

## Visual language

- Use two colors for the two systems: **editorial** and **engineering**.
- Use a third neutral color for deterministic evidence: tests, sources, and CI.
- Depict the human maintainer as the decision point, not merely another node.
- Show models by role rather than vendor logos whenever possible.

## Recommended recurring labels

- **Proposal** — model-produced draft, finding, design, code, or test.
- **Decision** — human scope, priority, and acceptance judgment.
- **Evidence** — source, test, validator, CI, or runtime result.
- **Record** — Git, planning artifact, metrics file, review archive, or lies log.

## Strong pull quotes

> AI is a contributor, not the authority.

> Convergence is a signal, not a vote.

> Tests are durable memory for agents that cannot hold the whole system in context.

> Review separates authorship from approval.

> If a task has a deterministic answer, prefer a script or test over another model.

> A model error becomes process debt only if the system learns nothing from it.

---

# Evidence appendix

## Security-document process sources

- `dknauss/ai-assisted-docs/README.md`
- `dknauss/ai-assisted-docs/AGENTS.md`
- `dknauss/ai-assisted-docs/reviews/PROCESS-SUMMARY.md`
- `dknauss/ai-assisted-docs/reviews/SOP.md`
- `dknauss/ai-assisted-docs/reviews/process-retrospective-2026-03-15.md`
- `dknauss/ai-assisted-docs/reviews/methodology/single-model-multi-agent.md`
- `dknauss/ai-assisted-docs/reviews/methodology/multi-model-editorial-board.md`
- `dknauss/ai-assisted-docs/reviews/rounds/2026-03-14/`
- `dknauss/ai-assisted-docs/docs/ai-authorship.md`
- `dknauss/ai-assisted-docs/scenarios/`

## Sudo engineering-process sources

- `dknauss/wp-sudo/CLAUDE.md`
- `dknauss/wp-sudo/AGENTS.md`
- `dknauss/wp-sudo/CONTRIBUTING.md`
- `dknauss/wp-sudo/docs/ROADMAP.md`
- `dknauss/wp-sudo/docs/current-metrics.md`
- `dknauss/wp-sudo/docs/release-status.md`
- `dknauss/wp-sudo/docs/llm-lies-log.md`
- `dknauss/wp-sudo/.planning/config.json`
- `dknauss/wp-sudo/.planning/README.md`
- `dknauss/wp-sudo/.planning/RETROSPECTIVE.md`
- `dknauss/wp-sudo/.planning/codebase/TESTING.md`
- `dknauss/wp-sudo/.planning/review/03-03-2026/`
- `dknauss/wp-sudo/.planning/review/codex-comprehensive-review-2026-06-20.md`
- `dknauss/wp-sudo/.planning/review/contributors/REVIEW-Zen+Codex.md`

## Git-history observations

- The security-document repositories contain Claude Opus 4.6 co-author trailers, Codex-named review branches, Copilot coding-agent PRs, and archived Gemini/Codex/Claude review rounds.
- Sudo local history across all refs contains extensive Claude-family co-author attribution, Claude-authored commits, Codex- and Copilot-referenced review fixes, Gemini and Codex assessment artifacts, and repeated design-review/TDD language.
- Sudo history also shows the process evolving: review comments prompted regression tests, CI wiring, canonical metrics, required conversation resolution, semantic branch naming, stronger nonce handling, and explicit model-tier cost discipline.

## Important caveats for presenting the history

- Do not treat co-author-trailer counts as a full measure of model contribution.
- Do not present historical test or line counts as current without re-running their verification commands.
- Do not treat an archived review artifact as correct merely because it is preserved; several are retained specifically to show how later verification corrected them.
