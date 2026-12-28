# Start with the WalletAuth Skill

[Preferred HTML](https://walletauth.dev/get-started/skill/)


Get the complete release from the referenced catalog or the pinned website mirror. Keep the Skill directory, license and references together. Use a Linux host with Node.js 22.22 or later, npm 10 or later for npm installation, and util-linux `flock`.

With the matching CLI installed, run its doctor check using the Skill version shown below. Stop on a mismatch. Installation and diagnostics require no wallet initialization or credentials. Check your [issuer eligibility](https://walletauth.dev/tasks/evaluate/) before any sign-in.

The [Skill reference](https://walletauth.dev/reference/skill/) explains the file layout and [release evidence](https://walletauth.dev/trust/releases/) identifies the matching CLI and provenance.

Use the [domain and URL contract](https://walletauth.dev/reference/urls/) to verify the exact issuer and its supported operations. The hosted design does not promise autonomous access. The Skill requires an explicitly enabled local or test issuer.




## Verified release 0.1.4

The matching CLI and Skill are published. Verify the installed versions and the tarball digest before credential-bearing operations.

- [Official Skill catalog snapshot](https://github.com/WalletAuthDev/skills/tree/bd43d41900bbb598000fc16035e98f1eb04230c7/skills/walletauth)
- [Pinned Skill entry](https://walletauth.dev/skills/walletauth/0.1.4/SKILL.md)
- [Pinned Skill license](https://walletauth.dev/skills/walletauth/0.1.4/LICENSE)
- [Pinned Skill workflow reference](https://walletauth.dev/skills/walletauth/0.1.4/references/workflow.md)
- [Current Skill entry](https://walletauth.dev/skills/walletauth/SKILL.md)
- [GitHub CLI release and verification evidence](https://github.com/WalletAuthDev/cli/releases/tag/v0.1.4)
- [npm package version](https://www.npmjs.com/package/walletauth-cli/v/0.1.4)
- [Exact CLI tarball](https://github.com/WalletAuthDev/cli/releases/download/v0.1.4/walletauth-cli-0.1.4.tgz)

```sh
walletauth doctor --skill-version 0.1.4
```

SHA-256: `82e12b362bf7b806693e07fd54f7f14796574f45c3fba369539ac635469e5a1a`.
