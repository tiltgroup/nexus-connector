---
name: compare-quotes
description: Compare the LTL freight quotes already requested in Nexus by cost and transit time, and look up lane pricing and historical rates for truckload pricing. Use when the user asks for a quote, rate, price or transit time on a lane, or wants to pick a quote to book.
---

# Compare quotes

## Truckload rates (read-only)

For a truckload price check, use the pricing data the schema offers for a lane, such as lane pricing and historical rates. Present the rate range with its source and date, and say how confident it is when the data is thin.

## LTL quotes

1. **Find the request.** This connection is read-only, so it can't request new quotes: compare the quote requests that already exist, and tell the user to request new ones in Nexus.
2. **Check for rates.** Carrier rates arrive shortly after a request. Read the quote request's status and its quotes. If no rates have arrived yet, tell the user and check again when they ask; don't poll in a tight loop.
3. **Compare.** List the quotes by total cost with the carrier, transit time, estimated delivery, service level and expiry. Flag quotes that expire soon.
4. **Booking stays in Nexus.** Recommend a quote with its carrier, total cost, transit time and expiry, and tell the user to book it in Nexus. Never say a quote was booked.
