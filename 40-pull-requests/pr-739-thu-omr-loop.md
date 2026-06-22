# PR #739 — docs: research-first covenant and adaptive worksheet engine ADR

- **Repository:** https://github.com/THU-MAIC/OpenMAIC
- **URL:** https://github.com/THU-MAIC/OpenMAIC/pull/739
- **State:** CLOSED
- **Author:** shivaram19 (ShivaramMorigala)
- **Created:** 2026-06-15T07:21:43Z
- **Closed:** 2026-06-17T14:55:59Z
- **Head:** feat/research-first-covenant → **Base:** main

## Description

> 🤖 This PR is AI-assisted (built with Kimi Code CLI). It contains only documentation and decision records.

## What this PR does

Introduces a research-first covenant and researched architecture proposals for the next phase of personalized worksheets: an adaptive worksheet engine with a printed-sheet → phone-camera OMR scan → adaptive-next-worksheet loop.

It also adds a complete, real-time research analysis of a Bharat Anand Harvard seminar on generative AI in education, using the repo’s own BFS/DFS/bidirectional/interpolation/intrapolation methodology.

### Research-first covenant and adaptive engine

- **`AGENTS.md`** — research-first methodology for this repo:
  - BFS / DFS / bidirectional research patterns.
  - 10-persona filter before ADR acceptance.
  - ADR template and numbered citation rules (`[T#]`, `[R#]`, `[G#]`, `[S#]`).
- **`docs/principles/research-first-covenant.md`** — short canonical principles document.
- **`docs/research/research-report-001-dr-math-adaptive-engine.md`** — synthesis of parallel research on:
  - Competitive landscape for AI worksheets / adaptive practice in India.
  - Mobile OMR scanning technology and MVP architecture.
  - Adaptive algorithms (1PL IRT + BKT hybrid).
  - Ed-tech SaaS pricing and GTM in India.
  - Curriculum / question-bank data sources.
- **`docs/research/research-report-002-adaptive-engine-deep-dive.md`** — deeper DFS/BFS research on:
  - Printable OMR template specification (bubble size, margins, corner markers, roll-number matrix).
  - CBSE Class 10 / JEE math taxonomy and open datasets (JEEBench, mmJEE-Eval).
  - LLM-generated math validation pipeline (SymPy verification, failure modes, difficulty estimation).
- **`docs/adrs/ADR-001-adaptive-engine-with-omr-loop.md`** — proposed architecture decision for the adaptive engine.
- **`docs/decisions/INDEX.md`** — decision log index.
- **`docs/decisions/DECISION-20260614-001/002`** — existing worksheet PDF/concurrency decisions, now tracked after un-ignoring `docs/` subdirectories.

### GenAI-in-education seminar analysis (new)

Real-time research on a Bharat Anand (Harvard VPAL) seminar about generative AI and education, structured by method:

- **`docs/research/genai-seminar-research-index.md`** — overview and map of the analysis.
- **`docs/research/bfs/genai-education-landscape.md`** — landscape of frameworks, adoption data, and policy (OECD, UNESCO, EU).
- **`docs/research/dfs/cost-of-error-framework.md`** — deep dive on Anand’s 2×2 matrix.
- **`docs/research/dfs/ai-tutoring-rct-evidence.md`** — Harvard PS2 RCT evidence and caveats.
- **`docs/research/dfs/learning-transfer-and-inequality.md`** — MOOCs, AI divide, MIT learning-transfer study.
- **`docs/research/bidirectional/access-interface-and-organization.md`** — cross-domain impact on organisations and healthcare.
- **`docs/research/interpolation/from-interface-to-pedagogy.md`** — connecting interface access to curriculum redesign.
- **`docs/research/intrapolation/critique-and-gaps.md`** — internal critique and missing dimensions.
- **`docs/references/bibliography-genai-education.md`** — consolidated references.

### Repository change

- **`.gitignore`** — previously ignored all of `/docs`. Now ignores `/docs/*` but explicitly keeps `docs/adrs/`, `docs/decisions/`, `docs/principles/`, `docs/references/`, and `docs/research/` tracked.

## Why this is separate from the worksheet feature PR

This PR is intentionally documentation-only and branched from `main` so reviewers can evaluate the research methodology and adaptive-engine direction independently of the implementation code in #1.

## Research status

- Research Report 001 and ADR-001 are **proposed**.
- Research Report 002 provides the deep-dive evidence needed to accept ADR-001.
- The GenAI seminar analysis is a **demonstration of the research methodology** applied to a current, real-world strategic talk.

## References

- Related implementation PR: #1
- Upstream issue: #737


## Files changed

