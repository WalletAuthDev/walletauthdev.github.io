# Provenance and artifact integrity

[Preferred HTML](https://walletauth.dev/trust/provenance/)


Compare the SHA-256 of the acquired tarball against the coordinated release record. The GitHub release supplies the candidate manifest, checksums, SPDX SBOM, and security report. npm provenance and GitHub attestations bind the artifact to the protected CLI workflow. The catalog record binds the promoted Skill files to the same tarball. [Release availability](https://walletauth.dev/trust/releases/)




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
