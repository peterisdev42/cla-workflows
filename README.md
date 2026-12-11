# CLA Workflows

Shared, minimal GitHub Actions integration for SCAD AI IDE and WeMatrix. MIT applies to this wrapper, not to project agreements or upstream Actions.

## Architecture

Each project keeps one caller in main, immutable legal documents on its cla branch, and signatures in private peterisdev42/cla-records on its own branch. This reusable workflow pins the unmodified StepSecurity Contributor Assistant v2.6.1. It does not check out or execute PR code. A thin adapter validates caller/event/configuration/commit coverage and publishes the assistant outcome on the verified PR head; it is not an independent signature engine.

## Configuration in each calling repository

- CLA_ENABLED (repository variable): set to true only when the maintainer has expressly opened signing and confirmed all applicable legal/privacy preconditions and storage checks. False or unset blocks signing; this is the global emergency stop. No per-PR approval label is required.
- CLA_DOCUMENT_SHA (repository variable): exact approved legal commit: SCAD AI IDE 281c4d24d464d97f30767efcc3cceaea0ab36f85; WeMatrix b90fc8cc042e7d41c70b1358cb1b9ec9fe545274. The workflow pins these independently from its own revision.
- CLA_STORAGE_TOKEN (repository secret): separately managed credential restricted to private cla-records with contents write and metadata read. Repository credentials are not branch-scoped. Never put secrets here or in logs.
- Use examples/caller.yml with an immutable workflow commit SHA. Project name, storage branch, numeric repository ID and approved legal SHA are centrally pinned; new projects or legal versions require a reviewed workflow revision.

Opening an eligible PR automatically posts version-specific CLA, privacy and contribution guidance and invokes the assistant. Existing signatures are checked automatically; unsigned contributors receive the declaration prompt. No per-PR maintainer approval or label is needed for the routine technical flow. The adapter blocks premature or edited declarations detected in the comment history and untrusted assistant markers. These checks are not a guarantee of legal consent, and the upstream assistant can scan existing comments. The assistant's public replies and acceptance comments are not private. Where separate prior consent, identity disclosure or authorization is legally required, ensure it has been completed before signing; if this cannot be assured, leave signing disabled and arrange the private process in the agreement. Never treat the opening switch, notice or passing status as proof of separate consent.

## Merge enforcement

Require the commit status CLA / authorization, NOT the workflow job check (irrelevant events can skip the action and report success). The adapter directly reports the status on the PR head; actions: read intentionally prevents the upstream automatic rerun from mutating old runs. Use the exact declaration or recheck comment to refresh. The assistant can fail while initializing the record file; let it create that file, then recheck. Runs are serialized per caller repository to reduce write races; GitHub concurrency may replace pending runs, so recheck if necessary.

The adapter refuses large PRs, unlinked/bot/co-authored commits and cases where the opener is not a linked commit author. No explicit allowlist is used. Upstream only reads the first 100 commits and a limited page of comments, and cannot prove complete rights coverage. Successful status is not final legal authorization. Maintainer must verify actual rights holders, co-authors, provenance, consent, original comments, storage evidence and the latest head before merging. Keep ordinary review and CI requirements. Other workflows with statuses: write can potentially spoof status; audit their trust boundaries and restrict permissions/bypasses. Branch protection and token isolation are not implemented by this workflow.

## Activation checklist

1. Review legal and privacy documents and explicitly announce approved version and opening date; do not collect real signatures before applicable preconditions.
2. Validate private storage access and backups, repository variable/secret configuration and automatic notice process.
3. Test in isolation, then with a genuine voluntary external fork PR: disabled, unsigned, signed, storage write, recheck, changed head, unrelated comments, non-main target, errors and unauthorized caller. Never create fake production signatures.
4. Verify observed CLA / authorization status is attached to the current PR head. Enable required status in main ruleset only after passing tests. Restrict bypasses and protect workflow/legal refs. Do not treat a skipped job as signed.
5. Keep manual rights review mandatory. If a check is unavailable or ambiguous, do not merge.

## Maintenance

Pin each caller to a reviewed full commit SHA, and update both callers deliberately. Never change the legal SHA just to upgrade automation. No extra server or npm dependencies. Deployment and static validation are not evidence of production activation.

Upstream: https://github.com/step-security/contributor-assistant-github-action/tree/b9bd60bf1b766fa48dae03427059187137236239
