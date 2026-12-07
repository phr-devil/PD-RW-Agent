# PD-RW-Agent

> **Post-RC convergence — capability focus.** `main` includes the frozen RC
> history and later evaluation records; the `v1.0.0-rc.1` tag remains the RC
> snapshot. This is not a new release or a validated improvement.
> PD-RW-Agent enhances a general-purpose research host (WorkBuddy/Codex).
> [PD-RW-Orchestrator](https://github.com/phr-devil/PD-RW-Orchestrator) owns
> external specialist-project selection and integration; PD-RW-Experience
> owns derivative lesson distillation. See [responsibility and evaluation plan](docs/CAPABILITY_FOCUS.md).

> **What this is.** A research-workflow component that WorkBuddy loads — a Skill
> (rules and procedure), a CLI (`pdrw-agent`, `science`) and an optional stdio MCP
> server. It is **not** an LLM and does not compete with WorkBuddy: WorkBuddy
> executes, PD-RW supplies the research rules, the project's own records supply
> the evidence, and ChatGPT supplies strategy and review. Nothing here authorizes
> a download, a reserved-data read, a manuscript, a figure or a submission; only
> the host can, and it does not delegate that.
>
> **Current release — 1.0.0-rc.1 (package `1.0.0rc1`; feature-frozen).**
> Six explicit layers (PD-RW rules · research project · Skill · Python science
> checks · service/CLI/MCP · runtime receipts), one **downgrade-only**
> projection from an evidence-linked Run to the next action, and one read-only
> **candidate review** for the question chosen at H3. No event field
> authenticates itself: `case_gate_check` reports what was claimed next to what
> it actually checked, `candidate-review` reports which declared relation is
> unstated or self-contradictory, and `decision` reports when a probe's
> reference is not a legal baseline, when its unit contradicts a declared
> independent group check, when no candidate probe separates any hypothesis,
> whether the probe you are about to run has already answered this premise, and
> whether the Run it cites actually ran this experiment — three separate
> questions (the Run ran / something on disk places it here / the premise is
> settled), each answered from the record or its frozen plan, never from two
> labels the caller wrote.
> Theory and simulation paths are representable (`ANALYTIC_DERIVATION`,
> `INSTANCE`/`REPLICATE`), so a form check cannot eliminate a legal direction.
> The handoff plan is three tiers — `NOW` / `NEEDS_NEW_AUTHORIZATION` /
> `FUTURE_CONDITIONAL` — because "this step spends a grant nobody has given yet"
> had no place to be written in a flat list.
> No scientific rule, H-node or permission gate changed, and MCP stays 11/21/24.
> **This is a release candidate, not a release:** what was verified by a real
> WorkBuddy session, what only by tests, and what is still `NOT_MEASURED` are
> listed separately in [RC 1.0](docs/RC_V1.0.md) — read that table before
> trusting any claim here.
> [Architecture](docs/ARCHITECTURE.md) · [Runtime](docs/RUNTIME_AND_MCP.md) ·
> [Preservation map](docs/DECISION_COVERAGE.md) ·
> [Feedback contract](docs/EXPERIMENT_FEEDBACK_LINK.md).
> Real research gain, Token and wall-clock savings remain `NOT_MEASURED`.

> **Evaluation handoff:** CAL-1 and CAL-2 have four recorded calibration runs,
> but execution was not blind and their keys need correction. Formal T1–T3
> were not run. The comparison is **NOT_READY** for a scientific-gain claim;
> see [EVAL-START](audit/EVAL-START-v1.0.0-rc.1-2026-11-20.md) and the
> [updated plan](audit/agent_comparison/PLAN.md).

## Release notes (newest first; the release above is the current one)

> **v1.0.0-rc.1 feature freeze, three integration repairs:** no new axis, no new
> tool. (1) `MAX_RUN_RECORD_BYTES` was 128 KiB while project 44's
> `RUN-002/metrics.json` is 411 202 bytes, so the binder refused a Run that
> really ran and filed it as an unverified closure — the cap is now 4 MiB and
> the record binds. (2) `SEALED`/`HOLDOUT`/`CONFIRMATION` were refused but `VAL`
> was not: `VAL/README.md` was read and parsed as a Run candidate. A reserved
> root is now reserved at the root segment, so `data/val/` inside DEV still
> reads. (3) `README.md` and `RUNTIME_AND_MCP.md` still called 0.9.14 "0.9.13"
> and described `premise_assumed_ids` as live; the header is now pinned to
> `__version__` by a test. Acceptance was three independent sessions on projects
> 19/48/44 (73 min, 0 paid, 0 downloads, 0 training); what they verified, what
> only tests did, and what is `NOT_MEASURED` are separated in
> [RC 1.0](docs/RC_V1.0.md).

> **v0.9.14 a Run that ran is not yet evidence about *your* experiment:** 0.9.13 split `status_verified`
> into `execution_verified` and `premise_verified`, and then answered the case in between with
> `HISTORICAL_EVIDENCE_PREMISE_ASSUMED` — recorded evidence, not a settled premise. That was still
> too generous. A **valid, bound, status-consistent** Run that nothing on disk ties to the probe
> retired the probe from the frontier and entered `historical_evidence_ids` on the strength of a
> label the caller wrote twice. Reproduced on real bytes: a k-scale grid citing `DEV/runs/RUN-005`,
> whose frozen v5 plan fixes one target scale and states no premise, came back as recorded evidence
> with no finding, though the grid was never run. Now `attribution_basis` says what ties the Run to
> the experiment — `RUN_RECORD`, `FROZEN_PLAN`, `CALLER_PREMISE_PLAN` (the Run executed the plan you
> named, checked against the record's `protocol_id`/`protocol_sha256`), or `NONE`. `NONE` reads
> `CLOSURE_ATTRIBUTION_UNCHECKED`: **not** evidence, **not** a next action, **not** a rerun — the next
> step is `CHECK_WHICH_PLAN_THE_RUN_EXECUTED`. Naming the plan reads
> `HISTORICAL_EVIDENCE_PREMISE_ATTRIBUTED`: citable, `premise_verified: false`, still not a closure.
> Three levels — the Run ran / something on disk places it here / the premise is settled — and none
> of them is a scientific conclusion. The Skill's handoff is now three tiers
> (`NOW` / `NEEDS_NEW_AUTHORIZATION` / `FUTURE_CONDITIONAL`) because 04 produced the same defect
> twice with one flat list: a reserved-VAL grid as *step 1* with the permission note at step 3, and a
> holdout evaluation as *step 3* of a shortest path. No history was edited, no protocol re-hashed, no
> new approver, ledger or checker axis; MCP stays 11/21/24.

> **v0.9.13 the contract is the interface:** four independent sessions in 03D each wrote a decision
> packet and every one was rejected — not on science, on shape. The rejections could not be
> repaired from: only the first defect was reported, and the message named the wrong thing
> ("Unexpected precheck names" for a `prechecks` **list**), so the obvious fix made it worse.
> `packet-check` now returns every violation at once with a field path, the value found and what
> the field accepts, plus the fields the decision path will silently ignore and the ones it reads
> but does not enforce (a prose `evaluation_unit` quietly disables the repeated-unit check).
> `normalize` moves only shapes that are a bijection of the input — a `prechecks` list keyed by its
> own ids, `predictions` written as pairs — and refuses a prose `scope` or a hoisted execution
> field, because choosing what those mean is the author's call. `template` prints a packet that
> already passes, with all six check names, so the closed vocabulary is visible before it is
> violated. Measured on the four real packets: 1/24/4/22 violations named individually instead of
> one opaque message; a session given the template went from "never adjudicated" to a valid packet
> in two rounds and three minutes, while a session asked to repair the four after the fact
> **declined all four** rather than invent a prediction direction, a `scope` key or a check name.
> Separately, `status_verified` now means the *closure* is verified and can no longer be true
> while `premise_verified` is false; `execution_verified` is the other half, and a closure whose
> premise is only the caller's label becomes `HISTORICAL_EVIDENCE_PREMISE_ASSUMED` — still not a
> next action, no longer presented as settled (0.9.14 renamed it: that label was still too
> generous, see above). No new approver, ledger, validator or checker axis;
> MCP stays 11/21/24.

> **v0.9.12 a premise label is not a bound premise:** `prior_execution.premise_id`
> and `proposed_premise.premise_id` are both caller text, so their equality was
> treated as proof that a cited Run tested this premise. It is not: with
> `--project-root` the resolver now also reads what the record claims about
> itself (`run_id` against the directory, structure rather than a bare metrics
> file) and which frozen plan it executed (the record's `protocol_id` /
> `protocol_ref`, resolved inside the project, hash compared when declared;
> `premise_ref` from the packet names the plan that encodes the premise under
> study). A Run that executed another plan no longer closes this probe: it
> returns to `NOT_YET_RUN` with `CLOSURE_PREMISE_CONTRADICTED` and the
> instruction to confirm which experiment was answered. `premise_binding_basis`
> says who answered the premise question (`RUN_RECORD`, `FROZEN_PLAN`,
> `PREMISE_PLAN`, `CALLER_DECLARATION`), `premise_verified` stays false when only
> the caller named it, and an unreadable plan keeps the closure unverified. No
> new approver, ledger, second validator or tool: MCP stays 11/21/24.

> **v0.9.11 a cited Run is checked, not trusted:** `status_verified` used to be
> `bool(run_ref)`, so a missing Run, another project's Run and a Run whose own
> record said INVALID all read as verified closure evidence, and a closure with
> no `premise_id` still counted as history. With `--project-root`, the existing
> `feedback_link` resolver binds the reference to a Run record inside that
> project and reports five axes separately — reference present, file bound,
> status consistent, same premise, therefore trustworthy. `STATUS_CONFLICT` and
> `CLOSURE_PREMISE_UNBOUND` are new, and neither closes a premise nor removes a
> live candidate. A `REFERENCE_NOT_LEGAL` false positive found on a real replay
> ("oracle upper bound and deployable arm") is fixed by stripping a named
> diagnostic arm before matching.

> **v0.9.10 a closed or ungranted probe is not a next action:** a cheap probe that
> had already answered the same premise still won the frontier, and an INVALID
> one still got recommended. `decision` now reads one optional per-probe field,
> `prior_execution`, and reports `applicability`/`next_action` per probe plus
> `historical_evidence_ids`, `repair_required_ids`,
> `revisit_on_new_information_ids`, `awaiting_new_information_ids`,
> `needs_authorization_ids` and `no_executable_next_probe`. A closure claimed
> without a Run reference is flagged `EXECUTION_DECLARED_NOT_VERIFIED` instead of
> being accepted or silently rerun. Verified on three frozen historical decision
> points (MCS-HEMO-26, RCT-CONTACT-26, PoPu-48): 0.9.6 and 0.9.9 both recommended
> a probe the record had already closed; 0.9.10 names none and keeps the closed
> one as evidence. One real DEV loop (PoPu RUN-005) was then executed end to end.

> **v0.9.9 a cheap probe is not automatically the decisive one:** the 0.9.8
> frontier could still name a LOW-cost probe that separated nothing, and an
> oracle-referenced probe could **dominate** the one legal probe (same pairs,
> lower cost) — so the only candidate left was the illegal comparison. Dominance
> is now computed only between probes that separate at least one declared pair
> *and* carry no `REFERENCE_NOT_LEGAL`. The others stay visible with their
> permitted use (`exploratory_probe_ids`, `diagnostic_upper_bound_ids`,
> `needs_unit_verification_ids`), plus `no_legal_decisive_probe`. Nothing is
> deleted, nothing stops automatically, and a window/frame metric only asks for
> an independent-unit count. A real two-case session is recorded in
> `audit/science03/`: same-reason reference and pseudo-label circularity stay
> model judgments, not checker output.

> **v0.9.8 holdout and experiment-design checks:** two capabilities were tested
> on cases that were *not* used to build them (CASE-12/13/17 and
> INT-SUCCESS-03/04, EXT-N06): the candidate review hit 3/3 documented defects
> with 0 false positives on the 3 successful directions, while both
> non-experimental directions were rejected **before** the fix because the card
> could not express a proof or a simulation replicate. `assess_proposal` now
> reports `REFERENCE_NOT_LEGAL`, `PROBE_UNIT_NOT_INDEPENDENT` and
> `no_decisive_probe`; previously a probe whose reference was a test-label oracle
> sat on the "cheap" frontier, windows counted as independent units while
> `group_independence` stayed PASS, and a packet where nothing separated anything
> still named a probe to run. No score, no ranking, no new approval.

> **v0.9.7 candidate review (science capability, not new process):** at H3 the
> only checks were card *shape* and author-choice binding, and the H6 warning
> heuristic fired on the literal string `UNKNOWN` — so a confident card claiming
> "no prior work, F1 improves, 29 279 frames" passed with zero warnings, while an
> honest card was the one that got flagged. `science.cli candidate-review`
> cross-checks eight declared relations (named nearest gap, knowledge gain vs
> replication, truth independence, evaluation unit, discriminating prediction,
> confirmation independence, confounders, prediction-time inputs) and returns
> the rule, a library precedent and the cheapest check per finding. It provides
> no score, no GO/STOP, reads no literature or Run, and exits 3. On six frozen
> cards reconstructed from CASE-10/11/14/21 and INT-SUCCESS-01/05 it surfaces
> 4/4 documented defects that v0.9.6 did not flag, and leaves both historically
> successful directions clean. **Model behaviour and research value are
> `NOT_MEASURED`.**
>
> **v0.9.6 bounded-input cache key (freeze candidate):** the gate fingerprint
> hashed only the first 900 characters of `run_feedback` and the first 500 of a
> derived evidence declaration. Two *legal* declarations that differed later
> therefore shared one key, and the second call was answered from the first
> call's advisory — a declared `ENGINEERING_FAILURE` came back as
> `VALID_SCIENTIFIC_NEGATIVE`. The digest now covers the complete bounded input
> (the event validator already caps each field at 1200 characters and the event
> at 20 fields); clipping survives only in the returned, human-auditable basis.
> A T1 declaration of a valid negative that contradicts its own declared Run
> state is still echoed as `category`, but reported as
> `category_effective = UNKNOWN`. `CASE_GATES_VERSION` 1.2 → 1.3. No tool,
> rule, permission, H-node or `next_actions` shape changed: MCP stays 11/21/24.
> Scripted stdio calls confirm both fixes; **a real model session was not
> available in this round**, so model adherence, Token cost and research gain
> remain `NOT_MEASURED`.

> **v0.9.0–v0.9.3 (summary):** evidence-linked probe feedback, a judged-Run
> next action, separate pre-decision/post-Run case timing, a strict `as_of`
> historical view for replay, and the `pdrw-probe-feedback-link-v1` contract.
> Details are in the tagged commits and `docs/EXPERIMENT_FEEDBACK_LINK.md`;
> the individual notes are not duplicated here.

> **v0.8.1 lean scientific autonomy:** The WorkBuddy Skill now explicitly preserves five root boundaries while restoring first-Pilot tolerance, meaningful narrow findings, fair traditional-method improvements, positive and negative lesson reuse, selective rule loading, no automatic project STOP and evidence-first paper closure. No new hard gates or permissions. Real research gains remain **NOT_MEASURED**. [Skill](skills/pd-rw-research/SKILL.md) · [Research guidance](skills/pd-rw-research/references/research-leverage.md).

> **v0.8.0 publication-first three-choice startup (historical behavior):** New PD-RW v1.4 projects require independent author H3 question, H4 evidence, and H6 contribution/Task selections; H5 is derived and bound to H6. Research focus and contribution method may adapt to stronger evidence-backed paper opportunities within an approved pivot envelope. Optional read-only H3/H4 card checks and v3 H6 upstream binding are provided, without true user authentication, real DEV/GPU execution, SEALED rights or manuscript permission. Existing v1.3/v1/v2 selections remain readable; **real WorkBuddy improvement NOT_MEASURED**. [Card contract](skills/pd-rw-research/references/plan-selection.md).

> **v0.7.9 research outcome alignment:** For the user's explicit goal, optimize **time to credible high-tier, high-citation-potential scientific results** (Q1 preferred; credible Q2+ minimum as defined by PD-RW). The WorkBuddy Skill now compares scientific importance, named nearest-neighbor delta, reusable knowledge and the shortest legitimate evidence path at H6 / meaningful pivots. Optional `science.cli decision` adds conservative declared probe-cost Pareto hints. This is **advisory**: no citation/acceptance forecast, no extra H6 gate, no new research executor or permissions, and **real WorkBuddy research gains remain NOT_MEASURED**. [Scope](skills/pd-rw-research/references/research-leverage.md).

> **v0.7.8 H6 decision closure preview (historical, superseded for new v1.4 projects):** New projects reuse user startup scope, AI researches H3-H5, and the Skill requires one specific H6 author choice. A hash-bound **read-only** Python checker rejects stale or malformed *declared* choices but cannot authenticate a user or enforce WorkBuddy actions. No new MCP tools. [Audit and limits](docs/V077_H6_PLAN_CHOICE.md).

> **v0.7.6 targeted science/runtime patch:** Compact resume keeps specific blocker reasons and source-reported read-only recovery routes. Optional hash-bound DEV/VAL Run matrix coverage is checked within existing `audit_scientific_experiment`; it never certifies metric validity or a preregistered plan. No new MCP tools or execution permissions. **Real 42/43/44 WorkBuddy comparisons remain NOT_MEASURED.** [Scope and limitations](docs/V076_TARGETED_AUDIT.md).

> **v0.7.5 WorkBuddy convergence (candidate):** compact, evidence-bounded resume hints coexist with the v0.7.4 full schema; the Skill prefers one resume call rather than repeating context reads. MCP profiles now expose `minimal` (11), `research` (17, default) or `diagnostic` (20) tools, without changing scientific authorization. Case-index search identifies review candidates but does not promote similarity to a scientifically validated lesson. Existing v0.7.4 host experiments remain intact and diagnostic-only. **Actual WorkBuddy A/B/C is still NOT_MEASURED.** [Design and acceptance](docs/V075_CONVERGENCE.md).

> **v0.7.4 first-pass runtime integration:** fixed CPU host records now
> mirror into the existing versioned operation-attempt ledger; duplicate
> logical IDs between host jobs and operational receipts are rejected.
> Resume summaries surface unresolved host attempts, output tampering and
> attempt-record conflicts, independently of scientific status. Existing
> standalone synthetic selftests and prior host records remain readable.
> No real DEV/GPU execution or original Run registration is enabled.
> [Read the runtime integration scope](docs/V074_RUNTIME_INTEGRATION.md).

> **v0.7.3 fixed-host reliability:** Windows process-exit observation,
> explicit INTERRUPTED checkpoints and an operator-only synthetic ACL
> fixture probe. This is diagnostic code, **not** a trusted production
> DEV/GPU executor. See [v0.7.3 scope and backlog](docs/V073_HOST_RELIABILITY.md).

> **v0.7.2 supervised CPU pilot:** separate operator-launched host CLI,
> Windows suspended child + Job Object kill-on-close (Linux session +
> parent-death safeguard), persistent fixed CPU diagnostic, live
> cancellation/timeout, plan-idempotent checkpoints and hash-verified
> read-only MCP status. Operator runner-catalog source SHA checks and
> OS-identity probes are diagnostic only. **No real DEV/GPU execution or
> authenticated WorkBuddy permission is enabled.**
> [Host contract](docs/V072_HOST_PILOT.md).

> v0.7.1: Legacy/machine state diagnostics, advisory independent SHA manifests,
> protected lexical paths, private DB migrations, bounded immutable DEV
> proposal contracts, fail-closed host admission and read-only PID/start-token
> observation. Real DEV/GPU execution is still disabled.
> See docs/V071_HOST_READINESS.md for limitations and acceptance criteria.

> **v0.7.0 host execution foundation (synthetic CPU only):** strict execution
> plans, source-bound preflight, private SQLite job checkpoints, idempotent
> fixed-code synthetic subprocess and fail-closed recovery. MCP/CLI expose
> **only read-only planning/status**, never arbitrary command execution.
> Scientific DEV/GPU execution still requires a separately secured host.
> See [v0.7 contract](docs/V070_HOST_EXECUTION.md).

> **v0.6.3 source-lineage and evidenced-lessons increment:** bounded,
> non-executing Python AST feature/split-fit risk detection and optional
> linked content-hash overlap checks; original Run + science-audit + baseline
> grounded negative metric lesson matching (never an automatic STOP).
> See [docs/V063_LINEAGE_LESSONS.md](docs/V063_LINEAGE_LESSONS.md).

> **v0.6.2 scientific-evaluation checks:** bounded, hash-bound DEV/VAL
> train/evaluation sample and group overlap; real metric recomputation;
> declared-input scope and matched baseline evaluation. The new tool is
> `audit_scientific_experiment` via Python CLI/MCP. It detects specific
> falsifiable faults without attesting truth, trained-code lineage, author
> approval or official confirmation. [Contract](docs/V062_SCIENCE_VALIDITY.md).

> **v0.6.1 research integrity increment:** read-only reconstruction of machine
> STATE/EVENTS metadata, original-PD-RW-contract Run evidence checks, and
> declared negative-lesson scope comparisons, exposed via CLI/MCP. None
> authenticates approvals, validates scientific truth, or permits execution.
> See [v0.6.1 contract](docs/V061_HISTORY_RUN_LESSONS.md).

> **v0.6.0 Python state/evidence increment:** The shared CLI/MCP service
> now provides bounded, read-only `audit_project_state` diagnostics:
> registered source availability, SHA-256 manifest coverage, historical
> snapshot excerpts and local declared rule-version mismatch. This does not
> verify scientific truth or original user authorization.
> See [v0.6 contract](docs/V06_STATE_EVIDENCE.md).

**Research agent integration for WorkBuddy, powered by the existing PD-RW workflow.**

> **v0.5.3 routing adjustment:** For an explicitly registered and permitted project, an MCP-enabled WorkBuddy Skill now requests an actual bounded MCP project-context call before broad file reads; the server uses the same Python service as the CLI. This is an instruction-level routing change, **not** a guaranteed host enforcement mechanism. See [WorkBuddy MCP-first acceptance](docs/RUNTIME_AND_MCP.md#historical-v053-workbuddy-mcp-first-routing-acceptance-replay-only).

> Status: **v0.5 controlled-continuation foundation** — original 5 read-only MCP tools plus 6 scoped resume/receipt/preview/handoff tools. Only private operational receipts may be written; real PD-RW Run registration is disabled in the Agent adapter (including caller-supplied callback) pending independently secured host authorization. Actual WorkBuddy end-to-end performance remains NOT_MEASURED.

> **v0.5.4 local increment:** read-only, advisory reuse of `CASE_LIBRARY` (`review_case_transfer`, `extract_case_candidates`, and an additive `case_library` field on `search_research_memory`). No writes to CASE_LIBRARY / STATE / Run / SEALED and no GO/STOP. Setup, restart steps and the ON/OFF ablation are in [RUNTIME_AND_MCP.md](docs/RUNTIME_AND_MCP.md#v054-local-increment-case_library-advisory-reuse) and `evals/case_learning_ablation.py`.

> **v0.5.5 local increment:** `case_gate_check` adds 3 advisory mandatory checkpoints (G1 H2–H3, G2 H6–H7, G3 H8–H10) and 2 conditional triggers (T1 anomalies/negatives, T2 material decision changes), with fingerprint-based cache reuse, real-retrieval + applicability verification and UNKNOWN marking. It reuses the existing retriever; no second database, no GO/STOP, and **no WorkBuddy host state-transition hard gate** (`enforcement_level.hard_gate=false`). See [RUNTIME_AND_MCP.md](docs/RUNTIME_AND_MCP.md#v055-local-increment-five-case-application-gates) and `evals/case_gate_eval.py`.

## v0.5.2 evidence-binding and negative lesson preview (optional local Python only)

Local `src/pdrw_agent/science/` helpers review **declared** competing hypotheses, classify failure types, compare exact premise/scope identities, bind cited IDs to hash-checked frozen sources, and validate/blind A/B/C replay packets. Byte matches do not prove science or historical authenticity.
**No additional MCP tools, permissions, research data writes or automatic scientific judgments.** Refer to [docs/V06_EVAL_PREVIEW.md](docs/V06_EVAL_PREVIEW.md).

```powershell
python -m pdrw_agent.science.cli decision --packet evals/examples/synthetic_decision.json
python -m pdrw_agent.science.cli lessons --packet evals/examples/synthetic_lessons.json
python -m pdrw_agent.science.cli decision --packet evals/examples/synthetic_decision.json --evidence-root evals/examples --evidence-manifest evals/examples/synthetic_case.json
python -m pdrw_agent.science.cli replay-check --root evals/examples --manifest evals/examples/synthetic_case.json
```

These examples are synthetic. Actual WorkBuddy performance, Token savings, and publishing impact remain `NOT_MEASURED`.

## Purpose

PD-RW-Agent makes an existing research project easier for an AI agent to **find, resume, route, and hand off**. It does **not** redefine scientific rules. [Problem-Data-Research-Workflow](https://github.com/phr-devil/Problem-Data-Research-Workflow) remains the sole authority for scientific workflow, review/authorization, DEV/SEALED boundaries, writing gates, and evidential standards.

## v0.5 continuation and controlled registration

See [docs/V05_EXECUTION.md](docs/V05_EXECUTION.md) for a minimal AI-oriented contract, operator setup, safe write boundary, receipt lifecycle and crash recovery.

Add `PDRW_RUNTIME_DIR` as a **private path outside the project and Git repositories** to allow non-scientific execution receipts. This is not an authorization token. It does not execute training.

## v0.4 Python Runtime + MCP

The **primary** installation and WorkBuddy MCP configuration are documented in [docs/RUNTIME_AND_MCP.md](docs/RUNTIME_AND_MCP.md). The shared service is `src/pdrw_agent/service.py`, called by the Python CLI and MCP server. No API subscription is required for these local tools.

```powershell
py -3.11 -m venv .venv
.\\.venv\\Scripts\\python.exe -m pip install -e ".[mcp]"
```

Use a private `project-map.local.json` and set `PDRW_AGENT_CONFIG` and `PDRW_WORKFLOW_ROOT`; never commit local data.

## Original v0.2 helpers (compatibility)

1. Clone this repository and PD-RW into separate local folders.
2. Copy `config/project-map.example.json` to **`project-map.local.json`** and replace the illustrative project paths with *verified* local paths. The local file is git-ignored.
3. Run the read-only helper:

```powershell
python skills/pd-rw-research/scripts/bridge.py doctor --workflow-root "D:/path/to/Problem-Data-Research-Workflow"
python skills/pd-rw-research/scripts/bridge.py resume --project-id "example-project" --project-map "./project-map.local.json" --workflow-root "D:/path/to/Problem-Data-Research-Workflow"
python skills/pd-rw-research/scripts/context.py route --workflow-root "D:/path/to/Problem-Data-Research-Workflow"
```

4. In WorkBuddy, install/import `skills/pd-rw-research/` as a Skill (or package it with `python tools/package_skill.py`). See [WorkBuddy Skill documentation](https://open.workbuddy.cn/docs/skill).
5. Try: **“按 PD-RW 恢复 example-project，并指出下一项已授权的工作。”** Verify the output against the original project evidence and authorization.

## Repository map

| Location | Responsibility |
| --- | --- |
| [skills/pd-rw-research/SKILL.md](skills/pd-rw-research/SKILL.md) | **Only Skill entry**: trigger, boot, recovery, rule routing, execution boundaries, handoff |
| [skills/pd-rw-research/references/](skills/pd-rw-research/references/) | Read only when needed: integration, execution, troubleshooting |
| [skills/pd-rw-research/scripts/bridge.py](skills/pd-rw-research/scripts/bridge.py) | Read-only `doctor` and `resume` JSON commands |
| [skills/pd-rw-research/scripts/context.py](skills/pd-rw-research/scripts/context.py) | Legacy live rule routing and advisory/delivery checker wrappers |
| [src/pdrw_agent/](src/pdrw_agent/) | Shared Python runtime: explicit registered projects, rules, evidence, memory, dedup |
| [src/pdrw_agent/integrations/mcp_server.py](src/pdrw_agent/integrations/mcp_server.py) | 24 defined MCP tools, exposed by `minimal`/`research`/`diagnostic` profiles (11/21/24); two private-receipt metadata writes, no scientific record writer |
| [docs/RUNTIME_AND_MCP.md](docs/RUNTIME_AND_MCP.md) | Windows setup, CLI usage and WorkBuddy stdio configuration |
| [docs/ROADMAP.md](docs/ROADMAP.md) | Delivery stages, acceptance criteria and explicit non-goals |
| [docs/V05_EXECUTION.md](docs/V05_EXECUTION.md) | v0.5 operator/AI contract, receipt recovery and trusted write limitations |
| [config/project-map.example.json](config/project-map.example.json) | Example only; actual project paths kept locally |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Boundaries, extension points, limitations |
| [tests/](tests/) and [evals/](evals/) | Deterministic checks and scenarios for real Agent evaluations |
| [docs/DECISION_COVERAGE.md](docs/DECISION_COVERAGE.md) | Prior effective design decisions, mapped to their single existing owner |
| [docs/WORKBUDDY_ACCEPTANCE.md](docs/WORKBUDDY_ACCEPTANCE.md) | On-device acceptance protocol (not yet measured) |

## Design invariants

- **Single source of truth:** scientific policy lives in PD-RW; scientific evidence lives in actual project artifacts.
- **Progressive disclosure:** read `SKILL.md`, then the relevant project's snapshot and PD-RW `AGENTS.md`; fetch other material only for the current task.
- **No phantom memory/authorization:** a summary, status file, static validator, or Skill text cannot prove real user permission or scientific validity.
- **No hidden side effects:** the shipped bridge only reads paths, local files, and Git HEAD; it never downloads data, trains, edits research files, or accesses SEALED.
- **Small changes:** update one owner, one caller, and focused tests. No new approvals, research phases, duplicate records, or multi-agent orchestration just for architecture.

## Tests

```powershell
python -m unittest discover -s tests -v
python tools/package_skill.py
```

Packaging creates `dist/pd-rw-research.zip` for import; **do not commit project data, user conversations, credentials, or authorization logs**.

## Current limits

Git HEAD is a local version marker, **not** proof the checkout matches remote. Project mapping is an operator-supplied locator, **not** scientific identity verification. The helper does not authenticate original author permissions or enforce tool access. **`context.py action-review` may report structural ALLOW on public read-only requests, but never grants protected effects.** WorkBuddy behavior and token savings require real client-side tests; they have **not yet been measured**.

For extension guidance, see [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).


### Runtime status and caveats

The new `src/` runtime is canonical for **new MCP/CLI tools**; `skills/.../scripts/` remain backwards-compatible standalone read-only adapters and are not another scientific authority. Real WorkBuddy Skill selection, stdio connection, safe OS-level SEALED isolation, and any memory or token benefit remain **NOT_MEASURED** until tested on the user's own client. Local Git commit != remote freshness. A duplicate-run candidate != a reproducible/identical scientific experiment. 
