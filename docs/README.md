# Darbot AWA documentation

Darbot AWA is a repository of reusable GitHub Agentic Workflow definitions. It is research and sample material, not an application or a production-ready workflow framework. The [root README](../README.md) remains the project overview; this page records the verified setup and operating details.

> [!NOTE]
> This is a Markdown fallback: no documentation renderer, dependency manifest, or tracked Pages deployment workflow is configured in this repository. Use the [static browser preview](index.html) for a local landing page. This does not enable or publish GitHub Pages.

## Evidence and inference

Documentation claims below are marked as follows:

- **Extracted fact** — directly represented by a tracked source file.
- **Inferred design** — a relationship or recommended reading of those facts, not a runtime guarantee.

The substantive claims were checked against the issue-observation revision `013f765bc50f963603a1a747ada2c1a35675a93c` and the pre-change branch revision `600d84b`. Source links point to the files that provide the evidence; they are not claims that the workflows have already been compiled or run.

## Quick start

The documented installation path is [gh-aw](https://github.com/githubnext/gh-aw), invoked through GitHub CLI:

```bash
gh aw add weekly-research -r darbotlabs/Darbot-AWA --pr
gh aw run weekly-research
```

**Extracted facts**

1. `gh aw add <workflow> -r darbotlabs/Darbot-AWA --pr` creates a pull request that installs a workflow into another repository ([`README.md`](../README.md#-weekly-research)).
2. Merge that pull request, sync the target repository's `main` branch, and run a workflow that has `workflow_dispatch` with `gh aw run <workflow>` ([`README.md`](../README.md#-weekly-research)).
3. Other workflow names can replace `weekly-research`; `issue-triage` is triggered only by issue events and cannot be started this way ([`issue-triage.md`](../workflows/issue-triage.md)).

The repository does not specify how to install GitHub CLI or the `gh-aw` extension. Confirm that `gh aw --help` works before following the commands.

## Repository setup and development

This repository currently has no package install, application build, lint, or test command. Its editable assets are Markdown workflow definitions and shared prompt fragments.

After changing a workflow:

```bash
gh aw compile
```

Review the generated files under `.github/workflows/`, commit the source and compiled output together, and test the workflow with `gh aw run <workflow>` when the trigger permits it. This development sequence is recorded in [`.github/copilot-instructions.md`](../.github/copilot-instructions.md).

**Validation limitation:** in the documentation-change environment, `gh aw compile` could not start because the extension could not be downloaded from GitHub (HTTP 403). This repository has no checked-in compiled workflows to validate as a substitute.

## Architecture

### Extracted structure

| Path | Role | Evidence |
| --- | --- | --- |
| [`workflows/`](../workflows/) | Eight Markdown workflow definitions with YAML frontmatter and agent instructions | [`weekly-research.md`](../workflows/weekly-research.md), [`update-docs.md`](../workflows/update-docs.md) |
| [`workflows/agentics/shared/`](../workflows/agentics/shared/) | Reusable prompt fragments for attribution, output reports, external-content handling, and tool failures | [`xpia.md`](../workflows/agentics/shared/xpia.md), [`job-summary.md`](../workflows/agentics/shared/job-summary.md) |
| [`workflows/agentics/shared/recent-events.sh`](../workflows/agentics/shared/recent-events.sh) | Standalone GitHub activity helper; it is not referenced by the tracked workflow definitions | File inventory and repository search |
| `.github/workflows/` | Expected output location after `gh aw compile`; not currently tracked | [development instructions](../.github/copilot-instructions.md) |

### Inferred design

```text
workflow Markdown
    +-- YAML frontmatter: trigger, expiry, permissions, tools
    +-- job instructions
    +-- @include shared prompt fragments
            |
            v
       gh aw compile
            |
            v
generated GitHub Actions workflow
```

This describes the intended source-to-Action relationship. It does not assert that a generated workflow is present or currently running.

## Configuration

The frontmatter in each workflow controls the contract:

- `on`: scheduled, manual, push, or issue triggers.
- `timeout_minutes`: run budget.
- `stop-time`: automatic expiry; remove or revise it and recompile if a workflow should continue.
- `permissions`: GitHub scopes requested by the generated workflow.
- `tools`: permitted GitHub, editor, web, or browser operations.
- `concurrency`: used by issue triage to keep one run per issue.
- `steps`: pre-agent GitHub Actions steps; the accessibility workflow's build/run step is currently a placeholder.

Source: [workflow format guidance](../.github/copilot-instructions.md) and the frontmatter in [`workflows/`](../workflows/).

Treat permission and tool changes as security-sensitive. Shared [`xpia.md`](../workflows/agentics/shared/xpia.md) tells agents to treat issue, pull-request, web, and other external content as untrusted. Shared [`no-push-to-main.md`](../workflows/agentics/shared/no-push-to-main.md) requires PR-based changes for the coding workflow that includes it.

## Workflow reference

| Workflow | Trigger | Output or action |
| --- | --- | --- |
| [`weekly-research`](../workflows/weekly-research.md) | Monday 09:00 UTC; manual | Creates one research issue |
| [`daily-team-status`](../workflows/daily-team-status.md) | Weekdays 09:00 UTC; manual | Closes previous status issues and creates a current status issue |
| [`daily-plan`](../workflows/daily-plan.md) | Weekdays 02:00 UTC; manual | Maintains one `project-plan` issue |
| [`issue-triage`](../workflows/issue-triage.md) | Issue opened or reopened | May label the issue and add analysis as a comment |
| [`daily-dependency-updates`](../workflows/daily-dependency-updates.md) | Weekdays 02:00 UTC; manual | Reads security alerts and creates or updates a dependency pull request |
| [`update-docs`](../workflows/update-docs.md) | Push to `main`; manual | Drafts documentation changes through a pull request |
| [`daily-qa`](../workflows/daily-qa.md) | Weekdays 03:00 UTC; manual | Reports quality findings through issues or comments |
| [`daily-accessibility-review`](../workflows/daily-accessibility-review.md) | Weekdays 03:00 UTC; manual | Uses Playwright and creates accessibility issues after target-specific setup |

All workflows declare a 15-minute timeout except issue triage, which declares 10 minutes. Short-lived workflows use `+48h`; planning, reporting, research, triage, and documentation workflows use `+30d`. Verify the current frontmatter before use because these values intentionally expire.

### Main interfaces

There is no library, HTTP, CLI, or other application API implemented by this repository. Its main integration surfaces are:

1. **gh-aw commands** in the root README and development instructions.
2. **Workflow frontmatter** defining triggers, permissions, tools, expiry, and optional pre-steps.
3. **Shared includes** under `workflows/agentics/shared/`.
4. **GitHub issue and pull-request outputs** requested by individual workflows.

The `update-docs` workflow mentions Astro Starlight as a desired documentation framework, but this checkout contains no Astro configuration, package manifest, or Starlight site. Do not treat that workflow text as evidence of a native renderer.

## Troubleshooting

### `gh aw` is unavailable

- Check `gh aw --help`.
- This repository does not own or document the extension installation procedure.
- Do not invent local substitutes for `gh aw compile`; validation requires the real compiler.

### `gh aw run` does not start an issue-triggered workflow

`issue-triage` has an `issues` trigger but no `workflow_dispatch` trigger. Open or reopen an issue in a configured target repository to exercise it.

### A scheduled workflow stopped

Its `stop-time` has likely expired. Review the workflow's risk and permissions, change the value only with approval, then recompile.

### A coding workflow cannot build or test the target repository

The dependency, QA, accessibility, and documentation samples require target-specific command configuration. The existing build-tool allowlist is commented and example-only in [`build-tools.md`](../workflows/agentics/shared/build-tools.md); the accessibility pre-step is an `echo` placeholder in [`daily-accessibility-review.md`](../workflows/daily-accessibility-review.md).

### Documentation does not resemble a deployed site

That is expected in this checkout. The repository currently supplies Markdown plus a static `index.html` fallback, not Astro Starlight or a GitHub Pages publishing action. No Pages setting should be changed without separate authorization.

## Revision evidence summary

| Claim | Evidence |
| --- | --- |
| Workflow files are Markdown plus YAML frontmatter | [`workflows/weekly-research.md`](../workflows/weekly-research.md), [format instructions](../.github/copilot-instructions.md) |
| `gh aw compile` produces Actions YAML | [compile instructions](../.github/copilot-instructions.md) |
| Eight installable workflow definitions exist | [`workflows/`](../workflows/) |
| Shared output includes AI attribution | [`job-summary.md`](../workflows/agentics/shared/job-summary.md) |
| No native docs renderer or Pages action is configured | Full tracked-tree inventory at revisions `013f765bc50f963603a1a747ada2c1a35675a93c` and `600d84b` |
| The project is experimental sample material | [`README.md`](../README.md), [`NOTICE.md`](../NOTICE.md) |
