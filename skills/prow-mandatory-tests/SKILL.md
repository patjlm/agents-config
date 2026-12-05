---
name: prow-mandatory-tests
description: Determine which OpenShift Prow tests are mandatory (merge-blocking) for a repo/branch/PR, and debug merge-blocking situations — stuck pipeline placeholders, label gates, tide "have not succeeded" messages, jira/invalid-bug. Use for "is this test required", "why won't tide merge", "what's blocking this PR", "mandatory tests" / "merge-blocking" analysis. For searching job failure logs across jobs, use the prow-job-search skill instead.
---

Tide (the OpenShift merge bot) blocks on **every non-success status context on the PR head SHA whose prow job is non-optional**. It does not filter by which GitHub app created the status, and GitHub only keeps the latest status per context. Sources: kubernetes-sigs/prow `pkg/tide/tide.go` (`unsuccessfulContexts`) and `pkg/tide/status.go`.

## Context policy (`pkg/config/tide.go` `GetTideContextPolicy`)

| Job config | Blocks? |
|---|---|
| `optional: true` | never |
| non-optional, `always_run: true` | always — these are exactly GitHub branch protection's required checks |
| non-optional, `always_run: false` / `run_if_changed` / `pipeline_run_if_changed` | **required-if-present**: mandatory the moment any status exists for the context (typically a placeholder created at PR open); no status = ignored |
| `skip-unknown-contexts` | defaults to false, so unknown contexts also block |

`ci/pipeline-gate` and other tide-level `required-contexts` (see below) are just more required contexts — the pipeline controller's test selection never changes tide's blocking set.

## Computing the full blocking set for a PR

Tide's status message truncates at 50 chars (`pkg/tide/status.go` `maxLabelChars`), so "Jobs X, Y have not succeeded" names only some contexts — **never treat it as complete**. Compute it yourself:

```bash
# All statuses on the head SHA, with the creating app (prow vs pipeline-controller)
gh api repos/<org>/<repo>/commits/<head-sha>/status --jq '.statuses[] | [.context, .state, .description] | @tsv'
# Check-runs too (gh pr checks shows both merged)
gh api repos/<org>/<repo>/commits/<head-sha>/check-runs --jq '.check_runs[] | [.name, .conclusion, .status] | @tsv'
```

Join every non-success context against the presubmit config's optionality:

```bash
# In openshift/release checkout: per-job optional / always_run / run_if_changed / pipeline_run_if_changed / context
yq '.presubmits["<org>/<repo>"][] | {name, context, optional, always_run, run_if_changed, pipeline_run_if_changed}' \
  ci-operator/jobs/<org>/<repo>/<org>-<repo>-<branch>-presubmits.yaml
```

Other inputs:
- Branch protection (the always-run required set): `gh api repos/<org>/<repo>/branches/<branch> --jq '.protection.required_status_checks'`
- Tide-level required contexts: `core-services/prow/02_config/_config.yaml` → `tide.context_options` (org/repo `required-contexts`, e.g. `ci/pipeline-gate` for hypershift)
- Tide label gates: `core-services/prow/02_config/<org>/<repo>/_prowconfig.yaml` → `tide.queries` (required/missing labels per branch)

To identify which app created a status, read its `target_url` (prow → `prow.ci.openshift.org`, pipeline-controller → the pipeline service) or the commit-status API's creator fields / avatar; app IDs change, don't hardcode them.

## Debug playbook

**Tide says "Needs X labels"** → label gates in the repo's `_prowconfig.yaml` queries. Typical required: `approved`, `lgtm`, `verified`, `backport-risk-assessed`, `jira/valid-bug`, `jira/valid-reference`; typical missing (must be absent): `do-not-merge/*`, `jira/invalid-bug`.

**`jira/invalid-bug`** → the openshift-ci-robot comment names the exact unmet validations. Backport example: a backport to an older stream must `depend on` a bug in the newer stream that is sufficiently advanced (MODIFIED+ for the previous stream, VERIFIED+ for released streams). Fix Jira, then comment `/jira refresh`.

**"Jobs X have not succeeded" but jobs show "Waiting for pipeline condition to trigger this job"** → stuck pipeline-controller placeholders. In repos with `trigger: lgtm` + `agentic: chai` (see `core-services/pipeline-controller/config.yaml` in openshift/release), the controller creates placeholders for its selected non-optional pipeline jobs and dispatches them once its condition (lgtm label) is met. Chai selection runs **once per HEAD SHA**; if its response never completes, placeholders stay pending forever. Escape hatch: comment `/test <job-name>` (context minus `ci/prow/`); works for the PR author and org members, and overwrites the placeholder. `/pipeline required|remaining` do NOT re-trigger chai. Compute the FULL remaining list (statuses × optionality) — the tide message is 50-char truncated.

**A mandatory job failed** → get artifacts from the prow URL's storage path (gcsweb: `gcsweb-ci.apps.ci.l2s4.p1.openshiftapps.com/gcs/test-platform-results/<path>/build-log.txt`), and use the `prow-job-search` skill / search.dptools.openshift.org to check whether the failure is a widespread flake across branches — retest with `/test <job>` if so.

**Prow plugin lag** → label/comment commands can take up to ~70 minutes to apply in bad periods; no bot reaction within minutes is not rejection. But a command from an unauthorized user (e.g. `/label` from a non-member) IS silently ignored — check the PR timeline before concluding.

**`/override <context>`** exists but is restricted to override approvers; prefer actually running the job.
