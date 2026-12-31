# redcell-io-platform-workflows

Reusable GitHub Actions workflows (`workflow_call`) shared by services in this
organization. Each one does one job in the path from a merged commit to a
running deployment: test, build and sign, promote.

Callers pin a release tag, not a branch or a commit SHA. From `v1.2`, the signature checks only accept images built while calling a `v*` release tag. For example:

```yaml
uses: redcell-io-org/redcell-io-platform-workflows/.github/workflows/ci-python.yml@v1.3
```

A released tag (`v1`, `v1.1`, `v1.2`, ...) is never moved or deleted (enforced by
a tag ruleset). A change to a workflow ships as a new tag, so callers only
pick up changes by bumping the tag they pin.

## Releases

| Tag | Adds | Caller changes needed |
|---|---|---|
| `v1` | `ci-python`, `build-image` (build, push, keyless sign, SBOM and provenance), `promote-dev` | — |
| `v1.1` | `ci-python`: optional `requirements-file` (pip cache) and `lint-command`; concurrency per Python version; this repo's `self-test` | none (new inputs default to off) |
| `v1.2` | image signature verification after signing (gate 1) and before promotion (gate 2); third-party actions pinned to commit SHAs; cosign version pinned; Dependabot | grant `packages: read` to the job calling `promote-dev.yml`; `image-name` must be `ghcr.io/redcell-io-org/<your repo>`; call by release tag |
| `v1.3` | `image-name` (`build-image.yml`, `promote-dev.yml`) and `service` (`promote-dev.yml`) become optional, derived from the calling repository when empty; `build-image.yml` adds the OCI source label; `promote-dev.yml` onboards a new service onto `dev` automatically from the gitops repo's `templates/service/`, instead of only failing | an explicit `service` must now also match `^[a-z][a-z0-9-]*[a-z0-9]$` and be at most 55 characters (the same rule applied to a derived name, since the name flows into gitops paths and, later, Kubernetes namespaces) — `redcell-io-demo-service`, which passes `service: demo`, already satisfies this |

Use the latest release (`v1.3`) for new services.

## `ci-python.yml`

Runs the test suite for a Python service.

**Inputs**
- `python-version` (default `3.12`)
- `runs-on` (default `ubuntu-latest`)
- `test-command` (default `python -m unittest discover -s tests -v`)
- `requirements-file` (default `""`) — when set, dependencies are installed
  from this file and `setup-python`'s pip cache is keyed on it. When empty,
  there is no install step and no cache, so callers that don't set it are
  unaffected.
- `lint-command` (default `""`) — when set, this command runs before the
  tests. When empty, the lint step is skipped.

**Secrets:** none.

**Outputs:** none.

A caller on `@v1.1` or later that passes only `python-version` behaves exactly as
before `v1.1`; the new inputs are additive and default to off.

## `build-image.yml`

Builds a container image, pushes it to GHCR, signs it keylessly with cosign,
and reports the digest.

**Inputs**
- `image-name` (default `""`, optional from `v1.3`): must be
  `ghcr.io/redcell-io-org/<repo>`, where `<repo>` is **the calling
  repository's own name** (for example
  `ghcr.io/redcell-io-org/redcell-io-demo-service`). From `v1.2`, gates 1
  and 2 derive the expected caller repository from this name and fail
  otherwise. **From `v1.3`:** when left empty, it's derived as
  `ghcr.io/<owner>/<repo>` (lowercased) from the calling repository. An
  explicit value is kept for compatibility, but must equal that derived
  value; a mismatch fails immediately with a clear error instead of later
  at gate 1. An existing caller that already passes the matching value is
  unaffected.
- `runs-on` (default `ubuntu-latest`)

**Secrets:** none (uses the job's built-in `GITHUB_TOKEN`).

**Permissions the caller must grant this job:** `contents: read`,
`packages: write` (push to GHCR) and `id-token: write` (the short-lived OIDC
identity used for keyless signing). Without `id-token: write`, signing fails.

**Outputs**
- `digest` — the image digest, `sha256:<64 hex>`. The image is tagged with
  the full commit SHA for people to read, but every deployment should refer
  to it by digest.

**Gate 1 — verify right after signing.** As soon as the image is signed,
this workflow runs `cosign verify` against it with the policy below, so a
signing or configuration fault is caught immediately, in the same run.

**OCI source label (`v1.3`).** Every build adds
`org.opencontainers.image.source=https://github.com/<owner>/<repo>` to the
image (the `docker/build-push-action@v7.4.0` `labels` input), so the image
links back to the repository that built it.

## `promote-dev.yml`

Opens a pull request against a GitOps repository that sets the image digest
for one service and environment.

**Inputs**
- `service` (default `""`, optional from `v1.3`) — when empty, derived as
  the calling repository's name without the `redcell-io-` prefix (for
  example `redcell-io-demo-service` derives `demo`). An explicit value
  always wins.
- `image-name` (default `""`, optional from `v1.3`) — when empty, derived
  as `ghcr.io/<owner>/<repo>` (lowercased) from the calling repository. An
  explicit value is kept for compatibility, but must equal that derived
  value; a mismatch fails immediately in `resolve` with a clear error
  instead of later at gate 2.
- `digest` (required)
- `gitops-repo` (required) — for example `<org>/<gitops-repo>`
- `environment` (default `dev`)

**Secrets**
- `GITOPS_TOKEN` (required) — a token with contents and pull-requests write
  access on the target GitOps repo, scoped to that repo only.

