# Register an OAuth application

[Preferred HTML](https://walletauth.dev/tasks/register-application/)


## Objective

Register a client only after obtaining authorization for this registration on the selected issuer.

## Availability

The autonomous path requires an enabled local or test issuer.

## Prerequisites

Confirm the intended client metadata, redirects and authorized registration context.

## Authorization boundary

A successful new registration requires its authorized initial access token. A session or ordinary management token alone cannot authorize creation.

## Procedure

Use the [official Skill](https://walletauth.dev/get-started/skill/) to allocate a request ID and request the registration with the exact authorized metadata.

## Expected outcome

The issuer returns the new registration metadata. A credential-bearing result uses protected storage.

## Verify or recover

Keep the original request ID and metadata after an indeterminate result. Use the [error guide](https://walletauth.dev/reference/errors/) before retrying.

## Evidence

Check the [authorization reference](https://walletauth.dev/reference/scopes/) and [release evidence](https://walletauth.dev/trust/releases/).
