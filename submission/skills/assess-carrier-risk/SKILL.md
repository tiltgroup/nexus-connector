---
name: assess-carrier-risk
description: Check a carrier, or the carrier on a Nexus load, for signs of fraud, double brokering or cargo-theft risk, before or after booking. Use when the user asks whether a carrier is safe, legitimate or risky, or wants a security check on a load.
---

# Assess carrier risk

Read-only. Report indicators with their evidence; a person decides. Never call anyone a fraud.

## 1. Identify

Find the carrier with `nexus_carrier_search` by name or `nexus_carrier_by_authority` by MC or DOT number. For the carrier on a load, `nexus_load_summary` names it and gives the load's declared value.

## 2. Check

Read `nexus_carrier_risk_signals` and `nexus_carrier_summary`. Note the evidence for every finding, and what you could not check.

- **Standing:** do-not-use status or an active safety hold (either ends the check: high risk), whether the carrier was added manually instead of being vetted, the assessment result, FMCSA out-of-service or not allowed to operate, and broker authority held by a carrier (a double-brokering sign).
- **History with us:** total and active loads, and alerts on its latest loads. A first-time carrier on a valuable load is a risk.
- **Cargo cover:** the cargo insurance limit against the load's declared value; no cargo policy; a policy expiring before delivery; a temperature-controlled load without refrigeration breakdown cover. A missing declared value hides this check, so say so.
- **Capacity:** the carrier's trucks against its active loads. A small carrier holding more loads than it has trucks is a strong sign.
- **Contacts:** a carrier contact on a free webmail address.
- **Tracking:** open alerts on the load about simulated GPS, lost signal, off route, location mismatch, a do-not-use driver, double brokering or CDL verification (`nexus_load_tracking`).

## 3. Report

Lead with a level and the reason:

- **High:** do not use, a safety hold, cargo cover below the declared value, simulated GPS, or several strong signs together.
- **Elevated:** one strong sign or several weak ones.
- **Low:** nothing notable.

Then each finding with its evidence, what could not be checked (missing data or permissions), and next steps, for example: call back on the carrier's number from FMCSA, not one from an email; require live tracking before release; escalate to a manager.
