# 0022 — pardis-toolabi

| | |
|-|-|
| Attestation | [0022_pardis-toolabi_attestation.md](./0022_pardis-toolabi_attestation.md) |
| Signature | [0022_pardis-toolabi_attestation.md.sig](./0022_pardis-toolabi_attestation.md.sig) |

## Checking the signature

The attestation is signed with an SSH key, with `ssh-keygen -Y sign` and the namespace
`file`. The signature is detached: it is the `.sig` file.

| | |
|-|-|
| Key | RSA 4096 `SHA256:DGStklLr+MqcqIFfmss3/0xNO1pIDdagq1C8uPDQmFA` |
| Where to get it | <https://api.github.com/users/pardis-toolabi/ssh_signing_keys> |

The key is a signing key of that GitHub account, so it is not in
<https://github.com/pardis-toolabi.keys>, which lists only authentication keys.

Run these two commands in this folder:

```bash
curl -s https://api.github.com/users/pardis-toolabi/ssh_signing_keys | grep -o 'ssh-[^"]*' | sed 's/^/pardis-toolabi /' > allowed_signers
ssh-keygen -Y verify -f allowed_signers -I pardis-toolabi -n file \
  -s 0022_pardis-toolabi_attestation.md.sig < 0022_pardis-toolabi_attestation.md
```

The first one writes every SSH signing key of that GitHub account to a list of allowed
signers. The second one must report a good signature made with the key above.
