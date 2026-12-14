## Summary

-

## Verification

- [ ] `go test -race ./...` passes
- [ ] Cross-platform `go vet` passes (`make vet`)
- [ ] No vendor-specific lock-in introduced into vendor-neutral packages (`piv`, `ctap`, `fido2`, `piv-pkcs11`, `ssh-sk-provider`, `pam-smartcard`)
- [ ] Sensitive values (PINs, keys, tokens) are wiped promptly and never logged
