# 0019 — Olaf van Wijk

| | |
|-|-|
| Attestation | [0019_olaf_van_wijk_attestation.md](./0019_olaf_van_wijk_attestation.md) |
| Signature | [0019_olaf_van_wijk_attestation.md.sig](./0019_olaf_van_wijk_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace `file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:Yuk4fA6WFotW+vwzPR45AuW5oqAxoSoBgho3yHMRK2Q` |
| Where to get it | <https://github.com/ovanwijk.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/ovanwijk.keys | sed 's/^/ovanwijk /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I ovanwijk -n file \
  -s 0019_olaf_van_wijk_attestation.md.sig < 0019_olaf_van_wijk_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed signers. The second one must report a good signature made with the key above.
