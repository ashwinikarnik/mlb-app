# Implementation Spec: ASU x MLB Landing Page (`/`) in Nuxt 3 with RDS Components

## Summary
Build a production-ready Nuxt 3 landing page at `/` using the provided screenshot + ZIP assets + uploaded content doc copy.  
Use RDS Vue components first, with minimal custom wrappers for layout details not covered by the library.  
The `Partnership Testimonial [TBD]` block will be excluded for this pass.

## Final Scope
1. New Nuxt 3 page at `/` reproducing desktop and mobile layouts shown in the screenshot.
2. All copy sourced from `Copy of MLB Landing page - content doc.docx`.
3. Asset ingestion from `ASU x MLB Landing page (Copy).zip`.
4. RDS-first component mapping and implementation.
5. Footer links follow a deterministic URL table (below); unknown destinations use `#`.

## RDS Integration Contract
1. Install and wire the RDS Vue package documented at `https://rds-vue-ui.edpl.us/?path=/docs/introduction-contributing--docs`.
2. Record the exact package name and version in `package.json` (no loose ranges like `*`).
3. Register RDS once at app bootstrap (`plugins/rds.ts` + `nuxt.config.ts` plugin entry).
4. Create `components/rds/` adapter wrappers to isolate library coupling:
   1. `RdsButton.vue`
   2. `RdsAccordion.vue`
   3. `RdsHeading.vue`
   4. `RdsText.vue`
5. Landing sections must consume adapters from `components/rds/` instead of importing vendor components directly.
6. If any required RDS component is unavailable, implement a thin local fallback in the adapter and document it in `TASKS.md` under `RDS Gap Log`.

## RDS Gap Log
1. No known gaps at planning time.
2. During implementation, append entries as:
   - `Component Needed`
   - `RDS Availability`
   - `Fallback Implemented`
   - `Follow-up Action`

## Content Model (Decision Complete)
1. SEO:
   1. `title`: `ASU and MLB Partnership`
   2. `metaDescription`: `Arizona State University and Major League Baseball are partnering to offer professional baseball players high-quality, accessible online education opportunities.`
2. Hero:
   1. `H1`: `Real-world skills, major league impact`
   2. Hero supporting paragraph (exact doc copy)
   3. Hero image alt text from doc
3. Support section:
   1. `H2`: `Supporting players on and off the field`
   2. Intro paragraph (exact doc copy)
   3. Accordion items (4):
      1. `Accessible online learning` + body + alt text
      2. `Same faculty, same degree` + body + alt text
      3. `Support for a diverse player community` + body + alt text
      4. `Inclusion through education` + body + alt text
4. Getting started section:
   1. `H2`: `How can players get started?`
   2. Body paragraph (exact doc copy)
   3. CTA: `Get started today`
   4. Image alt text from doc
5. Student testimonial section:
   1. Label: `Hear from our students`
   2. Quote text (Chris Young quote from doc)
   3. Attribution lines (name, degree, former MLB teams)
   4. Avatar alt text from doc
6. Excluded content:
   1. `Partnership Testimonial [TBD from MLB]` is not rendered.

## Component and File Architecture
1. `pages/index.vue`:
   1. Composes all sections in order.
   2. Defines page-level SEO metadata (`useSeoMeta`) from `data/landingContent.ts`.
2. `components/landing/`:
   1. `LandingHeader.vue`
   2. `LandingHero.vue`
   3. `LandingIntroStatement.vue`
   4. `LandingSupportAccordion.vue`
   5. `LandingGettingStarted.vue`
   6. `LandingStudentTestimonial.vue`
   7. `LandingFooter.vue`
3. `data/landingContent.ts`:
   1. Typed single source of copy + alt text + CTA labels + link targets.
   2. Must export `landingContent` and explicit TypeScript interfaces (see `Typed Contracts`).
4. `public/landing/`:
   1. Normalized asset filenames from ZIP.
5. `assets/styles/landing.css`:
   1. Page-level layout/tokens/utilities only.
6. `data/landingAssets.ts`:
   1. Explicit logical asset manifest used by section components.

## RDS Mapping Rules
1. Use RDS components for:
   1. Buttons
   2. Accordion
   3. Typography and section containers
   4. Header/footer primitives where available
2. If no direct RDS match:
   1. Build thin wrapper components that compose RDS primitives.
   2. Do not introduce custom visual atoms unless necessary for parity.

