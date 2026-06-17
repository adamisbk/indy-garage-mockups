# Customer App Mockups — Indy Garage

Strawman v1 of a customer-facing app for Indy Superbikes. Built as static HTML using the **Indy Superbikes design system** (yellow on black, Saira Condensed display, Barlow body, Spline Sans Mono for specs).

## What's here

- `index.html` — viewer with all 5 phone-sized screens side by side
- `design-system/` — copied from the design-system bundle (June 2026) so the mockup consumes the real brand tokens

## How to view

- **Live (share this with the team):** https://adamisbk.github.io/indy-garage-mockups/
- **Locally:** `open /Users/eck/Dev/indy-garage-mockups/index.html`

Side-scroll horizontally to see all 5 phones. Each is at native iPhone-14 size (390 × 844).

## What's in the strawman

1. **Home** — Bike profile (2018 YZF-R6), current mileage, "Next service due" card with primary CTA, quick actions, at-a-glance stats.
2. **Service history** — Vertical timeline with Indy entries, a self-logged entry, and an imported entry from a prior shop. Filter chips up top.
3. **Up next** — Detail for "Chain maintenance" with the *why*, what's involved, and dual CTAs: book it or do it yourself.
4. **Book service** — Service-type chips, day picker, time slots (real Indy hours: Mon/Sat 10–2, Tue–Fri 10–5), notes field, "request appointment" CTA (framed as a request since Lightspeed has no API).
5. **Maintenance guide** — Chain clean & lube. Persona-3 (friendly summary, time/difficulty/cost stats, tools, parts you can add to an order) up top. Persona-1 (R6-specific torque + slack specs from the service manual, with explicit "verify against your bike's manual" disclaimer) collapsed below. "Or have us do it" CTA at the bottom is the **liability escape valve**.

## Strategic decisions baked in

- **Acquisition not retention.** Onboarding is self-service. Every screen has a path that leads to a booking.
- **Persona 3 + Persona 1 progressive disclosure** on the guide screen — friendly summary first, specs section second.
- **Booking is a *request*, not a confirmed slot.** Lightspeed has no API; the request goes to the shop and a human confirms within 1 business day.
- **Liability handled three ways:** (1) cite the source manual on every spec, (2) explicit "verify against your bike's manual" disclaimer, (3) the "or have us do it" CTA always offered as the safe alternative.
- **Indy branding everywhere.** Wordmark only at the top of the home screen; the rest leans on consistent yellow accents.

## Known gaps / open questions

- **Bike photography is placeholder.** Per the design system, all imagery is hazard-pattern fills until real shop/bike photos arrive.
- **App name** is "Indy Garage" — working title. Could equally be just "Indy Superbikes" or something else.
- **Notifications, profile, multi-bike support, and onboarding flow are not mocked.** Next iteration if approved.
- **Lucide icons via CDN** are substitutions — same as the design system caveat.

## Next steps

1. Open the file, react to the visual direction.
2. Decide if any screen needs to be cut, added, or reframed before showing the team.
3. Use the file as the strawman for Sessions 1–3 of the brainstorming plan (`~/.claude/plans/we-re-starting-to-frame-lovely-pearl.md`).
