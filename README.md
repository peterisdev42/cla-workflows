# CLA Workflows

Shared GitHub Actions integration for SCAD AI IDE and WeMatrix. MIT applies to this wrapper, not to project agreements or upstream Actions.

## Architecture

Each project keeps one caller in `main`, immutable versioned legal/document bundles on its `cla` branch, and signatures in private `peterisdev42/cla-records` on its own project branch. This reusable workflow pins the unmodified StepSecurity Contributor Assistant v2.6.1. It does not check out or execute PR code. A thin adapter validates caller, event, configuration and commit coverage, then publishes the assistant outcome on the verified PR head; it is not an independent signature engine.

## Configuration in each calling repository

- `CLA_ENABLED` (repository variable): set to `true` only when the maintainer has expressly opened signing and confirmed all applicable legal/privacy preconditions. False or unset blocks signature processing; this is the global emergency stop. No per-PR approval label is required.
- `CLA_DOCUMENT_SHA` (repository variable): exact approved document-bundle commit: SCAD AI IDE `281c4d24d464d97f30767efcc3cceaea0ab36f85`; WeMatrix `b90fc8cc042e7d41c70b1358cb1b9ec9fe545274`. The CLA text remains v1.0; contributor instructions are maintained separately on the isolated cla branch. The workflow pins these independently from its own revision.
- `CLA_STORAGE_TOKEN` (repository secret): separately managed credential for private `cla-records` with contents write and metadata read. Repository credentials are not branch-scoped. Never put secrets here or in logs.
- Use `examples/caller.yml` with an immutable workflow commit SHA. Project name, storage branch, numeric repository ID and approved document SHA are centrally pinned; new projects or legal versions require a reviewed workflow revision.

## Privacy notice and comment lifecycle

For each eligible PR, the adapter publishes a pending `CLA / authorization` commit status before processing, then posts the current version's CLA, privacy and contribution notice before reading the PR commit list or comment history. A version-scoped label named `cla-notice-<12-character-document-SHA>` is only an idempotency marker, not an approval or authorization label. It is applied before posting the notice so a retry can recover if comment creation fails. No per-PR maintainer approval label is required.

The callers subscribe to `issue_comment` created, edited and deleted events. If a current-version acceptance declaration is edited or deleted, the adapter adds `cla-manual-review` and fails the required status. A maintainer must investigate the original comment and private record; do not remove that marker until the evidence has been resolved. Unrelated issue comments do not trigger CLA processing.

The assistant's public replies and acceptance comments are not private. Where separate prior consent, identity disclosure or authorization is legally required, ensure it has been completed before signing; if this cannot be assured, leave signing disabled and arrange the private process in the agreement. Never treat the opening switch, notice or passing status as proof of separate consent.

## Merge enforcement and administrator bypass

Require the commit status `CLA / authorization`, not the workflow job check (irrelevant events can skip the action and report success). The adapter directly reports the status on the PR head. The job has `actions: read` so the upstream action can inspect workflow runs; it deliberately does not have `actions: write`, so the upstream optional rerun request cannot mutate an earlier run. The wrapper publishes its own status against the current verified head. Use the exact declaration or `recheck` comment to refresh. The assistant can fail while initializing the record file; let it create that file, then recheck. Runs are serialized per caller repository to reduce write races; GitHub concurrency may replace pending runs, so recheck if necessary.

**Administrator bypass is intentionally allowed by both project Rulesets and must be retained.** The configured administrator bypass is a repository governance control, not a CLA signature: bypassing a required check does not create a record in `cla-records`, prove contributor acceptance, or establish that the contributor owns the rights. Do not add other bypass actors unless separately authorized. If an administrator uses the bypass, the repository operation should be documented in the relevant PR or issue and any required rights authorization must be verified separately.

The adapter refuses large PRs, unlinked/bot/co-authored commits and cases where the opener is not a linked commit author. No explicit allowlist is used. Upstream reads at most the first 100 commits and a limited page of comments, and cannot prove complete rights coverage. A successful status is not final legal authorization. The maintainer must verify actual rights holders, co-authors, provenance, consent, original comments, storage evidence and the latest head before merging. Keep ordinary review and CI requirements.

An audit of the current SCAD AI IDE and WeMatrix workflows found that the CLA caller is the only project workflow requesting `statuses: write`; repeat this audit whenever workflows or permissions change. Any other workflow with `statuses: write` can potentially spoof the required commit status. Branch protection, the intentionally enabled administrator bypass actor and token isolation are repository settings, not implemented by this workflow.

## Activation checklist

1. Review legal and privacy documents and explicitly announce the approved document SHA and opening date; do not collect real signatures before applicable preconditions.
2. Validate private storage access and backups, repository variable/secret configuration and automatic notice process.
3. Test in isolation, then with a genuine voluntary external fork PR: disabled, unsigned, signed, storage write, recheck, changed head, edited/deleted acceptance comment, unrelated comments, non-main target, errors and unauthorized caller. Never create fake production signatures.
4. Verify the observed `CLA / authorization` status is attached to the current PR head. The main Rulesets already require this status; do not treat a skipped check as signed. Retain the configured administrator bypass.
5. Keep manual rights review mandatory. If a check is unavailable or ambiguous, do not merge unless the administrator deliberately uses the configured bypass and separately verifies the required authorization.

## Maintenance

Pin each caller to a reviewed full commit SHA, and update both callers deliberately. Never change the legal text or document SHA merely to upgrade automation. No extra server or npm dependencies. Deployment and static validation are not evidence of production activation.

Upstream: https://github.com/step-security/contributor-assistant-github-action/tree/b9bd60bf1b766fa48dae03427059187137236239
