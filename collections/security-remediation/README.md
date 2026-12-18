# Crow Security Remediation

The Security Remediation collection covers two separate security workflows:

| Workflow | Starts from | Fixes | Main tools |
|---|---|---|---|
| [Source-code security review and remediation](#source-code-security-review-and-remediation) | The application's source code | Code-level findings from a security review, Sonar or security tickets | Crow review and remediation agents, codebase-memory-mcp, Sonar MCP |
| [Running-application vulnerability remediation](#running-application-vulnerability-remediation) | Images running in OpenShift | Critical/High CVEs that Sysdig reports in deployed images | `crow-image-remediate`, `crow-image-rollout`, Sysdig skills and MCP, Raven OpenShift MCP, `gh` |

The workflows are independent: use either one without the other.

## Install

Install it from Crow's release-maintained stable branch:

```powershell
apm install bcgov/crow/collections/security-remediation#stable --global --target copilot
```

For an immutable install of this release:

```powershell
apm install bcgov/crow/collections/security-remediation#v0.19.0 --global --target copilot
```

## Source-code security review and remediation

Scan an application's source, document its security-relevant architecture,
produce evidence-backed findings, and implement and verify remediations.
Routine framework and dependency maintenance has a separate
[Crow Framework & Dependency Update Agent](../../.apm/agents/crow-framework-dependency-update.agent.md)
in the Starter Package.
The existing `framework-upgrades` and `dependencies` scopes remain as
deprecated compatibility routes through the update skills.

Invoke the [Crow Raven Setup Agent](../../.apm/agents/crow-raven-setup.agent.md)
first. The security review workflow requires code intelligence and may
require the Sonar MCP server, depending on the requested scan and configured
project connections. When Sonar MCP is configured or selected during setup,
the Raven Setup Agent also verifies the local SonarScanner CLI and, when a
compatible SDK is available, the .NET/MSBuild scanner; it offers compatible
updates only after confirmation.

### Agents

- [Crow Raven Setup Agent](../../.apm/agents/crow-raven-setup.agent.md)
- [Crow Architecture Review Agent](../../.apm/agents/crow-architecture-review.agent.md)
- [Crow Security & Dependency Review Agent](../../.apm/agents/crow-security-review.agent.md)
- [Crow Security Remediation Agent](../../.apm/agents/crow-security-remediation.agent.md)
- [Crow Executive Summary Report Agent](../../.apm/agents/crow-executive-report.agent.md) —
  the security review's handoff target for a plain-language summary.

### Skills

- [crow-raven-setup](../../.apm/skills/crow-raven-setup/SKILL.md)
- [crow-project-context](../../.apm/skills/crow-project-context/SKILL.md)
- [crow-architecture-review](../../.apm/skills/crow-architecture-review/SKILL.md)
- [crow-security-review](../../.apm/skills/crow-security-review/SKILL.md)
- [crow-executive-report](../../.apm/skills/crow-executive-report/SKILL.md)
- [crow-sonar-scan](../../.apm/skills/crow-sonar-scan/README.md)
- [crow-application-architecture](../../.apm/skills/crow-application-architecture/SKILL.md)
- [crow-application-development](../../.apm/skills/crow-application-development/SKILL.md)
- [crow-code-review](../../.apm/skills/crow-code-review/SKILL.md) — required by
  the post-implementation self-review route.
- [crow-testing](../../.apm/skills/crow-testing/SKILL.md)
- [crow-framework-updates](../../.apm/skills/crow-framework-updates/SKILL.md)
- [crow-dependency-updates](../../.apm/skills/crow-dependency-updates/SKILL.md)

The collection also includes the
[technology-preferences module](../../.apm/skills/crow-solution-architecture/modules/technology-preferences.md)
and its [command-line helper](../../.apm/skills/crow-solution-architecture/scripts/technology-preferences.mjs),
conditionally used by `crow-project-context`.

The collection also includes the
[BC Gov UX review-remediation module](../../.apm/skills/crow-bcgov-ux/modules/review-remediation.md),
conditionally referenced by `crow-testing`'s manual-coverage guidance.

The collection keeps external issue publication and ticket updates
confirmation-gated. Review findings and remediation scope before allowing any
write to GHAS, a work tracker, or another provider.

Run the Architecture Review Agent first when architecture documentation is
missing or stale. It produces a compact validated
`architecture-security-facts.json` handoff that lets the security review reuse
verified boundaries and workflows without loading the full architecture
document. The security review still works without the handoff and re-verifies
stale or inferred facts.

## Running-application vulnerability remediation

Find the Critical/High CVEs in images running in an application's OpenShift
namespaces, open one scoped fix PR, verify it in dev before merge, promote the
merged fix through the remaining environments with recorded rollback and
approvals, and prove in Sysdig that the
CVEs are gone. Start with the
[step-by-step guide](../../.apm/skills/crow-image-remediate/README.md).

### Skills

- [crow-image-remediate](../../.apm/skills/crow-image-remediate/SKILL.md) — find
  and fix: one image, one package, one PR.
- [crow-image-rollout](../../.apm/skills/crow-image-rollout/SKILL.md) — roll out
  the same digest per environment, then confirm in Sysdig.

### Prerequisites

Crow does not bundle these; install them before first use:

- Sysdig's `sysdig-investigate`, `sysdig-remediate`, and `sysdig-sysql` skills:
  `npx skills install sysdig/skills <skill-name>`.
- The hosted Sysdig MCP server, registered at your region URL plus
  `/mcp/secure` and authenticated once with OAuth.
- OpenShift access through the Raven OpenShift MCP (set up with the
  [Crow Raven Setup Agent](../../.apm/agents/crow-raven-setup.agent.md)) or `oc`.
- `gh` signed in with write access to the application repository.
- Optional: `sysdig-runtime-investigate` and `sysdig-runtime-remediate`, to
  start from a runtime threat that Sysdig links to a fixable CVE.

Every write (branch, PR, ticket, deployment) needs explicit user approval; the
agent never merges or approves production.
