---
id: STORY-016
type: story
title: Kit BOM, order fulfillment, customer photo privacy retention & physical xTool QA
status: draft
signals:
  - SIG-043
epic: EPIC-008
iteration: 2
tasks: []
domains:
  - web-shop
  - order-management
  - job-prep-and-fabrication
repos:
  - fe
  - be
journeys:
  - UJ-003
  - UJ-005
actor: operator
living_docs:
  - domains/web-shop/requirements.md
  - domains/job-prep-and-fabrication/requirements.md
owner: "@milicaglumicic-speedstep"
date: 2026-12-27
---

# STORY-016: Kit BOM, order fulfillment, customer photo privacy retention & physical xTool QA

## Value Statement
**As a** workshop operator, **I want** kit pricing/BOM, private photo retention policies, Admin xTool downloads, and physical test-plot QA documented and verified, **so that** every shipped Paint-by-Numbers kit is profitable, legally compliant, and physically crisp.

## Acceptance Criteria *(Draft — refine after Iteration 1 demo)*
1. **Authoritative Kit Pricing & BOM:** Server-side pricing covering canvas (`A4` vs. `40×50`), **Assembled** frame vs. **Rolled** shipping tube, **1–2 brushes**, and **12 / 24** filled acrylic pots (plus refill ml estimate).
2. **Admin Fulfillment Pack:** Inside `/admin/orders`, operator downloads private xTool `.SVG`, numbered reference print sheet (PDF/PNG for the buyer to follow), and master-bottle refill pick list.
3. **Privacy & Retention (GDPR / ZZPL):** Customer photos stored in private Object Storage with explicit consent, no public URLs, and automated purge after order delivery/retention window.
4. **Physical xTool QA (`EVO-NNN`):** Test-plot one **A4 / 12-color** preset (e.g., *Natureland Map of Serbia*) and one **40×50 / 24-color** portrait on real gessoed canvas using xTool pen-plotting attachment; verify line crispness, readability of smallest numbers, speck-merge legibility, and acrylic coverage over grey pen ink.
