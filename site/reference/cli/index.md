# WalletAuth CLI

[Preferred HTML](https://walletauth.dev/reference/cli/)


The public npm package is `walletauth-cli` and the executable is `walletauth`. The supported standalone runtime is Linux with Node.js 22.22 or later, npm 10 or later for npm installation, and util-linux `flock`.

## Consumption methods

1. Install the exact approved version from npm into a user-writable prefix.
2. Run the same pinned npm version on demand with `npx` or `npm exec`.
3. Install from the exact verified GitHub Release tarball URL.
4. Download the release tarball, verify SHA-256 and provenance, and install the verified local file.

Find commands, prerequisites and checks in the [CLI distribution documentation](https://github.com/WalletAuthDev/cli#readme). Installation and software-only diagnostics are separate from wallet initialization and authenticated operations. [Official Skill](https://walletauth.dev/reference/skill/)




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
