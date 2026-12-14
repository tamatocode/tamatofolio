# Portfolio architecture and visual direction

## Product shape

A static, single-page portfolio for Adin Azam, served from `index.html`, `styles.css` and `main.js` without a backend or added UI dependency. The page keeps its established content sections and résumé-backed copy. The active preview remains the review surface; the redesign is local until the user asks otherwise.

## Design direction

- **Design Movement:** A personal retro “web zone” inspired by nicnonac.com, translating classic personal-homepage cues into a credible portfolio rather than copying the reference.
- **Core Principles:** recognizable browser framing; playful chrome surrounding serious, scannable content; legible body text; responsive and accessible controls.
- **Color Philosophy:** the supplied Pexels starfield frames cool-gray panels; cobalt title bars nod to old browser chrome; cyan, magenta and lime add period energy while body-text contrast remains clear.
- **Layout Paradigm:** a centered, deliberately narrower browser-window frame contains the portfolio, with compact title/menu/address chrome and a persistent left sidebar. The sidebar orders links About, Experience, Campus, Project, Say hello; on mobile it becomes a compact, collapsible menu.
- **Signature Elements:** browser/menu/address bars and a decorative welcome ticker; bevelled gray panels and cobalt title strips; a glowing star orbiting Adin’s wordmark, alongside the retained arrow-to-3D sculpture, reactive robot, cursor and project prism.
- **Interaction Philosophy:** real navigation points to actual sections with visible keyboard focus; chrome and the star are decorative, never fake controls. The 3D elements remain non-obstructive and essential content never depends on motion.
- **Animation:** retain existing requestAnimationFrame arrow-fold, cursor tilt, robot response and click-to-spin. The name-star orbit and ticker stop under `prefers-reduced-motion`; no scroll-jacking, flashing content or new 3D dependencies.
- **Typography System:** existing Space Grotesk/system and monospace fallbacks, with compact monospaced labels and heavy display headings. No new font dependency; body copy remains at readable sizes.
- **Brand Essence:** a hands-on builder’s field-notes portfolio for early-career product, growth, operations, business and technology opportunities; curious, practical, grounded.
- **Brand Voice:** concise, first-person, direct and specific; avoid inflated claims. Example lines: “I build, operate, and grow things from the ground up.” “Curious about the work between the first idea and the last detail.”
- **Wordmark & Logo:** retain the custom AA monogram and all-caps nameplate, now accented by an original CSS-drawn orbiting star and “FIELD NOTES / 01”; do not add unprovided organizational marks or copy the reference's wordmark.
- **Signature Brand Color:** cobalt browser title bars and action surfaces, balanced against neutral bevelled panels and restrained neon signals.

Do not copy the reference site's personal identity, photography, advertisements, games, visitor counters, claims or links. Keep Adin’s “From idea to execution” identity and résumé-backed content.
Use the user-supplied starfield at `public/pexels-felix-mittermeier-957061.webp` as the outer page background and credit Felix Mittermeier / Pexels in the footer. Keep content panels opaque enough for readable text.

## Structure and responsibilities

- `index.html`: semantic site content, browser-frame decoration, primary navigation, accessible hero sculpture, all résumé sections, and email contact.
- `styles.css`: base desktop/mobile layout, retro browser treatment, readable panel styling, responsive navigation, reduced-motion behavior, and retained 3D visual rules.
- `main.js`: mobile navigation, section indication, scroll progress, arrow-to-cube interaction, reactive hero robot, pointer cursor, and project prism behavior.
- `manus-routes.json`: the static home route.

## Interaction and accessibility

Decorative browser chrome and ticker are hidden from assistive technology and are not fake navigation controls. Real navigation stays anchored to actual page sections. Preserve visible focus, semantic headings, responsive layout, and readable body text. Respect `prefers-reduced-motion`; stop the ticker and retain static alternatives. Keep 3D sculpture, robot, cursor, and prism behavior intact.

On desktop, project cards occupy the main column while the three-sided project prism remains sticky in the right rail; its selected face responds to scroll position and pointer movement. Do not add a separate project-link list. On narrow or touch layouts, hide the prism rather than leaving an empty panel or restoring that list.

## Delivery

Use the existing local static preview on port 3000. Do not push code to GitHub or publish the site as part of this redesign; wait for the user's explicit request.
