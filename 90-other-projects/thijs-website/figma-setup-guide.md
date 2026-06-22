# Figma Setup Guide — Thijs Institutional Website

**Last updated:** 2026-06-16  
**Purpose:** Provide an operational manual for building the institutional marketing site Figma file. This version includes explicit clicks, naming conventions, and checkpoints so the process is reproducible and audit-friendly.

## 1. Workspace Preparation (5–10 minutes)

1. Open Figma → left sidebar → ensure you are inside the `Thijs Design` team. If missing, click `+ Create new team`, name `Thijs Design`, set icon (optional).  
2. Invite stakeholders: `Team settings` → `Members` → `Invite members` → add `product@thijs.school`, `design-lead@thijs.school`, `engineering@thijs.school`, `accessibility@thijs.school`, `privacy@thijs.school`. Set permission `Can edit` for design/product/engineering, `Can view` for others as needed.  
3. Under `Projects`, click `New project`, name it `Marketing Site 2026`, add emoji 📣 for quick visual identification.  
4. Toggle `Enable library` so published components from this project can be consumed by other files (Settings → Libraries → switch on when ready).

## 2. File Creation & Metadata (5 minutes)

1. Within `Marketing Site 2026`, click `New design file`. Immediately rename via title bar: `Thijs Marketing — Institutional Site v0.1`.  
2. Add description (click the info icon beside file name): paste
   ```
   ADR-002, BFS-002, DFS-002 alignment. Visual spec: docs/architecture/thijs-website/visual-design-spec.md.
   ```
3. Create cover frame: press `F`, set frame size to 1440 × 900; place hero mock text `Thijs Institutional Website — v0.1 Draft`. Use brand gradient background. Right-click frame → `Set as thumbnail`.

## 3. Page Structure Setup (10 minutes)

Use `Shift+P` or right-click tab > `Rename` to enforce alphabetical order.

1. Rename default page to `0_Foundations`.  
2. Add new pages (`+` near bottom) named sequentially: `1_Components`, `2_Compositions_Desktop`, `3_Compositions_Mobile`, `4_Userflows`, `5_Persona_Reviews`, `8_Playground` (optional variants), `9_Documentation`.  
3. In `9_Documentation`, insert text block `File Index` with quick links to each section using Figma’s link feature (`Ctrl+K`).

## 4. Foundations Page — Detailed Tasks

### 4.1 Colour Tokens (15 minutes)

1. On `0_Foundations`, create frame `Colour Tokens` (Frame tool `F`, size 1024 × 640).  
2. For each colour: draw rectangle 120 × 120 (`R`); fill with hex from spec. Duplicate horizontally with `Alt+Drag`.  
3. Below each swatch, add text label using `Body/Default` style (create temporary style if not defined yet). Format: `--thijs-charcoal (#1F262F) — Primary text / icons`.  
4. Select rectangle → right sidebar `Fill` → `Style` → `+` to create colour style. Name `Brand/Primary/Charcoal`, etc. Repeat for all tokens.  
5. Add sticky note (Comment tool `Shift+Cmd+K` or rectangle with yellow fill) listing contrast ratio manual check (use WebAIM contrast checker). Example note: `Contrast vs --thijs-cream = 10.3:1 (AA+AAA)`.  
6. Group swatches by category (Brand, Surface, Accent, Status). Label groups with 24 pt headings.

### 4.2 Typography Styles (20 minutes)

1. Create table using Auto Layout: insert frame `Typography Tokens`, set Auto Layout vertical, padding 32, spacing 16.  
2. For each style entry, create row frame with columns `Name`, `Typeface`, `Size`, `Line Height`, `Letter Spacing`, `Usage`, `Sample`. Use Auto Layout horizontal with `Space between`.  
3. Define text styles: select sample text, set typeface (Sentinel or Fraunces), size/line height per spec, then `Style` → `+` to save as `Heading/H1`. Repeat for H2, H3, Body Large (18/28), Body Default (16/26), Body Small (14/22), Metric (40/44 JetBrains Mono), Caption (14/20).  
4. For each style, add note: `Fallback: Fraunces → Times New Roman`, etc.  
5. Run `Type Details` plugin: `Plugins → Type Details` → `Analyze`. Copy results (line-height warnings, etc.) into Documentation page under section `Plugin Outputs`.

### 4.3 Grid & Effects (10 minutes)

