# Get Started

[Preferred HTML](https://walletauth.dev/get-started/)


Install the CLI and Skill, then use an existing or newly authorized test identity to list applications. A successful list may be empty.

1. [Check eligibility](#eligibility)
2. [Verify the release](#verify-release)
3. [Install the CLI](#install-cli)
4. [Install the Skill](#install-skill)
5. [Check compatibility](#check-compatibility)
6. [Use your identity](#use-your-identity)
7. [List applications](#list-applications)

## Check eligibility {#eligibility}

Use Linux, Node.js 22.22.0 or later, npm 10 or later for npm installation, and util-linux `flock`. Use a writable npm install location on `PATH`. Supported agent runtimes are Codex, Claude Code and OpenClaw. Check `node --version`, `npm --version`, `flock --version` and `npm prefix --global` first.

Use the matching installed WalletAuth CLI in a Linux runtime. The operator enables autonomous management on a freshly initialized development or test WalletAuth deployment.

Installation and software diagnostics can proceed without an issuer. Before any wallet action, get the exact trusted origin of an explicitly enabled local or test deployment from its operator. It uses HTTPS, or HTTP on loopback for development. A test issuer advertises the agent wallet-session grant under `<origin>/api/auth/.well-known/openid-configuration`. Stop if discovery, TLS trust, endpoint binding or eligibility fails. Use the origin you confirmed even if another issuer is available.

## Verify the release {#verify-release}

Use `walletauth-cli` version `0.1.4` and the matching WalletAuth Skill. The executable is `walletauth`. Check the reviewed release and compare the downloaded tarball hash with SHA-256 `82e12b362bf7b806693e07fd54f7f14796574f45c3fba369539ac635469e5a1a` before installing a file.

```sh
sha256sum walletauth-cli-0.1.4.tgz
```

The [approved GitHub release](https://github.com/WalletAuthDev/cli/releases/tag/v0.1.4) provides checksums, the candidate, SBOM and provenance. The [npm version](https://www.npmjs.com/package/walletauth-cli/v/0.1.4), [exact tarball](https://github.com/WalletAuthDev/cli/releases/download/v0.1.4/walletauth-cli-0.1.4.tgz) and [complete pinned Skill](https://walletauth.dev/skills/walletauth/0.1.4/SKILL.md) refer to this same release. Check the installed CLI version before wallet use.



## Install the CLI {#install-cli}

```sh
npm install --global --ignore-scripts walletauth-cli@0.1.4
walletauth --version
```

Expect `0.1.4`. If npm’s global prefix is unwritable, use `npm install --global --prefix "$USER_CLI_PREFIX" --ignore-scripts walletauth-cli@0.1.4` with an absolute path you own, then add its `bin` directory to `PATH`. If the executable is missing or the version differs, check `command -v walletauth` and the selected prefix before continuing.


## Install the Skill {#install-skill}

Run the command for your runtime from the project root after installing the matching CLI. The complete Skill consists of `SKILL.md`, `LICENSE` and `references/workflow.md`.

```sh
walletauth setup skills --agent codex --scope project
walletauth setup skills --agent claude-code --scope project
walletauth setup skills --agent openclaw --scope project
```

Choose one command. Project scope uses `.agents/skills/walletauth` for Codex, `.claude/skills/walletauth` for Claude Code, and `skills/walletauth` for OpenClaw. User scope is available through `--global` or `--scope user`. It uses each runtime’s approved user directory. Inspect the `skill_path` in the setup result and verify that the three files are present. Reopen the agent session in the selected project and check that it can locate `walletauth`. Setup copies the complete Skill and reports the installed path without initializing a wallet or signing in.

## Check compatibility {#check-compatibility}

```sh
walletauth doctor --skill-version 0.1.4
```

A compatible installation returns JSON with `status` set to `success` and `version` set to `0.1.4`. With a confirmed local or test origin, add `--origin "$TRUSTED_ORIGIN"` to check issuer eligibility anonymously. A mismatch exits nonzero. Stop before using any wallet and install the reviewed matching version. If the test profile is disabled or the origin fails discovery, ask the operator to confirm the intended deployment. Preserve the existing profile.


## Use your identity {#use-your-identity}

**Returning user.** Run `walletauth identity` and compare its public `agent_id` and `issuer` with your expected profile. It inspects the existing runtime. Reopen another agent session with the same protected state and repeat `walletauth identity` to confirm reuse. The displayed `agent_id` is a public project identifier. A verified user’s canonical OIDC `sub` is the lowercase Ethereum address.

**New identity.** Only when the operator explicitly requests creation, confirm and set `TRUSTED_ORIGIN` to the enabled test service and run:

```sh
walletauth init --origin "$TRUSTED_ORIGIN"
```

`init` protects the wallet state on disk and returns public identity metadata. It refuses to switch an existing runtime to a different issuer. Keep protected state outside the project and Skill directories. A failed check does not authorize replacing it.

## List applications {#list-applications}

In your agent session, invoke the WalletAuth Skill and ask:

> Use the WalletAuth Skill with my existing test identity. Sign in to its configured issuer if needed, then list the applications I can read. Return only their names and client IDs. If the issuer or permission is missing, explain what I need. Do not create or change anything.

The Skill uses `walletauth login` when needed and runs `walletauth list` with the caller’s read authority. The profile’s issuer and owner must match the task. Compare the names and client IDs with the expected test applications.

| Outcome | Agent response |
| --- | --- |
| Authorized applications | `Example application · example-client-id` |
| Successful empty result | `No authorized applications` |
| Issuer or access denied | Report the missing origin, eligibility or `clients:read` authority. Stop without listing or making changes. |

Run `walletauth logout` to end the current session. Use `walletauth identity` in a later session to confirm the same identity, then sign in again if needed. If logout fails, report it and keep the protected state for recovery.
