# 0021 — teddav

| | |
|-|-|
| Attestation | [0021_teddav_attestation.md](./0021_teddav_attestation.md) |
| Signature | [0021_teddav_attestation.md.sig](./0021_teddav_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:NgBzyPuU/PBjZ5vxK+DPd8lfPwQnj/NpoqXSdIb+Qjo` |
| Where to get it | <https://github.com/teddav.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/teddav.keys | sed 's/^/teddav /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I teddav -n file \
  -s 0021_teddav_attestation.md.sig < 0021_teddav_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
