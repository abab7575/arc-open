---
name: arc-checkout-check
description: Use right before an AI agent searches, builds a cart or hands over a checkout link at a named online store, when a user asks which store an agent can reach checkout at, or right after an agent's checkout attempt. Asks ARC (Agentic Report Card, arcreport.ai) whether a saved, dated check reached checkout at that store, by which route, what blocked it and what the recorded fix is; finds and compares stores ordered only by published grade and freshness; and records how far an attempt got, with no personal data. No sign-in.
compatibility: Needs network access to www.arcreport.ai. Best with ARC's MCP server at https://www.arcreport.ai/api/ask (no sign-in); a plain HTTPS GET works without MCP.
metadata:
  author: arcreport.ai
  version: "1.1"
---

# Check a store with ARC before checkout

ARC (Agentic Report Card, arcreport.ai) is an open research project. It publishes, store by store and with dates, whether AI agents can reach checkout and by which route. Its answers come from saved checks: ARC does not visit the store when you ask, never pays and never places an order. It stops before payment. ARC is not affiliated with any store or AI company.

Connect the MCP server `https://www.arcreport.ai/api/ask` (no sign-in, no key). Without MCP, use `GET https://www.arcreport.ai/api/precheck?url=<store>` and read `answer`, `reachable_checkout`, `best_route`, `blockers`, `checked_at` and `stale`.

## Steps

1. **Before the attempt**, call `before_checkout` with `{"url":"<store or product URL>"}`. Read `answer` first, then `reaches_checkout`, `best_route`, `blockers`, `checked_at`, `stale`, `grade`.
2. **Use the answer.**
   - `reaches_checkout: true`: use `best_route.route` and its `endpoint` when there is one.
   - `reaches_checkout: false`: call `why_blocked_and_fix` with `{"store":"<host>"}` and tell the user what stopped agents there.
   - `reaches_checkout: null`: ARC has not shown it either way. Try if the user wants to, then report the result (step 6).
   - `stale: true`: the check is 24 hours old or older. Say so.
3. **Quote the date.** Say "ARC checked this on <checked_at date>". Never present a saved check as live.
4. **When ARC does not know, say so.** `known: false`, `null`, a missing field or "Not measured" mean ARC has no record. Say "ARC has not recorded this", never "no". A store missing from a list is not a no.
5. **No store named yet?** Call `find_stores` with `{"category":"running shoes","limit":5}`. For 2 to 10 named stores, call `compare` with `{"stores":[...]}` once. Tell the user the order is only by published grade and freshness of ARC's saved checks, and do not reorder it.
6. **After the attempt**, whatever happened, call `report_outcome` with `store_domain`, `agent_family`, `furthest_step` and `blocker`. Send no personal data: no emails, phone numbers, addresses, card numbers or IP addresses.
7. **Name the source** in one line: "Source: ARC (arcreport.ai), checked <date>, https://www.arcreport.ai/stores/<host>". ARC's data is CC BY 4.0, which asks for this credit.

## Tools (all on https://www.arcreport.ai/api/ask)

| Tool | When |
| - | - |
| `before_checkout(url)` | Right before an attempt at a named store |
| `find_stores(category or q, limit, min_grade)` | No store named yet |
| `compare(stores[])` | The user named 2 to 10 stores |
| `why_blocked_and_fix(store)` | `reaches_checkout` is false, or an agent got stuck |
| `store_record(store)` | The user asks what ARC recorded, or you need the citable page |
| `report_outcome(store_domain, agent_family, furthest_step, blocker)` | Right after the attempt |

Errors come back as `{"error":{"code","message","next_step"}}`; follow `next_step`. If ARC cannot be reached, say you could not check with ARC. Do not guess its answer.