1. Create three frames labelled `Grid Desktop`, `Grid Tablet`, `Grid Mobile`.  
2. Apply layout grid (right sidebar `Layout grid` → `+`). Set to `Columns`, count 12, gutter 80, margin 96 for desktop; 8/32/64 for tablet; 4/16/24 for mobile. Click `Style` icon → `+` to save styles `Grid/Desktop/12x`, etc.  
3. Create separate frame `Elevation`. Place rectangles demonstrating `Elevation/Level1`, `Level2`, `Level3`. Apply drop shadow effect: `Effects → Drop shadow` (input values from spec). Save each as effect style.  
4. Add text describing CSS equivalents: `box-shadow: 0px 12px 24px rgba(15,21,27,0.12)`.

### 4.4 Icons & Misc Styles (optional)

- If custom icon strokes defined, create sample line icons and save stroke styles (`Stroke/Primary/Charcoal`).

## 5. Component Library Assembly (60–90 minutes)

### 5.1 Structure

1. Navigate to `1_Components`. Create layout frame `Component Inventory` with Auto Layout vertical spacing 64.  
2. Add subframes: `Navigation`, `Buttons`, `Chips`, `Inputs` (if any), `Cards`, `Metrics`, `Testimonials`, `Pricing`, `Footers`, `Misc`.  
3. Set each subframe to Auto Layout (padding 24, gap 32) to align child components.

### 5.2 Component Creation Steps

For each component type:

1. **Buttons:** Create base button using Auto Layout (horizontal), 24 px padding, 12 px radius. Insert text using `Body/Default`. Add icon placeholder if required. Convert to component `Component/Button/Primary`. Create variants (Duplicate `Cmd+D`): set Local Variables `State`. Use Figma’s `Variant` UI to add properties (right sidebar). Document hover/focus states in description (`Cmd+Shift+/` to open description).  
2. **Navigation:** Build header with logo placeholder (rectangle + text), nav links (text style `Body/Default`). Add property `Theme=Light|Dark` if needed.  
3. **Chips:** 8 px radius, 16 px vertical padding, set background style `Surface/Cream`. Add icons per spec.  
4. **Cards:** For persona card, use 32 px radius, include heading, bullet list with custom bullet icon (vector).  
5. **Accordions:** Use Auto Layout vertical, add indicator (chevron icon). Add variant `Expanded=true/false`.  
6. **Metrics:** Use `Metric` text style for number, `Body/Default` for label, background `Surface/Cream`.  
7. **Testimonials:** Card with 24 px padding, quote text, avatar circle (48 px). Add property `Source=Teacher|Principal|Student`.  
8. **Pricing:** Use Auto Layout; highlight `Growth` variant by adding effect style `Elevation/Level2` and switch accent border to `Accent/Ochre`. Add property `Tier=Starter|Growth|Network|Partner`.  
9. **Footer:** Multi-column layout using grid; include research links text elements.  
10. For each component, ensure all fills, strokes, text styles reference the tokens from foundations (no manual hex values).  
11. After building, select parent frame and run `Plugins → Design Lint`; fix flagged properties.

### 5.3 Component Documentation

1. For each main component, add annotation below: `Usage`, `Do`, `Don’t`. Example: `Do: Use primary button for main CTA. Don’t: Use more than one per section.`  
2. Link to relevant spec sections via comment: highlight component → `Cmd+Alt+M` to leave comment referencing spec page.

### 5.4 Publish

1. Open Assets panel (`Shift+2`) → `Library` icon → `Publish`. Ensure all components listed have correct names. Add release note e.g., `Initial component set: hero, buttons, workflow cards, pricing tiers.`  
2. Click `Publish`. Confirm success message. Note `Published v0.1` in Documentation page under `Library Releases`.

## 6. Composition Builds (90–120 minutes)

### 6.1 Desktop Composition

