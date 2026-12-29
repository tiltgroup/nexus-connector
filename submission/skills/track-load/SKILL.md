---
name: track-load
description: Find a Nexus load (shipment) and report where it is right now using iTracker live tracking. Use when the user asks about a load's status, location, ETA, delay, driver or stops, by load number, reference, customer or carrier.
---

# Find and track a load

Nexus holds the load; iTracker holds its live tracking. Every call runs as the signed-in user, so only loads that user can see are returned.

## 1. Find the load

With a Nexus load number, go straight to step 2. With a reference, customer or carrier, find it as in the find-loads skill. If several loads match, list them briefly (id, status, origin → destination, pickup date) and ask which one.

## 2. Read its tracking

- `itracker_load_live_tracking` with the load id as text: tracking status, ETA, delay, stops and each driver's last location. When several trackers come back, use the one whose drivers are tracking. No result means the load isn't tracked in iTracker; say so and use Nexus only.
- `nexus_load_tracking` for its stops, latest check calls and open alerts, and `nexus_load_summary` when the user also asks about its freight, parties or rates.

## 3. Answer

Lead with the answer: where the load is, whether it is on time, and the ETA to the next stop, with times in the stop's local time zone. Then add the last position and when it was recorded, and any open alerts. Say clearly when tracking data is stale or missing rather than guessing.

This connection is read-only: tell the user to make any change in Nexus.
