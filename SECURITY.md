# Security policy

## Reporting

Do not report credentials, private keys, decrypted application packages, or personal data in public issues or pull requests. Report suspected security problems privately to the repository owner through GitHub's private vulnerability reporting feature when it is available for this fork.

## Credential handling

- Never commit access tokens, private keys, signing certificates, provisioning profiles, or passwords.
- Store required credentials only in GitHub Actions secrets.
- Revoke or rotate any credential if it is exposed, then inspect the affected commit history and Actions logs.
- Keep generated IPAs and build intermediates out of Git history; use short-lived Actions artifacts.

## Workflow safety

- Workflows should declare the minimum required token permissions.
- User-supplied download URLs must be passed through environment variables, validated as HTTPS, and never interpolated directly into shell commands.
- Only workflows that create releases or push a deliberate baseline branch should receive `contents: write`.
