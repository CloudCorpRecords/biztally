# BUILD REPORT — biztally

Clean-room rebuild of `com.instilus/gpsr` v1.0.1
(remote-only MCP server at `https://www.instilus.com/mcp`), regenerated
2026-12-08 as a forwarding client for Publish Wave 36 (the
original build tree was deleted by the 2026-11-27 storage
cleanup; this tree was regenerated from the surviving spec
and parity fixture). Package: `@reneturcios/biztally`
0.1.0, registry name `io.github.CloudCorpRecords/biztally`.

## Surface built

Full surface: **8 of 8 captured tools built**, no omissions.

| Tool | Required fields as served |
|------|---------------------------|
| `forge_business_valuation_estimate` | annualRevenue, costOfGoodsSold, operatingExpenses, ownerPay, fairMarketSalary |
| `forge_ebitda` | annualRevenue, costOfGoodsSold, operatingExpenses |
| `forge_break_even` | fixedCostsPerMonth, pricePerSale, variableCostPerSale |
| `forge_profit_margin` | cost |
| `forge_freelance_rate` | targetAnnualIncome, workingWeeksPerYear, billableHoursPerWeek |
| `forge_acquisition_affordability` | askingPrice, deposit, interestRatePercent, loanYears, annualProfit |
| `forge_competitor_research_method` | question |
| `forge_shopify_store_audit` | domain |

Each served tool carries exactly the keys
`description, inputSchema, name`, exactly as captured. The tool literals
were generated programmatically from
`harness/fixtures/biztally.json` by
`publish/wave36-work/gen_wave36.py` (parse + re-serialise,
template substitution into `src/forward.ts`) — never
retyped — and a post-generation check (the
registration-integrity test suite, plus the parity
harness) confirmed the served literals deep-equal the
fixture's 8 tool objects, in order. Tools are
registered via the MCP SDK low-level Server API
(`ListToolsRequestSchema` / `CallToolRequestSchema`
handlers), not McpServer+zod.

## Fixture conflicts

**None.** The spec and the fixture agree on the tools'
names, descriptions, required fields and property shapes.

## Labelled reconstructions (from the spec's Wire section)

- Upstream endpoint pinned: `https://www.instilus.com/mcp`.
- Env override `UPSTREAM_BASE_URL` — labelled reconstruction.
- The registry record declares NO headers on the remote:
  no auth header is ever sent, under any environment.
  Tests assert that no `Authorization` header (and no
  `X-API-Key` header) is sent with an empty environment,
  with a key-style variable present, and with
  `AUTHORIZATION` / `API_KEY` variables present.
- Error rendering `biztally error:` text for upstream
  failures — labelled reconstruction.
- Upstream results pass through verbatim, including
  `isError` and extra fields. tools/call is forwarded as
  streamable-HTTP JSON-RPC: initialize (protocolVersion
  `2025-03-26`) → notifications/initialized → tools/call,
  honouring `Mcp-Session-Id` when issued; plain-JSON and
  SSE replies are both parsed. The forwarding core takes
  an injectable fetch; tests stub the upstream — no live
  network calls in tests.

## Deviations

None.

<!-- VERIFICATION: completed by fill_report.py after prep + gates -->
