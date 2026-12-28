# 0017 — Gaylord Warner

| | |
|-|-|
| Attestation | [0017_gaylord_warner_attestation.md](./0017_gaylord_warner_attestation.md) |
| Signature | [0017_gaylord_warner_attestation.md.sig](./0017_gaylord_warner_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:au0nQj32NoeEA5xBO+9EeiNTU0ODzdl7Sg6t8qFXsTY` |
| Where to get it | <https://github.com/guelowrd.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/guelowrd.keys | sed 's/^/guelowrd /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I guelowrd -n file \
  -s 0017_gaylord_warner_attestation.md.sig < 0017_gaylord_warner_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
