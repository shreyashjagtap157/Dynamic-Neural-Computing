# DNC (Dynamic Neural Computation) Documentation Audit — 2026-11-30

Scope: documentation-only audit performed through a connector-based repository scan on 2026-11-30. No test suite, lint, or CLI command was executed by this audit. Observations come from the repository's own documentation, commit history, and CI records referenced by documentation, as observed on this date.

## Purpose

DNC defines a formal execution model for dynamic neural computing: structured execution graphs (DAGs) of module instances with formal semantics, runtime planning/scheduling/execution with guarantees on invariant preservation, checkpoint/restore, and rollback. Key properties: DAG-only graphs (INV-2), module precondition enforcement (INV-3), single-ownership per module type (INV-4), copy-on-write working memory with append-only history, O(|V|^2) worst-case planner bound (INV-PLANNER-10), bounded behavioral drift after continual-learning updates (INV-CL-10). Core has no mandatory third-party runtime dependency.

## Maturity recorded by README (as of 22 October 2026)

- Governed research/reference platform; conformant research platform, not state-of-the-art performance or production readiness.
- Repository-status document records a Phase 16 readiness decision of NO-GO because external canary outcomes and independent human approvals are missing.
- Latest inspected quality-gates run 30709169315: Windows Python 3.12 and Ubuntu Python 3.12/3.13 passed; Ubuntu Python 3.11 failed one exact comparison in tests/test_phase3_observability.py (expected 0.8, received 0.8000000000000004). The README instructs not marking the cross-platform gate green until all required jobs pass. No GitHub release found in the audit.
- Full tensor-native execution, distributed training, and high-performance serving remain qualification work; a portable neural contract and optional PyTorch adapter provide the first backend foundation.

## Specification layers (from README)

- Layer 0 governance (16 principles PR-1 to PR-16), Layer 1 vocabulary, Layer 2 constitution (11 runtime invariants INV-1 to INV-11), Layer 3 semantics, Layer 4 mechanisms (planner pipeline, scheduler, cost semantics), Layer 5 observability (provenance, failure taxonomy, evaluation suite), Layer 6 evolution (continual learning, bounded drift), Layer 7 distributed (inter-process handoffs, at-least-once delivery). Draft-to-Baseline freeze via tools/freeze_spec.py; reference validation via tools/fix_refs.py --verify and --rfc2119.

## Implementation phases (historical scope from README; consult CI for current results)

- Phase 1: core execution engine, module registry, scheduler, invariant enforcement (30 tests). Phase 2: planner pipeline, replanning, control loop, cost semantics (9). Phase 3: provenance, failure taxonomy, evaluation suite, continual learning (12). Phase 4: RegressionMonitor, BiasEvaluationFramework / PR-15 fairness metrics (10). Phase 5B: DecisionPolicy, ExecutionProvider, ExecutionTrace, ReplayEngine (20). Phase 5C: Ollama, vLLM, OpenAI, Anthropic, Gemini providers (17). Phase 5D: ComputationMonitor with DCI, CCG, Budget Elasticity, Graph Entropy (17). Phase 7: DistributedCoordinator, IdempotentReceiver, partition handling, single-hop (22).
- CLI: dnc graph validate/inspect/project; python -m dnc; governed graphs require --context execution-context.json; --structural-only validates without claiming execution admission. M1 SDK: Python facade, content-addressed registries, fingerprint-pinned plugin boundary.

## Observed activity (commit history)

- 2026-10-22 docs: remove duplicate README title heading; docs: clarify project title and verified status; docs: add verified repository status and limitations
- 2026-08-01 Complete the M1 runtime robustness gate; Add governed SDK plugin and registry foundations; Harden atomic rollback and replay grade admission
- Latest push observed 2026-10-22.

## Documentation inventory (from README's own index; connector code search not yet indexed for this repo)

- docs/README.md (documentation index), docs/project/REPOSITORY-STATUS.md (current status), docs/project/M1-SDK-USAGE.md, docs/roadmap/M1-ROBUSTNESS-REPORT.md, docs/roadmap/ENTERPRISE-PLATFORM-ROADMAP.md, docs/research/USER-QUESTIONS-AND-ASSESSMENTS.md, specs/ (Layers 0-7).

## Observations and recommended documentation actions

1. The Ubuntu 3.11 float-comparison failure is documented as the blocker for a green cross-platform gate; fixing the numerical contract (or pinning the comparison tolerance as a documented contract change) and re-running the matrix is the fastest path to updating the status docs.
2. README's phase table explicitly says historical counts describe intended scope, not current results; consider moving it below the current-status warning or annotating each phase with its verified result to prevent misreading.
3. Phase 16 NO-GO depends on external canary outcomes and independent human approvals; REPOSITORY-STATUS.md should keep listing exactly which approvals are missing so the path to GO is auditable.
4. Docs correctly avoid claiming SOTA or production readiness; keep the "What this does not claim" framing when the PyTorch adapter work progresses.
5. Source-date check: status documentation is current as of 2026-10-22 (latest activity); no newer contradicting claims were observed.
