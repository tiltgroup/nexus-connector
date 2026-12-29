---
name: triage-alerts
description: Review and triage open shipment alerts and exceptions in Nexus, such as delays, lost tracking signal, off-route trucks, missing documents, detention and claims. Use when the user asks what needs attention or which loads have problems.
---

# Triage exceptions and alerts

## 1. Pull the open alerts

`nexus_active_alerts` lists the unresolved alerts the user has not snoozed, most severe first. Keep only the severity or type the user asked about. For problems drivers reported themselves, add `itracker_open_driver_issues`; for lost signal, `itracker_lost_signal_loads`.

## 2. Triage

- Group the alerts by severity, highest first, then by load, so one problem load reads as one item.
- For tracking-related alerts (lost signal, off route, stopped, pickup or delivery delay), check the live picture with the track-load skill before recommending action.
- For each item give: what happened, how long it has been open, the likely next step (call the carrier, update the customer, request documents) and who would normally own it.
- When more alerts exist than were returned, say how many you reviewed out of the total.

## 3. Acting on alerts

This connection is read-only. List the alerts the user wants to change and the action for each, tell them to make the change in Nexus, and never say an alert was changed.
