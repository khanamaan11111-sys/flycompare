# FlyCompare

FlyCompare is a free, independent flight and trip planning progressive web app hosted on GitHub Pages.

## What it does
- Build a personal one-way or round-trip itinerary and open independent flight-search providers to check current offers.
- Compare two quotations entered manually by the visitor; estimate group and per-traveller totals.
- Estimate trip budgets, save a browser-local draft and compare it with current inputs.
- Export planning summaries, comparisons and calendar reminders. Install as a PWA for offline access to cached app assets.

FlyCompare **does not retrieve live fares, issue tickets, make reservations or confirm flight availability**. Prices and budgets are visitor-entered estimates. It is not affiliated with any airline or booking provider.

## Stage 101 audit notes
- Reviewed and corrected the HTML page title, meta description and PWA manifest description to match the actual feature set.
- Updated the offline cache version to make the revised application assets available after service-worker update.
- Manual browser testing remains required: mobile layouts; form validation; local-storage restrictions; import/export files; calendar files; cross-tab invalidation; offline install/update; keyboard and screen-reader interaction.
- Before public promotion, check the live GitHub Pages deployment and external provider links in real browsers. This source review is not an end-to-end production certification.

## Stage 106: zero-upfront-cost growth plan
1. Finish manual browser and PWA QA before public promotion; verify the deployed pages, exports, offline behaviour and links.
2. Share the canonical homepage with the in-app Share FlyCompare control; explain that comparisons use visitor-entered quotations and no tickets are sold.
3. Submit the existing sitemap through Google Search Console when site ownership is verified; indexing is not guaranteed.
4. Track early feedback manually without collecting sensitive trip details. Prioritize broken flows and clarity over adding more features.
5. Potential later monetization: clearly disclosed referral links to external travel services, or sponsorships, only after confirming provider terms, applicable law and visitor trust. Do not invent fares, claim airline partnerships, add undisclosed tracking or charge users for bookings the app cannot perform.
6. Keep free GitHub Pages hosting and ownership; revisit costs only when traffic or a validated revenue opportunity justifies them.

This is a plan, not evidence of visitors, revenue, partnerships or production certification.


## Stage 116 — easier airport entry
- Flight planner origin and destination fields accept a suggested city name or a three-letter IATA airport code.
- Recognized city names are normalized to their IATA code for route summaries, shared search links, and saved recent searches.
- Other syntactically valid three-letter codes remain usable; the short built-in city-name suggestion list is not presented as a complete airport database.
- No external API, live fare feed, account, or paid service was introduced. Existing trip, budget, quote, and browser-local storage features were left in place.
- Service worker cache version refreshed so installed PWA clients can receive the updated app shell. Offline operation still requires browser testing after deployment.


## Stage 117 — expanded airport coverage
- Added city suggestions for additional Indian airports including Kochi, Kozhikode, Thiruvananthapuram, Varanasi, Amritsar, Srinagar, Patna, Ranchi, Bhubaneswar, Coimbatore, Mangaluru, Nagpur and Indore.
- Added common city-name aliases (Cochin, Calicut, Trivandrum and Mangalore) that resolve to the corresponding three-letter airport codes.
- Kept the existing three-letter code entry path, trip data formats, local-storage keys and free planning model unchanged.
- Refreshed the PWA cache version. Verify the deployed page and offline behaviour in a browser before treating this stage as QA-complete.


## Stage 118 — additional route shortcuts
- Added one-tap route presets for Bhopal–Mumbai, Bengaluru–Delhi, Mumbai–Dubai, Hyderabad–Dubai, Chennai–Singapore and Bengaluru–Dubai.
- Presets only fill the existing origin and destination fields; users still choose travel dates and other trip details and submit the existing planner form.
- No fare feed, booking flow, external account, new storage key or paid feature was introduced.
- Refreshed the service-worker cache version. Live deployment and browser testing remain pending.


## Stage 119 — clear route control
- Added a Clear route button beside Swap airports in the trip planner.
- Clear route empties only the From and To fields, refreshes their guidance text and places keyboard focus in the From field.
- It does not erase saved searches, budget drafts, checklist progress, travel dates, or other app data.
- Refreshed the service-worker cache version. Confirm the live GitHub Pages deployment and test the control in a browser before treating this stage as QA-complete.