1. Go to `2_Compositions_Desktop`. Create frame `Desktop_Home_v0.1` using `Grid/Desktop/12x`. Set frame `Layout grid` visible (hotkey `Ctrl+G`).  
2. Insert sections using component instances: drag from Assets `Hero`, `Workflow`, etc. Use Auto Layout vertical to stack sections (padding 96).  
3. Replace placeholder texts via right sidebar `Text` overrides; copy final copy from `messaging-outline.md`.  
4. Hero imagery: place photo placeholder (rectangle) with corner radius 24; overlay loop diagram (vector or Lottie preview). Add gradient overlay with fill `Gradient/Hero`.  
5. Workflow: place 4 step cards; ensure arrows align to column edges. Add numbering using chip component or text.  
6. Outcomes: insert metrics cards (3). For testimonial carousel, place 2–3 cards side by side, include navigation dots (vector).  
7. Persona deck: align cards across columns 2–4, 5–7, 8–10 for grid consistency.  
8. Product anatomy: left side—diagram placeholder (use vector representing laptop). Right side—accordion component.  
9. Pricing: align cards across columns; highlight Growth by scaling 1.05 or applying accent border.  
10. Collaboration band: full-width frame with gradient fill, text centred, CTA button anchored centre.  
11. Footer: ensure columns align grid; insert logos, contact info, research links.

### 6.2 Mobile Composition

1. On `3_Compositions_Mobile`, create frame `Mobile_Home_v0.1` using `Grid/Mobile/4x`.  
2. Duplicate sections from desktop via copy/paste but reorganise to single-column: hero image below text, workflow steps stacked with numbering, metrics cards stacked, persona cards as collapsible components, pricing cards stacked with Growth emphasised via accent border.  
3. Add sticky pilot CTA overlay: create component `StickyCTA` (button + shadow) and place at bottom of frame with note `Position: fixed; bottom: 16px`.  
4. Document where nav collapses: include screenshot of hamburger menu component.

### 6.3 Responsive Overlays & Redlines

