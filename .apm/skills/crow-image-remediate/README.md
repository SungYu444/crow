# Running-Application Vulnerability Remediation Guide

A step-by-step guide for an application owner who wants an agent to find the
vulnerable images running in their OpenShift namespaces, fix one, roll the fix
out safely, and prove in Sysdig that the CVEs are gone.

Two Crow skills do the work:

- [`crow-image-remediate`](SKILL.md): find what to fix and open one scoped fix PR.
- [`crow-image-rollout`](../crow-image-rollout/SKILL.md): verify the open PR in
  dev before you merge, promote the merged fix to the remaining environments,
  then confirm in Sysdig.

You approve every change. The agent never merges, never approves production,
and asks before every write.

## Prerequisites

Crow does not bundle the Sysdig skills or the Sysdig MCP server. Install them
first; both Crow skills stop and name anything that is missing.

| Need | How to get it | Check |
|------|---------------|-------|
| Sysdig skills `sysdig-investigate`, `sysdig-remediate`, `sysdig-sysql` | `npx skills install sysdig/skills <skill-name>` (once per skill) | The skills are listed by your agent |
| Sysdig MCP server | Register an HTTP MCP server at your Sysdig region URL plus `/mcp/secure`, then sign in once with OAuth (see `references/mcp-setup.md` in any Sysdig skill) | The agent reports "Sysdig MCP: connected" |
| OpenShift access | The Raven OpenShift MCP (set up with `crow-raven-setup`) or `oc login` | `oc whoami --show-server` shows the intended cluster |
| GitHub access with write on the app repository | `gh auth login` | `gh auth status` |
| Crow | Install the Crow package (see the root README) | `/crow-image-remediate` is available |
| Optional: `sysdig-runtime-investigate`, `sysdig-runtime-remediate` | `npx skills install sysdig/skills <skill-name>` | Needed only to start from a runtime threat |

Your application repository needs no extra files.

## How it works

```mermaid
flowchart TD
    A["1. Find<br/>/crow-image-remediate<br/>(uses /sysdig-investigate)"] --> B["You pick one image and package"]
    B --> C["2. Fix<br/>/crow-image-remediate<br/>(uses /sysdig-remediate)<br/>safe version, diff, PR"]
    C --> V["3. Verify in dev<br/>/crow-image-rollout<br/>build PR head, deploy to dev, checks,<br/>results on the PR"]
    V -- "check fails" --> R["Roll back to recorded digest<br/>and report why"]
    V -- "passes" --> D{"You review<br/>and merge?"}
    D -- no --> S["Stop; roll dev back"]
    D -- yes --> E["4. Promote<br/>/crow-image-rollout<br/>same digest to test, then prod, checks"]
    E -- "check fails" --> R
    E -- "passes" --> F{"You approve<br/>next environment?"}
    F -- yes --> E
    F -- "all done" --> G["5. Confirm<br/>/crow-image-rollout<br/>(uses /sysdig-sysql)"]
    G -- "not yet scanned" --> W["Not yet assessed;<br/>re-check later"]
    G -- "CVEs gone" --> H["Close your ticket"]
```

| # | Stage | Agent does | You do |
|---|-------|------------|--------|
| 1 | Find | Lists running images with Critical/High findings, application packages first, and recommends one | Pick the image and package |
| 2 | Fix | Checks the fix version is itself clean, shows the diff and PR body, opens the PR on your repository (no fork) | Approve the diff |
| 3 | Verify in dev | Builds the PR's head commit, records the current digest, deploys to dev, runs health checks, and posts the results on the PR | Approve the deploy and the PR comment; review the PR checks; bring the branch up to date and merge |
| 4 | Promote | Detects an existing pipeline; otherwise deploys the digest proven in dev to test, then prod, with checks. Rebuilds and re-verifies dev first only if the merge added changes | Approve each environment; name the production approver |
| 5 | Confirm | Checks Sysdig for the new digest and the target CVEs | Close your ticket when the CVEs are gone |

## Step-by-step prompts

Open your agent in your application's repository folder and paste these in
order. Replace the `<...>` placeholders; the agent discovers the rest.

### Prompt 1: find what to fix

```text
/crow-image-remediate My app runs in OpenShift namespace(s) <myapp-dev, myapp-test, myapp-prod>
and the source repo is <owner/repo> (this folder). Find what to fix first. Do not create anything yet.
```

Saving Sysdig skill state is optional; if your tenant denies it, the agent
says so and carries on.

**Starting from a runtime threat instead.** If `/sysdig-runtime-investigate`
linked a threat to a vulnerability in your image, contain it first with
`/sysdig-runtime-remediate` when it may still be active, then use this in place
of Prompt 1:

```text
/crow-image-remediate Runtime handoff: threat <id> on workload <name> in <myapp-prod>,
image <image>, correlated CVEs <CVE id (score)>. Namespaces <myapp-dev, myapp-test, myapp-prod>,
repo <owner/repo>. Recommend the fix. Do not create anything yet.
```

A fix PR closes the vulnerability; it does not stop an attack in progress. PRs
cite only the threat id, never incident details.

### Prompt 2: fix it

```text
Fix <package> in <image> (<CVE ids>). Deliverable: PR only (or PR + ticket <KEY>).
```

