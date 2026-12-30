# 0020 — Soham Zemse

| | |
|-|-|
| Attestation | [0020_soham_zemse_attestation.md](./0020_soham_zemse_attestation.md) |
| Signature | [0020_soham_zemse_attestation.md.sig](./0020_soham_zemse_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:mWUtlawCRNId1aLFheHAFqMO/BnMXi3YULpevsWcLsI` |
| Where to get it | <https://github.com/zemse.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/zemse.keys | sed 's/^/zemse /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I zemse -n file \
  -s 0020_soham_zemse_attestation.md.sig < 0020_soham_zemse_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
