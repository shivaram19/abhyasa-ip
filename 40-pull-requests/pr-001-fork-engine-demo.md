# PR #1 — feat: personalized worksheets + research-first adaptive engine covenant

- **Repository:** https://github.com/shivaram19/OpenMAIC
- **URL:** https://github.com/shivaram19/OpenMAIC/pull/1
- **State:** OPEN
- **Author:** shivaram19 (ShivaramMorigala)
- **Created:** 2026-06-15T05:16:52Z
- **Head:** feat/personalized-worksheets → **Base:** main

## Description

> 🤖 This PR is AI-assisted (built with Kimi Code CLI). I have reviewed the code locally and run the CI checks.

Closes THU-MAIC/OpenMAIC#737

## What this PR does

Adds a complete personalized worksheet generation system for educators, plus a research-first covenant and an adaptive-engine ADR for the next phase.

### Personalized worksheets (existing)

- **Student Roster** — persistent server-side JSON storage plus Dexie IndexedDB, with add/edit/delete/list UI at /students.
- **Import & OCR** — CSV/Excel bulk import and vision-LLM OCR marksheet scan to seed student weak/strong topics and past performance.
- **Worksheet Generation** — /worksheet for single-student and /batch-worksheets for class-wide generation.
- **Server-side PDF** — Playwright-based PDF rendering with the upstream file-tracing workaround for Next.js standalone builds.
- **Observability & Safety** — dependency-free concurrency limiter (default 3, configurable via PDF_CONCURRENCY_LIMIT) and structured JSON logging (LOG_FORMAT=json) for RED-style metrics.
- **Personalization** — injects student profile (name, weak/strong topics, attendance, past performance) into outline and quiz content prompts.

### Research-first covenant & adaptive-engine design (new)

- **AGENTS.md** — research-first methodology: BFS/DFS/bidirectional research, 10-persona filter, ADR template, and citation rules.
- **docs/principles/research-first-covenant.md** — canonical principles document.
- **docs/research/research-report-001-dr-math-adaptive-engine.md** — synthesis of competitive landscape, mobile OMR technology, adaptive algorithms (1PL IRT + BKT), Indian ed-tech GTM/pricing, and curriculum data sources.
- **docs/adrs/ADR-001-adaptive-engine-with-omr-loop.md** — proposed architecture for the closed loop: worksheet → print → OMR scan → adaptive next worksheet.
- **docs/decisions/INDEX.md** — indexed decision log including the new ADR/research report and the existing worksheet decisions.

## Architecture decisions

- DECISION-20260614-001: keep Playwright and fix standalone file tracing via outputFileTracingIncludes.
- DECISION-20260615-002: add a custom semaphore and structured logs instead of pulling in p-limit or an APM vendor.
- ADR-001: adopt 1PL IRT + BKT hybrid adaptive selection, server-side Python/OpenCV OMR, tuition-center-first GTM.

## Local verification

- [x] pnpm build passes
- [x] pnpm exec tsc --noEmit passes
- [x] pnpm format applied
- [x] pnpm lint --fix passes (remaining warnings are pre-existing)
- [x] /api/generate-worksheet-pdf returns a valid PDF and emits structured logs

## Notes for reviewers

- The branch is based on an older upstream main; I avoided merging the newer upstream commits into this PR to keep the diff focused. Happy to rebase if preferred.
- All student PII is kept out of logs; only aggregate counts, topic, duration, and success/failure are logged.
- The new research docs are now tracked after un-ignoring `docs/adrs`, `docs/decisions`, `docs/principles`, and `docs/research` in `.gitignore`.


<!-- This is an auto-generated comment: release notes by coderabbit.ai -->
## Summary by CodeRabbit

## Release Notes

* **New Features**
  * Personalize worksheets using student details; preview supports **“Print / Save as PDF”** and board-aligned context (including excluded topics).
  * **Batch** worksheet PDFs for multiple students in a single download.
  * Student roster management with add/edit/delete, **CSV/Excel import**, and **marksheet OCR** with one-click import.
  * Added **Teacher/Operator/Principal** dashboard demo experiences and a new **Dr. Math** landing page.
* **UI Enhancements**
  * Added a **Worksheets** shortcut plus refreshed **Students**, **Worksheet**, and **Batch Worksheets** pages with improved dialogs and toasts.
<!-- end of auto-generated comment: release notes by coderabbit.ai -->

## Files changed

