---
name: quote-and-book
description: Compare the LTL freight quotes already requested in Nexus by price and transit time. Use when the user asks which quote is cheapest or fastest, what quotes are open or expiring, or wants to pick a quote.
---

# Compare LTL quotes

1. **Find the request.** With a PO, BOL, PRO, pickup or quote number, use `nexus_ltl_quotes_by_number`; to see everything still open, use `nexus_open_quotes`. If several match, ask which one.
2. **Compare.** Read it with `nexus_ltl_quote_comparison` and list the quotes by total cost with the carrier, transit time, estimated delivery, service level and expiry. Flag quotes that expired or expire soon. If quoting failed or no rates have arrived, say so with the reason given.
3. **Requesting and booking stay in Nexus.** This connection is read-only. Recommend a quote with its carrier, total cost, transit time and expiry, and tell the user to request or book it in Nexus. Never say a quote was requested or booked.
