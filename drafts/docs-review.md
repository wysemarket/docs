# Docs review

Checked against `flock/partner-service` (local branch `feat/admin-demand-withdrawal-account`, commit df5fd37). Confirm this matches what is deployed.

## Questions for engineering

1. What are the public API addresses for sandbox and production? The docs use `BASE_URL`.
2. `snapshot` and `snapshots`: is batch `fill_cursor` live? The old text said it needs a build that includes "DNA #319". I removed that internal reference.
3. Market status is `ACTIVE` in Builder examples and `OPEN` in Market Maker examples. Is that right?
4. The candles example returns no candles. What does a real response look like?
5. The price history example has no points. What does one point look like?
6. The single-market page (Market Makers) promises a minimum order value, but its example does not show `min_notional`. Is it returned?
7. Builder errors: the table lists names like `unauthorized` and `conflict`, but the code returns codes like `TRADE_CONFLICT` and `DNA_UNAVAILABLE`, or only `detail`. Which should developers rely on? Should `DNA_UNAVAILABLE` be public?
8. These exist in the code but are not documented: API keys, webhook endpoints, statements, reports, treasury limits and moves, sandbox endpoints. Which should be public?
9. The API title and `flock` portal docs still say "Partner API". The portal also has the old signing text, `$(uuidgen)` examples and old terms. The code description says the environment is signed, but the code does not sign it.
10. Should the footer's "Wyse Partner terms" and "Wyse Market Maker terms" be renamed? These are legal document names, so I left them.
11. The key form for Builders uses other permission names than the docs ("View markets", "View customer accounts", "View trades"). Which should the docs use?
12. No Builder endpoint returns HTTP 429 in the gateway code, and an upstream 429 becomes 503. Should the Builder `rate_limited` row stay?
13. Are Market Maker account balances in naira? The docs say so, but the gateway passes the values through without a unit.

## Changes by page

| Page | Change |
| --- | --- |
| All | New terms: WyseMarket API, Builders, Market Makers, WysePartners |
| All endpoint pages | Added who can use it |
| POST and PUT examples | `$(uuidgen)` replaced with `$IDEM`, because the key is part of the signature |
| Authentication | Removed the wrong "environment" signing line. Added Market Maker permissions. Python helper can now reuse an idempotency key |
| Errors | Added missing codes, widened the meaning of `forbidden`, removed a duplicate note |
| Find a customer, Prices now | Added the required query parameter to the example |
| Preview, Get a quote | Outcome is `YES`, not `Yes` (selling matches the exact text). Added errors |
| List trades | Example state `filled` changed to `completed` |
| List markets (Builders) | Explained how to get the next page |
| Limits pages, Money and fees | Defined atoms |
| Set a customer's limit | Example amount changed to match its response |
| Place an order | Said when `session_epoch` is required |
| Record an identity check, Place a trade | Added or clarified errors |
| Session, snapshots | Split dense text into short sections |
| Home, overviews, introduction, concepts, funding, webhooks | Plainer wording and definitions |

## Not done

- Comparison with Polymarket and Kalshi.
- A browser preview. The Mintlify CLI needs a newer Node.js.
- Renaming the `demand-partners/` and `partner-api/` folders, which would change page URLs.
