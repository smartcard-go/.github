# .github

What every smartcard-go repository shares.

- `.github/workflows/go-ci.yaml` and `go-release.yaml`: the CI and release of
  a Go module, which each repository calls from its own workflows. The
  repository provides the Makefile targets `generate`, `vet` and `licenses`
  and a `tools/go.mod`; one with binaries also `notices` and a
  `.goreleaser.yaml`, and a library calls the release with
  `goreleaser: false`, for a release with generated notes only.
- `SECURITY.md` and the issue forms: the defaults for any repository without
  its own.
- `profile/README.md`: the page at <https://github.com/smartcard-go>.

A repository calls the shared CI like this, pinned to a tag of this one:

```yaml
jobs:
  ci:
    uses: smartcard-go/.github/.github/workflows/go-ci.yaml@v1.0.0
```

A check inside a called workflow is named after both jobs, such as
`ci / test (ubuntu-latest)`, which is the name a ruleset must require.