1. For each section, create overlay frame named `Redline/Hero`, etc., with stroke colour orange (#FF8A65). Add callouts pointing to spacing (e.g., `Padding 96px`).  
2. Add note for breakpoints: text block `Breakpoint 1: ≥1280 (desktop). Breakpoint 2: 768–1279 (tablet). Breakpoint 3: ≤767 (mobile).`  
3. Provide variant frames for tablet if specifics differ (e.g., 2-column layout). Label frames `Tablet_Home_v0.1`.

## 7. Documentation & Version Control (30 minutes)

1. On `9_Documentation`, create sections: `Approval Log`, `Change Log`, `Plugin Outputs`, `References`, `Open Issues`. Use table components or manual grids.  
2. Approval Log initial row: `Version v0.1 — Product Lead (Pending) — Founder (Pending) — Accessibility (Pending) — Engineering (Pending) — Privacy (Pending)`.  
3. Change Log entry: `2026-06-16 — Initial layout assembled — DesignerName`.  
4. Plugin Outputs: paste screenshots from `Design Lint`, `Contrast`, `Type Details`, `Spell Checker`. Provide brief note “All passes except minor contrast on CTA hover (resolved).”  
5. References: create bullet list linking to research docs using `Ctrl+K`. Example: `BFS-002 — docs/research/bfs/bfs-002-indian-institutional-ai-worksheet-landscape.md`.  
6. Open Issues list: capture remaining tasks (e.g., `Awaiting pilot metrics image replacements`).  
7. Populate `5_Persona_Reviews` page with ten frames—one per persona from Voice Revenge Vizuara AI agent instructions. Inside each frame record: sections that satisfy the persona, supporting copy/visual notes referencing `communication-mapping.md`, unresolved gaps, and reviewer initials/date once approved.

## 8. Plugin Workflow — Step-by-Step

1. **Design Lint:** `Plugins → Design Lint` → `Run`. Review panel; click each issue to jump to offending layer. Fix by applying correct style. After zero issues, screenshot result (`Cmd+Shift+4` on mac) and paste into Documentation.  
2. **Contrast (Able):** `Plugins → Able` → select text elements in hero, workflow, CTA, footer. Record pass/fail results; adjust colours if fail (e.g., lighten text). Document final ratios.  
3. **Spell Checker:** `Plugins → Spell Checker` → `Start scan`. Fix typos (e.g., `deatils` → `details`). Log message “Spell check complete — no issues.”  
4. **Figmotion:** On hero loop diagram, `Plugins → Figmotion` → create timeline 2.5s, animate step arrows; export `JSON` or `MP4` preview. Link exported file path in Documentation.  
5. **Automator (optional):** If replicating sections to other frames, use `Plugins → Automator` script to duplicate with offset 400px. Record usage if helpful.  
6. **Iconify (temporary icons):** If using placeholder icons, mark them with red stroke to ensure replacement before final publish; add note in `Open Issues`.

## 9. Asset Management & Export (30 minutes)

1. Create page-level frame `Asset Register` listing all imagery and icon components. Name each `Asset/Image/Hero-Teacher`, etc.  
2. For each asset, add note referencing storage path in shared drive: `Drive://Thijs/Marketing/Photos/2026-06-12`.  
3. When final assets ready, select component → `Export` → set format (SVG for icons, PNG for images). For retina, add `2x`.  
4. Export to local folder, then upload to shared drive `Marketing Site 2026/Exports/2026-06-16`.  
5. Document export list in Documentation table (`Asset name`, `Format`, `Resolution`, `Location`).  
6. If assets are placeholders, highlight with magenta stroke and note “Replace before go-live.”

## 10. Approval Workflow — Detailed Checklist

### 10.1 Internal Design QA

- Checklist: all layers have tokens, no red manual colours, type styles consistent, spacing multiples of 8.  
- Update Change Log entry `Design QA complete — 2026-06-16`.  
- Set `Open Issues` to include outstanding data/imagery tasks.

### 10.2 Product Review

- Share read-only link (top-right `Share` → `Copy link`). In message to product lead, include bullet summary (Hero message, CTA placements, primary flows).  
- Track feedback in `Documentation > Product Feedback` table: `ID`, `Comment`, `Status`, `Owner`.  
- Implement revisions, mark status `Resolved`, record new Change Log entry with date.

### 10.3 Founder Narrative Review

- Highlight hero copy, storytelling sections. Use `Highlight` plugin or manual rectangle overlay.  
- Founder comments recorded; copy comment URLs into Documentation for traceability.

### 10.4 Accessibility Review

- Provide instructions doc to reviewer (link or attach).  
- Reviewer uses `Able` plugin and manual tab order simulation: `Prototype` mode, set `Starting point`, use keyboard navigation to ensure logical order.  
- Document each issue with severity and resolution plan. Example: `Issue A11Y-01 — CTA hover contrast borderline; resolved by adjusting to #D2A15B.`

### 10.5 Privacy/SRE Review

- Export PDF of Product Anatomy section: `File → Export frames to PDF`.  
- Email to privacy officer with summary of data flows.  
- Record response (approved / changes). If changes needed, update design and re-export. Attach approval email screenshot in Documentation.

### 10.6 Engineering Review

- Walk through components verifying variant names align with React props (e.g., `state`, `tier`).  
- Capture engineering notes (e.g., `Need guidelines for animation handoff`). Update `Open Issues` and plan follow-up meeting if necessary.  
- Once approved, mark `Engineering` column in Approval Log as `Approved` with date.

### 10.7 Finalise & Freeze

1. Once all approvals recorded, duplicate file (`File → Save as .fig file` for backup; `Duplicate` for final). Rename duplicate `Thijs Marketing — Institutional Site v1.0 (Frozen)`. Set team permissions to `Can view` except designated maintainers.  
2. In original working file, update title to `v1.1` if further work planned.  
3. Publish components again if updates occurred; set release `v1.0`. Add release notes in publish dialog referencing adjustments.  
4. Notify engineering + stakeholders via Slack/email summarising: link to final Figma (`view-only`), list of approvals, exported assets location, outstanding follow-up tasks.  
5. Update `implementation-plan.md` under `Design Production` with note `High-fidelity design approved — link: <Figma URL>`. Include persona review summary and link to the `5_Persona_Reviews` page to document compliance with the ten-lens covenant.
6. Add a link in Documentation page to `pilot-component-checklist.md` and map each visual section to C01-C14 IDs for engineering traceability.

## 11. Deliverables Checklist (Expanded)

- ✅ File saved under `Marketing Site 2026` with metadata referencing research docs.  
- ✅ Foundations page includes annotated colour/typography/grid/effects with contrast notes.  
- ✅ Component library built, linted, documented, and published (`v0.1`/`v1.0`).  
- ✅ Desktop/mobile compositions complete with redlines, responsive notes, CTA overlays.  
- ✅ Documentation page captures approval log, change log, plugin outputs, references, open issues.  
- ✅ Persona review page completed with ten lens sign-offs and linked evidence.  
- ✅ Asset register created; exports stored in shared drive with table referencing locations.  
- ✅ Approval workflow executed: product, founder, accessibility, privacy/SRE, engineering sign-offs recorded.  
- ✅ Frozen version archived; working file bumped to next iteration as needed.  
- ✅ Implementation plan updated with final Figma link.
