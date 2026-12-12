# AGENTS.md

## Architecture
- Static site with no build step. Netlify publishes `public/` (see `netlify.toml`).
- `public/index.html` holds all the markup, CSS and JS for a 3-step funnel: `#services`, then `#location`, then `#call` (the lead form). Steps are switched with the URL hash (`show()`/`go()` in the inline script).
- Leads go to Netlify Forms (form `lead`, URL-encoded POST to `/`); success/thank-you depends only on that. A backup JSON copy is fired at FormSubmit (`FORM_ENDPOINT`, private form ID) and its result is ignored. The hidden `company` field is the honeypot (`netlify-honeypot`, and `_honey` for FormSubmit). Any new field must also exist as an input in the HTML form or Netlify drops it.
- The logo lives at `public/img/mink-hair-logo.png` (700×220 RGBA) and is always referenced through `/.netlify/images?...&fm=webp` with a srcset of 185/370/555 widths. Never inline it as base64 again, because that made the HTML about 4× bigger.

## Mobile performance conventions (keep these)
- Don't use `filter: blur()` or `backdrop-filter` on large or animated elements. The background glow uses pre-softened `radial-gradient`s and animates only `transform`.
- Animate only `transform`/`opacity`. Infinite animations should run only while their step is visible (`.view.show ...`).
- Hover effects go inside `@media (hover:hover) and (pointer:fine)` so they don't stick on touch screens.
- The Google Fonts stylesheet loads without blocking rendering (the `media="print"` onload swap), so text first shows in the system font.
- Images need explicit `width`/`height` so the layout doesn't shift while they load.
