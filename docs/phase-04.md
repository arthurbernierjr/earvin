<!-- Two cafe versions share one PostgreSQL store. Check the first boot rules and database contract here when a second worker refuses to start. -->

# Phase 4 · Two cafes, one order

Ann orders two burgers and a taco for $13.85. While her cart is open, the cafe raises the burger price from $5.95 to $8. She refreshes the page and lands on a new version of the app. Which price does she pay?

Ann keeps her original quote. Each line holds the price the customer saw when they added that dish. Bob starts a new order and pays today’s $8 price. Both copies of Goat Cafe read those prices from the same database. If either release started by loading its sample menu again, it could silently undo the cafe’s price change.

## What survives a release

```text
                  One configured public origin
                 Two private loopback listeners
             ┌────────────────┬────────────────┐
             │      r042      │      r044      │
             │  Wardell/Kofu  │  Wardell/Kofu  │
             └────────┬───────┴────────┬───────┘
                      │ same keys      │
                      └───────┬────────┘
                              ▼
                   One PostgreSQL database
           ┌──────────────────┼──────────────────┐
           │                  │                  │
       Accounts         Open and paid         Live menu
      Ann and Bob      orders with quotes    Burger $8.00
                              │
                   Ann’s receipt $13.85
                   2 × $5.95 + 1 × $1.95
```

A release owns its code and temporary directory. PostgreSQL owns customer records and the menu. Operators supply the stable keys from outside the archive. Goat Cafe keeps its bearer token in browser storage. Wardell verifies it on each authenticated request. The app does not exercise a separate Kofu cookie login.

## First boot

Use the [CLI walkthrough](../README.md#set-up-the-database-and-start-a-private-candidate) with a new disposable store. The local alpha assumes a trusted signed Goat Cafe app, its four top-level models and a dedicated public schema. Use `npm run acceptance` to create and remove the entire test environment automatically.

1. **Review the target.** Confirm the database, trusted public key, plan and archive digest. Use independent random keys. An inventory such as `{"POSTGRES_URI":1,"SECRET":1,"KOFU_SESSION_KEY":1}` records version numbers only.
2. **Initialize once.** The `state-init` command requires `--approve-init`. Earvin refuses an occupied public schema. Wardell connects without starting HTTP and creates its tables. Earvin records the contract and initializing digest in a single row in `public.earvin_state`.
3. **Review and load the menu.** Use `state-seed --approve-seed` with the same digest. The four application tables must still be empty. Wardell writes seven categories and 22 dishes in a transaction. Another initialization or seed attempt fails.
4. **Start both releases.** Run `candidate` in two terminals using the respective release pins and the same environment. Each gets an OS-selected private port. Compare `publicOrigin` and `schema` in the JSON status. The private URLs should differ. Stop either with Ctrl+C. Keep the other running and check the same order.

## When startup stops

Earvin checks the signed application name, public origin, schema label and binding versions against the stored contract. It also compares a digest of the Wardell model catalog, including embedded line items. A database-specific challenge verifies both keys without storing the keys. Changing a key while keeping its version number still fails.

The worker checks Wardell’s saved registry and table presence before connecting the app. Wardell then checks physical columns and indexes using its own adapter. The verified app instance is the one that starts HTTP. Review model changes separately, including seemingly harmless additions. This conservative preset can reject a reordered declaration. It has no command to migrate, adopt a populated database, rotate keys or promote traffic.

Setup takes an exclusive transaction advisory lock. Candidate checks share the corresponding read lock. These locks coordinate cooperating Earvin processes. Keep independent schema writers offline. Wardell and Earvin commit through separate connections. If a process dies after Wardell commits but before Earvin records completion, inspect the tables and marker before acting. Earvin refuses to claim an occupied database or reseed populated tables. Recreate only a disposable test store. Never clear customer tables to force a retry.

## What the acceptance test proves

The test builds two different commits with a single disposable signing identity. It verifies the build marker in server HTML, client JavaScript and an authenticated menu response. Both versions exercise all ten API routes. Concurrent edits cross the two listeners. A pair of simultaneous checkout requests must return one HTTP 200 and one HTTP 409. A direct SQL read confirms one paid order for Ann at exactly 1,385 cents.

Desktop, tablet and phone browsers open carts on r042. The harness stops the first listener and starts r044 on its old port while the other listener remains available. Each tab reloads and checks the original token, cart ID and quote before checkout. Both workers and PostgreSQL then restart. Each browser verifies the receipt again, signs out and signs back in. This deliberate private port reuse can interrupt connections. Phase 5 will test live switching through NGINX.

The benchmark keeps six menu readers and one sequential cart writer in each comparison. The shared run alternates requests across both versions. Its recovery time covers PostgreSQL and both workers. Compare single-worker restarts separately.

## Local results · December 16, 2026

The compiled CLI and thirteen engine modules reached 100% line, branch and function coverage. All 62 Earvin tests passed without skips. The 31-file npm package installed independently and passed initialization, seeding and a candidate check. The seven cafe domain tests and twelve browser journeys passed. The desktop, tablet and phone runs each covered the checkout, an unpacked archive, one supervised candidate and the two-version sequence. Coverage measures Earvin’s compiled runtime separately from the cafe, test harness and benchmark.

| Setup | Menu reads/s | Menu p95 | Cart edits/s | Cart p95 |
| --- | ---: | ---: | ---: | ---: |
| Direct checkout | 2,589 | 5.04 ms | 223 | 5.79 ms |
| Unpacked release | 2,643 | 4.13 ms | 223 | 5.91 ms |
| One candidate | 2,559 | 5.06 ms | 222 | 5.98 ms |
| Two releases sharing PostgreSQL | 3,067 | 4.89 ms | 212 | 5.98 ms |

In this local run, alternating between two workers increased read throughput by 19.8% and reduced edit throughput by 4.4% against one candidate. Relative to the unpacked release, one candidate handled 3.2% fewer reads and 0.3% fewer edits. Each setup used 3,000 measured reads and 500 measured edits. These sequential measurements cannot establish a persistent difference.

One candidate started in 912 ms and restarted in 974 ms. Restarting PostgreSQL and both workers took 2.245 seconds. All three double builds agreed on the signed output under one test key. Median double build and signing time was 5.84 seconds. The full results are in `artifacts/phase-04.json` and browser evidence is in `artifacts/shared/`.
