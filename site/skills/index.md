# WalletAuth Skills for AI agents

[Preferred HTML](https://walletauth.dev/skills/)


To verify the tools first, [set up the Skill](#released-skill). For a separate wallet task, ask your agent to sign in, check its permissions or manage an OAuth application. First choose **whose wallet owns the application**. That determines which Skill the agent should use and who must approve the task.

| Owner | Skill | Where it runs | How access works |
| --- | --- | --- | --- |
| The agent’s own Ethereum wallet | [`walletauth`](#released-skill) | Released Skill for Codex, Claude Code and OpenClaw on Linux | A persistent local wallet signs in to an explicitly enabled development or test issuer. |
| A human wallet owner | [`walletgate-cli`](#delegated-skill) | Repository-local companion for Codex in a reviewed WalletAuth checkout | The human signs in through a browser and approves selected application permissions or registration. |

The examples below are tasks for these two Skills. Install the Skill once and reuse it across tasks. The CLI handles signing, tokens and credential storage. Keep private keys, recovery phrases, signatures, cookies, tokens, secret files and their contents out of prompts.

## Find a task {#find-a-task}

| Capability | Examples |
| --- | --- |
| [Identity](#identity) | [Inspect](#inspect-identity) · [Initialize](#initialize-identity) · [Check after restart](#check-after-restart) |
| [Authentication](#authentication) | [Sign in](#sign-in) · [Sign out](#sign-out) |
| [Authorization](#authorization) | [Ask for read access](#read-authority) · [Delegate to an agent](#delegated-read) · [Prepare a registration](#prepare-registration-authority) |
| [Application Management](#application-management) | [List](#list-applications) · [Inspect Demo](#inspect-application) · [Register](#register-application) · [Resume](#resume-registration) · [Register a machine](#register-a-machine) · [Update](#update-application) · [Delete](#delete-application) |

## Set up a Skill {#set-up-a-skill}

### Install walletauth {#released-skill}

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


### Installation questions {#installation-questions}

Ask only for unresolved choices. Combine related questions, show relevant candidates and substitute actual versions and paths. A decline leaves the installation unchanged.

| Condition | Exact question | Behavior if unresolved |
| --- | --- | --- |
| The target host cannot be inferred | “Which agent should use WalletAuth here — Codex, OpenClaw or Claude Code?” | Do not install for every detected host. |
| Several projects or OpenClaw agents are plausible | “Which project or OpenClaw workspace should receive the Skill?” | Show the relevant candidates. Do not guess from the shell directory. |
| The requested reach is ambiguous | “Should the Skill be available only here or across your projects for this agent?” | Prefer the active project for “here.” Wait if no safe target exists. |
| Matching CLI absent and user-level install not covered | “WalletAuth needs a matching CLI. May I install walletauth-cli version V for your user account?” | Substitute the verified version. If declined, make no new installation and report the prerequisite. |
| Existing trusted versions differ | “I found CLI X and Skill Y. May I update them to the reviewed version V? The CLI may also serve other projects.” | Show actual versions and affected locations. Keep the existing pair until authorized. Never silently downgrade. |
| Local changes or a name collision | “I found a customized walletauth Skill at PATH. Should I leave it in place and stop, or check another scope?” | Preserve it. Check for shadowing before proposing an alternative. Never silently overwrite or move it. |
| Approved source requires a local archive | “Which reviewed WalletAuth archive and independently verified SHA-256 should I use?” | Wait for trustworthy release evidence. A mismatched digest is a hard stop. |

### Prompts for your agent

| Host | Copyable prompt |
| --- | --- |
| Codex | Install the WalletAuth Skill in this Codex project from the verified release at https://walletauth.dev/get-started/. Install the matching CLI for my user if missing. Confirm that I can select $walletauth here. Preserve customizations and stop before contacting an issuer or using a wallet. |
| OpenClaw | Install the WalletAuth Skill in this OpenClaw agent’s active workspace from the verified release at https://walletauth.dev/get-started/. Install the matching CLI for my user if missing. Verify that this agent can load it and run the CLI in its execution environment. Leave other workspaces unchanged. Stop before issuer or wallet operations. |
| Claude Code | Install the WalletAuth Skill for this Claude Code project from the verified release at https://walletauth.dev/get-started/. Install the matching CLI for my user if missing. Verify that /walletauth is available here. Preserve local changes. Stop before issuer or wallet operations. |

### Connect in a separate task

Before wallet work, set `TRUSTED_ORIGIN` to the operator-confirmed HTTPS origin without a path or trailing slash. HTTP is permitted only on a development loopback address. Check the issuer anonymously.

```sh
walletauth doctor --skill-version 0.1.4 --origin "$TRUSTED_ORIGIN"
```


If the deployment check fails, keep the existing wallet and report the failure. Never substitute a different origin. Unless a prompt explicitly names the delegated companion, use the released `walletauth` Skill below.

### Prepare walletgate-cli {#delegated-skill}

Use the [repository-local Skill](https://github.com/WalletAuthDev/walletauth/blob/main/.agents/skills/walletgate-cli/SKILL.md) for a human-owned application. Open a reviewed [WalletAuth checkout](https://github.com/WalletAuthDev/walletauth) in Codex on Linux with Node.js 22.22.0 or later and npm. With approval to install the checkout’s locked dependencies, run from its root.

```sh
npm ci
npm run cli -- help
```

Confirm Codex sees `.agents/skills/walletgate-cli/SKILL.md`. Invoke `walletgate-cli` by name, give it the owner-confirmed origin and describe the exact target and allowed operations. Use the repository command prefix `npm run cli --`. The public installer distributes `walletauth` separately.

## Identity {#identity}

### Inspect a wallet {#inspect-identity}

> Use WalletAuth to show my existing test identity and issuer. If this runtime has no identity, stop without creating one.

The Skill runs `walletauth identity` locally. Expect public `agent_id`, wallet `address`, `chain_id` and `issuer`. If the state is missing, unreadable or unexpected, ask the operator to confirm the runtime. A public address alone cannot authorize a task.

### Initialize a wallet {#initialize-identity}

> I authorize a new WalletAuth identity in this unused test runtime at the origin I confirmed. Check the deployment first. If an identity already exists, preserve it and stop.

After the operator confirms a new identity is appropriate, the Skill runs `walletauth init --origin "$TRUSTED_ORIGIN"`. It reports public identity fields and stores the signing key locally. The OIDC user subject is the verified lowercase address. The `agent_id` combines that address with the issuer host. Discovery failures require investigation before continuing.

### Check after restart {#check-after-restart}

> Compare the current WalletAuth address and issuer with the public values from our previous session. Do not sign in or change state.

Use `walletauth identity` again with the original protected storage. Report a match or explain which public field differs. A mismatch ends the task, even if another profile works.

## Authentication {#authentication}

### Sign in {#sign-in}

> Use my existing WalletAuth test identity to sign in to its configured issuer. Confirm the issuer and session expiry without showing credentials.

The CLI runs `walletauth login`. It handles the Sign-In with Ethereum (SIWE) message and signature. A successful session proves wallet control. If discovery, the challenge or verification fails, report the stage and stop. A login alone grants no permission to edit applications.

### Sign out {#sign-out}

> End this agent’s WalletAuth session. Keep its identity available for my next task.

The Skill runs `walletauth logout`. Report the confirmed outcome. If the service cannot confirm logout, preserve the recovery state and report the uncertainty. A later login can reuse the same wallet.

## Authorization {#authorization}

### Request read access {#read-authority}

> Check whether my agent can obtain application read access. Request only `clients:read`. Do not retrieve the applications yet.

The CLI runs `walletauth token --scope clients:read`. Report only the scope and expiry. A denial ends the task. A request for read access does not authorize a switch to another wallet or a broader scope.

### Wait for human approval {#delegated-read}

> Use walletgate-cli to request read access to my Demo application. Give me the approval link, wait for my decision, then list only what I approved.

The companion initiates a delegated login for the human’s confirmed service.

```sh
npm run cli -- login --origin "$TRUSTED_ORIGIN" --label "Read Demo" --no-open --profile demo
```

Give the human the generated link. The owner signs in and selects read permission for Demo. **Wait for a successful callback** before running `npm run cli -- list --profile demo`. Denial or expiry ends the attempt. Use `npm run cli -- logout --profile demo` when the owner wants to revoke the grant.

On a remote host with no browser, choose one of these alternatives before login.

- **Device approval.** Run `npm run cli -- login --device --origin "$TRUSTED_ORIGIN" --profile demo`. Share the verification URL and public code. The owner compares the code, signs in, reviews the selection and approves continued access. Keep the confidential device code with the CLI.
- **SSH forwarding.** Run `npm run cli -- login --origin "$TRUSTED_ORIGIN" --no-open --ssh-host "$SSH_HOST" --profile demo`. The owner establishes the printed SSH forward on the browser machine before opening the URL.

### Prepare registration authority {#prepare-registration-authority}

> For the approved Demo registration and its existing request ID, prepare a single-use initial access token for the callback `https://example.test/callback`. Do not create the application yet.

The agent needs `clients:register` for the exact metadata. It runs `walletauth iat --request-id "$REQUEST_ID" --name Demo --redirect https://example.test/callback` and reports the expiry. Send a protected file path only to the authorized process. The token lasts at most five minutes and expires sooner if the grant ends. A denial requires separate registration permission. Ordinary `create` tasks handle this step internally.

## Application Management {#application-management}

Examples use the fictional client ID `example-client-id`. Replace it with the exact ID returned by an authorized read. A name can identify several registrations.

### List applications {#list-applications}

> Use the WalletAuth Skill with my existing test identity. Sign in if needed, list the applications I can read and return only their names and client IDs. Make no changes.

With `clients:read`, the Skill uses `walletauth list`. Example output is **Demo** · `example-client-id`. An empty successful list means there are no readable results. A denial means the list was unavailable.

### Inspect Demo {#inspect-application}

> Show the redirect URIs for Demo. If several applications have that name, ask me to choose the client ID.

After an authorized list, use `walletauth get example-client-id` with read permission. Return the permitted redirect set. If the target is missing or inaccessible, report that result without creating a replacement.

### Register an application {#register-application}

> Register Demo with the single redirect URI `https://example.test/callback` under my test wallet. Save the request ID for recovery. Return the new client ID and keep credentials out of chat.

With explicit registration authority, allocate a UUID using `walletauth request-id`. Retain the returned `request_id` as `REQUEST_ID` together with the issuer, owner and complete metadata. Run `walletauth create --request-id "$REQUEST_ID" --name Demo --redirect https://example.test/callback`. Report the client ID. The CLI stores any one-time secret in a protected file. On denial or an uncertain result, keep the original ID.

### Resume a registration {#resume-registration}

> Check whether the interrupted Demo registration completed. Reuse its original request ID, owner, name and callback. Stop if any value is missing.

Repeat the original authorized `create` with identical inputs. A replay can recover public metadata without returning the secret again. If the outcome remains uncertain, preserve the ID and stop. Lost secrets require separately authorized recovery.

### Register a machine {#register-a-machine}

> Register Demo Worker as a machine-only client using `client_secret_basic`. Allow it to read only its own registration. Do not enable sign-in, update or deletion.

The agent needs registration and the applicable read authority. Use a fresh registration UUID and `walletauth create --request-id "$REQUEST_ID" --name "Demo Worker" --machine --auth-method client_secret_basic --self-operation read`. Expect a client ID and protected secret handoff. A delegated machine request also requires the human’s approval of the specific machine and operations. If denied, stop. The machine cannot list sibling applications.

### Update an application {#update-application}

> Rename `example-client-id` to Demo Reports. Keep its complete redirect set. I authorize reading the current configuration and verifying this change. Stop if the original redirects cannot be confirmed.

Use `clients:read` to inspect the exact owned client, then `clients:update` to submit the full replacement name and every confirmed redirect URI. If its only callback is `https://example.test/callback`, use `walletauth update example-client-id --name "Demo Reports" --redirect https://example.test/callback --scope clients:read`. Verify the outcome. Never guess missing redirect values.

### Delete an application {#delete-application}

> I confirm permanent deletion of `example-client-id` on the verified test issuer. Delete that registration only. Stop if the owner or target differs.

The Skill checks the task, exact target, enabled deletion policy and `clients:delete`. Only then may it run `walletauth delete example-client-id --yes`. Report a confirmed deletion or the specific uncertainty. Verify an uncertain result by reading only when separately authorized. Never repeat a destructive action on assumption.

## Working on a human-owned application {#working-on-a-human-owned-application}

Use the same target and task boundaries after [human approval](#delegated-read). The companion can run `npm run cli -- get example-client-id --profile demo` after a read grant. For a new registration, request registration consent separately. Managing a newly registered client requires another owner grant for that client. Never treat a successful read as approval for an update or deletion.

[Home](https://walletauth.dev/) · [Get Started](https://walletauth.dev/get-started/) · [CLI](https://walletauth.dev/cli/) · [API](https://walletauth.dev/api/) · [Published Skills reference](https://walletauth.dev/skills/)
