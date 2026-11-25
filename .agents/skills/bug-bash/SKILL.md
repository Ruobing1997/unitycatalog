---
name: bug-bash
description: Execute or resume a named bug-bash charter in an authorized test environment and report evidence-backed results from a real browser.
---

# Bug Bash

## Select the charter

- For UC-001, read [the Catalog lifecycle charter](references/uc-001.md). Load it only when UC-001 is selected.
- For another charter, use the instructions supplied for that charter. If the charter or target is unclear, resolve it before taking actions that change state.

## Run or resume

1. **Fresh run.** Record the run ID, revision, target, isolation boundary, browser and selected scenarios. Check tool access and prove readiness with a functional read before changing state.
2. **Resume.** Read the prior run record and evidence. Recheck the revision, target and current state of recorded fixtures. Keep supported prior results and continue from the first incomplete selected scenario. Resolve uncertain previous writes with independent reads before retrying them.
3. **Execute.** Use the available real browser and the charter's normal UI path. Wait for observable state. Track resources created by the run, including their names and backend IDs when available. For each assertion, capture the relevant UI observation, request or absence of a request, and independent backend read when applicable. A success toast alone cannot establish persisted state.
4. **Clean up.** Perform destructive cleanup only with explicit authorization and verified run ownership. Check the target and resource identity immediately before deletion, then verify absence independently. Record any leftover fixture and why it remains.

## Report

- Give every selected scenario a status. **PASS** means evidence supports every required outcome. **FAIL** means an observed result contradicts a requirement. **BLOCKED** means a missing prerequisite, permission or required observation prevents a verdict.
- Record expected and actual behavior, fixture identity, evidence links, and cleanup status. Distinguish prior evidence from actions performed in the current invocation. Redact credentials, tokens and unrelated data.
- Keep exploratory UX observations separate from deterministic failures. Record steps and reproducibility. Use the charter's acceptance criteria as written and flag ambiguities for review.
- Do not automatically modify product code, rewrite acceptance criteria, or publish GitHub issues or pull requests.
