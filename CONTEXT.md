# Project: AI Yard/Interior Visualizer (AI SaaS)

> Working title: **YardGen** (placeholder — rename later).
> Goal: Let homeowners and pros upload a photo/screenshot of a yard, house exterior, or interior and tell the AI exactly how they want it to look; return realistic, style-consistent design renders and options they can save, compare, and share.

---

## 1) Problem & Opportunity

* Home and landscape design concepts are hard to visualize before spending time/money.
* Existing tools either require pro skills (CAD/BIM), are slow/expensive (manual renders), or are too generic (one-click filters).
* AI image models now enable fast, realistic design variations from everyday photos (phones, screenshots, realtor listings).

**Opportunity**: A focused, guided AI visualizer built for exterior + interior scenarios, pairing powerful models with guardrails, room/yard understanding, and shopping links to make designs actionable.

---

## 2) Vision & Positioning

* **Vision**: A "try-before-you-buy" visual design studio for any space.
* **Positioning**: Consumer-friendly like a photo app, yet credible for pros (contractors, landscapers, realtors, stagers).
* **Differentiators**:

  1. Strong prompt → render reliability via structured intents ("Change siding to cedar shingle, add black trim, expand front path with pavers").
  2. Scene awareness: exterior vs interior modes; semantic masking for sky/grass/walls/floor/windows; multi-view consistency.
  3. Material catalog + SKU backfill → shoppable outputs and takeoff hints.
  4. Side‑by‑side compares and interactive A/B sliders.

---

## 3) Target Users

* **DIY/Homeowners**: exploring style changes before hiring or buying.
* **Pros**: contractors, landscape designers, architects, realtors/stagers who need quick concept visuals.
* **Retail partners**: decor, landscaping, paint, flooring, and exterior material brands seeking visual try-ons.

---

## 4) Key Use Cases

1. **Exterior facelift**: new paint scheme, door style, roof color, siding, trim, shutters; add porch/pergola; driveway material swap.
2. **Yard redesign**: lawn-to-native garden, xeriscape, raised beds, patio, fire pit, pool sketch, fencing.
3. **Interior re-style**: flooring change, wall color/material, lighting, furniture style, layout variations.
4. **Seasonal/lighting variants**: daytime → golden hour, winter → summer landscaping.
5. **Budget tiers**: "under $2k refresh" vs "full remodel look".
6. **Pro proposal pack**: client-ready boards with renders, palettes, and shopping list placeholders.

---

## 5) Scope v1 (MVP)

* Upload photo (JPG/PNG/HEIC) or paste MLS/Redfin link → auto-screenshot import.
* Choose **Mode**: Exterior / Yard / Interior.
* Guided prompt builder:

  * Surfaces & elements (walls, roof, trim, windows, door, driveway, lawn, beds, deck, fence, lighting).
  * Styles & materials (e.g., modern farmhouse, cedar, stucco, board‑and‑batten, flagstone, herringbone brick).
  * Color pickers (hex/brand/color family).
* Smart masking (auto-segmentation) + optional brush to refine.
* Generate **3–6 variations** with consistent perspective/scale.
* Compare view: grid + before/after slider + favorite/notes.
* Export PNG/JPG; share link with watermark.
* Account + billing, rate limits, credit packs.
* Basic telemetry + feedback ("looks fake", "nailed it", "wrong surface", etc.).

**Out of scope (MVP)**: multi-room walkthroughs, CAD exports, exact bill of materials, vendor integrations beyond simple outbound links.

---

## 6) Non‑Goals

* Photorealistic structural engineering drawings.
* Precise measurement guarantees (estimates only, with disclaimers).
* Realtime AR.

---

## 7) Success Metrics

* Time to first compelling render (< 90s).
* v1 Save/Share rate > 30% of sessions.
* CSAT ≥ 4.3/5 on render quality.
* Conversion to paid ≥ 5–10% of active free trials.
* Churn < 6% monthly for pros.

---

## 8) Competitive Landscape (high level)

* General image editors (Photoshop, Canva) with generative fill.
* Vertical AI remodel apps (interior-only or exterior-only).
* 3D/BIM tools (SketchUp, Revit) — powerful but heavy.
  **Our wedge**: best‑in‑class visual try‑on for house/yard, fast and guided.

---

## 9) Technical Overview

### 9.1 Core Inference Stack

* **Model choice**: placeholder **"Google Nano + Banana"** indicates two things to validate:

  1. **On‑device/edge small model** (e.g., "Nano") for prompt normalization, segmentation hints, safety filters, and UX latency.
  2. **Cloud GPU inference** (e.g., **Banana.dev** or similar) for heavy image generation/editing (img2img/inpainting).
* Candidate generators/editors: large diffusion or image transformer models with strong **inpainting** and **style control**. Keep an abstraction layer so we can switch vendors (e.g., Google Imagen/Editor, Stable Diffusion SDXL/SD3.5, Playground, Ideogram, etc.).

### 9.2 Pipeline (MVP)

1. **Upload** → EXIF strip, orientation fix, resolution policy (target 1–2k px longest side).
2. **Scene detect** (exterior/yard/interior) + **semantic segmentation** (sky, vegetation, ground, façade, roof, windows, trim, doors, driveway, walls, floor, ceiling, furniture).
3. **Prompt structuring**: user intent → structured directives with materials & colors; add negative prompts ("do not change windows").
4. **Mask prep**: combine auto-masks + user strokes into clean matte; feathering per surface.
5. **Generator call**: img2img/inpaint with consistency constraints; multi‑seed variation (k=3–6).
6. **Post‑process**: perspective-aware shadows, edge cleanup, color matching, denoise; watermark + metadata.
7. **Storage**: originals + masks + prompts + seeds for reproducibility.

