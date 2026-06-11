# IONS Donor Constellation — v0.24

Single-file HTML cultivation tool, loads from `data/` JSON files. No build step. Run with `python3 -m http.server 8000` then open `http://localhost:8000`. Gate phrase `noetic2026`.

## What's new in v0.24

**Strategic-narrative pages for leadership readers + layered onboarding UX.** v0.23 was a research deep-dive into the SEFC orbit. v0.24 makes the tool legible to the readers who don't operate it daily — the Board, the executives, the incoming Director of Advancement, and the Major Gift Officer working the desk.

### Five new tabs, grouped under "Briefings"

1. **For the Board** — governance-level memo. Where IONS stands in FY25 terms, four decision points ahead, what authorization is needed at each. Explicitly written so the Board does not need to learn the operational tabs.
2. **Executive Brief** — for Welss + Brophy. The $1.93M-$5.78M Year-1 capacity case with a top-5 funder table, the five executive authorizations needed now (Welss-Yotopoulos peer-CEO timing, Welss-Jill-Shah within 60 days, Karen-Leibsohn working-level outreach, APEI consulting continuation through Q4 2027, Director of Advancement search Q3 2026), and the 24-36 month capital-campaign feasibility framework.
3. **Advancement** — Director of Advancement architectural read. Portfolio segmentation across 182 nodes by cohort, IONS Agent ring with role cards, desk setup tied to the six daily-desk tabs, four monthly success metrics, first-90-days sequence, the cross-departmental APEI integration thesis with Experience & Engagement.
4. **MGO Playbook** — Karen's desk-level operating manual. Weekly cadence (Monday Review through Friday Log+Reflect), five-step ask choreography, 12-month move map sequenced by quarter (every move with owner and target outcome), three quantitative metrics, four qualitative anchors.
5. **How to Use This Tool** — orientation page. The four-tab-group structure (Interact / Strategy / Briefings / Reference), reading-by-role guidance, three practical features, guided tour launcher, FAQ.

### Tab nav reorganized into four section groups

- **Interact** — Constellation, Dashboard, Caseload, Pipeline (daily desk tools)
- **Strategy** — Strategic pathway, SEFC orbit, Bridge paths, Science fit (synthesis tabs)
- **Briefings** — For the Board, Executive Brief, Advancement, MGO Playbook (new narrative pages)
- **Reference** — IONS Agents, Email drafts, Legend & glossary, How to use, Print briefing

### Layered onboarding UX

- **First-visit guided tour.** Eight-step Intro.js-style overlay with spotlight + bubble. Auto-launches on first visit, dismissible at any step. Walks through the four tab groups, the Constellation view, the Caseload view, Strategic pathway, SEFC orbit, the new Briefings cluster, Bridge paths, and the help button. localStorage tracks completion under `STORE_KEY + ':tour-completed'`.
- **Persistent help button.** Floating `?` in the top-right corner of the page. Opens a quick-reference modal with the full tab roster grouped by section, plus "Restart guided tour" and "Go to How to Use" actions.
- **Inline hover tooltips.** Every tab nav button shows a one-line tooltip on hover describing what the tab does. Subtle, low-friction, useful for users who don't take the full tour.

### Cross-tab navigation

Inline `tab-ref` spans in the narrative pages link to other tabs naturally. Click any tab name in prose to jump to that tab. This lets the narrative pages cross-reference each other ("see Strategic pathway", "see SEFC orbit") without breaking the reading flow.

## Version history (recent)

- **v0.24** — Strategic-narrative pages + layered onboarding UX (this version)
- **v0.23** — SEFC orbit deep-dive integrated; Emerald Gate / SEFC / Dominik wealth-pipeline architecture; 9 new cohort_C nodes
- **v0.22** — Strategic Pathway tab
- **v0.21** — Research-funded-projects deep dive: consciousness research labs + top-25 constituent diligence
- **v0.20** — Funder grant-giving histories deep dive
- **v0.19** — Multi-year Honor Roll deep scrape (FY17-FY25)
- **v0.18** — Emerald Gate correction (active funder, not prospect)
- **v0.17** — External funder research notes
- **v0.16** — Agent ring research notes
- **v0.15** — Strategic KIs in constellation; Rusty Shores added
- **v0.4-v0.14** — Core constellation tool development

## Companion research documents

- `SEFC_DEEP_DIVE_v023.md` — v0.23 prose memo of the Emerald Gate/SEFC/Dominik architecture
- `RESEARCH_FUNDED_PROJECTS_v021.md` — v0.21 prose summary of consciousness-research-lab and constituent diligence
- `FUNDER_GRANT_HISTORIES_v020.md` — v0.20 prose summary of funder grant-giving deep dive
- `HONOR_ROLL_DEEP_SCRAPE_v019.md` — v0.19 multi-year Honor Roll analysis
- `EXTERNAL_FUNDER_RESEARCH_NOTES.md` — v0.17 funder profiles
- `AGENT_RESEARCH_NOTES.md` — v0.16 IONS agent biographies

## Data files

- `data/cohort_A_institutional.json` — Foundation/trust funders (16 nodes)
- `data/cohort_B_individual.json` — Individual major donors (14 nodes)
- `data/cohort_C_prospect.json` — External prospects (25 nodes)
- `data/cohort_D_lapsed_and_internal.json` — Lapsed donors + IONS internal
- `data/sefc_constellation.json` — v0.23 SEFC orbit structured sidecar
- `data/agent_research_notes.json` — IONS agent biographies
- `data/initiatives_catalog.json` — Strategic Knowledge Initiatives (KIs)
- `data/external_funder_research_notes.json` — Funder profiles
- `data/honor_roll_multi_year_matrix.json` — Multi-year Honor Roll cross-tab
- `data/funder_grant_histories.json` — Funder 990-PF analysis
- `data/research_funded_projects_v021.json` — Research labs + constituent diligence
- `data/meta.json` — Version history and metadata

## How to run

```
cd ions-constellation-v023
python3 -m http.server 8000
```

Open `http://localhost:8000` in browser. Gate phrase: `noetic2026`. First visit auto-launches the guided tour. The `?` button in the top-right opens help any time.

## Notes for new viewers

If you're seeing this tool for the first time:

- **Board members** — read **For the Board**. That page is self-contained.
- **Welss / Brophy** — read **Executive Brief**, then **SEFC orbit**, then **Strategic pathway**.
- **Director of Advancement** — read **Advancement**. The first-90-days plan is the on-ramp.
- **Karen / MGO** — read **MGO Playbook**. Bookmark it. Use **Caseload** as your daily Monday view.
- **Anyone else** — read **How to Use This Tool**.

The guided tour (auto-launches on first visit, restartable from the `?` button) gives a three-minute structural overview before any of the above.
