# Visual Design Specification — Thijs Institutional Website

**Last updated:** 2026-06-16  
**Applies to:** Homepage and shared marketing surfaces  
**Source inputs:** ADR-002, homepage wireframe, messaging outline, communication mapping

## Brand Atmosphere

- **Tone:** Warm, scholastic, forward-looking. Balance alumni authenticity with cutting-edge AI credibility. Every visual should signal relief from chaos and confidence in outcomes.  
- **Mood board keywords:** Chalk-and-laser, calm focus, collaborative lab, precise craftsmanship.

## Layout & Grid

- **Breakpoints:**  
  - `Desktop`: ≥1280 px, 12-column grid, 80 px gutters, 1440 px max width.  
  - `Tablet`: 768–1279 px, 8-column grid, 32 px gutters, 1024 px max width.  
  - `Mobile`: ≤767 px, single-column, 24 px side padding.  
- **Vertical rhythm:** Base spacing unit 8 px; stack sections with 96 px top/bottom padding desktop, 64 px tablet, 48 px mobile.

## Typography

- **Display / Headlines:** `Sentinel` (or `Fraunces` variable serif if Sentinel unavailable). Weight 600 for H1/H2, 500 for H3. Tracking −1% for hero headings.  
- **Body / UI:** `Manrope` sans-serif, weights 400–600.  
- **Code / Statistics:** `JetBrains Mono` 500 for metrics badges and CTA modifiers.  
- **Fallback stack:** `"Fraunces", "Times New Roman", serif` and `"Manrope", "Inter", -apple-system, sans-serif`.  
- **Accessibility:** Maintain ≥1.6 line-height body, 1.2 headlines; ensure contrast ≧ WCAG AA (4.5:1 body, 3:1 large text). 
- **Emotive guidance:** Headings should be direct and empathetic (e.g., “Your teachers teach. Thijs handles the grind.”). Pair with steady, lower-contrast body text to convey calm confidence.

## Color System

| Token | Hex | Usage |
| --- | --- | --- |
| `--thijs-charcoal` | `#1F262F` | Primary text, navigation, icon strokes |
| `--thijs-ink` | `#0E141B` | Hero background overlay, footer base |
| `--thijs-ochre` | `#C88B34` | Accent line, CTA hover, highlight bars |
| `--thijs-cream` | `#F5F1E8` | Section backgrounds, cards |
| `--thijs-sage` | `#8BAA9E` | Secondary buttons, info badges |
| `--thijs-sky` | `#6FA7D6` | Data visualization, link hover |
| `--thijs-alert` | `#D15252` | Error states, caution banners |

- **Gradients:** Hero overlay `linear-gradient(135deg, rgba(15,21,27,0.92), rgba(31,38,47,0.78))`. CTA band `linear-gradient(120deg, #1F262F 0%, #6FA7D6 100%)` with 70% opacity overlay on imagery to create a healing “deep breath” effect.

## Imagery & Illustration

- Use documentary-style photography from Natalmanjaya classrooms (teachers moving between desks, students bubble-filling worksheets).  
- Overlay subtle motion lines and annotated callouts that resemble blueprint scribbles.  
- Avoid stock photos that feel generic; if placeholders needed, use desaturated halftone-grade images until production assets delivered.
- Capture before/after energy: start of section shows busy teacher, overlay arrow transitions to calm teacher observing students. Imagery should tell the stress-relief story referenced in communication mapping.

## Iconography & UI Elements

- Custom 2 px-stroke icons derived from geometric shapes.  
- Icon palette: charcoal stroke with ochre or sage fills for emphasis.  
- Buttons: 12 px corner radius, 4 px outline for focus state (`outline: 2px solid var(--thijs-sky); outline-offset: 2px`).

## Motion & Interaction

- **Hero loop diagram:** 2.5 s staggered fade-in for each step arrow; loop pauses when user hovers to aid comprehension.  
- **Workflow cards:** Elevate to 8 px shadow and shift accent bar from left to top on hover.  
- **Testimonials:** Auto-play carousel with 8 s interval; pause on focus/hover; include explicit prev/next controls for accessibility.  
- **CTA band:** Micro parallax (background image shifts 4 px opposite scroll direction) to imply momentum.
- **Emotion curve:** Motion should ease in gently to reinforce calm; avoid abrupt transitions. Use `cubic-bezier(0.25, 0.46, 0.45, 0.94)` for stress-relief animations (workflow cards) and highlight resolution of tension.

## Accessibility & Compliance

- All CTA colours tested to maintain AA contrast on both cream and gradient backgrounds.  
- Provide keyboard focus order matching visual order; skip link offered at top of page.  
- Ensure animation prefers `prefers-reduced-motion` (disable parallax, reduce loop diagram animation to static).  
- Provide descriptive captions and alternative text for all instructional imagery.

## Component Specifications

### Hero Section

- Left column width 6 columns (desktop), right column 6 columns hosting imagery with 24 px inset shadow.  
- Hero headline max-width 580 px. CTA stack: primary button 48 px height, secondary text link with chevron icon.  
- Persona badges: horizontal chip group (`Teacher Insight`, `Principal ROI`, `Student Care`), each chip 36 px height with sage background.
- Stress-relief cues: include subtext ribbon `Built with alumni who lived the workload` below hero copy per messaging outline.

### Workflow Stepper

- Flex row with equal-width cards, each 320 px min width. Step numbers inside ochre circles (36 px).  
- Include vertical connectors for tablet/mobile variant drawn via pseudo-elements.
- Each step includes microcopy referencing benefit dimension (time saved, confidence boost). Align with communication mapping table.

### Metrics Tiles

- Background `--thijs-cream`, 24 px padding, JetBrains Mono 40 px numeric, supporting text 16 px Manrope.  
- Provide inline `abbr` tooltips for statistical definitions.
- Add sublabel `Result: teachers saved X hours/week` to keep benefit explicit.

### Pricing Cards

- Emphasise Growth tier with elevated box-shadow (`0 24px 48px rgba(15,21,27,0.12)`).  
- Each card includes list of 4 bullet ticks using custom icon.  
- Add note about ₹5.5 lakh target below cards with tinted background.
- Secondary text per tier clarifies the buyer value dimension (e.g., “Lower risk: includes compliance review”).

## Asset Delivery Checklist

- Collect pilot photography (minimum 5 hero-quality shots).  
- Export icon set (SVG) at 24 px and 48 px sizes.  
- Provide colour tokens and typography styles in design system (Figma library).  
- Document animation spec in motion handoff sheet referencing easing curves (`cubic-bezier(0.33, 1, 0.68, 1)` for hero diagram).
- Attach communication mapping checklist to design handoff to confirm alignment.

## Review & Sign-off

- Stakeholder review order: Product (narrative alignment) → Design lead → Accessibility reviewer → Engineering lead.  
- Approval recorded alongside ADR-002 status update prior to implementation sprint.
