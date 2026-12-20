# List applications owned by your wallet

[Preferred HTML](https://walletauth.dev/tasks/manage/)


## Objective

List OAuth applications owned by your Ethereum wallet on an explicitly enabled WalletAuth issuer. With a supported issuer and `clients:read`, run `walletauth list` from the authenticated owner context.

## Availability

The autonomous operation requires a local or test issuer with the agent profile enabled. Check [issuer eligibility](https://walletauth.dev/tasks/evaluate/).

## Prerequisites

Use the [matching Skill and CLI](https://walletauth.dev/get-started/skill/) and an authorized owner session.

## Authorization boundary

The read permission covers the authenticated wallet's own applications. Machine credentials apply to the calling registration. A delegated human grant is limited to its approved targets and scopes. Stop if the issuer, permission or expected owner differs from the task. A read request grants no authority to change an application.

## Procedure

After [authenticating to the selected issuer](https://walletauth.dev/tasks/authenticate-agent/), run:

```sh
walletauth list
```

## Expected outcome

The command returns structured application metadata for the authenticated owner. An empty collection is a successful result.

## Verify or recover

Compare the issuer, authenticated owner and returned app IDs with the expected context. Stop on unsupported issuer, absent scope or a different owner. Review [errors](https://walletauth.dev/reference/errors/) before retrying. For an explicitly authorized deletion, verify the exact target, policy and operation permission before proceeding.

## Evidence

Review the [CLI interface](https://walletauth.dev/reference/cli/) and the [coordinated release evidence](https://walletauth.dev/trust/releases/).
