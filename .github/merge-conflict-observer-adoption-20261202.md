# Source-only merge-conflict observer adoption

## Scope and source

This caller applies to `edithatogo/blueprint-extension` on `main`, starting from
commit `19a813094766314a56b97fbbd54ddf5a842b2861` and tree `c205d0452cf2db58368b3c3eb8a30dabfde03c46`. It is part of the
repositories-with-open-PRs cohort; that classification does not assert that each
current PR is conflict-free.

This maintenance caller applies to this fork only. The Antigravity prompts, legacy Gemini commands, Qwen/MCP adaptation plan, state-file conventions, confirmation boundaries and release metadata retain their existing behavior. The required README documentation identifies the new repository maintenance tool without installing or running any agent extension.

Both central source references select
`edithatogo/repository-standards@815472862ddc38564816363f1d7d98a9a83306dd`. The reusable workflow
has Git blob `8f05c4e0f48445c1c45da0027a9f3541a2dd49f2`.
Only `contents: read` and `pull-requests: read` are granted. There are no caller
steps, local checkout or inherited secrets. The shared job checks out its fixed
central source without persisted credentials, reads current metadata and may
acquire bounded public Git objects to prepare at most two isolated proposals in
12 minutes. It cannot write repository refs, publish PRs, merge, execute models
or treat a proposal as verified consumer acceptance.

PR changes, default-branch pushes, eligible workflow wake-ups, daily checks and
manual invocation request reconciliation. The self-loop guard excludes the
three reconciliation workflow names. GitHub serial concurrency may coalesce
pending events; a separate run for every event is not promised.

## Ownership and validation

The complete current open-PR file inventories were checked: #6 (`5ff510f4187c`).
The proposed paths do not overlap those PRs. The existing workflows and their
permissions, settings, required checks and application sources are preserved.

The proposed caller passed actionlint 1.7.12 and offline/pedantic Zizmor 1.31.1.
Exact caller/shared-source checks and 16 negative controls rejected altered
source pins, write permissions, inherited secrets, local execution, unsafe
checkout, unbounded timeouts, weakened event/serialization guards and duplicate
YAML keys. The staged change passed the existing pinned Gitleaks 8.30.1 scanner
with its unchanged shared configuration. Repository ignore files and inline
allowances cannot waive this check.
This is scoped source validation, not whole-history privacy or consumer-suite
qualification. Exact file bytes, Git blobs and the proposed tree are retained
in the publication handoff.

The exact existing Extension CI essential-file check passed on the proposed source. Antigravity/Gemini/Qwen/MCP smoke tests were not run: no prompt, command, state transition or platform adapter changed. These workflow-source checks do not qualify agent behavior. Existing privacy and applicable PR checks remain required before integration.

## Integration and rollback

- [x] Prepare the scoped source change and its validation evidence.
- [ ] Recheck the latest default head and active PR paths before publication.
- [ ] Pass applicable checks and integrate through the normal repository process.
- [ ] Observe a receiving-default-branch run before reporting deployment complete.

Rollback removes this caller. No upstream fork change, local-computer installation,
runtime migration, application release or additional authority is implied.

## Applicable source context

- [AGENTS.md](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/AGENTS.md)
- [README.md](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/README.md)
- [CONTRIBUTING.md](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/CONTRIBUTING.md)
- [PLAN.md](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/PLAN.md)
- [requirements.md](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/requirements.md)
- [.github/pull_request_template.md](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/.github/pull_request_template.md)
- [.github/workflows/ci.yml](https://github.com/edithatogo/blueprint-extension/blob/19a813094766314a56b97fbbd54ddf5a842b2861/.github/workflows/ci.yml)
