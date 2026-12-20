# Authenticate an agent

[Preferred HTML](https://walletauth.dev/tasks/authenticate-agent/)


## Objective

Authenticate an agent by proving control of the authorized Ethereum wallet.

## Availability

Use an explicitly enabled WalletAuth local or test issuer.

## Prerequisites

Use a trusted issuer and the matching installed Skill and CLI with an existing authorized identity.

## Authorization boundary

Confirm consent to sign in to this issuer with this wallet before requesting a proof.

## Procedure

Follow the [official Skill](https://walletauth.dev/get-started/skill/) after [checking eligibility](https://walletauth.dev/tasks/evaluate/).

## Expected outcome

A session bound to the expected issuer and wallet identity.

## Verify or recover

Inspect the structured result and stop on unsupported issuer, mismatched identity or revoked session.

## Evidence

Read the [SIWE protocol boundary](https://walletauth.dev/reference/protocols/) and [release evidence](https://walletauth.dev/trust/releases/).
