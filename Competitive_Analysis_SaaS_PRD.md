<!--
HCL Software brand applied: Dark Teal #17707F (H1/primary), Software Teal #2EC0CB (accent),
Ice Blue #DCE6F0 (table headers), Arial typeface. Render with HCLSW theme.
-->

# Product Requirements Document — CompetIntel
### A Competitive-Analysis SaaS Platform

| | |
|---|---|
| **Document owner** | Product Management, HCL Software |
| **Status** | Draft v1.0 |
| **Last updated** | 2026-06-30 |
| **Classification** | Confidential — Internal |
| **Source artifacts** | `competitive_analysis_megaprompt.md`, `Competitive Analysis Sample.pptx`, `CompetitiveAnalysisToolExample.xls` |

> **One-line:** A SaaS tool that turns a feature-level competitive scoring grid into a defensible, customer-facing competitive summary and roadmap projection — automatically, with the math (variance ranking, A/B/C/D classification, roadmap simulation) as the engine, not the human.

---

## 1. Background & Problem

Today this workflow lives in a hand-built Excel heat map plus a hand-built PowerPoint slide (see attached `.xls` / `.pptx` source artifacts). The model works but is fragile and manual:

- Scoring, sub-category rollups, the "Unique Product Advantage" flag, and the heat-map coloring are re-done by hand each cycle; errors and color inversions are easy and silent.
- Selecting *which* categories reach the customer slide is done by gut feel, not by a repeatable rule. The source method (rank sub-categories by **score variance across competitors**, take the top N) is sound but un-enforced.
- Roadmap "what-if" projections (does next quarter's investment reach parity / overtake a competitor?) require manual re-scoring and re-coloring.
- The customer-facing slide and the internal sheet drift out of sync because nothing guarantees the slide is *derived* from the sheet.

**Core principle to preserve (non-negotiable):** Nothing on the customer-facing output is independently authored. Every number, rank, glyph, and category name on the slide is *derived* from the scoring grid. The product enforces this; it cannot be bypassed.

## 2. Goals & Non-Goals

### 2.1 Goals
1. Replace the manual Excel+PPT pipeline with a hosted app where scoring is entered once and all downstream artifacts derive live.
2. Enforce the variance-driven selection method so category choice is objective and reproducible.
3. Make roadmap projection a first-class simulation (Current / Next / Next+1) rather than a manual re-score.
4. Guarantee data integrity: blank ≠ zero, estimates flagged end-to-end, color directionality stated and locked, formula-equivalent live recompute.
5. Export to the same Excel + PowerPoint deliverables so existing consumers see no regression.

### 2.2 Non-Goals (v1)
- Automated competitor data scraping / web crawling. Scores are entered or imported, not harvested.
- Win/loss analytics, battlecards, CRM integration, alerting (candidate for a later platform release).
- Real-time multi-user co-editing (collaboration is async in v1).
- Mobile-native authoring (responsive read/view only).

## 3. Target Users & Personas

| Persona | Role | Primary use |
|---|---|---|
| **Competitive Analyst / PMM** | Owns the model | Builds categories/features, enters scores, manages estimates, publishes |
| **Sales Engineer** | Consumer + contributor | Supplies scores from field, reads internal heat map |
| **Product Manager** | Roadmap owner | Enters Next / Next+1 commitments, reads projected movement |
| **Sales Rep / Exec** | Read-only consumer | Views/exports the customer-facing summary slide |

## 4. Domain Model

```
Workspace
 └─ Product (our product) + its category
     └─ Comparison (a scoring run, dated)
         ├─ Competitor[] (≤6 in v1, matches template column structure)
         ├─ Category (top-level, e.g. Product Capabilities / Architecture / Company Info)
         │   └─ SubCategory (≥4 features required; carries a description gloss)
         │       └─ Feature (scored 1–5 per column)
         ├─ Score (Feature × Column → 1–5, with {supplied|estimated} provenance)
         └─ RoadmapCommitment (Feature × {Next|Next+1} → projected score)
```

**Columns on every scored feature row:** `Ours (Current)`, one per competitor, `Ours (Next)`, `Ours (Next+1)`.

## 5. Functional Requirements

### 5.1 Scoring Grid (the source of truth)
- **FR-1** Enter 1–5 scores per feature per column. Sub-category totals, category totals, and the Unique Advantage flag recompute live (formula-equivalent — never a one-time static write).
- **FR-2** **Unique Product Advantage flag** per feature: TRUE only if our score *strictly* exceeds every competitor's score on that row (configurable to "TRUE on tie for highest").
- **FR-3** **Heat-map coloring** by configurable three-color logic (good / mid / weak). The app states in plain language which color means "good for us" and locks it; directionality is shown before any publish to prevent silent inversion.
- **FR-4** **Sub-category floor:** every sub-category must hold **≥4 features**. The app blocks publish and prompts consolidation (merge thin sub-categories) rather than allowing a 1–2-feature "category." A generic catch-all ("Completeness of Solution") is permitted only as a home for real leftover content, never invented filler.
- **FR-5** Sub-category descriptions ("what this covers") live as a header-row gloss / tooltip, **not** as a separately scored feature row.

### 5.2 Estimates & Gaps
- **FR-6** A score may be marked **estimated** (vs supplied). Estimated cells carry a distinct amber treatment, a required basis note, and a routing tag (e.g. "Route to Product" / "Route to Sales Engineering"). Sub-category totals inherit the amber flag if any child is estimated.
- **FR-7** On gaps, the app prompts: (a) restrict selection to fully-complete sub-categories, or (b) fill with marked estimates so all are eligible. It never silently zero-fills.
- **FR-8** Estimate flags propagate to the published slide (visible marker + footer note) so an estimate never reads as confirmed fact.

### 5.3 Variance Ranking & Selection
- **FR-9** Compute **population variance** of each sub-category total across all competitor columns (including ours). Rank descending.
- **FR-10** Select **top N** (default 4) as the customer-slide rows. Show the *full* ranked list with the cut line, and **explicitly flag a near-tie** at the N/N+1 boundary.
- **FR-11** If honest consolidation yields fewer than N sub-categories, show all of them and state plainly that "top N" became "all N available" — never pad.
- **FR-12** Re-rank automatically after estimates/gaps are resolved; the displayed ranking is always the post-resolution one.

### 5.4 A/B/C/D Classification
- **FR-13** Classify **every** sub-category (not just top N) into:
  - **A — Differentiated Strength:** rank #1 (or tie) AND a TRUE unique-advantage feature.
  - **B — Competitive Parity:** top-half rank, no unique-advantage feature.
  - **C — Competitive Gap:** bottom-half rank, gap to leader below threshold (default <40% of max sub-category score).
  - **D — At Risk:** last place, **OR** gap to leader ≥ threshold even if not literally last (the "wide gap, not just last" trigger).
- **FR-14** Persist the classification as a durable table/tab. Thresholds configurable, locked per comparison.
- **FR-15** **Pattern check:** if the top-N slide rows skew toward one letter (e.g. mostly D), surface that explicitly — "your most customer-visible differentiators are currently your biggest gaps" — rather than burying it.

### 5.5 Roadmap Simulation
- **FR-16** `Ours (Next)` = next-quarter committed roadmap; `Ours (Next+1)` = next-year. Columns always exist, even with no commitments yet.
- **FR-17** **Blank ≠ zero:** empty roadmap cells render visually neutral (distinct blue tint), are excluded from totals (`COUNT=0 → blank`), and never produce a false "we win" color signal.
- **FR-18** Entering a projected score recomputes that sub-category's total, rank, and glyph for the projection column **only**; untouched neighbors stay blank/neutral.
- **FR-19** Default: slide row selection stays fixed to today's top-N across Current/Next/Next+1 for clean side-by-side; only rank/glyph values move. Option to re-rank per-column with explicit warning.
- **FR-20** Projected cells are visually distinguished from shipped reality on every artifact.

### 5.6 Customer-Facing Summary (slide / view)
- **FR-21** One view matching the sample: title bar; header row (green "Customer Criteria" cell, blue competitor cells, green "Ours" Current/Next/Next+1 cells); one row per selected sub-category with its name + underlying features beneath.
- **FR-22** Each cell = **colored rank number** (green = 1/best → red = worst) stacked above a **derived circle glyph** (full = Complete / half = Partial / open = Weak), where the glyph is a transform of the numeric sub-category total against configurable fill thresholds (default thirds).
- **FR-23** **Two independent color systems, never conflated:**
  1. *Rank-number gradient* — green(1st) → red(last), one color per rank position.
  2. *Feature-text color* — **blue** = strict unique advantage, **green** = competitive/close, **red** = trailing badly. Three colors, not five; no amber in feature text.
- **FR-24** Color each underlying feature individually by our standing on *that* feature (not just the rollup) so a hidden 2/5-vs-5/5 gap inside a mid-tier category is still visible.
- **FR-25** Feature labels: plain text, no raw "(3/5)" score on the slide. Two legends: rank/circle, and feature-text color.

### 5.7 Export
- **FR-26** Export Excel (live formulas + conditional formatting, blank-safe, estimate/roadmap tints, A/B/C/D tab) and PowerPoint (single slide per spec above). Arial throughout, set as workbook-wide default and on every PPT text element.

## 6. Guardrails (enforced in product)

1. No customer-facing category name that doesn't trace to an actual sub-category and its variance rank.
2. Never invent a score or roadmap commitment — require entry or explicit "estimated + basis + routing."
3. State color/rank directionality before publish.
4. Keep projected vs actual visually distinct everywhere.
5. Excel exports are live (formulas/CF), not static snapshots.
6. Blank is not zero — tested on every release.
7. ≥4 features per sub-category; consolidate thin ones.
8. Descriptions are glosses, not scored rows.
9. Fewer-than-N → show all and say so.
10. Arial enforced as default, not per-cell.

## 7. UX / UI Notes (HCL Software brand)

- Typeface **Arial** throughout. Headings Dark Teal `#17707F`; accents Software Teal `#2EC0CB`; table headers Ice Blue `#DCE6F0` / dark text or `#17707F` / white.
- The **scoring heat-map colors** (good/mid/weak) and the **slide rank gradient** are *functional data colors* — they intentionally use green→red semantics and are exempt from the teal-only palette; brand teal applies to chrome, nav, headers, and buttons.
- Roadmap columns use a neutral blue tint distinct from scoring colors.
- Estimate amber and projection markers are reserved, consistent treatments.
- Clean, flat, white-space-forward; no 3D / heavy shadow.

## 8. Non-Functional Requirements

| Area | Requirement |
|---|---|
| **Auth / tenancy** | SSO (SAML/OIDC), workspace-scoped RBAC: Admin / Editor / Viewer. Multi-tenant isolation. |
| **Confidentiality** | Competitive data is confidential; encrypt at rest + in transit; never expose one customer's data in another's artifact; no PII required. |
| **Auditability** | Log who changed which score/commitment and when; comparisons are versioned & dated snapshots. |
| **Integrity** | Deterministic recompute; blank-safe totals; estimate provenance preserved through export. |
| **Performance** | Recompute + recolor a full grid (≤6 competitors × ~10 sub-cats × ~6 features) in <300 ms. |
| **Reliability** | Export jobs idempotent; partial failures retried with backoff. |
| **Accessibility** | Color is never the *only* signal — rank number + glyph + (optional) label back every color. |

## 9. Data Import / Migration

- **Import** the existing `.xls` template structure (categories, sub-categories, features, scores) so current users migrate in one pass.
- Macro guardrail learned from source: do not assume a template's VBA macro contains the scoring logic. On import, scan macros (olevba-equivalent), read what they actually do, and report; cosmetic macros (icon pasting) are dropped in favor of native live mechanisms, suspicious macro layers are flagged, not silently ported.

## 10. Success Metrics

- Time to produce a published comparison: target **<30 min** (from multi-hour manual today).
- Zero color-inversion / blank-as-zero defects in published artifacts (hard gate).
- % of published slides whose every element is traceable to a score = **100%** (enforced, measured).
- Adoption: # active comparisons / quarter; # roadmap simulations run.

## 11. Release Plan

| Phase | Scope |
|---|---|
| **MVP** | Scoring grid + live rollups + Unique Advantage flag + heat-map coloring + variance ranking + top-N selection + A/B/C/D + Excel/PPT export. |
| **R2** | Roadmap simulation columns (Next / Next+1) + projection on slide + estimate workflow + import/migration. |
| **R3** | Saved templates, comparison versioning/diff, sharing & view-only links, audit dashboard. |
| **Later (platform)** | Data ingestion, battlecards, win/loss, alerting, CRM integration. |

## 12. Open Questions

1. Hard cap of 6 competitors (template parity) or allow more in v1?
2. Are circle-fill thresholds and the 40% A/B/C/D gap global defaults or per-comparison overrides?
3. Should re-ranking the Next/Next+1 columns ever be the *default*, or always opt-in with warning?
4. Export targets beyond Excel + PPTX (Google Slides / PDF)?
5. Is per-feature commenting/sourcing (citation of where a score came from) in scope for R2?

## 13. Appendix — Glossary

- **Variance selection:** population variance of sub-category totals across competitor columns; high variance = vendor choice matters = slide-worthy.
- **Unique Product Advantage:** feature where our score strictly beats all competitors.
- **Circle glyph:** Complete / Partial / Weak, derived from sub-category total vs fill thresholds.
- **Current / Next / Next+1:** today / next-quarter committed / next-year committed columns.
