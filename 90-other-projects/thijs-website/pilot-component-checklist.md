# Pilot Component Checklist — Thijs Institutional Website

**Last updated:** 2026-06-16  
**Purpose:** Define pilot-grade checks for every homepage component before development sign-off and before launch.

## How to Use This Checklist

1. For each component, complete all **P0** checks (launch blockers).  
2. Complete as many **P1** checks as possible (quality multipliers).  
3. Log evidence links in the final column (`Figma frame`, `PR`, `analytics dashboard`, `screenshot`).  
4. Mark each component as `Green` only when all P0 checks pass and pilot metric threshold is met.

### Status Definitions

- `Green`: ready for pilot traffic.  
- `Yellow`: functionally working but action/conversion or trust gap remains.  
- `Red`: launch blocker (broken function, broken claim, inaccessible flow, missing compliance copy).

## Global Preconditions (must be complete first)

- [ ] Pilot metrics dataset available from `pilot-data-collection.md` (time saved, grading speed, satisfaction, mastery).  
- [ ] Research claims mapped to citations (BFS-002, DFS-002, ADR-002, pilot IDs).  
- [ ] Analytics event schema approved (CTA click, section engagement, form submit, schedule click).  
- [ ] Lead capture path defined (`Book a Pilot` form or calendaring flow) and tested end-to-end.  
- [ ] Accessibility baseline in place (keyboard navigation, focus states, color contrast AA, reduced motion handling).  
- [ ] Privacy and consent copy reviewed by privacy stakeholder.

## Component-Level Pilot Checks

## C01 — Sticky Navigation + Top CTA

**Primary job:** orient visitors fast and route high-intent users to pilot booking.

**P0 checks**
- [ ] Nav labels match messaging architecture: `Why Thijs`, `How It Works`, `Outcomes`, `Pricing`, `Resources`, `Join Us`.  
- [ ] `Book a Pilot` CTA always visible on desktop and reachable within one scroll on mobile (sticky bottom alternative allowed).  
- [ ] Anchor links scroll to correct sections without overlap from sticky header.  
- [ ] Mobile hamburger opens/closes with keyboard and screen-reader labels (`aria-expanded`, `aria-controls`).  
- [ ] Logo click returns to hero and preserves session analytics context.

**P1 checks**
- [ ] Active section highlight updates on scroll.  
- [ ] Nav CTA microcopy tested (`Book a 14-day Pilot` vs `Start Pilot`).  
- [ ] UTM parameters preserved from landing URL into pilot form.

**Pilot metric target**
- Nav CTA click-through rate (CTR) >= 4%.  
- Mobile menu interaction error rate < 1%.

## C02 — Hero (Headline, Subheadline, Visual, Primary CTA)

**Primary job:** capture attention in <5 seconds and communicate stress relief + institutional value.

**P0 checks**
- [ ] Headline explicitly states relief outcome (teachers focus on teaching, not grind).  
- [ ] Subheadline includes worksheet → OMR → adaptive loop in plain language.  
- [ ] Primary CTA text indicates low-risk next step (`Book a 14-day pilot`).  
- [ ] Secondary CTA supports lower-intent users (`See workflow` or `Watch walkthrough`).  
- [ ] Hero visual reflects real classroom context (not generic stock); if placeholder, clearly tagged for replacement.  
- [ ] Persona badges visible and readable at all breakpoints.

**P1 checks**
- [ ] Hero supports A/B testing slots (headline variant, CTA text variant).  
- [ ] Emotion check: visual + copy reviewed against "stress release" language standard.  
- [ ] Hero loads quickly (LCP target <= 2.5s on 4G simulation).

**Pilot metric target**
- Hero CTA CTR >= 6%.  
- Bounce rate from hero section < 45%.

## C03 — Workflow Stepper (Generate → Print → Scan → Assign)

**Primary job:** reduce perceived complexity and show clean execution.

**P0 checks**
- [ ] Exactly four steps shown; each step has one-sentence outcome statement.  
- [ ] Each step references a pain removed (prep time, grading delay, manual assignment).  
- [ ] Mobile vertical timeline remains readable with logical order.  
- [ ] Any animation pauses with `prefers-reduced-motion` enabled.  
- [ ] Step content aligns with DFS-002 architecture terminology.

**P1 checks**
- [ ] Inline metrics shown where available (e.g., `<3 min scoring`).  
- [ ] Optional demo modal or GIF opens without layout shift.  
- [ ] Tooltips explain technical terms (OMR, adaptive packet).

