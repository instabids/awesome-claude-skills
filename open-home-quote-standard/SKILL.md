---
name: open-home-quote-standard
description: Author and validate bilingual (EN/ES) residential project scope forms, contractor bid sheets, and dated .gov permit checklists using the Open Home Quote Standard (OHQS v1.18.0) across 100 residential trades and 77 U.S. municipal overlays.
---

# Open Home Quote Standard (OHQS v1.18.0)

Build consistent, apples-to-apples residential home-improvement scope briefs, bilingual homeowner intake questionnaires, and dated municipal permit checklists using the open **Open Home Quote Standard (OHQS v1.18.0)** — covering 100 adaptive residential trade scope packs (403 bilingual EN/ES questions with `complexity_tier` and `permit_relevance`), 98 five-module trade packs, and 77 primary-source municipal `.gov` permit overlays across 45 U.S. states plus Washington, D.C. (63 cities).

## When to Use This Skill

- Creating a structured home-repair, maintenance, or remodeling scope brief so multiple contractors bid on the exact same physical work and exclusions.
- Building or validating `*.ohqs.json` bilingual scope forms, 5-module trade packs (`scope_items`, `site_measurements`, `exclusions`, `photos`, `material_system_variants`), or HOA three-bid RFP packets.
- Adding dated primary-source U.S. municipal `.gov` permit checklist references without inventing local code rules or dollar estimates.
- Sizing residential materials (concrete, roofing, paint, HVAC BTU, flooring, fencing, drainage, electrical load) with pure-math, zero-pricing calculators.

## What This Skill Does

1. **Adaptive Bilingual Scope Generation**: Guides Claude to generate English (`en`) and Spanish (`es`) scope questions with ascending `order` numbers, whole-word conditional branching (`when.question` + `when.any_of`), and an explicit `"Not sure" / "No estoy seguro"` option (`unsure_ok: true`) on every question.
2. **Light vs. Heavy Job Streamlining**: Uses OHQS v1.1 `complexity_tier` (`light | standard | heavy`) and `permit_relevance` (`none | conditional | typical`) so lightweight maintenance scopes (for example, lawn mowing or gutter cleaning) hide permit clutter while heavy structural or utility upgrades include full permit and photo checklists.
3. **Zero-Pricing Physical-Scope Discipline**: Keeps scope briefs strictly focused on physical dimensions, materials, written inclusions/exclusions, and site access — never inventing local dollar prices, permit fees, or contractor guarantees.
4. **Primary-Source Permit Attribution**: Pairs municipal permit guidance with official `.gov` URLs, `checked_on` dates, and the complete verbatim `public_disclaimer` field so homeowners verify current rules directly with their local building department.

## How to Use

### Basic Usage

```
Use the open-home-quote-standard skill to create a bilingual (EN/ES) roof replacement scope brief and contractor bid checklist I can print and share with three roofers.
```

### Advanced Usage

```
Use the open-home-quote-standard skill to generate a valid OHQS v1.18.0 JSON scope form for a 400 sq ft paver patio installation, including whole-word conditional follow-ups, written exclusions, photo prompts, and a municipal permit verification section.
```

## Example

**User**: "Build a clean apples-to-apples scope sheet for a 20x16 ft paver patio installation that I can send to local contractors."

**Output**:
```markdown
# Project Scope Brief — Paver Patio Installation (OHQS v1.18.0)
Pack: `paver_patio.installation` | Complexity: `standard` | Permit Relevance: `conditional`

## Site & Physical Dimensions
- Approximate patio footprint: 20 ft x 16 ft (320 sq ft)
- Current ground condition: [ ] Grass / soil  [ ] Existing concrete  [ ] Existing pavers  [ ] Not sure
- Access width for equipment/materials: [ ] 36 in gate  [ ] 48+ in gate  [ ] Open yard  [ ] Not sure

## Scope Items & Written Exclusions
- Included: Excavation depth, compacted aggregate base, bedding sand, concrete/clay pavers, edge restraint, polymeric joint sand, final grading cleanup.
- Clarify in writing: Utility line locates (811), drainage/slope away from foundation, disposal of excavated soil, and any HOA architectural review packet.

## Permit & Source Check
Confirm local impervious-coverage and patio permit thresholds directly with your city or county building department (.gov primary source). Informational scope checklist only — not legal, engineering, or permitting advice.
```

**Inspired by:** [Open Home Quote Standard (OHQS v1.18.0)](https://github.com/instabids/open-home-quote-standard) and [Open Home Datasets (CC BY 4.0)](https://github.com/instabids/open-home-datasets) by InstaBids Labs, Inc.

## Tips

- **Never invent prices or code exemptions**: Leave pricing blank for contractors to fill in, and cite only dated `.gov` primary records for permit thresholds.
- **Preserve CC BY 4.0 attribution**: When reusing OHQS trade packs or municipal permit datasets, credit `InstaBids Labs, Inc.`, link the upstream repository (`https://github.com/instabids/open-home-quote-standard`) and `.gov` sources, and link [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Safety first in photo prompts**: Never ask homeowners to open electrical panel covers, climb onto roofs, or walk through active flood/hazard areas to take scope photos.
- **Validate in CI**: Validate generated `*.ohqs.json` files offline with `instabids/ohqs-validate-action` (pinned to commit SHA `5a7214d8ba0932823b23ba0f458b62ef5d3a0153`).

## Common Use Cases

- Preparing printable apples-to-apples contractor bid sheets (`Send to Any Contractor` Markdown/PDF) for homeowners and property managers.
- Standardizing HOA three-bid RFP packages across roofing, painting, paving, plumbing, HVAC, and exterior maintenance trades.
- Validating structured residential scope JSON in developer tools, web quote builders, and AI agent workflows using the open schema and live calculators at `https://instabids.ai/us/calculators`.
