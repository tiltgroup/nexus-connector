---
name: find-loads
description: Find and list Nexus loads (shipments) by reference number, customer, carrier, coverage, delay or schedule. Use when the user asks which loads match something, for a list or count of loads, or "what's moving, at risk or uncovered".
---

# Find loads

## Pick the tool

- A reference number (PO, BOL, customer reference): `nexus_loads_by_reference`.
- The user's own loads: `nexus_signed_in_user` for their id, then `nexus_my_loads`.
- Loads without a carrier: `nexus_uncovered_loads`, or `nexus_uncovered_loads_by_pickup` when the user names a day or period.
- On the road, scheduled today, or late: `nexus_loads_in_transit`, `nexus_loads_scheduled_today`, `nexus_delayed_loads`; late by live tracking: `itracker_late_tracked_loads`.
- One customer's: `nexus_customer_search` for the id, then `nexus_customer_loads` or `nexus_customer_delayed_loads`.
- One carrier's: `nexus_carrier_search` or `nexus_carrier_by_authority` for the id, then `nexus_carrier_loads`.

When a name or reference matches more than one record, list the matches briefly and ask which one. If no tool filters by what the user asked, say so and offer the closest list; never present a partial list as the full answer.

## Answer

- Give the count first ("14 loads are in transit, showing the first 10"), then a compact table: load id, status, origin → destination, pickup and delivery appointments, customer, carrier.
- To go deeper on one load, use the track-load skill.