- `.gitignore` (+6/-2)
- `AGENTS.md` (+141/-0)
- `DESIGN.md` (+160/-0)
- `PRODUCT.md` (+107/-0)
- `app/abhyasa/_components/faq.tsx` (+77/-0)
- `app/abhyasa/_components/features.tsx` (+78/-0)
- `app/abhyasa/_components/footer.tsx` (+39/-0)
- `app/abhyasa/_components/for-whom.tsx` (+93/-0)
- `app/abhyasa/_components/hero.tsx` (+62/-0)
- `app/abhyasa/_components/loop.tsx` (+66/-0)
- `app/abhyasa/_components/pilot-form.tsx` (+184/-0)
- `app/abhyasa/_components/pricing.tsx` (+111/-0)
- `app/abhyasa/_components/problem.tsx` (+50/-0)
- `app/abhyasa/_components/sticky-header.tsx` (+88/-0)
- `app/abhyasa/_lib/constants.ts` (+24/-0)
- `app/abhyasa/_lib/scroll.ts` (+3/-0)
- `app/abhyasa/landing-content.tsx` (+41/-0)
- `app/abhyasa/page.tsx` (+21/-0)
- `app/api/generate-worksheet-pdf/route.ts` (+233/-0)
- `app/api/generate/scene-content/route.ts` (+4/-1)
- `app/api/generate/scene-outlines-stream/route.ts` (+2/-4)
- `app/api/ocr-marksheet/route.ts` (+153/-0)
- `app/api/students/[id]/route.ts` (+56/-0)
- `app/api/students/import/route.ts` (+49/-0)
- `app/api/students/route.ts` (+35/-0)
- `app/batch-worksheets/page.tsx` (+313/-0)
- `app/drmath/page.tsx` (+286/-0)
- `app/engine/demo/page.tsx` (+142/-0)
- `app/engine/operator/page.tsx` (+191/-0)
- `app/engine/principal/page.tsx` (+202/-0)
- `app/engine/teacher/page.tsx` (+268/-0)
- `app/globals.css` (+36/-36)
- `app/page.tsx` (+13/-1)
- `app/students/page.tsx` (+224/-0)
- `app/worksheet/page.tsx` (+515/-0)
- `components/access-code-guard.tsx` (+11/-1)
- `components/engine/demo-shell.tsx` (+49/-0)
- `components/engine/question-vault-picker.tsx` (+164/-0)
- `components/engine/student-gap-card.tsx` (+83/-0)
- `components/worksheet/marksheet-ocr-modal.tsx` (+298/-0)
- `components/worksheet/student-form.tsx` (+252/-0)
- `components/worksheet/student-import-modal.tsx` (+212/-0)
- `components/worksheet/student-profile-form.tsx` (+147/-0)
- `components/worksheet/worksheet-preview.tsx` (+161/-0)
- `docs/adrs/ADR-001-adaptive-engine-with-omr-loop.md` (+143/-0)
- `docs/adrs/ADR-002-end-to-end-demo-engine.md` (+83/-0)
- `docs/adrs/ADR-002-thijs-institutional-website-strategy.md` (+62/-0)
- `docs/decisions/DECISION-20260614-001-pdf-rendering.md` (+50/-0)
- `docs/decisions/DECISION-20260615-002-pdf-observability-concurrency.md` (+73/-0)
- `docs/decisions/INDEX.md` (+8/-0)
- `docs/principles/research-first-covenant.md` (+41/-0)
- `docs/research/abhyasa-landing-design-decomposition.md` (+165/-0)
- `docs/research/abhyasa-landing-research.md` (+83/-0)
- `docs/research/research-report-001-dr-math-adaptive-engine.md` (+415/-0)
- `lib/abhyasa-engine/diagnostics.ts` (+143/-0)
- `lib/abhyasa-engine/format-worksheet.ts` (+69/-0)
- `lib/abhyasa-engine/mock-data.ts` (+538/-0)
- `lib/abhyasa-engine/selector.ts` (+87/-0)
- `lib/abhyasa-engine/types.ts` (+71/-0)
- `lib/abhyasa-engine/use-demo-state.ts` (+76/-0)
- `lib/generation/generation-pipeline.ts` (+1/-0)
- `lib/generation/outline-generator.ts` (+6/-5)
- `lib/generation/prompt-formatters.ts` (+48/-1)
- `lib/generation/scene-generator.ts` (+7/-1)
- `lib/logger.ts` (+31/-7)
- `lib/prompts/templates/quiz-content/system.md` (+12/-0)
- `lib/prompts/templates/requirements-to-outlines/system.md` (+8/-0)
- `lib/server/student-storage.ts` (+105/-0)
- `lib/types/generation.ts` (+18/-0)
- `lib/types/worksheet.ts` (+13/-0)
- `lib/utils/database.ts` (+27/-0)
- `lib/worksheet/board-context.ts` (+140/-0)
- `lib/worksheet/concurrency-limiter.ts` (+89/-0)
- `lib/worksheet/demo-students.ts` (+60/-0)
- `lib/worksheet/import-parsers.ts` (+227/-0)
- `lib/worksheet/pdf-generator.ts` (+143/-0)
- `lib/worksheet/pdf-template.ts` (+143/-0)
- `lib/worksheet/student-store.ts` (+87/-0)
- `middleware.ts` (+9/-0)
- `next.config.ts` (+8/-0)
- `package.json` (+4/-0)
- `pnpm-lock.yaml` (+116/-73)
- `scripts/setup-and-run-worksheets.sh` (+154/-0)

## Commits

- `9515e71` feat: personalized worksheet platform with student roster, batch PDFs…
- `56578f8` chore(agents): adopt research-first covenant and un-ignore docs subdirs
- `1300adf` docs(research): add Dr. Math adaptive engine research synthesis
- `4cea7bf` docs(adrs): propose adaptive worksheet engine with OMR scan loop
- `afe5775` docs(decisions): index new ADR and research report
- `c2c7b2e` docs(decisions): track existing worksheet architecture decision records
- `1feb46b` Update app/api/generate-worksheet-pdf/route.ts
- `c15dfd3` Update app/api/ocr-marksheet/route.ts
- `f8a06c1` feat(worksheets): add board-aware context to PDF generation
- `87a840f` docs(design): add PRODUCT.md and DESIGN.md for Dr. Math
- `f2ca188` design: apply Dr. Math tokens (teal/warm neutrals) and add marketing …
- `8c3af2c` feat: abhyasa landing page, worksheet redesign, and public subdomain …
- `e502c33` docs(adr): add ADR-002 for end-to-end demo engine and update AGENTS.md
- `344c9a5` feat(engine): add core adaptive engine lib with mock data, diagnostic…
- `269c9ca` feat(engine): add shared UI shell and reusable dashboard components
- `8574374` feat(engine): add teacher, operator, principal, and setup pages
- `f69e219` feat(drmath): link to end-to-end engine demo from landing
