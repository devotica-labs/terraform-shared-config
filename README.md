# terraform-shared-config

[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![meta-ci](https://github.com/devotica-labs/terraform-shared-config/actions/workflows/meta-ci.yml/badge.svg)](https://github.com/devotica-labs/terraform-shared-config/actions/workflows/meta-ci.yml)
[![Release](https://github.com/devotica-labs/terraform-shared-config/actions/workflows/release.yml/badge.svg)](https://github.com/devotica-labs/terraform-shared-config/actions/workflows/release.yml)

Canonical reusable GitHub Actions workflows and Terraform tooling configs for the Devotica Terraform practice. Consumed by every repo under [`devotica-labs`](https://github.com/devotica-labs).

> **Why this repo exists.** One source of truth for the entire CI / release / drift pipeline. Bumping a tool version, tightening a gate, or adding a new check is a single PR here that propagates to every consumer on their next `@vX.Y.Z` bump (or automatically, if pinned at floating `@v1`).

---

## Quick reference — when each workflow runs

This repo ships **six** workflow files. They split into two groups by what triggers them:

| Workflow | `on:` trigger | Runs in **this** repo? | Runs in **consumer** repos? |
|---|---|:---:|:---:|
| [`meta-ci.yml`](#meta-ciyml) | `pull_request` + `push` to `main` | ✅ every PR / push | ❌ |
| [`release.yml`](#releaseyml) | `push` to `main` | ✅ release-please on `main` | ❌ |
| [`terraform-module-ci.yml`](#terraform-module-ciyml) | `workflow_call` only | ❌ | ✅ via wrapper |
| [`terraform-project-ci.yml`](#terraform-project-ciyml) | `workflow_call` only | ❌ | ✅ via wrapper |
| [`terraform-module-release.yml`](#terraform-module-releaseyml) | `workflow_call` only | ❌ | ✅ via wrapper |
| [`terraform-drift.yml`](#terraform-driftyml) | `workflow_call` only | ❌ | ✅ via wrapper (cron) |

Reusable workflows do **not** fire when this repo is pushed. They only fire when a consumer repo invokes them via `uses: devotica-labs/terraform-shared-config/.github/workflows/<file>@v1`.

---

## Architecture

```mermaid
flowchart LR
    subgraph Consumers["Consumer repos under devotica-labs"]
        MOD["terraform-aws-vpc<br/>terraform-aws-iam-role<br/>terraform-aws-rds<br/>...10 modules"]
        PROJ["sample-infra<br/>client-A-infra<br/>client-B-infra"]
    end

    subgraph Shared["terraform-shared-config (this repo)"]
        MCI["terraform-module-ci.yml<br/>module CI"]
        PCI["terraform-project-ci.yml<br/>project CI"]
        MRL["terraform-module-release.yml<br/>module release"]
        DRF["terraform-drift.yml<br/>drift detection"]
        META["meta-ci.yml<br/>self-linting (PR gate)"]
        SELFREL["release.yml<br/>self-versioning (release-please)"]
        CFG["pre-commit · tflint · terraform-docs<br/>checkov · editorconfig"]
    end

    subgraph Policies["devotica-labs/terraform-policies"]
        OPA["OPA / conftest rule pack"]
    end

    subgraph Ext["External targets"]
        REG["registry.terraform.io<br/>devotica-labs namespace"]
        SBX["AWS Sandbox account<br/>+ client AWS accounts"]
    end

    MOD -->|workflow_call @v1| MCI
    MOD -->|workflow_call @v1| MRL
    PROJ -->|workflow_call @v1| PCI
    PROJ -->|cron + workflow_call @v1| DRF
    MOD -.->|references| CFG
    PROJ -.->|references| CFG

    MCI -->|conftest fetches| OPA
    PCI -->|conftest fetches| OPA

    MRL -->|publishes signed tags| REG
    PCI -->|OIDC plan/apply| SBX
    DRF -->|OIDC read-only plan| SBX

    classDef shared fill:#1F4E79,color:#fff,stroke:#1F4E79;
    classDef consumer fill:#eaf1f8,color:#1a1a1a,stroke:#2E75B6;
    classDef pol fill:#dcfce7,color:#1a1a1a,stroke:#15803d;
    classDef ext fill:#fef3c7,color:#1a1a1a,stroke:#854d0e;
    class MCI,PCI,MRL,DRF,META,SELFREL,CFG shared;
    class MOD,PROJ consumer;
    class OPA pol;
    class REG,SBX ext;
```

---

## Quickstart — adopting in a new repo

Five steps to wire up a fresh `devotica-labs/terraform-aws-<name>` module repo (or `<client>-infra` project repo):

1. **CI workflow.** Copy [`examples/module-ci.example.yml`](./examples/module-ci.example.yml) into the new repo as `.github/workflows/ci.yml` (or [`examples/project-ci.example.yml`](./examples/project-ci.example.yml) as `.github/workflows/terraform.yml` for project repos — one caller for plan and apply; create the GitHub environment first, see [Required GitHub environment setup](#required-github-environment-setup)).
2. **Release workflow** (module repos only). Add a 10-line wrapper at `.github/workflows/release.yml` that calls `terraform-module-release.yml@v1` — see [§terraform-module-release.yml](#terraform-module-releaseyml).
3. **Drift workflow** (project repos only). Add a wrapper at `.github/workflows/drift.yml` that calls `terraform-drift.yml@v1` on a daily `schedule: cron` — see [§terraform-drift.yml](#terraform-driftyml).
4. **Tool configs.** Copy the four canonical configs (`tflint/.tflint.hcl`, `pre-commit/.pre-commit-config.yaml`, `terraform-docs/.terraform-docs.yml`, `checkov/.checkov.yaml`) plus `.editorconfig` into the repo root.
5. **Optional secrets.** Add `INFRACOST_API_KEY` as an org-level secret if you want PR cost-diff comments. The job skips silently when the secret is unset, so this isn't blocking.

Pin to `@v1` (recommended — auto-tracks the latest minor) or `@v1.x.y` (exact pin, used only when chasing a regression). See [Versioning policy](#versioning-policy).

---

## Workflows

### `meta-ci.yml`

**Type:** Self-CI. **Trigger:** `pull_request` + `push` to `main`. **Visibility:** runs only in this repo.

This repo's reusable workflows are consumed by every other repo in the org — a typo here breaks them all. `meta-ci` is the safety net that catches issues before they ever reach the floating `@v1` tag.

| Job | What it checks |
|---|---|
| `actionlint` | `actionlint` v1.7.7 over every workflow YAML — unknown contexts, malformed `if:`, bad `uses:` SHAs |
| `yamllint` | `yamllint` v1.35.1 strict mode (line-length and document-start relaxed for GHA conventions) |
| `release-please-schema` | JSON-schema validates `.github/release-please-config.json` against the upstream release-please schema; verifies `…manifest.json` is a `{path: semver}` map |
| `json-syntax` | Every `.json` file under version control parses cleanly — catches stray trailing commas in any committed config |

If any job fails, the PR is blocked. Branch protection on `main` should require `meta-ci` as a status check.

---

### `release.yml`

**Type:** Self-CI. **Trigger:** `push` to `main`. **Visibility:** runs only in this repo.

Versions this repo. On every push to `main`, [release-please](https://github.com/googleapis/release-please) opens or updates a release PR with the next version bump and a generated changelog.

| Job | Behaviour |
|---|---|
| `release-please` | Opens a release PR (e.g. `chore(main): release 1.2.0`). On merge of that PR, creates the `v1.2.0` GitHub Release and pushes the immutable tag |
| `retag-floating-major` | Runs only when `release_created == true`. Force-moves the floating `v<MAJOR>` tag (e.g. `v1`) to the newly published release so every consumer pinned at `@v1` picks up the change automatically |

> You never `git tag` this repo by hand. Conventional Commits (`feat:`, `fix:`, `feat!:`) drive the bump.

---

### `terraform-module-ci.yml`

**Type:** Reusable. **Trigger:** `workflow_call`. **Consumed by:** every `devotica-labs/terraform-aws-*` module repo.

The full module-CI gauntlet — fmt, validate, lint, sec, policy, test, docs, examples, cost.

#### Inputs

| Input | Type | Default | Purpose |
|---|---|---|---|
| `terraform-version` | string | `1.11.4` | Pin for `hashicorp/setup-terraform` |
| `working-directory` | string | `.` | Module root (use when the repo nests modules) |
| `conftest-plan-from` | string | `examples/basic` | Subpath under `working-directory` to render the conftest plan from. Module roots have required variables and cannot be planned in isolation, so we plan an example caller. Set to `"."` only for modules with no required vars |
| `run-terraform-test` | bool | `true` | Runs `terraform test -filter=…` for every file listed in `terraform-test-files` (default unit + contract) |
| `terraform-test-files` | string (JSON array) | `'["tests/unit.tftest.hcl","tests/contract.tftest.hcl"]'` | Override when test files are named differently or split into more layers |
| `run-tflint` | bool | `true` | tflint with AWS plugin, recursive |
| `run-tfsec` | bool | `true` | `aquasecurity/tfsec-action` — fails on HIGH/CRITICAL findings |
| `run-checkov` | bool | `true` | Checkov terraform framework |
| `run-conftest` | bool | `true` | Pulls `terraform-policies@<conftest-policy-ref>` and runs conftest against `terraform plan -json` |
| `run-policy-tests` | bool | `false` | Opt-in: runs `conftest verify --policy policies` on the module's own policy tests when `policies/**/*.rego` exists. Installs `conftest-version` with a sha256 check |
| `run-terraform-docs-check` | bool | `true` | terraform-docs README sync (mode controlled by `terraform-docs-auto-update`) |
| `terraform-docs-auto-update` | bool | `false` | `true` → bot inject + git-push README; `false` → CI fails on diff |
| `run-infracost` | bool | `true` | PR cost-diff comment (Tier-2 informational; skips silently when `INFRACOST_API_KEY` unset) |
| `run-examples-build` | bool | `true` | `terraform validate` in every `examples/<name>/` folder listed in `examples-build-targets` (default `basic` + `complete`) |
| `examples-build-targets` | string (JSON array) | `'["basic","complete"]'` | Override when a module ships extra example folders (e.g. `with-ipv6`, `multi-region`) |
| `checkov-blocking` | bool | `false` | Flip Checkov to blocking once skip list is reviewed |
| `conftest-policy-ref` | string | `v1` | Git ref of `terraform-policies` to use |
| `gitleaks-version` | string | `8.18.4` | OSS gitleaks binary version (no paid license) |

#### Secrets

| Secret | Required | Purpose |
|---|---|---|
| `INFRACOST_API_KEY` | optional | When unset, infracost job skips silently |

#### Pipeline shape

```mermaid
flowchart LR
    PR["PR opened"] --> FMT["fmt"]
    FMT --> VAL["validate"]
    VAL --> P2A["tflint"]
    VAL --> P2B["tfsec<br/>HIGH/CRIT"]
    VAL --> P2C["gitleaks (binary)"]
    VAL --> P2D["terraform-docs"]
    VAL --> P3A["conftest (central pack)"]
    VAL --> P3B["terraform test"]
    VAL --> P4A["checkov<br/>(informational)"]
    VAL --> P4B["infracost<br/>(informational)"]
    VAL --> P4C["examples build"]
    P2A --> GATE{all green?}
    P2B --> GATE
    P2C --> GATE
    P2D --> GATE
    P3A --> GATE
    P3B --> GATE
    P4C --> GATE
    P4A -.->|comment| PR
    P4B -.->|comment| PR
    GATE -- yes --> REVIEW["non-author review"]
    REVIEW --> MERGE["merge to main"]
    classDef inform fill:#fef3c7,stroke:#854d0e,color:#854d0e;
    class P4A,P4B inform;
```

#### Consumer wrapper

`github.com/devotica-labs/terraform-aws-<name>/.github/workflows/ci.yml`:

```yaml
name: CI

on:
  pull_request:
    branches: [main]
  push:
    branches: [main]

permissions:
  contents: write          # required if terraform-docs-auto-update = true
  pull-requests: write
  id-token: write

jobs:
  ci:
    uses: devotica-labs/terraform-shared-config/.github/workflows/terraform-module-ci.yml@v1
    with:
      terraform-version: "1.11.4"
      working-directory: "."
      terraform-docs-auto-update: true
    secrets: inherit
```

> 💡 A copy-pasteable version with every override commented out is at [`examples/module-ci.example.yml`](./examples/module-ci.example.yml).

---

### `terraform-project-ci.yml`

**Type:** Reusable. **Trigger:** `workflow_call`. **Consumed by:** `sample-infra` and every `<client>-infra` project monorepo.

Per-service plan / apply pipeline for service-first project layouts (`vpc/`, `s3/`, `rds/`, …) per Foundation Plan §4.

Plan and apply are separate jobs with separate IAM roles:

- **Plan** uses a read-only role. It runs `terraform plan -input=false -out=tfplan` for every service, writes the plan to the job summary, records the sha256 of each `tfplan` as a job output, and uploads the saved plans as an artifact kept for 1 day.
- **Apply** uses a write role and runs only on push to the default branch or `workflow_dispatch`, never on a pull request. It runs in the GitHub environment named by `environment`, so it waits until a required reviewer approves. It then downloads the saved plan, checks that its sha256 matches the plan job output, and runs `terraform apply -input=false tfplan`. There is no `-auto-approve`: the approval is the environment review of a plan that is already fixed.

A plan made on a pull request is never applied. After merge, the push to main plans again from the merged commit, and that saved plan (shown in the summary of the same run) is the one reviewers approve and apply applies. If the state changes between plan and apply, Terraform refuses the stale plan file and the run fails without changing anything.

#### Inputs

| Input | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `services` | string (JSON array) | ✓ | — | e.g. `'["vpc","s3","rds"]'` — service folders to plan and apply |
| `environment` | string | — | `prod` | Selects `tfvars/<env>.tfvars` and `backend/config.<env>.hcl`, and is the GitHub environment the apply job runs in |
| `plan-role-arn` | string | — | `""` | Read-only OIDC role for the plan job. Falls back to `aws-role-arn` |
| `apply-role-arn` | string | — | `""` | OIDC role for the apply job, trusted only from the GitHub environment. Falls back to `aws-role-arn` |
| `aws-role-arn` | string | — | `""` | **Deprecated.** One role for both jobs, used only when the role above is empty. A warning is written to the job summary when it is used |
| `aws-region` | string | — | `ap-south-1` | |
| `terraform-version` | string | — | `1.11.4` | |
| `run-plan` | bool | — | `true` | Run plan + conftest. The plan job also runs whenever `run-apply` is true |
| `run-apply` | bool | — | `false` | Apply the saved plan in the environment-gated apply job. Has effect only on push to the default branch or `workflow_dispatch` |
| `run-tflint` / `run-tfsec` / `run-checkov` / `run-conftest` / `run-infracost` | bool | — | `true` | Per-job toggles |
| `conftest-policy-ref` | string | — | `v1` | Git ref of `terraform-policies` |
| `conftest-version` | string | — | `0.56.0` | |
| `gitleaks-version` | string | — | `8.18.4` | |

#### Secrets

| Secret | Required | Purpose |
|---|---|---|
| `INFRACOST_API_KEY` | optional | Cost breakdown in the job summary on pull requests — skips silently when unset |

#### Permissions

The workflow sets `contents: read` at the top. Only the `plan` and `apply` jobs add `id-token: write`, to assume their AWS role. No job has any other write permission, so Infracost writes to the job summary instead of commenting on the pull request. The caller must grant at least `contents: read` and `id-token: write`.

#### Pipeline shape

```mermaid
flowchart LR
    EV["PR / push / dispatch"] --> FMT["fmt"]
    EV --> GL["gitleaks (binary)"]
    FMT --> MX{per-service matrix<br/>no AWS access}
    GL --> MX
    MX --> TFL["tflint"]
    MX --> TFS["tfsec<br/>HIGH/CRIT"]
    MX --> CKV["checkov<br/>(informational)"]
    MX --> COST["infracost<br/>(informational)"]
    MX --> PLAN["plan job<br/>plan role<br/>plan -out=tfplan + conftest<br/>sha256 + artifact"]
    PLAN -- "push to main / dispatch<br/>and run-apply=true" --> ENV["GitHub environment<br/>required reviewer"]
    ENV --> APPLY["apply job (per service)<br/>apply role<br/>check sha256<br/>terraform apply tfplan"]
    classDef inform fill:#fef3c7,stroke:#854d0e,color:#854d0e;
    class CKV,COST inform;
```

Concurrency: the plan job uses one group per repo, environment and ref (a newer pull request push cancels the older plan; plans on main are not cancelled). Each apply job uses one group per repo, environment and service with `cancel-in-progress: false`, so two applies of the same service never run at once. GitHub keeps only one waiting run per group: a newer apply run for the same environment and service replaces one that is still waiting for approval, and the older run is cancelled without applying. Its plan would be out of date anyway; the newer run carries its own plan.

Calling this workflow twice with the same `environment` in one workflow run is not supported: both calls would upload a plan artifact with the same name. Use one call per environment and list all its services in `services`.

#### Required GitHub environment setup

Do this in the project repo **before** setting `run-apply: true`. If the environment does not exist, GitHub creates it on the first run **without** any protection.

1. Settings → Environments → New environment, named exactly like the `environment` input (for example `prod`).
2. **Required reviewers:** add at least one person or team. The apply job waits until one of them approves.
3. **Prevent self-review:** on, so the person who pushed the change cannot approve their own deployment.
4. **Deployment branches and tags:** "Selected branches and tags", with only `main`.

IAM roles (created per account, for example by `terraform-bootstrap-template`):

- **Plan role:** read-only for AWS resources. It must not be able to change any infrastructure. It does need to read the state (state bucket and KMS key) and to write the Terraform state lock, because `terraform plan` takes the lock: the DynamoDB lock table, or the lock file in the S3 state bucket when `use_lockfile` is used. Grant write access to the lock only, nothing else.
  Trust `sub` values: both `repo:<org>/<repo>:pull_request` and `repo:<org>/<repo>:ref:refs/heads/main`. The second is needed because the plan after merge runs on main, outside the environment.
- **Apply role:** the permissions needed to change the infrastructure. Trust `sub` value: only `repo:<org>/<repo>:environment:<environment>` (for example `environment:prod`). A job only gets that subject when it runs in that GitHub environment, so the apply role cannot be used from a pull request or from any job that skipped the review.

Both trust policies must compare `token.actions.githubusercontent.com:sub` with `StringEquals` and list complete subjects, with no wildcards (`*` or `?`), and must also require `token.actions.githubusercontent.com:aud` = `sts.amazonaws.com`.

> **Security: use private repos for apply.** Repos that use this workflow to apply must be private. The saved `tfplan` artifact can contain secret values (for example passwords or keys that are inputs or outputs of resources). In a public repo, any signed-in GitHub user can download a workflow artifact while it exists, which is 1 day here.

#### Consumer wrapper

One workflow covers both pull requests and merges:

```yaml
# sample-infra/.github/workflows/terraform.yml
on:
  pull_request:
    branches: [main]
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  id-token: write

jobs:
  terraform_prod:
    uses: devotica-labs/terraform-shared-config/.github/workflows/terraform-project-ci.yml@v2
    with:
      services: '["vpc"]'
      environment: "prod"
      plan-role-arn: "arn:aws:iam::111122223333:role/GitHubActionsTerraformPlan"
      apply-role-arn: "arn:aws:iam::111122223333:role/GitHubActionsTerraformApply"
      run-plan: true
      run-apply: true   # ignored on pull_request
    secrets: inherit
```

> Copy-pasteable version at [`examples/project-ci.example.yml`](./examples/project-ci.example.yml). The account ID `111122223333` is a placeholder.

#### Migrating from `aws-role-arn`

1. Create the plan and apply roles described above, and the GitHub environment with a required reviewer.
2. Replace `aws-role-arn:` with `plan-role-arn:` and `apply-role-arn:`.
3. Merge the separate plan and apply caller workflows into one that runs on `pull_request`, `push` to main and `workflow_dispatch`. `run-plan: false` with `run-apply: true` now still plans first, because apply only applies a saved plan.

If you keep only `aws-role-arn` for now, both jobs use it and each prints a deprecation warning. The apply job now runs in the GitHub environment, so its OIDC subject changes to `repo:<org>/<repo>:environment:<environment>`; add that subject to the old role's trust policy or the apply job cannot assume it.

---

### `terraform-module-release.yml`

**Type:** Reusable. **Trigger:** `workflow_call`. **Consumed by:** every `devotica-labs/terraform-aws-*` module repo via a thin `release.yml` wrapper triggered on push to `main`.

Replaces the duplicated release pipeline that used to live inline in every module repo.

#### Pipeline

```
push to main
   ↓
release-please opens / updates release PR (Conventional Commits → version + CHANGELOG)
   ↓ (PR merged)
GitHub Release created · vX.Y.Z tag pushed
   ↓
cosign keyless-sign tag (Sigstore Fulcio + Rekor transparency log)
   ↓
CycloneDX SBOM generated for the module
   ↓
Both artifacts attached to the GitHub Release
   ↓
Floating v<MAJOR> tag force-moved to the new release
```

#### Inputs

| Input | Default | Purpose |
|---|---|---|
| `release-type` | `terraform-module` | release-please release-type |
| `release-please-config-file` | `.github/release-please-config.json` | release-please config |
| `release-please-manifest-file` | `.github/release-please-manifest.json` | release-please manifest |
| `cosign-installer-version` | `v3` | `sigstore/cosign-installer` (informational; SHA-pinned in workflow) |
| `retag-floating-major` | `true` | Force-move `v<MAJOR>` after publish |

#### Permissions required at the wrapper

```yaml
permissions:
  contents: write       # create releases, tag, force-move floating tag
  pull-requests: write  # release-please opens release PRs
  id-token: write       # cosign keyless OIDC signing (Fulcio)
```

#### Consumer wrapper

```yaml
# terraform-aws-vpc/.github/workflows/release.yml
name: release

on:
  push:
    branches: [main]

permissions:
  contents: write
  pull-requests: write
  id-token: write

jobs:
  release:
    uses: devotica-labs/terraform-shared-config/.github/workflows/terraform-module-release.yml@v1
    secrets: inherit
```

---

### `terraform-drift.yml`

**Type:** Reusable. **Trigger:** `workflow_call`. **Consumed by:** `sample-infra` and every `<client>-infra` repo via a thin wrapper triggered on `schedule: cron`.

Daily drift detection — runs `terraform plan -detailed-exitcode` per service per environment. Exit code `2` (drift detected) opens a GitHub issue and fails the workflow run so it surfaces on the repo dashboard.

#### Inputs

| Input | Type | Required | Default | Purpose |
|---|---|---|---|---|
| `services` | string (JSON array) | ✓ | — | e.g. `'["vpc","s3","rds"]'` |
| `environment` | string | ✓ | — | Target env — must match an existing `tfvars/<env>.tfvars` |
| `aws-role-arn` | string | ✓ | — | OIDC IAM role |
| `aws-region` | string | — | `ap-south-1` | |
| `terraform-version` | string | — | `1.11.4` | Must match the apply path |
| `open-issue-on-drift` | bool | — | `true` | Open a GitHub issue on exit code 2 |
| `fail-on-drift` | bool | — | `true` | Fail the run on drift (visible on dashboard) |

#### Permissions required at the wrapper

```yaml
permissions:
  id-token: write   # OIDC into target AWS account
  contents: read
  issues: write     # open drift issue
```

#### Consumer wrapper

```yaml
# sample-infra/.github/workflows/drift.yml
name: drift

on:
  schedule:
    - cron: "0 4 * * *"   # 04:00 UTC daily
  workflow_dispatch:        # manual ad-hoc trigger

permissions:
  id-token: write
  contents: read
  issues: write

jobs:
  drift_sandbox:
    uses: devotica-labs/terraform-shared-config/.github/workflows/terraform-drift.yml@v1
    with:
      services: '["vpc"]'
      environment: "sandbox"
      aws-role-arn: ${{ vars.AWS_OIDC_ROLE_ARN }}
    secrets: inherit
```

---

## Tool configs

Workflow files are only half the story. The other half is the canonical tool configuration that every repo should drop into its root.

| Path | Drop into consumer repo as | Purpose |
|---|---|---|
| [`pre-commit/.pre-commit-config.yaml`](./pre-commit/.pre-commit-config.yaml) | `.pre-commit-config.yaml` | Local pre-commit hooks — fmt, validate, tflint, gitleaks |
| [`tflint/.tflint.hcl`](./tflint/.tflint.hcl) | `.tflint.hcl` | tflint AWS plugin + tagging enforcement |
| [`terraform-docs/.terraform-docs.yml`](./terraform-docs/.terraform-docs.yml) | `.terraform-docs.yml` | terraform-docs config — generates README inputs/outputs |
| [`checkov/.checkov.yaml`](./checkov/.checkov.yaml) | `.checkov.yaml` | Checkov skip list (informational mode by default) |
| [`.editorconfig`](./.editorconfig) | `.editorconfig` | Whitespace / line-ending baseline |

> Treat this repo as the source of truth. When you need to tighten a rule, update the file here first, then bump consumers' `@v1` reference (or rely on the floating `v1` tag picking up automatically). Drift between consumer-side copies and this canonical version is caught at PR time by the `fmt`, `tflint`, and `terraform-docs` jobs.

---

## Versioning policy

This repo follows [SemVer](https://semver.org) via Git tags. Consumers pin to a major version:

| Pin form | Behaviour |
|---|---|
| `@v1` (recommended) | Auto-tracks the latest `v1.x.y`. The `release.yml` workflow force-moves this floating tag on every release |
| `@v1.2.0` (exact) | Use only when chasing a regression — pin, fix, then return to `@v1` |
| `@main` | **Not supported.** Don't pin to floating refs |

What triggers each kind of bump:

| Bump | Triggered by |
|---|---|
| **Major** (`v1.x.y` → `v2.0.0`) | Removing a workflow input · changing default behaviour in a way consumers can break on · raising the minimum Terraform version |
| **Minor** (`v1.1.0` → `v1.2.0`) | Adding a new optional input · adding a new job · adding a new reusable workflow file |
| **Patch** (`v1.1.0` → `v1.1.1`) | Bumping a SHA-pinned action · tightening a non-default rule · doc-only changes |

Conventional Commits drive this. `feat:` → minor, `fix:` → patch, `feat!:` (or footer `BREAKING CHANGE:`) → major.

---

## Releases

| Tag | Date | Highlights |
|---|---|---|
| **`v1.1.0`** *(merged, awaiting release-please tag)* | 2026-05-08 | New reusable workflows: [`terraform-drift.yml`](./.github/workflows/terraform-drift.yml) and [`terraform-module-release.yml`](./.github/workflows/terraform-module-release.yml) (cosign + CycloneDX SBOM + auto-retag). Self-CI [`meta-ci.yml`](./.github/workflows/meta-ci.yml). New inputs `examples-build-targets` and `terraform-test-files` make the module-CI matrices configurable. Plus PR template and governance metadata. Backwards-compatible — every change adds optional surface |
| `v1.0.2` | 2026-05-08 | Unblock org consumers — gitleaks switched to OSS binary (no paid license) · `infracost` truly informational (skips silently when `INFRACOST_API_KEY` unset) · new `terraform-docs-auto-update` mode pushes regenerated README to PR branch |
| `v1.0.1` | 2026-05-07 | Corrected broken SHA pins for checkov, gitleaks, infracost actions |
| `v1.0.0` | 2026-05-04 | Initial scaffold — `terraform-module-ci.yml` + `terraform-project-ci.yml`, canonical `tflint`/`checkov`/`pre-commit`/`terraform-docs` configs |

See [CHANGELOG.md](./CHANGELOG.md) for the full release-please-generated history.

---

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md). External pull requests are not accepted at this time; please file issues for bug reports and feature requests.

---

## Governance

| File | Purpose |
|---|---|
| [`LICENSE`](./LICENSE) | Apache-2.0 |
| [`SECURITY.md`](./SECURITY.md) | Vulnerability reporting (`security@devotica.com`) + supported-versions policy |
| [`CODE_OF_CONDUCT.md`](./CODE_OF_CONDUCT.md) | Contributor Covenant 2.1 — `conduct@devotica.com` for reports |
| [`CONTRIBUTING.md`](./CONTRIBUTING.md) | Workflow rules, Conventional Commit conventions, release process |
| [`CHANGELOG.md`](./CHANGELOG.md) | release-please-managed history (don't edit by hand) |
| [`.github/CODEOWNERS`](./.github/CODEOWNERS) | Default reviews → `@cloud-leads`; workflows → `@cloud-leads + @security` |
| [`.github/dependabot.yml`](./.github/dependabot.yml) | Weekly GitHub Actions SHA refresh, Mon 09:00 IST |
| [`.github/PULL_REQUEST_TEMPLATE.md`](./.github/PULL_REQUEST_TEMPLATE.md) | What & why · behaviour change · tested how · checklist |

---

## License

Apache-2.0. See [LICENSE](./LICENSE).
