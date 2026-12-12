# Admit — CPAP Solutions One-Page Website

This repository contains the Week 1 Workshop project (**From idea to a public page**) for **Admit Co., Ltd. (บริษัท Admit จำกัด)**.

## Project Context & Research
- Market context, product comparisons, and pricing leads are documented in `CPAP_Market_Research.md`.
- Treat all market statistics and dealer prices in `CPAP_Market_Research.md` as **unverified estimates** compiled on **12 December 2026**.
- Any unconfirmed warranty detail or specification must remain marked `TODO: verify` rather than guessed.

## Design System & Visual Rules
- **Brand Identity:** `admit.` — clean, trustworthy medical-device aesthetic combined with contemporary editorial typography and smooth scroll-linked motion design.
- **Color Palette (Strict):**
  - Background Canvas: `#F7F8F7`
  - Surface / Cards: `#FFFFFF`
  - Primary Ink / Active Pill: `#111827`
  - Muted Text: `#4B5563`
  - Medical Sky Blue Accent: `#0284C7` (tint `#E0F2FE`)
  - Clinical Emerald Green Accent: `#10B981` (tint `#D1FAE5`)
- **Typography:** `Inter` sans-serif with large editorial display headings (`breathe deeper.`), tabular numbers for scroll progress, and rounded pill CTAs (`rounded-full`).
- **Assets:** Use clean, self-contained vector illustrations (`<svg>`) for the brand logo and product renders so the page works reliably offline and avoids external image copyright issues.

## Page Architecture & Required Sections
1. **Top Sticky Navbar:** Custom `admit.` SVG logo on the left; smooth-scrolling links to all 7 required sections (`#image-section`, `#details-section`, `#pros-section`, `#cons-section`, `#review-section`, `#buy-section`, `#contact-section`).
2. **Hero & Interactive 3-Model Switcher:**
   - Switching between the 3 models updates all 7 sections dynamically:
     1. `AirSense 11 AutoSet APAC TRI C` — `57,900 THB`
     2. `AirSense 10 AutoSet APAC TRI C` — `42,900 THB`
     3. `AirSense 10 AutoSet for Her APAC TRI C` — `46,900 THB`
3. **7 Required Sections (in exact order):**
   - `01 / Product Image`
   - `02 / Details & Specs`
   - `03 / Pros`
   - `04 / Cons`
   - `05 / Editorial Review`
   - `06 / How to Buy`
   - `07 / Contact` (always last)

## Rules for All Work & Edits
1. **Never invent data or reviews.** Do not add fake customer testimonials, invented star ratings, or unverified medical claims.
2. **Medical safety compliance.** Never claim a CPAP device "cures" or "diagnoses" sleep apnea. Keep the "Talk to a Doctor First" notice visible near the purchase section.
3. **Single-source product data.** All model specs, pros, cons, prices, and SVG visuals live inside the structured `CPAP_DATA` object in `index.html`—never hardcode conflicting specs across sections.
4. **No secrets in code.** Never commit API keys, tokens, or `.env` files to this public repository.
5. **Preserve company contact info:**
   - Admit Co., Ltd. (บริษัท Admit จำกัด), Lat Phrao Soi 101, Khlong Chan, Bang Kapi, Bangkok 10240
   - Hours: Mon–Fri 09:00–18:00 | Tel: 02 036 9090, 098 330 3322 | Email: `@Admitstudio` | LINE: `@admitstudio`