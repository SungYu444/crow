# OpenShift Rollout Mechanics

## Which tool does what

| Task | Use |
|---|---|
| List or inspect pods, deployments, image streams, events, logs; find pods by image | Raven OpenShift MCP read tools, else `oc get` / `oc logs` |
| Change images, tags, triggers, rollouts, rollback | Raven OpenShift MCP write tools when installed and enabled, else `oc`; each change needs user approval |

If the OpenShift MCP is absent, use `oc` for everything and say so. The `oc`
commands below show the intended change; the matching MCP tools are:

| Step | Raven OpenShift MCP tool (0.3.1 or later) | `oc` fallback |
|---|---|---|
| Promote a digest to an environment's tag | `openshift_tag_image` (`sourceNamespace`, `sourceImageStream`, `sourceDigest`, `targetNamespace`, `targetImageStream`, `targetTag`) | `oc tag` |
| Set a container image by digest | `openshift_set_image` (`kind`, `name`, `container`, `image`) | `oc set image` |
| Make triggers manual or automatic | `openshift_set_triggers` (`mode`, `resumeIfPaused`, default `true`) | `oc set triggers`, then `oc rollout resume` |
| Pause, resume, restart | `openshift_rollout_pause`, `openshift_rollout_resume`, `openshift_rollout_restart` | `oc rollout pause/resume/restart` |
| Wait and check | `openshift_rollout_status` (read-only, `timeoutSeconds`) | `oc rollout status` |
| Roll back | `openshift_rollout_undo` with an explicit `revision` or `digest` | `oc set image` to the recorded digest |

**Write-tool flow.** Every write tool defaults to `dryRun: true` and returns
`before`, the predicted `after`, a `diff`, `rollbackArgs` and a single-use
`confirmation` token valid for at most five minutes. Show the diff, get the
user's yes, then repeat the same call with `dryRun: false` and `confirm`
set to that token. A stale or expired token means run a new dry run. A `noOp`
result means nothing needed changing. Keep each call's `rollbackArgs` with the
environment record.

**Write-tool results to act on.**
- `openshift_rollout_status` returns `complete: false` with a `reason`
  (timeout or `ProgressDeadlineExceeded`), counts and recent events instead of
  failing; treat it as a failed health check. Its `revision` and per-container
  digests are the record to pass to `openshift_rollout_undo`.
- `openshift_tag_image` refuses to roll out through an automatic image trigger
  unless `allowTriggeredRollout` is set; set the triggers to manual first
  instead. It refuses a target tag that does not exist yet; create the first
  one with `oc tag` after approval.
- `auditIncomplete` or `readbackIncomplete` means the change was applied but
  not fully recorded or re-read; inspect the resource before continuing.
- A write refused for configuration (writes disabled, toolset not listed,
  namespace or host not allowed, missing RBAC) is `blocked`. Report the message
  and the setting it names; never work around it with `oc`.

**Enabling writes** is the user's decision, made in the Raven server's
environment: `OPENSHIFT_WRITE_ENABLED=true`, `OPENSHIFT_WRITE_TOOLSETS=rollout`
(add `scale` only if needed), `OPENSHIFT_ALLOWED_NAMESPACES` set to the
application's namespaces, and optionally `OPENSHIFT_ALLOWED_CLUSTER_HOSTS`.
Never change these yourself.

## Record and roll back

```text
oc get deploy/<name> -n <ns> -o jsonpath='{.spec.template.spec.containers[*].image}'
oc get pods -n <ns> -l <selector> -o jsonpath='{.items[*].status.containerStatuses[*].imageID}'
oc set image deploy/<name> <container>=<previous-image@digest> -n <ns>   # rollback
```

Prefer the running pods' digest as the record; the Deployment may hold a tag.

## Trace the build to the commit

Read the commits with `gh pr view <n> --json headRefOid,mergeCommit`.

- **Before merge**, the build for the first environment must come from the PR's
  current head commit (`headRefOid`) after it is pushed.
- **After merge**, the digest you deploy must come from the merge commit, or
  from the PR's final head when `git diff --quiet <head> <merge>` shows the
  merge added nothing else. Ask the user to bring the branch up to date with
  the base before merging so the verified digest stays valid.

How to check the build:

- **Git-source build** (BuildConfig `source.type: Git`, or CI): confirm the
  build's `spec.revision.git.commit` (or the CI run's head SHA) equals the
  required commit and its output digest equals the digest you deploy.
- **Binary or local build** (`oc start-build --from-dir`, `--from-archive`,
  a local `docker build`): OpenShift records no commit. Build only from a
  checkout with no uncommitted or untracked changes whose `HEAD` is the
  required commit (or, after merge, a later default-branch commit that
  contains it), then record the built commit on the build:
  `oc annotate build/<build> remediation.crow/source-commit=<sha> -n <ns>`.
  Prefer the repository's own build script when it enforces this.
- If the build is older than the required commit, came from another commit,
  or the checkout was not clean, do not deploy it; rebuild or stop and report.

Report the head or merge commit, build name and digest together.

## Deploy the same digest

- Promote within a cluster by digest: `oc tag <src-ns>/<is>@sha256:<digest> <dst-ns>/<is>:<tag>`
  or `oc set image deploy/<name> <container>=<registry>/<dst-ns>/<is>@sha256:<digest>`.
- Check the Deployment for an `image.openshift.io/triggers` annotation. A trigger
  on a tag makes `oc tag` roll the deployment out immediately, before any check
  or recorded baseline. Record state first, then
  `oc set triggers deploy/<name> --manual -n <ns>`.
- `oc set triggers --manual` leaves the Deployment paused. Resume it with
  `oc rollout resume deploy/<name> -n <ns>` or the image change does nothing.
- Wait with `oc rollout status deploy/<name> -n <ns> --timeout=300s`.

## Health checks after each deploy

1. Rollout complete; all pods Ready; restart count not increasing.
2. No new Warning events (`oc get events`), no crash loops or image pull errors.
3. Logs show no new error pattern compared with the logs recorded before the change.
4. The patched package version is present in the running pod, using the
   language's own version command via `oc exec` (for example `pip show`,
   `npm ls`, `java -version`, `mvn dependency:list` where installed).
5. The application's own readiness or smoke endpoint responds, when the user
   names one. Do not expose a new Route or change network exposure.

Run checks only after pods are fully started; a half-started pod gives false failures.
Pod `imageID` may be an image config id on some nodes; compare digests carefully
and report the discrepancy rather than guessing.

## Optional stronger gate

If the application repository already has a behavioural regression gate (for
example a `.remediation/gate.json` from the user's own tooling), offer to run it
as an additional check. Do not require or create one.

## Sysdig confirmation

Sysdig sees a new digest only after its next scan, which can take minutes to
hours. Query the image reference or digest first. If absent, report `not yet
assessed`. When present, filter application findings with
`Vulnerability.packageType != 'OS'` and confirm the target CVE ids are absent.
Avoid regex escapes in SysQL; use `=~ '(?i).*<text>.*'`.
