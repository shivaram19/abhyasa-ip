# Implementation Plan — Thijs Institutional Website

**Last updated:** 2026-06-16  
**Prerequisites:** ADR-002 approved, visual design spec signed-off, pilot metrics compiled, DFS-003 playbook reviewed

## Objectives

1. Ship a responsive marketing site that communicates the worksheet → OMR → adaptive loop and drives institutional pilot sign-ups.  
2. Maintain strict alignment with research-first covenant: content and visuals must reference BFS-002 and DFS-002 findings, with all claims cited.  
3. Deliver production-ready Next.js pages with localisation hooks for future state-board variants.

## Work Breakdown Structure

### 1. Content Finalisation

- Gather Natalmanjaya pilot metrics, quotes, and consent for publication.  
- Draft copy per messaging outline; annotate citations inline.  
- Review with product lead, legal/privacy officer, and teacher representative.

### 2. Design Production

- Build high-fidelity Figma file using wireframe + visual spec.  
- Produce component variants (desktop/tablet/mobile) with auto-layout constraints.  
- Export style tokens (colour, typography) and iconography; publish in shared design library.  
- Accessibility review: contrast, type scale, motion toggles.  
- Populate Figma `5_Persona_Reviews` page documenting how each Voice Revenge persona lens is addressed; secure preliminary feedback before broader approvals.

### 3. Frontend Development

| Task | Notes |
| --- | --- |
| Set up `app/(marketing)/layout.tsx` shell | Include sticky nav, footer, global styles, metadata for SEO |
| Implement Hero section | Utilise responsive image component, include animation hooks guarded by `prefers-reduced-motion` |
| Build Workflow component | Consider server-supplied step data for reuse |
| Create Metrics/Testimonial modules | Fetch data from static JSON or CMS placeholder |
| Persona benefits grid | Ensure focus order, keyboard navigation |
| Product anatomy section | Use accessible accordions (ARIA-compliant) |
| Pricing tier cards | Add CTA buttons with analytics tracking |
| Collaboration CTA band | Link to GitHub/org contribution page |
| Footer | Provide reference links to research docs + privacy statement |

### 4. Content Management & Localisation Prep

- Decide between filesystem MDX or headless CMS (e.g., Contentlayer) for marketing content; document choice in follow-up ADR if adding new dependency.  
- Abstract copy into structured data to allow future translations for different state boards.  
- Build citation shortcode to surface tooltips referencing BFS/DFS/ADR documents.

### 5. QA & Verification

- Cross-browser test (Chrome, Firefox, Safari, Edge) on desktop/tablet/mobile viewports.  
- Lighthouse audit targeting ≥90 performance/accessibility/SEO.  
- Manual screen-reader pass (NVDA/VoiceOver).  
- Validate analytics events (e.g., CTA clicks) and ensure user consent management.  
- Conduct stakeholder persona sign-off checklist (teacher, principal, SRE, privacy officer, student representative).  
- Verify ten persona lenses (per AGENTS instructions) are satisfied; capture notes in Figma and link back to `communication-mapping.md`.  
- Execute `pilot-component-checklist.md` end-to-end and require `Green` status for C01–C14 before launch.

### 6. Launch Operations

- Merge into main branch after code review.  
- Update `CHANGELOG.md` marketing section.  
- Coordinate with comms to announce via alumni mailing list and GitHub README highlight.  
- Monitor post-launch metrics; create observation log within 48 hours.

## Timeline (indicative)

| Phase | Duration | Dependencies |
| --- | --- | --- |
| Content collection | 1 week | Access to pilot data |
| High-fidelity design | 1.5 weeks | Content draft approval |
| Frontend build | 2 weeks | Design sign-off |
| QA & accessibility | 0.5 week | Build complete |
| Launch prep | 0.5 week | QA sign-off |

Total ~5.5 weeks assuming sequential flow; overlap design and content tasks where feasible.

## Open Questions / Follow-ups

- Do we introduce CMS dependency now or in later iteration? (Requires new ADR if yes.)  
- What analytics platform satisfies privacy constraints (self-hosted vs. third-party)?  
- Are multilingual/localised pages part of MVP or future release?

## Success Metrics

- ≥3 pilot booking submissions within first month.  
- Bounce rate <45% on desktop, <55% on mobile.  
- Accessibility audit passes with zero critical issues.  
- Persona satisfaction survey ≥4/5 across teacher, principal, parent testers.