### 9.3 Web App Architecture

* **Frontend**: React/Next.js + TypeScript; Tailwind; shadcn/ui; upload & masking canvas (WebGL); magic-eraser brush.
* **Backend**: Node (REST + WebSocket progress); Prisma + Postgres (users, jobs, credits); object storage (S3/GCS).
* **Worker/Inference**: job queue (Redis) → GPU runners (Banana.dev or self-host on Modal/RunPod/AutoScale).
* **Auth & Billing**: OAuth (Google/Apple), Stripe.
* **Observability**: Sentry, OpenTelemetry; feature flags (Unleash).
* **Content Safety**: automatic safety filter before/after generation; terms-compliant.

### 9.4 Data & Privacy

* Opt‑in for training/tuning; default **no**.
* Per‑project data retention policy; regional storage.
* PHI/PII scrubber; face blurring option.
* SOC2 roadmap; DPA + SCCs for EU.

---

## 10) Product Requirements (v1)

### 10.1 User Flows

* **Onboarding** → sample projects to try without sign‑up.
* **Create Project** → upload/import link → choose mode → guided intent → masks → generate → compare → save/share.
* **Pro Mode**: brand palette presets; client presentation export (PDF deck with 3–5 variations + color swatches).

### 10.2 Core Features

* Photo import & MLS link grabber.
* Guided intent UI (materials, styles, colors, budget tier).
* Auto segmentation + brush refine.
* Image generation with variations + seed lock.
* Compare views (grid/slider), favorites, notes.
* Export PNG/JPG + share link.
* Credit system + subscriptions.

### 10.3 Quality Controls

* **Guardrails**: lock unselected surfaces; negative prompts; preserve geometry; limit hallucinations (cars/people).
* **Checks**: horizon and perspective sanity; color harmony evaluation; fallbacks (retry with stronger masks).
* **Human-in-the-loop**: quick report issues → enrich training data (optional if user opted-in).

---

## 11) Pricing & Packaging (draft)

* **Free trial**: 10 credits (one render set = 2–3 credits).
* **Starter** ($12/mo): 50 credits, HD exports, watermark off.
* **Pro** ($39/mo): 250 credits, batch uploads, brand palettes, priority queue.
* **Business** ($149/mo): 1,500 credits, team seats, shareable client boards, API access.
* **Credit packs**: $10 for 60 credits.
* **Add‑ons**: pro presentation pack export; private model fine‑tunes (BYO data).

---

## 12) Go‑to‑Market

* SEO: "exterior color visualizer", "landscape AI before after", "room redesign AI".
* Partnerships: paint, flooring, plant nurseries, hardscape vendors.
* Pros community: contractor/realtor/stager tools; affiliate revenue.
* Social: before/after reels; user showcase gallery.

---

## 13) Risks & Mitigations

* **Render realism gaps** → invest in segmentation, inpainting, and post‑processing; restrict scope to surfaces that work well.
* **IP & brand misuse** → content moderation; banned prompts list; terms enforcement.
* **Latency/cost** → hybrid stack (edge small models + burst GPUs); queueing + tiered quality.
* **Model/vendor lock‑in** → abstraction layer; A/B across providers.
* **Expectation management** → clear disclaimers; "inspiration, not exact construction docs".

---

## 14) Milestones (90‑day plan)

**Weeks 1–2**: Design flows; pick initial model provider(s); PoC on 20 test photos.
**Weeks 3–6**: Build upload → segment → inpaint → compare pipeline; Stripe; auth.
**Weeks 7–10**: Guided intent UI; quality controls; share/export.
**Weeks 11–12**: Pro features (palettes, PDF export); polish; private beta with 20 pros.
**Week 13**: Public waitlist + pricing page; iterate on feedback.

---

## 15) Open Questions / Assumptions

* "Google **Nano Banana**" intent: assume **Gemini/Gemma Nano** on-device + **Banana.dev** cloud GPUs; confirm actual providers and licenses.
* Need for **exact** material SKUs vs inspirational matches in MVP?
* Do we need multi-view consistency (front + angled) in v1, or defer?
* Do we support **floor plans** or only photos?
* What output resolution is the sweet spot (1k, 2k, 4k) vs cost/latency?
* MLS import ToS compliance for various sites.

---

## 16) Compliance & Legal

* Content policy for realistic exteriors/interiors (no people swapping, no hate/violence).
* Copyright/IP: user must own/hold rights to uploads; license to process images; watermark defaults for public shares.
* Regional privacy (GDPR/CCPA); DPA/SCCs; data retention controls.
* Accessibility (WCAG 2.2 AA) for UI.

---

## 17) Glossary

* **Inpainting**: editing parts of an image guided by a mask/prompt.
* **Semantic segmentation**: classifying each pixel by category (wall, grass, sky, etc.).
* **Prompt builder**: structured UI that translates user intent into model directives.
* **Seed**: random initialization controlling output reproducibility.

---

## 18) Appendix: Nice‑to‑Have (Post‑MVP)

* Multi‑angle render set for exteriors; panorama support for interiors.
* AR overlay on phone; LiDAR depth refine (iOS).
* Shopping list export with rough quantity takeoffs.
* Community templates (styles, palettes).
* API/Embeds for retailer partners.
