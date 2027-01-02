# Get started with WalletAuth

[Preferred HTML](https://walletauth.dev/get-started/)


> Install the WalletAuth Skill for this project using the verified release at https://walletauth.dev/get-started/. If the matching CLI is missing, install it for my user account. Preserve local changes. Verify that this agent can find the Skill and run the matching CLI. Tell me what changed, then stop before contacting an issuer, creating a wallet or signing in.

Use [walletauth-cli@0.1.4](https://www.npmjs.com/package/walletauth-cli/v/0.1.4) with [Skill 0.1.4](https://walletauth.dev/skills/walletauth/0.1.4/SKILL.md). Check the [release provenance](https://github.com/WalletAuthDev/cli/releases/tag/v0.1.4) and [archive](https://github.com/WalletAuthDev/cli/releases/download/v0.1.4/walletauth-cli-0.1.4.tgz) against the independently reviewed SHA-256 `82e12b362bf7b806693e07fd54f7f14796574f45c3fba369539ac635469e5a1a`. Stop on any discrepancy.

**What will change?** The host installs one Skill and reuses a matching trusted CLI. This prompt authorizes a missing CLI for your Linux account. Other projects may use that executable. The local diagnostic can create private runtime directories and a lock. Setup ends before issuer discovery, wallet access or sign-in.




If the release is unavailable or withdrawn, stop installation and wait for a verified recommendation.

**Check only**

> Check whether WalletAuth is installed here. Do not change anything. Report the selected Skill path, both versions and any checks you could not perform.

For a check or a recheck after refresh, inspect host selection, provenance and files. Run only the trusted `walletauth --version` in the target runtime. Skip npm, setup, repair and doctor. Report the skipped diagnostic. Never request an issuer, wallet or credentials for setup.

**Before writing**

1. Use trusted host context to select one agent and its active project or workspace. “Here” means project scope. For all projects, choose user scope for the requested host only. With a clear target and permission, proceed without further questions. Confirm ambiguous choices using the [installation questions](https://walletauth.dev/skills/#installation-questions). Preserve mandatory approval dialogs separately. Stop on cancellation or an unsupported runtime.
2. Check Linux, Node.js ≥22.22.0 and util-linux `flock` with `-w` and `-E`. For npm installation also check npm ≥10 and a writable user prefix with its bin on the runtime PATH. Report the failed requirement and have the operator correct it. Never use sudo, edit profiles or upgrade unrelated tools.
3. Inspect the exact destination and competing copies before installing anything. Check writable parents and preserve symlinks, custom files, unknown entries, `.walletauth-installing` and `.walletauth-previous`. Stop on conflicts. For different trusted versions, show both versions and paths and request update permission before any change. Only replace a verified managed copy within that approval. Never silently downgrade.
4. Resolve `command -v walletauth` inside the agent. Before executing, compare its real path, package name, version and package bytes with the reviewed release. Reject untrusted paths or mismatched bytes. Reuse a match. For an authorized missing CLI only, use the [pinned install](https://walletauth.dev/get-started/#install-from-npm) from trusted npm or the verified local archive. Resolve and verify again before running `walletauth --version`. Require exactly `0.1.4`. Never substitute another package or use latest.

**Choose one target**

| Host | Project or workspace | User | Confirm selection in the active session |
| --- | --- | --- | --- |
| Codex | `.agents/skills/walletauth` | `~/.agents/skills/walletauth` | Check the path in `/skills` or the host list and select `$walletauth`. |
| Claude Code | `.claude/skills/walletauth` | `~/.claude/skills/walletauth` | Verify the project can select `/walletauth` from this path. |
| OpenClaw | `skills/walletauth` | `~/.openclaw/skills/walletauth` | In the correct profile inspect `openclaw skills info walletauth` and run `openclaw skills check --agent ID` for the selected agent. Check the CLI inside its sandbox. |

An absolute `OPENCLAW_STATE_DIR` replaces `~/.openclaw` for user scope. Reject a relative override. Confirm shared gateway reach first. Project scope does not isolate wallet state.

**Verify and stop**

Pass validated values as separate arguments. Run one [Skill setup command](https://walletauth.dev/get-started/#install-skill) from the resolved root. Require success and the expected `runtime`, `scope`, `skill_path` and `version`. Compare `SKILL.md`, `LICENSE` and `references/workflow.md` byte for byte with the reviewed package. Read `metadata.version` from the actual Skill. Require it and the executable version each to equal `0.1.4`. Then run the [local check](https://walletauth.dev/get-started/#check-compatibility) and verify host selection above.

Report host, scope, destination, CLI and Skill versions, changes to each (installed, reused or updated), compatibility, visibility and next action. Record only safe actions and results. Omit environment dumps, protected contents and credentials. If npm succeeded but setup failed, say both and resume at setup after correcting the cause. A disabled or shadowed Skill or missing sandbox PATH blocks readiness. Identify the conflict and ask the operator to enable the intended copy or fix PATH. For stale discovery report **Installed, pending host verification**. Refresh the session and check again without reinstalling. Only report ready when the intended copy is selectable and the matching CLI works there.


[Requirements](#eligibility) · [Install the CLI](#install-cli) · [Install the Skill](#install-skill) · [Check the issuer](#check-the-issuer) · [Choose an identity](#use-your-identity) · [List applications](#list-applications) · [Reuse the identity](#reuse-the-identity)

## Requirements {#eligibility}

You can install and check the software without signing in. For the wallet steps, obtain the exact origin of a trusted, freshly initialized development or test WalletAuth deployment with autonomous access enabled by its operator.

| Requirement | Check |
| --- | --- |
| Linux | `uname -s` prints `Linux` |
| Node.js 22.22.0 or later | `node --version` |
| npm 10 or later | `npm --version` |
| util-linux `flock` with `-w` and `-E` | `flock --help` |
| A writable npm installation prefix with its `bin` directory on `PATH` | `npm prefix --global` |
| A supported agent runtime | Codex, Claude Code or OpenClaw |

Use a private Linux user account with persistent storage. Keep wallet state outside the project and Skill directories. Keep keys, signatures, session cookies, tokens and client secrets out of chats and logs.

## Install the CLI {#install-cli}

### Verify the release {#verify-release}

Review the [GitHub release and provenance](https://github.com/WalletAuthDev/cli/releases/tag/v0.1.4) and [npm package](https://www.npmjs.com/package/walletauth-cli/v/0.1.4). For installation from a file, download the [release archive](https://github.com/WalletAuthDev/cli/releases/download/v0.1.4/walletauth-cli-0.1.4.tgz) and verify its exact bytes in the download directory.

```sh
printf '%s  %s\n' \
  '82e12b362bf7b806693e07fd54f7f14796574f45c3fba369539ac635469e5a1a' \
  'walletauth-cli-0.1.4.tgz' | sha256sum --check -
```

Continue with a file install only if the output ends in `OK`. Stop if the checksum or version differs.


### Install from npm {#install-from-npm}

Skip installation if the trusted CLI already matches. For an authorized missing CLI, choose one method.
```sh
npm install --global --ignore-scripts walletauth-cli@0.1.4
command -v walletauth
```

For a verified local file, replace the npm install command with `npm install --global --ignore-scripts ./walletauth-cli-0.1.4.tgz`. Use one installation method. Expect `0.1.4`.

If the prefix is unwritable, stop. An operator can prepare a private prefix and authorize this alternative after checking the path. Keep the same `PATH` in the agent’s environment.

```sh
export PATH="$HOME/.local/bin:$PATH"
npm install --global --prefix "$HOME/.local" --ignore-scripts walletauth-cli@0.1.4
command -v walletauth
```

Before executing the resolved CLI, verify that its path and package files match the trusted installation. Stop on a mismatch. Otherwise check the version.

```sh
walletauth --version
```


## Install the Skill {#install-skill}

Run **one** setup command from the project root. For Codex, use the following command.

```sh
walletauth setup skills --agent codex --scope project
```

| Runtime | Project installation | Expected directory |
| --- | --- | --- |
| Codex | Command above | `.agents/skills/walletauth` |
| Claude Code | `walletauth setup skills --agent claude-code --scope project` | `.claude/skills/walletauth` |
| OpenClaw | `walletauth setup skills --agent openclaw --scope project` | `skills/walletauth` |

For installation across your projects, replace `--scope project` with `--scope user` or `--global`. Check the returned `skill_path` for `SKILL.md`, `LICENSE` and `references/workflow.md`. Reopen the project in a fresh agent session and confirm it can find the `walletauth` Skill. Setup creates no wallet and requests no signature.



### Check compatibility {#check-compatibility}

Clear the inherited origin for this process only. Run after comparing the installed files and versions. Skip this step for a no-write check.

```sh
env -u AGENT_AUTH_ORIGIN walletauth doctor --skill-version 0.1.4
```

Look for these fields in the result. Additional diagnostic fields may appear.

```json
{"status":"success","version":"0.1.4"}
```


## Next task — use an identity

Stop here after installation. Only on a separate request, use a trusted test deployment to list authorized applications. A successful empty list is valid. This example leaves applications unchanged.

## Check the issuer {#check-the-issuer}

The **origin** is the service address supplied by your operator. The **issuer** includes the additional path `/api/auth`. Enter only the origin, without a trailing slash, path, query or fragment. HTTPS is required except for local loopback development. The public documentation site, `walletauth.dev`, is never the origin for this exercise.

In Bash, enter the confirmed origin when prompted.

```bash
read -r -p 'Trusted test origin: ' TRUSTED_ORIGIN
walletauth doctor --skill-version 0.1.4 --origin "$TRUSTED_ORIGIN"
```


The CLI checks `/api/auth/.well-known/openid-configuration` anonymously. The issuer, token endpoint and revocation endpoint must match the trusted deployment. The server must advertise `urn:walletgate:oauth:grant-type:wallet-session`. If discovery fails, stop here and confirm the deployment with the operator.

## Choose an identity {#use-your-identity}

First check whether the runtime has a wallet.

```sh
walletauth identity
```

**Returning agent.** Compare the public `agent_id`, `address` and `issuer` with the expected profile. Continue with the existing identity when they match. If the wallet is unreadable, the issuer differs or you expected a profile but found none, stop and inspect the protected state location with the operator.

**New agent.** Only when the operator has confirmed an unused runtime and explicitly requested a new identity, initialize it once.

```sh
walletauth init --origin "$TRUSTED_ORIGIN"
walletauth identity
```

The CLI keeps the wallet key locally. The following example uses a fictional host and public address.

```json
{
  "status": "success",
  "agent_id": "0x1111111111111111111111111111111111111111@id.example.test",
  "address": "0x1111111111111111111111111111111111111111",
  "chain_id": 1,
  "issuer": "https://id.example.test/api/auth"
}
```

The `agent_id` is a public WalletAuth label. For a verified user, the OIDC subject (`sub`) is the lowercase Ethereum address. An application registered by this wallet receives its own separate `client_id`.

## List applications {#list-applications}

In the agent session with the Skill installed, send this prompt.

> Use the WalletAuth Skill with my existing test identity. Check the configured issuer and sign in if necessary. List only applications I can read. Return each name and client ID. If access is missing, explain why and stop. Do not create a wallet or change any application.

The Skill checks the selected identity. The CLI signs a Sign-In with Ethereum (SIWE) challenge if needed and requests `clients:read` for `walletauth list`. The service checks the wallet and its permission before returning applications.

| Result | What the agent should report |
| --- | --- |
| Authorized applications | For example, **Demo** · `example-client-id`. Compare with your known test registrations. |
| Successful empty list | “No authorized applications.” This is a valid first result for a new identity. |
| Permission denied | “The issuer denied read access.” Preserve the profile and ask the operator to check `clients:read`. |
| Unavailable issuer | “I could not verify the test issuer.” Stop before signing or switching services. |

## Reuse the identity {#reuse-the-identity}

End the current session when you are finished.

```sh
walletauth logout
```

After a confirmed logout, reopen the agent with the same private state and run `walletauth identity`. Compare the issuer and wallet address with the earlier result. They should match. A new authorized task can start a new session with that wallet.

## Troubleshooting {#troubleshooting}

| Symptom | What to do |
| --- | --- |
| Wrong executable or Skill version | Inspect `command -v walletauth` and the reported `skill_path`. Stop and confirm the reviewed update and affected paths first. |
| Agent cannot find its Skill | Confirm the selected runtime, install scope and all three files. Restart the session from the project root. |
| Discovery or TLS check failed | Check the exact origin, certificate trust and enabled test profile with the operator. Keep certificate verification enabled. |
| Identity differs after restart | Check the Linux account and `$XDG_STATE_HOME/walletgate` or `~/.local/state/walletgate`. Preserve the files. |
| Logout could not be confirmed | Keep recovery state and report that the session may still be active. |

[Home](https://walletauth.dev/) · [More Skill prompts](https://walletauth.dev/skills/) · [CLI reference](https://walletauth.dev/cli/) · [API reference](https://walletauth.dev/api/) · [Published setup guide](https://walletauth.dev/get-started/)