**Permissions the caller must grant this job:** `contents: read` and
`packages: read`. `packages: read` lets the job log in to GHCR (with the
run's own `GITHUB_TOKEN`, not `GITOPS_TOKEN`) to verify the image's
signature, which works even on a brand-new service whose package is still
private.

**Name resolution (`v1.3`).** A small `resolve` job runs first: it checks
that `environment` is one of `dev`, `staging` or `prod`; derives the names
above when empty; and validates the `service` name — whether it was passed
explicitly or derived — against `^[a-z][a-z0-9-]*[a-z0-9]$` with a length
limit that keeps `<service>-staging` within the 63-character Kubernetes
name limit (checked regardless of the `environment` being promoted right
now, so a name that passes today keeps working once staging and prod
exist). An invalid `environment` or `service` stops the run here, before
the `promote` job starts and before anything is checked out or written.
`resolve`'s outputs (`service`, `image-name`, and `repo`, the lowercased
calling repository name) feed both the `promote` job's `concurrency` group
and its steps — job-level `concurrency` is evaluated before any step runs,
so it cannot read a step output directly; this is why name resolution has
to happen in an earlier job rather than a step of `promote` itself.

**Gate 2 — verify before any gitops edit.** Before touching the gitops
repository, this workflow installs cosign and runs `cosign verify` against
`image-name@digest` with the policy below. If verification fails, nothing
is pushed and no pull request is opened.

**Onboarding (`v1.3`).** After checking out the gitops repository, if
`services/<service>/overlays/<environment>` does not exist:
- **`environment` isn't `dev`, or `templates/service/{base,overlays/dev}`
  is missing or incomplete in the gitops repo:** the workflow fails clearly,
  with an error naming the missing overlay and pointing at the platform
  team's service onboarding procedure, exactly as before `v1.3`.
- **Otherwise** it first checks (using `GITOPS_TOKEN`) whether an open pull
  request already exists in the gitops repo with a head branch starting with
  `onboard/<service>-dev-`. If one does, it prints that pull request's URL as
  a notice and finishes successfully without writing anything, so onboarding
  never opens two PRs for the same service while one is pending review. If
  none does, it copies the template into `services/<service>/`, replaces the
  `__SERVICE__` and `__REPO__` placeholders, pins `overlays/dev`'s image to
  the verified digest, and opens an **onboarding pull request** (branch
  `onboard/<service>-dev-<run id>-<run attempt>`, title
  `onboard <service> to dev: <digest>`) instead of failing.

If the overlay already exists, the workflow first checks that the overlay's
current `images: name: app` `newName` equals the resolved `image-name` for
this caller. If it doesn't, the service name in gitops already belongs to a
different repository's image, and the run fails with a clear error instead
of silently repointing another service's deployment at this caller's image.
Otherwise the behaviour is the unchanged one-line promotion below.

If the overlay is missing on `dev` but `services/<service>/` already exists
(for example a previous onboarding that was only partly done by hand), the
workflow fails clearly instead of copying the template into it, which would
otherwise produce a nested `base/base` and other broken paths; onboard the
service by hand instead (the platform team's onboarding runbook).

**Outputs:** none. The result is a pull request:
- branch: `promote/<service>-<environment>-<run id>-<run attempt>`
- title: `promote <service> to <environment>: <digest>`
- body: the source commit SHA and the workflow run URL
- scope: exactly one file, the target overlay's `kustomization.yaml`

If the overlay already has this digest, the run ends successfully with no pull request.

A human reviews and merges that pull request; this workflow never merges.

## The image verification policy

`build-image.yml` (gate 1) and `promote-dev.yml` (gate 2) both run the same
`cosign verify` policy, written directly in each workflow (never taken from
a caller input, so a caller can't weaken it):

- issuer: `https://token.actions.githubusercontent.com`
- signer identity (anchored regexp):
  `^https://github\.com/redcell-io-org/redcell-io-platform-workflows/\.github/workflows/build-image\.yml@refs/tags/v[0-9]+(\.[0-9]+)*$`
- caller repository: `redcell-io-org/<repo>`, derived from the image name
  `ghcr.io/redcell-io-org/<repo>`

This proves the image was built by this shared build workflow, at a
released tag, for that specific service. The same policy also runs as gate
3, inside `redcell-io-gitops`'s `validate.yml`, in its required
`kustomize-build` check, so no gitops change can merge an unverified image.

The identity is this repository's `build-image.yml` (not the caller's
workflow) because Sigstore builds the certificate identity from the OIDC
`job_workflow_ref` claim, which names the called reusable workflow. The
caller is checked separately through the `repository` claim
(`--certificate-github-workflow-repository`).

## Pinning

Every third-party action (`actions/checkout`, `actions/setup-python`,
`docker/setup-buildx-action`, `docker/login-action`,
`docker/build-push-action`, `sigstore/cosign-installer`) is pinned to a
40-character commit SHA, resolved from that action's current major release
in its official repository, with a `# vX.Y.Z` comment for people to read.
`cosign` itself is pinned through the installer's `cosign-release` input.
This repo's own workflows are versioned with immutable tags (`v1`, `v1.1`,
`v1.2`, ...) instead, protected by a tag ruleset that blocks moving or deleting `v*` tags.

## Dependabot

`.github/dependabot.yml` checks the `github-actions` ecosystem weekly and
opens one grouped pull request for all updated actions. Its PRs follow this
repo's normal ruleset (one approval from someone other than the last
pusher).

## `self-test.yml`

Runs on every pull request and on push to `main` in this repo only (it is
not a reusable workflow). It parses every workflow file under
`.github/workflows/` with PyYAML, then runs
[`actionlint`](https://github.com/rhysd/actionlint) (downloaded pinned, with
its checksum verified) against them. The job is named `actionlint`, so it
can be required as a status check on this repo's own pull requests.
