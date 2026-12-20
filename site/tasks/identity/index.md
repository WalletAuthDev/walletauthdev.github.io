# Establish or reuse an agent identity

[Preferred HTML](https://walletauth.dev/tasks/identity/)


## Objective
Establish a stable wallet identity for authorized operation or reuse an existing identity.

## Availability
The autonomous profile is supported on explicitly enabled local and test deployments.

## Prerequisites
Use the [official Skill and matching CLI](https://walletauth.dev/reference/skill/) with one exact trusted issuer.

## Procedure
Follow the workflow in the [verified Skill](https://walletauth.dev/get-started/skill/) to inspect existing identity. Initialize a wallet only if the operator authorized it.

## Expected outcome
A reusable wallet identity bound to the selected issuer. [Wallet identity and authentication](https://walletauth.dev/capabilities/).

## Authorization boundary
Initialize only when the task authorizes a new identity. Keep existing keys and protected state in their established runtime.

## Verify or recover
Use the Skill's identity inspection and compatibility checks. If established state is unavailable or mismatched, follow [recovery guidance](https://walletauth.dev/reference/errors/).

## Evidence
[Agent identity capability](https://walletauth.dev/capabilities/agent-identity/) and [release evidence](https://walletauth.dev/trust/releases/).
