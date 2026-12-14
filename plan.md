# Plan — Adin Azam portfolio

## Product and implementation

Build a single-page, responsive personal portfolio that introduces Adin as a hands-on builder across technology, product, growth and operations. The site will use plain semantic HTML, CSS and lightweight vanilla JavaScript; no backend, database, third-party UI package, stock imagery or fabricated logos are needed. The static page will be served by the declared project runtime on port 3000. `manus-routes.json` at the project root declares the home route before the first server start. Keep content in clear HTML sections; use CSS for custom diagrams, metric strips and decorative marks, plus a clearly visible dimensional robot in the hero that reacts to pointer and scroll. Preserve the arrow-to-3D-cube scroll transformation and click-to-spin interaction without adding a 3D library or hijacking scroll.

The source of truth for professional facts is the confirmed one-page résumé retrieved from Adin’s earlier chat. Keep organization names, titles, date ranges, durations and figures as stated. Use the supplied hero and About copy and the résumé’s wording and exact scale for role details. Do not show his phone number or date of birth; only show the supplied email. Do not create certifications. Omit any project/social/resume links that were not supplied; never fabricate URLs or show missing-link placeholders.

## Project structure

- `index.html` — accessible page shell, responsive sidebar navigation, hero, all requested portfolio sections and footer.
- `styles.css` — design tokens, retro window and sidebar layout, responsive breakpoints, custom diagrams, orbiting wordmark star, 3D sculpture geometry, focus/hover states, and reduced-motion handling.
- `main.js` — progressive enhancement for mobile navigation, current-section indication, accessible menu state, and frame-scheduled scroll/pointer interaction for the hero sculpture; content remains readable without JavaScript.
- `manus-routes.json` — declared home page route.
- `plan.md` and `TODO.md` — project plan and outcome-level delivery tracking.

## Design

**Design Movement:** A personal retro web-zone that borrows classic 1990s browser chrome, starfield backgrounds, bevelled desktop-window panels and playful neon marquees from the user-provided nicnonac.com reference, while retaining Adin’s “From idea to execution” identity.

**Core Principles:** recognizably retro without copying the reference’s content; direct and human; legible at current type sizes; responsive and accessible, with decorative chrome kept separate from navigation and controls.

**Color Philosophy:** starry near-black outer space frames classic cool-gray window surfaces; cobalt title bars recall old browser chrome; cyan, magenta and lime accents create period-appropriate energy while dark-on-light body text remains readable.

**Layout Paradigm:** a centered browser-window frame contains the full one-page portfolio, with compact chrome and a persistent left sidebar. The sidebar order is About, Experience, Campus, Project, Say hello; it collapses into an accessible mobile menu. Existing résumé sections and content remain individually scannable.

**Signature Elements:** (1) a starfield backdrop with browser title/menu/address bars and welcome ticker; (2) a left sidebar and Adin’s AA/nameplate with an original, glowing orbiting star; (3) bevelled gray panels, neon accents, and the existing arrow-to-3D cube, reactive robot, cursor and project prism.

**Interaction Philosophy:** keep real sidebar section links and keyboard focus obvious; browser chrome and the orbiting star are decorative only. The route sculpture reacts to scroll and pointer movement, and can be spun with mouse or keyboard; it remains decorative and does not cover text, change scroll behavior, or carry essential information.

**Animation:** retain the existing requestAnimationFrame arrow fold, cursor tilt, robot response and click-triggered spin. The ticker and orbiting star stop under `prefers-reduced-motion`; no scroll-jacking, flashing content or new 3D dependencies.

**Typography System:** system Tahoma/Verdana for compact classic interface labels, Courier New for technical microcopy and a heavy system sans-serif display face for headings. No added font dependency; body copy stays at readable sizes.

**Brand Essence:** A student builder’s field journal for people hiring across product, growth, operations, business and technology; practical, thoughtful, and clear.

**Brand Voice:** concise, first-person where personal context helps, factual in role descriptions. Example lines: “I build, operate, and grow things from the ground up.” “A few notes from the work—what I owned, what shipped, and what changed.”

**Wordmark & Logo:** custom text mark “AA / FIELD NOTES” with a small drawn route/arrow motif; not a borrowed company or school logo.

**Signature Brand Color:** cobalt browser chrome with bright cyan, magenta and lime signal colors.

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
