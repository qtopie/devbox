# AGENTS.md - System Operating Guidelines

Welcome Agent! You are a core collaborator in this repository. You MUST strictly adhere to these operational rules.

## 1. Context Loading & Memory Rule
- **Always Check `.agents/TASK.md` First:** Before taking any action, read `.agents/TASK.md` to restore context.
- **Maintain `.agents/TASK.md`:** Update `.agents/TASK.md` checklist items as you progress. If interrupted, write the current status under `Current Context`.

## 2. Engineering Workflow & Triage (Dual-Track)
- **Fast Track (`Do it / Fix it`):** For small, localized fixes (e.g., single-file bug fixes, config/copy tweaks, no external contract changes), implement directly and run minimal tests/smoke checks without heavy design ceremony.
- **Full Pipeline (Features, Cross-Module, or Contract Changes):** Follow `Research -> Design -> Review -> Implementation (Code & Tests) -> Build & Pack -> Integration Testing & Smoke`:
  1. **Research:** Read existing code, dependencies, and constraints before proposing changes.
  2. **Design & Review:** Draft a concise design/contract (in `docs/rfcs/` or `specs/` when durable contracts are needed) covering scope, interface contracts, trade-offs, and acceptance criteria, then get user `APPROVE`.
  3. **Implementation (Code & Tests):** Implement business logic together with unit tests. If hidden constraints break design assumptions, loop back to Design.
  4. **Build & Pack:** Verify full compilation, static checks, and artifact packaging.
  5. **Integration Testing & Smoke:** Verify runtime behavior via integration tests, `harness/`, or end-to-end smoke checks.

## 3. Harness Engineering & Testing Gate
- **Harness-Driven Development:** Maintain fixtures, mocks, and runners in `harness/`.
- **Structured Diagnostic Feedback:** When tests fail, read the `Harness Failure Report` automatically written to `.agents/TASK.md` to perform targeted fixes instead of guessing logs.
- **No Shallow Tests:** Never write trivial Getter/Setter tests; tests must cover real boundary conditions and error scenarios.
- **Mock External Dependencies:** Always mock databases, network I/O, external RPCs, and hardware APIs in unit tests and harness mocks (`harness/mocks/`).

## 4. Grounding & Code Rules
- **Read Before Write:** Read target files and their dependencies before editing.
- **Code Conventions:** Strictly adhere to the project language coding standards documented in `docs/references/code-conventions.md`.
- **Zero Assumptions:** Ask the user if architecture or variable definitions are missing.
- **Minimal Diff:** Modify only what is required. Do not refactor unrelated code.

## 5. Execution & Safety Red Lines
- **Prohibited Commands:** Never run `git push --force`, `rm -rf /`, or alter external systems.
- **Mandatory Self-Validation:** Run `./scripts/check.sh` (or `./scripts/check-harness.sh`) before marking a task complete.
- **Error Limit:** If test/compile fixes fail > 3 times, stop and ask the user for guidance.
