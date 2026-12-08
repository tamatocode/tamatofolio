# Plan — Adin Azam portfolio

## Product and implementation

Build a single-page, responsive personal portfolio that introduces Adin as a hands-on builder across technology, product, growth and operations. The site will use plain semantic HTML, CSS and lightweight vanilla JavaScript; no backend, database, third-party UI package, stock imagery or fabricated logos are needed. The static page will be served by the declared project runtime on port 3000. `manus-routes.json` at the project root declares the home route before the first server start. Keep content in clear HTML sections; use CSS for custom diagrams, metric strips and decorative marks, plus a clearly visible dimensional robot in the hero that reacts to pointer and scroll. Preserve the arrow-to-3D-cube scroll transformation and click-to-spin interaction without adding a 3D library or hijacking scroll.

The source of truth for professional facts is the confirmed one-page résumé retrieved from Adin’s earlier chat. Keep organization names, titles, date ranges, durations and figures as stated. Use the supplied hero and About copy and the résumé’s wording and exact scale for role details. Do not show his phone number or date of birth; only show the supplied email. Do not create certifications. Omit any project/social/resume links that were not supplied; never fabricate URLs or show missing-link placeholders.

## Project structure

- `index.html` — accessible page shell, responsive navigation, hero, all requested portfolio sections and footer.
- `styles.css` — design tokens, editorial layout, responsive breakpoints, custom diagrams, 3D sculpture geometry, focus/hover states, and reduced-motion handling.
- `main.js` — progressive enhancement for mobile navigation, current-section indication, accessible menu state, and frame-scheduled scroll/pointer interaction for the hero sculpture; content remains readable without JavaScript.
- `manus-routes.json` — declared home page route.
- `plan.md` and `TODO.md` — project plan and outcome-level delivery tracking.

## Design

**Design Movement:** Editorial field journal meets an understated product operations dashboard, following the user’s “From idea to execution” direction.

**Core Principles:** direct and human; structured for fast scanning; visually specific without decoration for decoration’s sake; restrained, legible and responsive.

**Color Philosophy:** warm paper/off-white evokes a working notebook; deep ink/navy keeps the work serious and readable; electric blue signals action and progress; a small acid-lime accent marks selected metrics and active states.

**Layout Paradigm:** asymmetric editorial two-column composition on desktop, with a narrow numbered section rail/marginal notes and a wide content column; collapses into a clean single column on mobile. Sections are separated by fine rules and a running progress motif rather than generic repeated cards.

**Signature Elements:** (1) an “idea → build → operate → learn” progress line; (2) section numbers and tiny margin labels; (3) an arrow that folds into an orbital 3D cube, accompanied by a small dimensional robot that tracks pointer and scroll, plus metric callouts paired with nearby organization/project labels.

**Interaction Philosophy:** clear anchors, visible keyboard focus, compact mobile navigation, and restrained hover/focus treatment. The route sculpture reacts to scroll and pointer movement, and can be spun with mouse or keyboard; it remains decorative and does not cover text, change scroll behavior, or carry essential information.

**Animation:** let scroll progress fold the arrow into a faceted orbital cube, with subtle pointer tilt and an optional click-triggered spin. Use requestAnimationFrame and passive input listeners, no external 3D dependency, no scroll-jacking or long entrance sequence; disable continuous transforms under `prefers-reduced-motion` and keep a clear static fallback.

**Typography System:** Space Grotesk for display headings and compact labels; system sans-serif for reading text. Use a Google Fonts stylesheet with local system fallbacks so the page stays usable if the font request fails.

**Brand Essence:** A student builder’s field journal for people hiring across product, growth, operations, business and technology; practical, thoughtful, and clear.

**Brand Voice:** concise, first-person where personal context helps, factual in role descriptions. Example lines: “I build, operate, and grow things from the ground up.” “A few notes from the work—what I owned, what shipped, and what changed.”

**Wordmark & Logo:** custom text mark “AA / FIELD NOTES” with a small drawn route/arrow motif; not a borrowed company or school logo.

**Signature Brand Color:** electric blue `#2456e8`, reserved for links, progress and selected accents.

## Information architecture and content handling

1. Hero with exact supplied headline/introduction, two actions, and five metrics with distinct accurate source labels (CreativArts, RecurX, Kronos/hackCBS as appropriate).
2. About, using the supplied first-person profile, plus the four supplied “How I work” themes.
3. Experience as distinct entries: CreativArts E-commerce Operations Intern (21 months, Nov 2024–Present); EduVirtus Web Developer Intern (8 weeks, Jun–Jul 2026); Havish M Consulting Machine Learning Live Project (8 weeks, November–January 2026). Include résumé-backed context, responsibility and results only.
4. Projects: RecurX (Blockchain), Engagement Automation (AI Systems), and Habilite Clinics (Frontend), with individual scope, contribution, learning language grounded in the résumé, and supported outcomes. No made-up project URLs.
5. Leadership & campus involvement: Core Committee, Kronos (Jun 2025–Jun 2026) and Organising Committee, Darkroom (Sep 2024–Jun 2025), separate entries.
6. Awards & achievements: four résumé entries, preserving distinctions, participants and year.
7. Education: include the B.Sc. (Hons.) Computer Science program at SSCBS, University of Delhi, with its pursuing status and CGPA.
8. Skills: résumé-listed tools/platforms, programming/data and domains.
9. Interests: history, nutrition, photography and roller skating as written.
10. Contact section and footer with `adin.24504@sscbs.du.ac.in`; show no unavailable social, project or résumé URLs or placeholders.

## Dependencies and serving

No npm dependency is required. Use the preconfigured Webdev runtime with a foreground Python static server bound to `0.0.0.0:3000`. Keep the site browser-safe and static; do not introduce tracking or a contact backend. The contact action will be an email link and a mailto invitation. Verify the route manifest and page over HTTP after startup, inspect console-free source and runtime logs, and use the available language diagnostics for HTML/CSS/JavaScript if supported.
