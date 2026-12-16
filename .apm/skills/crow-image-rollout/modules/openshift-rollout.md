# OpenShift Rollout Mechanics

## Which tool does what

| Task | Use |
|---|---|
| List or inspect pods, deployments, image streams, events, logs; find pods by image | Raven OpenShift MCP read tools, else `oc get` / `oc logs` |
| Change images, tags, triggers, rollouts, rollback | Raven OpenShift MCP write tools when installed and enabled (dry run first, then the confirmed call), else `oc`; each change needs user approval |

If the OpenShift MCP is absent, use `oc` for everything and say so. The `oc`
commands below show the intended change; the MCP write tools perform the same
operations.

## Record and roll back

```text
oc get deploy/<name> -n <ns> -o jsonpath='{.spec.template.spec.containers[*].image}'
oc get pods -n <ns> -l <selector> -o jsonpath='{.items[*].status.containerStatuses[*].imageID}'
oc set image deploy/<name> <container>=<previous-image@digest> -n <ns>   # rollback
```

Prefer the running pods' digest as the record; the Deployment may hold a tag.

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