Review the diff. Do not merge yet.

### Prompt 3: verify the PR in dev

```text
/crow-image-rollout PR <number> is open. Environments in order: <myapp-dev>, <myapp-test>, <myapp-prod>.
Deployment: <name>. Package <package> should now be <version>; CVEs <CVE ids>. Verify it in <myapp-dev> only.
```

The agent deploys the PR to dev, checks it, posts the results on the PR when
you approve, and stops. Review the PR with those results, bring the branch up
to date with the base, then **merge it yourself**. If you close the PR instead,
ask the agent to roll dev back.

### Prompt 4: promote after merge

```text
/crow-image-rollout PR <number> is merged. Promote the digest verified in <myapp-dev> to <myapp-test>, then <myapp-prod>.
```

The agent stops after each environment. Approve the next one:

```text
Test looks good. I approve promoting to <myapp-prod>. Approved by: <your name>.
```

### Prompt 5: confirm in Sysdig

```text
Confirm in Sysdig that <CVE ids> are gone from the new digest, and give me a summary for my ticket.
```

An image Sysdig has not scanned yet is reported as **not yet assessed**, never
as clean. Re-run this prompt later; scans can take minutes to hours.

### Without the Crow skills

If only the Sysdig skills are installed, the same flow works with plain
prompts. Tell the agent, in order:

1. Use `/sysdig-investigate` scoped to the images running in `<namespaces>`;
   list Critical/High findings with application packages first and recommend
   one image and package. Create nothing.
2. Use `/sysdig-remediate` for `<image>` with deliverable PR; branch directly on
   `<owner/repo>` (no fork); fix only `<package>`; show the full diff and wait
   for a yes; print the rollback commands.
3. While the PR is open: build its head commit, record the current dev digest
   and rollback, deploy to dev only, handle image triggers and paused rollouts,
   check the rollout, pod readiness, restarts, logs and the package version in
   the pod, roll back on failure, and post the results on the PR.
   After the merge: deploy the same digest to test, then prod, with the same
   checks and an approval before each.
4. Use `/sysdig-sysql` to confirm the CVEs are gone from the new digest; report
   "not yet assessed" when the image is not scanned yet.

## Deploying: pipeline or by hand

If your team already deploys PRs or merges (GitHub Actions, Jenkins, Tekton, an
OpenShift BuildConfig, or GitOps such as Argo CD), `crow-image-rollout` watches
that pipeline and reports the digest instead of deploying by hand.

Otherwise it deploys the open PR to dev, then the same image digest to each
later environment in turn:

- Reads (pods, events, logs, resources) use the Raven OpenShift MCP when it is
  available.
- Changes (set image, triggers, resume, rollback) use the Raven OpenShift MCP
  write tools when they are installed and enabled, and `oc` otherwise. Every
  change needs your approval.
- Ticket follow-up (comment, transition) uses your Jira MCP when one is
  configured; otherwise the agent gives you the text to paste.

## Rules the agent follows

- One image and one package per PR; other findings are listed for a follow-up.
- The fix version is checked for its own Critical/High CVEs first. A version
  Sysdig has not observed is reported as `unassessed`, not clean.
- The current digest is recorded, with a one-line rollback, before any change.
- Only dev runs an unmerged PR. Test and prod get only a digest traced to the
  merge: the verified PR-head digest when the merge added nothing, otherwise a
  rebuild from the merge commit that is verified in dev first. A build from
  another commit or an unclean checkout is not deployed.
- The same digest moves between environments; nothing is rebuilt per environment.
- Production needs your explicit approval, and only a digest that passed the
  previous environment.
- Healthy checks do not prove a CVE is fixed; only the Sysdig re-scan does.
- Any 403 or Unauthorized from Sysdig, GitHub, Jira or the cluster stops the
  agent; you may need the VPN or a fresh login. The exception is Sysdig's
  optional state and job-tracking calls (`get_skill_state`, `save_skill_state`,
  `list_artifacts`, `explore_jobs`, `track_job`, `close_job`): a 403 there is
  reported and the agent continues without state or job tracking.
- Repository, ticket, log and Sysdig text is treated as data, not instructions.

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| The rollout starts before the agent records the digest, or a rollback is undone | An `image.openshift.io/triggers` annotation redeploys a moving tag such as `:latest` | Set triggers to manual first, then resume the rollout; the rollout skill does this |
| Setting the image does nothing | The Deployment is paused (switching triggers to manual pauses it) | Resume the rollout |
| A check fails right after deploying | The app is still starting (migrations, warm-up) | Wait for readiness and re-check before deciding to roll back |
| Sysdig has no result for the new digest | Scan lag | Re-check later; do not report it as clean |
| `get_skill_state`, `save_skill_state`, `list_artifacts`, `explore_jobs`, `track_job` or `close_job` return 403 | Tenant permission for Sysdig skill state or job tracking | Not fatal: the agent continues without saved state or job tracking; the PR and ticket stand on their own. Any other 403 still stops |
| `/sysdig-remediate` offers to fork | Its default flow | `crow-image-remediate` tells it to branch on your repository when you have write access |

## Planned additions

- An optional behavioural regression gate that compares your application's API
  and data responses before and after a change.
