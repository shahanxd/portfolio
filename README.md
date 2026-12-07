# portfolio

my profile site. it has exactly two sides, **creative** and **tech**, and the top of the page is a pixel-art garden (mughal / ottoman / indian feel) staged differently for each. switching sides pixel-dissolves the whole page. below the garden is the actual portfolio, same palette, same liveliness.

not deployed yet. it's going on shahanxd.me.

## running it

needs node 22.12 or newer.

```bash
npm install
npm run dev      # http://localhost:5173 (also /tech and /creative)
npm run check    # type-check, build, prerender, then check the built pages
npm run serve    # serves dist/ at http://localhost:4173, same as the host will
```

`vite preview` doesn't serve `/tech` without a redirect, use `npm run serve` instead.

## how it's put together

- **the hero** is a raw WebGL2 layered-sprite renderer with whole-number upscaling, particles, a split dissolve that runs on the hero and the page together, poster-first load, and proper pause / context-loss / reduced-motion handling. parallax is off on purpose, only small sprites move (blinks, a hand, screen glow).
- **the art** lives in `art/scene/`. `scripts/build-scene-art.mjs` packs it into `public/art/atlas.json` + `atlas.png`, and `npm run art:sections` cuts the section art into `public/art/sections/`. prompts are logged in `art/prompts.md`.
- **the page** is in `src/sections/` (tech, creative, shared). primitives are in `src/components/`, and there's a dev-only gallery of them at `/src/components/kit/index.html`. colours come from the scene palettes in `src/styles/tokens.css`.
- **no GSAP.** reveals are stepped data attributes, sprites use the web animations API, loops are CSS under `html[data-motion=on]`. `?still=1` freezes everything in its final state for screenshots.
- `src/motion/quiet.ts` stills everything while sumud or salamah are on screen. those two are serious and nothing should bounce around them.
- **all the words** are in `src/content/site.ts`. anything wrapped in `draft()` or marked `confirmed: false` is a stand-in. drafts are outlined on the dev server with `?drafts=1`, unconfirmed stuff is left out of production builds.

## decisions worth knowing

- the side comes from the URL only. the bare address is creative; if you last picked tech it redirects to `/tech` before paint, so there's no flash of the wrong side.
- output files are flat (`tech.html`, not `tech/index.html`) so hosts serve `/tech` without a redirect.
- both sides use the same section ids (`about`, `work`, `proof`, `contact`), so switching keeps your place.
- nothing is invented. no achievements, numbers or quotes unless they're real. the proof section hides itself until it has real entries.
- links that leave the site open in a new tab (`src/components/outbound.ts`). in-page links, the side switch and mailto don't.

## still to do

- write salamah's blurb (`src/content/site.ts`, `salamah.body`)
- the SIH 2026 result for metagross, once it's out
- sign off on the two hero previews (`art/scene/preview-creative.png`, `art/scene/preview-tech.png`)
- a pass at phone sizes, and on real safari / firefox
- a 404 page
- trim the font subsets once the type is final
- the dusk scene: paint out the laptop-lid logo if it's visible at art size, and add glow back around the lantern, laptop and rover as light in the engine
- deploy

the plan it all started from is in [docs/original-plan.md](docs/original-plan.md).
