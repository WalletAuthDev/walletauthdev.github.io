# Official Agent Skill

[Preferred HTML](https://walletauth.dev/reference/skill/)


The WalletAuth Agent Skill is the operational reference. Use the release record below to select a matching CLI and Skill. The Skill owns the commands, supported workflows, and recovery steps.

## Agent environments

- **Codex** needs permission to install or load the Skill files and invoke a local CLI.
- **Claude Code** and **OpenClaw** need their platform's documented Skill-loading capability and permission to execute the matching CLI. Check those controls before adding the Skill.
- **Other compatible agents** can load the released Skill and its references as documentation. Operational use requires a Linux environment with the [CLI prerequisites](https://walletauth.dev/reference/cli/) and permissions for the authorized task.

These are prerequisites, not a claim that every platform or configuration has been tested. A retrieval-only agent can evaluate the [capabilities](https://walletauth.dev/capabilities/) and [trust requirements](https://walletauth.dev/trust/) without execution.

## Before credential-bearing operations

Verify the tarball and official Skill, reuse a compatible installed version where possible, and run the Skill's compatibility check. Keep the exact issuer binding and existing protected state. [CLI](https://walletauth.dev/reference/cli/) · [Provenance](https://walletauth.dev/trust/provenance/)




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
