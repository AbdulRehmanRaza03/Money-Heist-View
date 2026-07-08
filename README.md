# The Resistance — Money Heist Fan Tribute

Unofficial, non-commercial, fan-made tribute site inspired by *La Casa de Papel / Money Heist*. Zero official footage, logos, or promo images — every visual is original SVG/canvas artwork built for this project.

## Run it
No build step. Just open `index.html` in a browser, or push the folder to GitHub Pages.

```
git init
git add .
git commit -m "fan tribute site"
git branch -M main
git remote add origin <your-repo>
git push -u origin main
```
Then enable Pages on the `main` branch, root folder.

## Stack
- HTML5 / CSS3 / vanilla ES6+
- GSAP + ScrollTrigger (scroll reveals)
- Lenis (smooth scroll)
- Typed.js (quote generator)
- Three.js (hero WebGL particles + wireframe)
- Native Canvas 2D (money-rain physics)
- Web Audio API (ambient drone + click sound — synthesized, no audio files)
All loaded from public CDNs — no npm/build tools required.

## What's real vs. what's scoped down
Being upfront: the original brief asked for real video, licensed-feel audio tracks, and 3D model files. Those need actual media-production tools this build didn't have, so:
- **Sound** is synthesized in-browser (Web Audio oscillators), not a produced ambient track.
- **3D** is a lightweight Three.js particle/wireframe scene, not sculpted models.
- **No video** section was included, since there's no source footage that's legally safe to ship in a fan project.
- **Mask/gallery art** is original line-art SVG, not AI-generated bitmap images.

Everything else — loader, hero, timeline, character cards, animated SVG blueprint, money rain, gallery + lightbox, quote generator, stats counters, world map, FAQ accordion, validated contact form, custom cursor, magnetic buttons, tilt cards — is fully wired and functional.

## Folder structure
```
index.html
css/styles.css
js/script.js
assets/images/   original SVG artwork
favicon.svg
robots.txt
sitemap.xml
LICENSE
```

## Copyright
This project does not use any Netflix trademarks, logos, screenshots, or official promotional material. Character names are used descriptively for commentary/fan-tribute purposes. See LICENSE for code reuse terms.
