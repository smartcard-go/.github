# .github

Organization-wide defaults and reusable workflows shared by `smartcard-go`
repositories.

- `.github/workflows/go-ci.yaml`: reusable Go CI (`go test -race`, `go mod tidy -diff`,
  cross-OS `go vet`, `golangci-lint`, and weekly `govulncheck`). Works both with
  repositories that provide `tools/go.mod` + Makefile targets (`generate`, `vet`,
  `licenses`) and with minimal Go modules. Supports optional `test-os`, `cgo`,
  `apt-packages`, and `run-lint` inputs.
- `.github/workflows/go-release.yaml`: reusable GoReleaser v2 release workflow
  with SLSA build provenance (`gh attestation verify <file> --owner smartcard-go`),
  or notes-only GitHub releases for pure libraries (`goreleaser: false`).
- `SECURITY.md`, `.github/ISSUE_TEMPLATE/`, and `.github/pull_request_template.md`:
  default community health files for repositories without their own.
- `profile/README.md`: the organization landing page at
  <https://github.com/smartcard-go>.

## Calling the shared CI

Pin to a release tag of this repository (Renovate automatically keeps tags
current):

```yaml
jobs:
  ci:
    uses: smartcard-go/.github/.github/workflows/go-ci.yaml@v1.2.0
```

A check inside a called workflow is named after both jobs, such as
`ci / test (ubuntu-latest)`, which is the name a repository ruleset must
require.