- `.gitignore` (+7/-2)
- `AGENTS.md` (+140/-0)
- `docs/adrs/ADR-001-adaptive-engine-with-omr-loop.md` (+143/-0)
- `docs/adrs/ADR-003-board-aware-worksheet-generation.md` (+131/-0)
- `docs/adrs/ADR-004-dr-math-b2b2c-pricing-and-packaging.md` (+119/-0)
- `docs/decisions/DECISION-20260614-001-pdf-rendering.md` (+50/-0)
- `docs/decisions/DECISION-20260615-002-pdf-observability-concurrency.md` (+73/-0)
- `docs/decisions/INDEX.md` (+8/-0)
- `docs/principles/research-first-covenant.md` (+41/-0)
- `docs/references/bibliography-genai-education.md` (+27/-0)
- `docs/references/bibliography-indian-edtech-and-boards-2026.md` (+62/-0)
- `docs/research/bfs/bfs-002-indian-institutional-ai-worksheet-landscape.md` (+38/-0)
- `docs/research/bfs/bfs-003-state-board-curriculum-landscape.md` (+76/-0)
- `docs/research/bfs/bfs-004-indian-edtech-market-landscape.md` (+70/-0)
- `docs/research/bfs/bfs-005-regulatory-and-omr-landscape.md` (+50/-0)
- `docs/research/bfs/genai-education-landscape.md` (+102/-0)
- `docs/research/bidirectional/access-interface-and-organization.md` (+101/-0)
- `docs/research/bidirectional/bidirectional-003-board-to-jee-alignment.md` (+54/-0)
- `docs/research/bidirectional/bidirectional-004-global-to-india-edtech.md` (+55/-0)
- `docs/research/bidirectional/bidirectional-005-compliance-to-trust.md` (+39/-0)
- `docs/research/dfs/ai-tutoring-rct-evidence.md` (+117/-0)
- `docs/research/dfs/cost-of-error-framework.md` (+118/-0)
- `docs/research/dfs/dfs-002-go-to-market-and-adaptive-loop-foundations.md` (+52/-0)
- `docs/research/dfs/dfs-003-class-10-math-topology.md` (+102/-0)
- `docs/research/dfs/dfs-003-data-sources-and-governance.md` (+70/-0)
- `docs/research/dfs/dfs-003-pilot-metric-build-playbook.md` (+194/-0)
- `docs/research/dfs/dfs-004-b2b-saas-pricing-economics.md` (+64/-0)
- `docs/research/dfs/dfs-004-phygital-and-ai-tutoring-models.md` (+58/-0)
- `docs/research/dfs/dfs-005-dpdp-compliance-for-dr-math.md` (+66/-0)
- `docs/research/dfs/dfs-005-jee-cbse-math-dependency-graph.md` (+89/-0)
- `docs/research/dfs/dfs-005-omr-pipeline-and-template-design.md` (+91/-0)
- `docs/research/dfs/learning-transfer-and-inequality.md` (+86/-0)
- `docs/research/genai-seminar-research-index.md` (+36/-0)
- `docs/research/interpolation/from-interface-to-pedagogy.md` (+116/-0)
- `docs/research/interpolation/interpolation-003-multi-board-worksheet-generation.md` (+72/-0)
- `docs/research/interpolation/interpolation-004-dr-math-gtm-pricing.md` (+67/-0)
- `docs/research/interpolation/interpolation-005-product-requirements.md` (+62/-0)
- `docs/research/intrapolation/critique-and-gaps.md` (+106/-0)
- `docs/research/intrapolation/intrapolation-003-gaps-and-risks.md` (+42/-0)
- `docs/research/intrapolation/intrapolation-004-market-risks-and-assumptions.md` (+67/-0)
- `docs/research/intrapolation/intrapolation-005-gaps-and-risks.md` (+40/-0)
- `docs/research/research-report-001-dr-math-adaptive-engine.md` (+415/-0)
- `docs/research/research-report-002-adaptive-engine-deep-dive.md` (+302/-0)
- `docs/research/research-report-003-state-board-syllabus-mapping.md` (+64/-0)
- `docs/research/research-report-004-indian-edtech-market-2026.md` (+58/-0)
- `docs/research/research-report-005-dpdp-jee-omr-deep-dive.md` (+46/-0)

## Commits

- `c4424b4` chore(agents): adopt research-first covenant and un-ignore docs subdirs
- `8cfe94d` docs(research): add Dr. Math adaptive engine research synthesis
- `c652090` docs(adrs): propose adaptive worksheet engine with OMR scan loop
- `92ba170` docs(decisions): index new ADR and research report
- `6e2727e` docs(decisions): track existing worksheet architecture decision records
- `8bd979c` docs(research): add adaptive engine deep-dive report
- `2f9b761` chore(docs): un-ignore docs/references and add GenAI seminar research…
- `38789d6` docs(research/bfs): add GenAI-in-education landscape mapping
- `c2355f1` docs(research/dfs): add deep-dives on cost-of-error, AI tutoring, and…
- `53dcb64` docs(research/bidirectional): link interface revolution to org and he…
- `2f9aa6c` docs(research/interpolation): connect interface access to pedagogy re…
- `68b6966` docs(research/intrapolation): internal critique of the seminar
- `0cc4e95` research: add BFS-002 Indian institutional AI worksheet landscape
- `c77c4fc` research: add report 003 on Indian state board Class 10 syllabus mapping
- `df0a9de` research: add report 004 on Indian EdTech market 2026 and consolidate…
- `1e73754` research: add report 005 (DPDP + JEE/CBSE + OMR) and ADRs 003/004
