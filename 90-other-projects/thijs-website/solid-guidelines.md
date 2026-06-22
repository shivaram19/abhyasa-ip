# SOLID Application — Thijs Institutional Website

**Last updated:** 2026-06-16  
**Scope:** Translate SOLID principles into concrete UX, content, and engineering practices so the institutional site remains maintainable while guiding visitors toward pilot actions.

## 1. Single Responsibility Principle (SRP)

- **Sections own one persuasion job:** Hero captures attention and promise; workflow explains how; outcomes prove value; persona deck personalises benefits; pricing drives commitment. Avoid mixing multiple CTAs per section. Refer to `communication-mapping.md` for assignments.
- **Components remain focused:** `Hero`, `WorkflowStepper`, `MetricsGrid`, `PersonaDeck`, `PricingTable`, `CollaborationBanner` each handle one presentation concern. Shared utilities (e.g., `CalloutBadge`) live in `components/ui/`.
- **Copy modules:** Maintain copy in structured JSON/MDX by section so content editors can refine messaging without affecting layout logic. Each file covers one theme.
- **Analytics events:** Track one primary outcome per component (e.g., `hero_cta_clicked`, `pricing_compare_clicked`) to link behaviour to conversions clearly.

## 2. Open/Closed Principle (OCP)

- **Expandable section registry:** Expose `sections.config.ts` array that describes order/visibility. Future sections (e.g., case studies) append new entries without altering existing component internals.
- **Variant-friendly components:** Design Figma components with variant controls (`tone=principal|teacher|parent`) so we can extend persona messaging without editing base frames. Match React props to these variants.
- **Content pipeline:** Store copy/metrics in data files; augment with new locales or segments by adding files, not rewriting logic.
- **Styling tokens:** Use CSS variables/Tailwind config for colours/spacing. Introducing new palettes for campaigns should mean adding tokens, not editing dozens of style rules.

## 3. Liskov Substitution Principle (LSP)

- **Interchangeable CTAs:** All CTAs conform to a shared interface (`label`, `href`, `intent`, `analyticsId`). Swapping a primary button for secondary treatment should not break layout or tracking.
- **Persona cards:** Each persona card component can be replaced (e.g., new persona) as long as it provides `title`, `benefits[]`, `cta`. Ensure layout gracefully handles varying copy lengths.
- **Media slots:** Hero imagery, testimonials, and diagrams rely on a `MediaBlock` abstraction that accepts images, video, or animation. Any variant should render without additional conditional logic.

## 4. Interface Segregation Principle (ISP)

- **Props grouped by concern:** Separate presentational props from analytics/config. Example: `Hero` receives `content` (headline, subheadline, ctAs[]) and `media` objects; analytics hook operates via context provider. Components don’t accept large monolithic prop objects.
- **Persona hooks:** Provide targeted hooks (`usePrincipalMessaging`, `useTeacherMessaging`) so updates for one persona don’t require touching combined interfaces. Each hook reads from persona-specific data files.
- **CMS/editor tools:** Offer tailored markdown templates per section (e.g., `outcomes.yaml`, `pricing.json`). Contributors edit only relevant fields; no single file mixes all messaging.

## 5. Dependency Inversion Principle (DIP)

- **Data layer abstraction:** Components consume content via domain services (`getHeroContent(locale)`, `getMetrics()`). Underlying source (local JSON, CMS API) can change without rewriting components. Record actual source in ADR if switching.
- **Analytics injection:** Provide analytics context at layout level that supplies event dispatch. Components depend on interface `track(event)` not a specific provider (e.g., Plausible vs. PostHog).
- **Design → code alignment:** Token exports from Figma (via design tokens plugin) feed Tailwind/theme config. UI depends on abstract token interface rather than hard-coded values.

## Conversion Impact

- Applying SRP/OCP keeps messaging crisp and testable, making A/B experimentation faster.  
- LSP/ISP ensure persona experiences can evolve without regressions, sustaining relevance for principals, teachers, and privacy officers.  
- DIP future-proofs analytics/personalisation tooling, so we can iterate on conversion funnels without rewriting the front end.

## Implementation Checklist

- [ ] Define component interfaces in `components/marketing/types.ts` reflecting SOLID guidance.  
- [ ] Create content service layer under `lib/marketing-content/`.  
- [ ] Configure analytics provider injection via context.  
- [ ] Document persona hooks and data files.  
- [ ] Link Figma token exports to Tailwind/theme configuration.  
- [ ] During code review, enforce SOLID compliance using checklist above.
