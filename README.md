# commerce-platform

A small TypeScript service that is **governed by [Tenet](https://github.com/Arul6851/tenet)**.

This repository is deliberately a separate codebase from Tenet itself. Tenet is
a tool you point at someone else's repository, and this is that repository: it
declares its own constraints in `.tenet/tenet.json`, connects to Tenet over MCP
from outside, and gets its pull requests checked by Tenet in CI.

Nothing here imports Tenet. The only coupling is the tenet file and the MCP
server configuration.

## The constraints

`.tenet/tenet.json` declares two active tenets, both `block_merge`:

**Checkout Persistence Boundary** — `checkout` must reach persistence through
`gateway`, and must never import the `database` layer directly. The route is
`checkout -> gateway -> database`.

**Maximum Combined Discount** — customer discounts that can be combined must
never total more than 30%. `holidayDiscount` and `premiumLoyaltyDiscount` are
both in the `customer` stack group, so their percentages sum against that cap.

Both are enforced by static analysis, not by review. TypeScript compiles fine
either way; Tenet is what says no.

## Layout

```
src/checkout/checkout-service.ts        governed by the persistence boundary
src/gateway/database-gateway.ts         the only legal route to the database
src/database/raw-database-client.ts     off-limits to checkout
src/pricing/discount-policy.ts          holidayDiscount
src/loyalty/premium-loyalty-discount.ts premiumLoyaltyDiscount
src/payment/payment-service.ts
```

## Working on this repo with an agent

Check Tenet out **beside** this repository:

```
hacks/
├── tenet/               https://github.com/Arul6851/tenet
└── commerce-platform/   this repository
```

Build Tenet's MCP server once:

```bash
cd ../tenet
npm ci
npm run build --workspace=@tenet/mcp
```

Then open this repository in Claude Code. `.mcp.json` starts Tenet's MCP server
from that sibling checkout and points it at this repo:

```json
{
  "mcpServers": {
    "tenet": {
      "command": "node",
      "args": ["${TENET_HOME:-../tenet}/packages/mcp/dist/index.js"],
      "env": { "TENET_REPO_PATH": "." }
    }
  }
}
```

If Tenet lives somewhere other than `../tenet`, set `TENET_HOME` to its path.
The server runs the built `dist` with plain `node` — no `npx`, so there is no
package download when the editor starts.

Two tools become available:

- `tenet_list` — the active tenets, structured. Call it before writing code.
- `tenet_verify` — re-runs the analysis from source and returns `PASS` or
  `BLOCK` with file, line, column and the offending value for each violation.
  Call it before you finish.

The verdict is recomputed on every call, so an agent that gets a `BLOCK` can
fix the code and call again to confirm.

## Checking locally without an agent

From the Tenet checkout:

```bash
cd ../tenet
npm run cli -- check --repo ../commerce-platform
```

Exit code is 0 on PASS and 1 on BLOCK.

## Typecheck

```bash
npm install
npm run typecheck
```

This repository is self-contained: `tsconfig.json` extends nothing outside it,
and Tenet does not need to be present to compile.
