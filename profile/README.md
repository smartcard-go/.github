# smartcard-go

Smart cards from Go, without cgo, on macOS, Linux and Windows.

| Repository | What it is |
|---|---|
| [pcsc](https://github.com/smartcard-go/pcsc) | The transport: readers, connections, transactions, and a PC/SC service in memory for tests. Also the `pcsc` command, to check a reader and card. |
| iso7816 *(next)* | Commands and responses as ISO 7816-4 defines them, and BER-TLV, over any transport. |
| piv *(after)* | The PIV card application of NIST SP 800-73: certificates, PINs, and keys on the card as Go signers. Also the `piv` command, and a PIV card in memory for tests. |

Each layer knows only the one below it: `pcsc` moves bytes, `iso7816` knows
what a command is, and `piv` knows what a PIV card does with it.

## How the repositories work

- **Releases** are tags, made with `make release`, and published by
  GoReleaser with build provenance:
  `gh attestation verify <file> --owner smartcard-go`.
- **CI** is shared: each repository calls the workflows in
  [.github](https://github.com/smartcard-go/.github).
- **Dependencies** are kept current by Renovate, under one policy in
  [renovate-config](https://github.com/smartcard-go/renovate-config).
- **The git repositories use SHA-256** object IDs.
