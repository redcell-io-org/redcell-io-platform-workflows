# redcell-io-platform-workflows

Reusable GitHub Actions workflows (`workflow_call`) shared by services in this
organization. Each one does one job in the path from a merged commit to a
running deployment: test, build and sign, promote.

Callers pin a released tag, for example:

```yaml
uses: redcell-io-org/redcell-io-platform-workflows/.github/workflows/ci-python.yml@v1
```

A released tag (`v1`, `v2`, ...) is never moved. A change to a workflow ships
as a new tag, so callers only pick up changes by bumping the tag they pin.

## `ci-python.yml`

Runs the test suite for a Python service.

**Inputs**
- `python-version` (default `3.12`)
- `runs-on` (default `ubuntu-latest`)
- `test-command` (default `python -m unittest discover -s tests -v`)

**Secrets:** none.

**Outputs:** none.

## `build-image.yml`

Builds a container image, pushes it to GHCR, signs it keylessly with cosign,
and reports the digest.

**Inputs**
- `image-name` (required) — for example `ghcr.io/<org>/<service>`
- `runs-on` (default `ubuntu-latest`)

**Secrets:** none (uses the job's built-in `GITHUB_TOKEN`).

**Outputs**
- `digest` — the image digest, `sha256:<64 hex>`. The image is tagged with
  the full commit SHA for people to read, but every deployment should refer
  to it by digest.

## `promote-dev.yml`

Opens a pull request against a GitOps repository that sets the image digest
for one service and environment.

**Inputs**
- `service` (required)
- `image-name` (required)
- `digest` (required)
- `gitops-repo` (required) — for example `<org>/<gitops-repo>`
- `environment` (default `dev`)

**Secrets**
- `GITOPS_TOKEN` (required) — a token with contents and pull-requests write
  access on the target GitOps repo, scoped to that repo only.

**Outputs:** none. The result is a pull request:
- branch: `promote/<service>-<environment>-<run id>-<run attempt>`
- title: `promote <service> to <environment>: <digest>`
- body: the source commit SHA and the workflow run URL
- scope: exactly one file, the target overlay's `kustomization.yaml`

A human reviews and merges that pull request; this workflow never merges.
