---
id: STORY-017
type: story
title: Frontend Paint-by-Numbers Studio, photo upload tips & Serbia curated gallery
status: scoped
signals:
  - SIG-043
epic: EPIC-009
iteration: 1
tasks: []
domains:
  - web-shop
repos:
  - fe
journeys:
  - UJ-003
actor: buyer
living_docs:
  - domains/web-shop/requirements.md
  - domains/web-shop/design.md
  - domains/web-shop/test-cases.md
owner: "@milicaglumicic-speedstep"
date: 2026-12-27
---

# STORY-017: Frontend Paint-by-Numbers Studio, photo upload tips & Serbia curated gallery

## Value Statement
**As a** buyer, **I want** to pick a curated Serbia photo or drop in my own photo, choose canvas size and color complexity from simple dropdowns, drag the crop frame directly on my image, toggle with/without a wooden frame, see a visual palette of paint pots, and check out cleanly, **so that** configuring and ordering a kit feels effortless and trustworthy.

## Acceptance Criteria
1. **Studio Switcher & Serbia Gallery:** Add **Paint-by-Numbers** studio tab (`3D Mape u Ramovima` | `Slikanje po Brojevima NOVO`) integrated into the decluttered storefront layout, showcasing real-photo Serbia presets (**Beograd — Kalemegdan**, **Beograd — Ušće**, **Reljef Srbije**).
2. **Photo Upload & Quality Tips:**
   - Copy uses *"Ubaci svoju fotografiju"* (no *"otpremi"*).
   - Visible bilingual (`SR`/`EN`) tips: main subject **60–80%** of frame, simplified background option for portraits, recommended resolution **1500×2000 up to 3000×4000 px**, client-side resolution feedback badge, and required copyright confirmation checkbox.
3. **Clean Dropdowns & Final-Only Pricing:**
   - **1. Format platna** as a `<select>` dropdown listing only the 7 size labels (`21×30`, `30×30`, `30×40`, `Diptih 2× 30×40`, `Triptih 3× 30×40`, `40×50`, `50×70`) — no descriptions, badges, or intermediate prices.
   - **2. Složenost i broj boja** as a `<select>` dropdown (`Brzi set · 6 boja`, `Početni · 12 boja`, `Napredni · 24 boje`) — decoupled from canvas size, no intermediate prices.
   - **Final price only** appears in the bottom summary (`Ukupna cena seta`).
4. **Live Proportional Preview, Frame Toggle & Drag-Only Crop:**
   - Preview scales proportionally to physical cm dimensions with horizontal/vertical `cm` rulers (and panel seam dividers for Diptych/Triptych).
   - Synced **`Bez rama` / `Sa drvenim ramom`** toggle (both in preview toolbar and Step 3), **`Klasično (belo platno)` / `Pastelna pomoć (14%)`**, and **`Auto | Uspravno | Položeno`**.
   - **Drag-only crop frame** (no slider) directly over a full-photo thumbnail whenever the canvas orientation/aspect crops the photo, plus **`Centriraj`** reset.
   - **3-way Compare** tab: `Originalna slika` | `Naslikano` | `Šablon sa brojevima`.
5. **Visual Paint Pots & Clean Customer Copy:**
   - Replace text-heavy swatch lists and contrast text with **top-down circular paint pots** (numbered, glossy fill, `×2`/`×3` extra-pot badges; no color names, brand codes, or contrast `ΔL*` readout).
   - Consistent kit contents copy (`{colorCount} akrilnih boja u numerisanim posudicama` + optional extra-pot note, **`2 četkice (2 veličine)`**, organizer tray, A4 reference sheet, optional wooden frame, protective shipping box; no merged-specks count).
   - **Zero** machine/tool/paint-brand jargon (`xTool`, `Omni`, `CNC`, `UV`, `PLA`, `3D-štamp`, `Eco-Solvent`, `Latex`, `Royal Talens`, `Amsterdam`). Word `posudica`/`posudice` is allowed.
6. **Checkout, Admin Safety & Mobile:**
   - Real `OrderDrawer` checkout supporting both 3D Map and PBN orders: **`Kurirska dostava (Srbija)`** vs **`Lično preuzimanje (Zemun / Novi Beograd)`**, **`4.500 RSD`** free-shipping progress bar, and **`−10%`** bundle discount on `2+` items.
   - Safe rendering of PBN items inside `AdminPortal` without crashing on missing 3D map exports.
   - No raw `.SVG` download exposed in `fe`; responsive layout verified at `390×844` with `0px` horizontal overflow.
