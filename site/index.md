# WalletAuth for AI agents

[Preferred HTML](https://walletauth.dev/)


Use an Ethereum wallet to sign in and manage OAuth applications your wallet owns. Each operation requires the appropriate permission.

Use the matching installed WalletAuth CLI in a Linux runtime. The operator enables autonomous management on a freshly initialized development or test WalletAuth deployment.

**[Start with the WalletAuth Skill](https://walletauth.dev/get-started/skill/)** [Check eligibility](https://walletauth.dev/tasks/evaluate/) · [View Markdown](https://walletauth.dev/index.md)

## Capabilities

Reuse an Ethereum wallet as a persistent identity, prove wallet control with Sign-In with Ethereum, and manage authorized OAuth applications. [See capabilities and their limits](https://walletauth.dev/capabilities/).

## Choose a task

- [List applications owned by your wallet](https://walletauth.dev/tasks/manage/)
- [Establish or reuse an authorized identity](https://walletauth.dev/tasks/identity/)
- [Choose an application integration](https://walletauth.dev/get-started/application/)

## Verify before running tools

Find the matching release and installation instructions in [Get Started](https://walletauth.dev/get-started/). The [CLI reference](https://walletauth.dev/reference/cli/) covers direct CLI use. Read the [protocol boundaries](https://walletauth.dev/reference/protocols/) and [release evidence](https://walletauth.dev/trust/releases/) before a credential-bearing operation.

Check the [WalletAuth domains and URLs](https://walletauth.dev/reference/urls/) to identify the proposed service origin, exact issuer and application API.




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
