# smartcard-go

Smart cards, FIDO2 security keys, and hardware-backed cryptography in idiomatic
Go for Linux, macOS, and Windows.

## Architecture

Each layer depends only on the layers beneath it, and every core library ships
an in-memory virtual card or authenticator (`pcsctest`, `hidtest`, `pivtest`,
`ctaptest`, `openpgptest`) so downstream tools can be tested end-to-end without
physical hardware.

### Transports & Secure Channels

| Repository | Description |
|---|---|
| [pcsc](https://github.com/smartcard-go/pcsc) | Cgo-free PC/SC smart card transport on Linux, macOS, and Windows, plus `pcsctest` and the `pcsc` CLI. |
| [hid](https://github.com/smartcard-go/hid) | Cgo-free cross-platform USB HID transport with `hidtest`. |
| [iso7816](https://github.com/smartcard-go/iso7816) | ISO/IEC 7816-4 command/response APDUs, command chaining, `GET RESPONSE`, and BER-TLV. Zero dependencies, no cgo. |
| [scp](https://github.com/smartcard-go/scp) | GlobalPlatform SCP03 and SCP11a/b/c secure channels over `iso7816`. |
| [vpcd](https://github.com/smartcard-go/vpcd) | Virtual smart card (`ifd-vpcd`) mTLS bridge, PIV APDU policy filter, and remote PC/SC relay. |

### Card Applications & Cryptography

| Repository | Description |
|---|---|
| [piv](https://github.com/smartcard-go/piv) | NIST SP 800-73-5 PIV SDK, `piv` CLI, and `pivtest` virtual card. No cgo. |
| [ctap](https://github.com/smartcard-go/ctap) | FIDO CTAP1 (U2F) and CTAP 2.0–2.3 (including PQC ML-DSA and `ctaptest`) over USB HID and ISO 7816-4 NFC. |
| [webauthn](https://github.com/smartcard-go/webauthn) | W3C WebAuthn Level 3 client and Relying Party verifier (PRF/`hmac-secret`, `largeBlob`, ML-DSA). |
| [openpgp](https://github.com/smartcard-go/openpgp) | OpenPGP Smart Card 3.4 SDK, `openpgptest` emulator, and `openpgp` CLI. |
| [cms](https://github.com/smartcard-go/cms) | RFC 5652 CMS `SignedData` and `EnvelopedData` (stdlib only, no cgo). |
| [smime](https://github.com/smartcard-go/smime) | RFC 8551 S/MIME signing and encryption backed by hardware `crypto.Signer` / `crypto.Decrypter`. |
| [pdf](https://github.com/smartcard-go/pdf) | ISO 32000-2 PDF SDK and CLI (Go 1.27 generic methods): view, edit, AES-256/128 & `Adobe.PubSec` encryption, and CMS / PAdES `crypto.Signer` signatures. |
| [jpeg2000](https://github.com/smartcard-go/jpeg2000) | Pure-Go JPEG 2000 (ISO/IEC 15444-1) decoder for PIV facial images. |

### System Integration Modules

| Repository | Description |
|---|---|
| [pkcs11](https://github.com/smartcard-go/pkcs11) | Go 1.27 PKCS#11 v3.2 provider framework (`.so`/`.dylib`/`.dll`), persistent `filetoken`, RFC 7512 `uri`, and v3.2/v2.40 `client`. |
| [piv-pkcs11](https://github.com/smartcard-go/piv-pkcs11) | Vendor-neutral PKCS#11 v3.2 shared module and `p11-kit` descriptor for any SP 800-73-5 PIV card. |
| [yubikey-pkcs11](https://github.com/smartcard-go/yubikey-pkcs11) | PKCS#11 v3.2 shared module for YubiKey PIV (RSA, ECDSA, Ed25519, X25519, ML-DSA, ML-KEM). |
| [ssh-sk-provider](https://github.com/smartcard-go/ssh-sk-provider) | OpenSSH Security Key provider (`SSH_SK_PROVIDER`) over USB HID & NFC with parallel multi-key touch racing. |
| [pam-smartcard](https://github.com/smartcard-go/pam-smartcard) | Cross-platform Linux-PAM & macOS OpenPAM module (thin C99 shim + hardened Go daemon + CLI) for FIDO2 and PIV. |

### CLIs, Agents & Plugins

| Repository | Description |
|---|---|
| [yubikey](https://github.com/smartcard-go/yubikey) | YubiKey SDK and CLI for PIV (ML-DSA/ML-KEM), FIDO2, OpenPGP, OATH, Management, and SCP03/SCP11. |
| [fido2](https://github.com/smartcard-go/fido2) | Vendor-neutral FIDO2 / CTAP 2.0–2.3 CLI over USB HID and NFC. |
| [piv-pki](https://github.com/smartcard-go/piv-pki) | PKI and CA toolchain for issuing, renewing, and verifying PIV certificates, CHUIDs, and Security Objects. |
| [piv-ssh-agent](https://github.com/smartcard-go/piv-ssh-agent) | Pure-Go SSH agent backed by any PIV card with reader pinning. |
| [piv-gitsign](https://github.com/smartcard-go/piv-gitsign) | Git commit and tag signing (`gpg.format = x509`) with any PIV card. |
| [age-plugin-piv](https://github.com/smartcard-go/age-plugin-piv) | `age` encryption plugin for PIV key management keys. |
| [age-plugin-fido2](https://github.com/smartcard-go/age-plugin-fido2) | Post-quantum `age` encryption plugin using FIDO2 `hmac-secret` and ML-KEM-768 + P-256. |
| [epost](https://github.com/smartcard-go/epost) | SMTP email CLI with PIV-backed S/MIME signing and encryption. |
| [bitwarden](https://github.com/smartcard-go/bitwarden) | Pure-Go Bitwarden client/server CLI with Connect-RPC v2, Unix peer-credential auth, and FIDO2 PRF. |

### Shared Foundations & Packaging

| Repository | Description |
|---|---|
| [clikit](https://github.com/smartcard-go/clikit) | Shared Cobra completions, terminal I/O, X.509/CRL/OCSP revocation, rendering, and APDU tracing helpers. |
| [daemonkit](https://github.com/smartcard-go/daemonkit) | Hardened Unix socket peer-credential IPC, `memguard`/`runtime/secret` enclaves, Connect-RPC v2 auth, and screen-lock watchers. |
| [homebrew-tap](https://github.com/smartcard-go/homebrew-tap) | Homebrew formulas for all `smartcard-go` CLIs and native modules (`brew tap smartcard-go/tap`). |
| [.github](https://github.com/smartcard-go/.github) | Shared GitHub Actions CI/release workflows, issue templates, and security policy. |
| [renovate-config](https://github.com/smartcard-go/renovate-config) | Organization-wide Renovate policy with 3-day supply-chain cooldown, OSV alerts, and tiered automerge. |

## How the repositories work

- **Releases** are published from git tags with SLSA build provenance attestations:
  `gh attestation verify <file> --owner smartcard-go`.
- **Homebrew**: install CLIs and modules via `brew tap smartcard-go/tap`.
- **CI** is shared through reusable workflows in [.github](https://github.com/smartcard-go/.github).
- **Dependencies** are kept current by Renovate under one supply-chain policy in
  [renovate-config](https://github.com/smartcard-go/renovate-config), with
  weekly `govulncheck` scans and SHA-pinned GitHub Actions.
- **Security** vulnerabilities are reported privately via GitHub Security
  Advisories — see [SECURITY.md](https://github.com/smartcard-go/.github/blob/main/SECURITY.md).
