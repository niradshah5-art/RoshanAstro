# Astronomy Manila Hub

A single-page website for a high school astronomy club, built as one self-contained
`index.html` file — no build step, no dependencies to install, no server required.

## Features

- **What's Up** — the ten biggest current developments in astronomy, refreshed weekly
- **Astronomy 101** — core concepts for beginners
- **Sky Tonight** — a live, interactive sky map. Auto-detects your location (or pick a
  city / enter custom coordinates), pick any date and time, and see the sky-dome view
  plus the ten brightest objects currently above the horizon. Powered by
  [Astronomy Engine](https://github.com/cosinekitty/astronomy) (MIT licensed).
- **Deeper Dive** — short primers on black holes, exoplanets, dark matter, supernovae,
  gravitational waves, and cosmology, including a Crab Nebula spotlight
- **Resources** — curated links to NASA, ESA, ESO, ISRO, CNSA, IAU, and top astronomy
  podcasts (StarTalk Radio, Astronomy Cast, and more)
- **Events** — Philippines-specific astronomy clubs and agencies (PhilSA, PAGASA, ALP,
  PAS, UP AstroSoc, Manila Observatory)
- **Submit Your Work** — a place for members to share projects, including a link to the
  Arnett supernova light-curve model explorer
- **Ask a Question** — a simple contact form (opens the user's email client)
- **Quiz** — a Basic and an Advanced 5-question multiple-choice quiz with instant
  scoring and answer highlighting

## Hosting this on GitHub Pages

1. Create a new repository on GitHub and upload the contents of this folder
   (at minimum, `index.html` needs to be at the repository root).
2. Go to the repo's **Settings → Pages**.
3. Under "Build and deployment," set **Source** to "Deploy from a branch," choose the
   `main` branch and the `/ (root)` folder, then save.
4. GitHub will publish the site at `https://<your-username>.github.io/<repo-name>/`
   within a minute or two.

## Notes

- This site loads two external resources at runtime: Google Fonts
  (`fonts.googleapis.com`) and the Astronomy Engine library
  (`cdn.jsdelivr.net`). An internet connection is required for visitors —
  this is normal for any static site and works fine on GitHub Pages.
- The hero/background image is a NASA/ESA/CSA James Webb Space Telescope image of the
  Carina Nebula (public domain), served via The Atlantic's CDN.
- No backend, database, or build tooling — edit `index.html` directly and
  push to update the live site.

## Contact

Club contact: Roshan Shah — mplm190@gmail.com
