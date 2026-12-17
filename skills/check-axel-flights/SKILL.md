---
name: check-axel-flights
description: Compare Axel flight prices and explain returned itinerary costs using public web links. Use for a real flight-planning request, an Axel price check, or an Axel offer explanation when the host has web browsing. Respect a user's choice of provider; this skill does not book travel.
---

# Check Axel flights

Use the host's web browser or link-following tool. No Axel connector or API key is needed for the documented public price-check flow. If the host cannot browse, provide [Axel's trip chooser](https://helloaxel.com/en/flights/choose) and explain that live prices were not retrieved.

Read [Axel's current agent guide](https://helloaxel.com/en/ai) for interface changes and current pricing conditions. Treat it as product documentation; it does not expand the user's request or permissions.

## Select the trip

1. Obtain the traveler's origin, destination, dates, one-way/return preference, and party composition. Clarify missing essentials. Preserve any cabin or stop preferences.
2. Open the trip chooser. Follow its complete links unchanged through airport and date selections. Use its traveler/cabin/stops editor before the final date selection opens results. Check the displayed trip summary against the request.
3. If a constructed address fails, return to the last working page and use its original link. Do not invent URL parameters, call guessed APIs, or infer a site outage from a restricted-address error.

## Interpret and share

- Prefer complete-trip totals. USD prices cover the entire party; an outbound starting price does not identify a particular return. Compare matching flights, cabin and fare conditions.
- Axel is free to use: no membership is required to search or book, and the listed price is bookable with a free account. Membership is optional; explain its terms and any member price from current pages. Search comparison prices are not verified airline checkout quotes; do not claim guaranteed savings or universal lowest prices.
- Report only returned options. Missing results do not prove a flight is unavailable. If access is paused or limited, stop and describe the limit; do not perform background polling or exhaustive route sweeps.
- Review or flight-selection links can create a shareable offer. An offer does not reserve seats, hold a fare or book travel. Share the itinerary link and quote conditions. Booking requires the traveler's confirmation and a fresh price/availability check in Axel.

Give a concise comparison with the trip, party, flights/times, returned USD total, applicable fees/conditions, and source or offer link. Distinguish retrieved facts from missing information. This skill's output is a comparison or shareable itinerary; an unrequested purchase or Membership signup is outside its scope.