## Asset Processing Plan
1. Extract ZIP and normalize filenames to ASCII kebab-case.
2. Build explicit asset manifest in code (`logicalKey -> /landing/...`).
3. Map each section to exact assets from screenshot/doc context.
4. Use provided logo and hero/student imagery for desktop/mobile parity.

## Canonical Asset Mapping
1. `brandLogo`: `/landing/mlb-x-asu-logo.png`
2. `heroDesktop`: `/landing/mask-group.jpg`
3. `heroMobile`: `/landing/hero-standard-01-v3.jpg`
4. `introIcon`: `/landing/john-asu-local-student.png`
5. `supportImageDesktop`: `/landing/121724-asu-online-sociology-ma-graduate-louis-bryant-0647-jr-f-1.png`
6. `supportAccordionImage1`: `/landing/2o1a2992.jpg`
7. `supportAccordionImage2`: `/landing/240410-asu-outstanding-graduates-spring-2024-day-4-dp7a7679-sm-1.jpg`
8. `supportAccordionImage3`: `/landing/210901-asu-thrive-magazine-david-reed-asu-online-alumni-01-3.jpg`
9. `supportAccordionImage4`: `/landing/240920-asu-students-california-grand-center-2590-enhanced.jpg`
10. `gettingStartedImage`: `/landing/241011-asu-football-game-vs-utah-fan-photos-dsc00103-aes-2.png`
11. `testimonialAvatar`: `/landing/mask-group-2.jpg`
12. `footerRankBadge`: `/landing/group-120095.svg`

## Typed Contracts
1. `data/landingContent.ts` must define:
   1. `type Cta = { label: string; href: string; ariaLabel?: string }`
   2. `type AccordionItem = { id: string; title: string; body: string; alt: string; imageKey: string }`
   3. `type FooterLink = { label: string; href: string; external?: boolean }`
   4. `type LandingContent = { seo: { title: string; description: string }; hero: {...}; intro: {...}; support: {...}; gettingStarted: {...}; testimonial: {...}; footer: {...} }`
2. `data/landingAssets.ts` must define:
   1. `type LandingAssetKey =` union of all logical keys in `Canonical Asset Mapping`.
   2. `const landingAssets: Record<LandingAssetKey, string>`.

## Footer Link Policy
1. Use this exact destination table:
   1. `Contact ASU` -> `https://www.asu.edu/contact`
   2. `Accessibility` -> `https://www.asu.edu/accessibility`
   3. `Privacy` -> `https://www.asu.edu/about/privacy`
   4. `Terms of Use` -> `https://www.asu.edu/about/terms-of-use`
   5. `Emergency` -> `https://www.asu.edu/emergency`
   6. `Maps and Locations` -> `#`
   7. `Jobs` -> `#`
   8. `Directory` -> `#`
2. Placeholder links must include `TODO(url)` comments in `landingContent.ts`.

## Responsive Behavior Requirements
1. Desktop: two-column section compositions and wide hero treatment per screenshot.
2. Mobile: single-column stacked flow with preserved section order.
3. Accordion: first item open by default; keyboard-accessible.
4. CTAs remain visible and touch-friendly at mobile widths.

## QA and Acceptance Tests
1. Build/type checks:
   1. `nuxt build` passes
   2. Type checks pass with no errors
2. Viewport checks:
   1. `375px`, `768px`, `1280px+` screenshots are captured and compared manually to the provided design screenshot.
   2. Section order and CTA placement are identical to the design at all three breakpoints.
   3. No horizontal overflow at `375px`.
3. Accessibility checks:
   1. All images have meaningful alt text from doc
   2. Accordion is keyboard operable
   3. Visible keyboard focus for all links/buttons.
4. Interaction checks:
   1. Header CTA and Getting Started CTA render and navigate (or use expected placeholder).
   2. Accordion opens one panel at a time and preserves state on keyboard interaction.
5. Content checks:
   1. H1/H2/H3 text exactly matches content doc (punctuation and capitalization).
   2. Student quote and attribution lines exactly match content doc.
6. No console/runtime errors on initial load.

## Assumptions and Defaults
1. MCP access remains unavailable in this execution environment; screenshot + ZIP + doc are source of truth.
2. Route remains `/`.
3. RDS usage remains “RDS-first with minimal wrappers.”
4. Non-final footer URLs are acceptable as placeholders until finalized.
5. Text normalization rule: preserve doc punctuation; convert smart quotes to typographically valid HTML entities only when required by linting/encoding.
