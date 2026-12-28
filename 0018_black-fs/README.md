# 0018 — Furkan Sevim (black-fs)

| | |
|-|-|
| Attestation | [0018_black-fs_attestation.md](./0018_black-fs_attestation.md) |
| Signature | [0018_black-fs_attestation.md.sig](./0018_black-fs_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace `file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | ED25519 `SHA256:1vM6nsdNYMYzjxNtIgJU2WH2j3TuRjG4izGTyj7KGs4` |
| Where to get it | <https://github.com/black-fs.keys> |

Run these two commands in this folder:

```bash
curl -s https://github.com/black-fs.keys | sed 's/^/black-fs /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I black-fs -n file \
  -s 0018_black-fs_attestation.md.sig < 0018_black-fs_attestation.md
```

The first one writes every SSH key of that GitHub account to a list of allowed signers. The second one must report a good signature made with the key above.
