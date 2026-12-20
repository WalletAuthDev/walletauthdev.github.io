# Errors and recovery

[Preferred HTML](https://walletauth.dev/reference/errors/)


Stop credential-bearing work when the release checksum, issuer binding, or installed Skill version fails verification. Inspect the exact version and existing state before retrying.

If a scope is unavailable or credentials are revoked, obtain authorization through the supported issuer flow. If registration is indeterminate, retain the same request ID and consult the Skill's reconciliation guidance. [Official Skill](https://walletauth.dev/reference/skill/) · [Permissions](https://walletauth.dev/trust/permissions/)
