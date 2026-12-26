# Meridian Solana Receipt Verify

Fail CI when a deployed Solana program no longer matches its
[Meridian receipt](https://github.com/meridian-network-33/meridian).
A receipt binds a program ID, the deployed ELF hash, the upgrade
authority, canonical metadata pins, and checked invariants. When the
deployed program changes, verification reports `stale` instead of
letting an old claim ride on new bytes.

Read-only JSON-RPC. Nothing is signed or sent to a cluster. An RPC
error reports `verdict=error` and fails the job; it never reports
stale.

## Usage

```yaml
name: receipt
on:
  schedule:
    - cron: "23 6 * * *"
  workflow_dispatch:
permissions:
  contents: read
jobs:
  verify:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: meridian-network-33/meridian-receipt-verify@v1
        with:
          receipt: receipt.json
          # rpc: https://your-own-endpoint.example
          fail-on-stale: "true"
```

## Inputs

| Input | Required | Default | Description |
| --- | --- | --- | --- |
| `receipt` | yes | | Path to a Meridian receipt JSON in the caller repo |
| `rpc` | no | `https://api.mainnet-beta.solana.com` | Solana JSON-RPC endpoint, read-only |
| `fail-on-stale` | no | `"true"` | Fail the job when the verdict is stale |

## Outputs

| Output | Description |
| --- | --- |
| `verdict` | `fresh`, `stale`, `inconsistent`, or `error` |

Public RPC rate limits are the usual failure, so teams should pass
their own endpoint. Pin a full commit SHA instead of `@v1` if you
want the verifier itself frozen.

## Limits

This verifies a receipt against live chain state. It is not an
audit, does not prove deployed bytes match any source, and does not
say a program is safe. Behavior claims inside a receipt cover only
the cases listed in that receipt. The verifier code in `proof/` is
vendored from the main Meridian repo at release time; it does not
track main.

## Get a receipt

Issue one with the main repo, or request a free receipt trial:
https://github.com/meridian-network-33/meridian/issues/new?template=receipt_trial.yml

MIT licensed.
