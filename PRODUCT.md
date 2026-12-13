# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Inferred from the published site and the owner's brief (no separate interview; this run is an unattended redesign of the existing site): a car owner in Kazan or elsewhere in Russia who wants a bigger, more heat-stable brake kit for the street, fast road, or a track day. They need to know whether a 330–380 mm disc fits their wheels, what a 4- or 6-piston kit costs, and how to ask VRAKK to check the car and install it.

## Product Purpose

VRAKK sells and installs sports brake kits in Kazan: 4- and 6-piston calipers (Brembo, AP Racing, Alcon, Wilwood) with 330–380 mm discs and pads matched to how the car is driven. The site lets a visitor explore the hardware in 3D, configure a kit, check rough fitment by VIN or make, estimate stopping distance, and send a lead. Success is a serious enquiry with a car, a kit, and consent to be contacted.

## Positioning

A Kazan workshop that specifies, supplies, and installs named brake kits, and shows the assembly as a working 3D model rather than a catalog photo. VRAKK is not an official dealer of Brembo, AP Racing, Alcon, Wilwood, Hawk, EBC, Ferodo, or Pagid. Prices on the site are approximate until an engineer checks the VIN.

## Operating Context

The visitor is usually on a phone or a laptop, often away from the car, comparing kits before calling. The real scenes the site already serves: picking a caliper and color, decoding a VIN, reading a rough stopping-distance estimate, and sending a request by form or Telegram. Installation, bleeding, and bedding happen in Kazan after the lead.

## Capabilities and Constraints

- Static GitHub Pages site. All pages and assets must keep working from the `/stopper-site/` base path. No build step, no server-rendered app.
- Interactive 3D must stay: `assets/brake-4p.glb`, `assets/brake-6p.glb`, and the Sketchfab calipers in `assets/real/` (`brembo-4p`, `brembo-6p`, `monoblock-4p`, `monoblock-6p`, `wilwood-4p`). Hero exploded view, variant toggle, brake-heat demo, hover labels, and the configurator orbit view all stay functional. Models may be restaged and relit.
- Fitment uses `assets/fitment.json` and the NHTSA vPIC VIN API, with a WMI fallback. Wheel data credit: ANKUSI Wheel Fitment Dataset, CC BY 4.0. Disc-size figures are labeled as estimates.
- Stopping-distance block is a labeled estimate, not a measured test.
- Leads: `window.VRAKK_LEADS.endpoint` is `https://vrakk-leads.284864.workers.dev`. The form POSTs the same JSON shape. If the relay fails, the same request opens Telegram `https://t.me/hv99978` with the text prefilled. Honeypot field `website`, consent checkbox, phone formatting, and promo codes stay.
- Promo: personal `VRK-XXXX` codes (3–10%, 48 hours, localStorage) and fixed codes TRACK10 (10%) and VRAKK5 (5%). The engineer confirms the discount.
- Contacts that must remain exact: +7 (917) 229-08-89, Telegram @hv99978, Kazan.
- Prices that must remain: city kit ≈ 110 000 ₽/axle (Wilwood DynaPro, 4 pistons, plain 330 mm disc, 1 year); active ≈ 297 000 ₽/axle (AP Racing CP9660, 6 pistons, 380 mm drilled+slotted, 2 years); track ≈ 406 000 ₽/axle (Brembo GT, 6 pistons, 380 mm drilled+slotted, 2 years). Configurator brand prices, pad and disc surcharges, and the 355 mm size adder stay as coded.
- Legal pages `privacy.html` and `consent.html` keep their text (revision 9 October 2026). The operator is a private individual in Kazan; IP details are not yet added.
- Do not invent customers, partnerships, measured lap times, or official-dealer status.
- Fast, responsive, and usable with `prefers-reduced-motion`.
- 3D credits (Sketchfab CC BY 4.0, Poly Haven CC0) stay visible.

## Brand Commitments

- Name: VRAKK. Place: Kazan.
- The owner's personal identity is hacker-style, in the spirit of DedSec from Watch Dogs, and the emblem is a hooded figure. The mark must be an original hooded figure, not a copy of the Watch Dogs logo.
- The published site already uses a red chevron wordmark (`#ff2416`). That red is an existing brand color.
- The redesign must feel premium and specific. It must not look like a generic template or a typical generated landing page, and it must not be gimmicky.
- Optional motifs the owner said may be ignored: heat, glowing discs, carbon, telemetry, HUD, glitch, terminal chrome.

## Evidence on Hand

- Live page and source: `index.html`, `assets/app3d.js`, `assets/fitment.json`, GLB models, `assets/studio_1k.hdr`, `assets/render-exploded.webp`, `assets/hero-fallback.webp`, `assets/og.jpg`, `assets/favicon.svg`.
- Product copy, FAQ, prices, and the lead relay are in the repo. There are no customer testimonials, and none should be written.
- Inferred, not stated by a live interview: the primary user described above. Open: whether the owner wants the red chevron retired in favor of only the hood, and any IP/legal name beyond "физическое лицо, г. Казань".

## Product Principles

- Show the hardware. The 3D assembly is the proof; adjectives are not.
- Every number on the page is either a real spec, an approximate price, or a labeled estimate.
- A visitor must be able to call, write in Telegram, or send the form without hunting.
- The workshop voice stays plain Russian. No new performance claims.
- The site stays a static folder. Motion and pictures never block the form or the phone number.

## Accessibility & Inclusion

The existing page is in Russian, uses visible focus, labels on form fields, and a consent checkbox required before a lead is sent. Keep keyboard access, form errors that name the problem, and a readable phone link. Honor `prefers-reduced-motion`.
