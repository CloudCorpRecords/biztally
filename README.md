# biztally

Small-business calculators: valuation, EBITDA, break-even, margins, freelance rates, store audit. biztally is a local forwarding client for the hosted MCP service at www.instilus.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`forge_business_valuation_estimate`** — Estimate what a small business is worth using Normalised EBITDA and typical small-business earnings multiples. Required: `annualRevenue`, `costOfGoodsSold`, `operatingExpenses`, `ownerPay`, `fairMarketSalary`.
- **`forge_ebitda`** — Calculate EBITDA and adjusted EBITDA for a small business. Required: `annualRevenue`, `costOfGoodsSold`, `operatingExpenses`.
- **`forge_break_even`** — Work out how many sales a month a business needs to cover its costs, and how many to hit a target profit. Required: `fixedCostsPerMonth`, `pricePerSale`, `variableCostPerSale`.
- **`forge_profit_margin`** — Convert between profit margin and markup, and work out the price a target margin requires. Required: `cost`.
- **`forge_freelance_rate`** — Work out the hourly or day rate a freelancer or consultant needs to charge, once unbillable time is accounted for. Required: `targetAnnualIncome`, `workingWeeksPerYear`, `billableHoursPerWeek`.
- **`forge_acquisition_affordability`** — Check whether a business being bought can pay for its own purchase out of profit, and what happens if it underperforms. Required: `askingPrice`, `deposit`, `interestRatePercent`, `loanYears`, `annualProfit`.
- **`forge_competitor_research_method`** — The method for researching competitors or a market before committing money, and what each finding is worth. Required: `question`.
- **`forge_shopify_store_audit`** — Audit a real Shopify store from its public pages and score it out of 100 for speed, SEO, trust and product pages. Required: `domain`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/biztally mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "biztally": {
      "command": "npx",
      "args": ["-y", "@reneturcios/biztally", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/biztally
docker run --rm ghcr.io/cloudcorprecords/biztally forge_business_valuation_estimate '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
biztally forge_business_valuation_estimate '{"annualRevenue":1,"costOfGoodsSold":1,"operatingExpenses":1,"ownerPay":1,"fairMarketSalary":1}'
biztally forge_ebitda '{"annualRevenue":1,"costOfGoodsSold":1,"operatingExpenses":1}'
biztally --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://www.instilus.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so biztally sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `biztally error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 8 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