**Pilot metric target**
- >= 60% of visitors scroll through entire workflow section.  
- >= 20% of workflow viewers trigger next action (CTA, demo, pilot form).

## C04 — Outcomes Metrics Panel

**Primary job:** prove measurable progress and decision confidence.

**P0 checks**
- [ ] Every metric has source ID (e.g., `[Pilot-2026-01]`).  
- [ ] Numbers include plain-language implication (e.g., "50% faster prep -> fewer late evenings").  
- [ ] No unverifiable claims; all stats traceable to pilot dataset.  
- [ ] Metric typography is legible on mobile (no clipping, no overflow).  
- [ ] `Download pilot case study` CTA is present and functional.

**P1 checks**
- [ ] Tooltip definitions exist for statistical terms.  
- [ ] Metric card order prioritizes strongest institutional outcomes (time, performance, trust).  
- [ ] PDF download event captured with attribution.

**Pilot metric target**
- Case-study download rate >= 2.5% of sessions.  
- >= 70% trust rating in user interviews for “claims feel credible”.

## C05 — Testimonials Carousel

**Primary job:** convert skepticism into social proof.

**P0 checks**
- [ ] Includes at least one teacher, one principal, one student/parent voice.  
- [ ] Testimonials are specific (problem solved + result), not generic praise.  
- [ ] Consent and attribution available for each quote/image.  
- [ ] Carousel controls are keyboard accessible and pause on hover/focus.  
- [ ] Fallback static layout exists if JS fails.

**P1 checks**
- [ ] “Talk to our alumni principal” link opens valid contact path.  
- [ ] Quote length constrained for readability.  
- [ ] Rotation interval tuned to avoid cognitive overload.

**Pilot metric target**
- >= 15% of testimonial viewers click a trust action (contact/case study/pilot).  
- Qualitative interviews: “felt relatable” score >= 4/5.

## C06 — Persona Benefits Deck

**Primary job:** match buyer frequency (principal, teacher, parent) and reduce decision friction.

**P0 checks**
- [ ] Principal card answers ROI and execution concerns.  
- [ ] Teacher card answers workload and control concerns.  
- [ ] Parent/student card answers visibility and care concerns.  
- [ ] Optional privacy row or link addresses compliance questions.  
- [ ] Each card has a contextual CTA (`See dashboard`, `Preview teacher tools`, etc.).

**P1 checks**
- [ ] Copy format follows "Outcome -> Benefit" pattern.  
- [ ] Icons reinforce meaning and are not decorative noise.  
- [ ] Persona order can be reconfigured for campaign segments.

**Pilot metric target**
- Persona-card CTA aggregate CTR >= 3%.  
- Interview comprehension: users can identify their persona path in <= 10 seconds.

## C07 — Product Anatomy + Safeguards Accordion

**Primary job:** lower risk perception (privacy, reliability, explainability).

**P0 checks**
- [ ] Diagram labels include worksheet generation, OMR scoring, adaptive engine, teacher override.  
- [ ] Accordions include: `Security & Privacy`, `SRE Readiness`, `Adaptive Engine`.  
- [ ] Privacy copy states encryption + retention controls.  
- [ ] Reliability copy includes fallback/manual flow for scan failures.  
- [ ] `Request security brief` link works.

**P1 checks**
- [ ] Observability terms explained in plain language for non-technical buyers.  
- [ ] Accordions deep-linkable via URL hash for sales follow-up.  
- [ ] Security brief download tracked in analytics.

**Pilot metric target**
- Security brief request rate >= 1% of sessions.  
- Objection reduction in sales calls: privacy concern mentions decrease over baseline.

## C08 — Pricing & Packaging Cards

**Primary job:** make buying decision obvious and low-friction.

**P0 checks**
- [ ] Four tiers visible: `Starter`, `Growth`, `Network`, `Partner`.  
- [ ] Growth tier visually highlighted as recommended path (if strategy unchanged).  
- [ ] Each tier states student scope, onboarding, and risk guardrails.  
- [ ] ROI anchor visible (vs. legacy OMR + manual effort).  
- [ ] `Compare plans` or `Calculate ROI` action is functional.

**P1 checks**
- [ ] Pricing copy avoids ambiguity (no hidden-fee language).  
- [ ] Tier cards maintain readability on narrow devices.  
- [ ] Optional toggles for monthly/termly display (if product supports).

**Pilot metric target**
- Pricing-section CTA CTR >= 4%.  
- Form completion from pricing path >= 30% of pricing CTA clicks.

## C09 — Community & Collaboration Section

**Primary job:** turn mission resonance into contribution/action.

