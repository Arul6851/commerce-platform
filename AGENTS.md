<!-- TENET:BEGIN — generated from tenet.json v1, do not edit -->

## Tenets

2 active tenet(s) constrain this repository. They are enforced
deterministically by static analysis, not by review — code that violates one
is blocked even when it compiles and its tests pass.

### Checkout Persistence Boundary

- id: `checkout-persistence-boundary`
- enforcement: `block_merge` (severity: critical)
- scope: `checkout`, `gateway`, `database`

Checkout must access persistence through DatabaseGateway and must never directly depend on the database layer.

  `checkout` must not import `database` directly.
  Required route: checkout -> gateway -> database

### Maximum Combined Discount

- id: `maximum-combined-customer-discount`
- enforcement: `block_merge` (severity: critical)
- scope: `pricing`, `loyalty`

Maximum combined customer discount must never exceed 30%.

  Combinable discounts in stack group `customer` must never total more than 30%.
  Every declaration in that group counts toward the cap, across all files.

Run `tenet_verify` (MCP) or `tenet check` before you finish. The verdict is
recomputed from source on every call.

<!-- TENET:END -->