**P0 checks**
- [ ] Alumni origin story is concise and credible.  
- [ ] Collaboration asks are clear (`Contribute worksheets`, `Join research`, `Sponsor board pack`).  
- [ ] GitHub and contribution links are live.  
- [ ] Funding expansion message (₹5.5 lakh target) is contextual, not distracting.

**P1 checks**
- [ ] Partner honor wall or social proof placeholder ready.  
- [ ] Contribution funnel instrumentation active.

**Pilot metric target**
- Collaboration-action CTR >= 2%.  
- At least 5 qualified collaboration inquiries in pilot window.

## C10 — CTA Band (End-of-Page Conversion Block)

**Primary job:** capture high-intent users before exit.

**P0 checks**
- [ ] Primary CTA text states concrete next step + time bound (`Start Pilot in 14 Days`).  
- [ ] Secondary CTA supports readiness gap (`View Implementation Checklist`).  
- [ ] Contrast and readability pass on gradient background.  
- [ ] CTA action path tested end-to-end (click -> form -> confirmation).

**P1 checks**
- [ ] Microcopy includes reassurance (no long contracts, teacher-first onboarding).  
- [ ] A/B slot available for CTA verb testing.

**Pilot metric target**
- End-of-page CTA CTR >= 5%.  
- Exit rate reduction from this section >= 10% vs baseline.

## C11 — Footer (Trust + Research Transparency)

**Primary job:** close trust loop for serious evaluators.

**P0 checks**
- [ ] Contains compliance links, contact channel, and research references (BFS/DFS/ADR).  
- [ ] Privacy contact path is explicit for institutional IT/compliance teams.  
- [ ] Footer links are valid and open expected resources.  
- [ ] Social/community links are current.

**P1 checks**
- [ ] Footer includes newsletter or update subscription path.  
- [ ] Citation links include short descriptions.

**Pilot metric target**
- >= 1% of sessions click research references.  
- No broken footer links in production monitoring.

## C12 — Mobile Sticky Pilot CTA + Drawer UX

**Primary job:** preserve conversion intent on small screens.

**P0 checks**
- [ ] Sticky CTA does not cover key content or accessibility controls.  
- [ ] CTA remains visible after scroll and respects safe-area insets.  
- [ ] Drawer navigation trap/focus order works correctly.  
- [ ] Tap targets >= 44x44 px.

**P1 checks**
- [ ] Sticky CTA hides intelligently when keyboard opens.  
- [ ] Motion transitions on open/close are smooth and reduced-motion compatible.

**Pilot metric target**
- Mobile CTA CTR >= desktop CTA CTR * 0.8.  
- Mobile rage-click rate < 2%.

## C13 — Lead Capture Form / Scheduling Flow

**Primary job:** convert intent into qualified pilot leads.

**P0 checks**
- [ ] Minimum required fields: institution name, role, student volume, phone/email, preferred timeline.  
- [ ] Form validation messages are clear and non-technical.  
- [ ] Submission confirmation includes next-step expectation (e.g., "We contact you in 24h").  
- [ ] Consent checkbox and privacy policy link present.  
- [ ] Events tracked: form started, form submitted, form failed.

**P1 checks**
- [ ] Auto-capture source (UTM/referrer) into submission payload.  
- [ ] Optional calendar embed load time < 2s.

**Pilot metric target**
- Form completion rate >= 35% from form starts.  
- Qualified lead rate >= 60% of submissions.

## C14 — Analytics + Citation Infrastructure Components

**Primary job:** ensure decisions are measurable and claims remain credible.

**P0 checks**
- [ ] Event taxonomy implemented and documented (all CTA IDs unique).  
- [ ] Citation tooltip or reference links render correctly on desktop/mobile.  
- [ ] Analytics dashboards show component-level funnel (hero -> pricing -> submit).  
- [ ] Data collection complies with privacy policy.

**P1 checks**
- [ ] Weekly pilot report template auto-generated from dashboard.  
- [ ] Segment view available by persona intent path.

**Pilot metric target**
- 100% primary CTA clicks tracked with source attribution.  
- 0 uncited numeric claims in production copy.

## Final Pilot Go/No-Go Gate

- [ ] All C01–C14 components at `Green`.  
- [ ] Critical conversion path (`Hero CTA -> Lead form -> Confirmation`) succeeds on desktop + mobile.  
- [ ] At least one persona from each segment (principal, teacher, parent/privacy stakeholder) completes usability review with score >= 4/5.  
- [ ] Research and claim audit passed (no unsupported statements).  
- [ ] Launch sign-off captured in ADR-002 thread and implementation plan.
