# shadowbox.pro

The website for Shadowbox Pro, procedural drawing and design tools for iOS by Background Noise LLC. Served by GitHub Pages
at https://shadowbox.pro (the `CNAME` file). Plain HTML and CSS, no build step: preview with
`python3 -m http.server 8000` in this folder.

- `index.html`: the landing page, one screen in bgnoise.co's style (its tokens, JetBrains Mono and the Distortion
  wordmark, the ringed frame with grain), its other words in the first
  placeholder's system sans (SF Pro on Apple devices) at the placeholder's sizes:
  "shadowbox" with PRO as a small badge raised like a superscript, its bottom edge on the top of the x (the nav's
  mono in a thin outlined box), a line on the app with "Coming soon" in an inverted box under it (grey with black
  words), and a phone that turns slowly in 3D, a wireframe slab (outlines on its front,
  back and long sides, joined at the corners) with the screenshot on both faces. It holds still at an angle for
  visitors who prefer reduced motion. On a phone the turning phone sits above the words, which rest at the window's
  foot, the line about the app a step smaller with the "Coming soon" box beside it, a size smaller.
  Its footer is bgnoise.co's: "© 2026", the "BGNoiseCo." wordmark, and a link to bgnoise.co where the studio's has
  "Top".
  One subtle rule divides the name from the line about the app.
  Around the frame are the app's closed drawers: the header and footer are the top and bottom faces, a band as wide
  as they are tall is each side face, and lines in the app's surfaceDim grey mark the window's edge and the four
  diagonals from the screen's corners to the window's. On a phone (under 566px) the header and footer stay as they
  are and the drawers are the app's 16pt band on all four sides, between them and the window.
  The header carries the app's icon and "shadowbox" with the PRO badge (linking home; the badge steps aside under
  360px), then
  Contact (bgnoise.co's fan of Instagram and the email, decoded by the page's script, a tap copying it; it drops
  below the header up to 720px wide) and Wiki.
- `wiki/index.html`: the app's guide, built from the app repo with
  `python3 WikiSite/build_wiki.py --public --out ../shadowbox.pro/wiki/index.html`, then its footer link relabelled
  from "Background Noise Co." to "shadowbox.pro" (on this site "/" is the landing page).
- `404.html`: the page GitHub Pages serves for a missing path, in the same style.
- `images/`: the phone's screen (`phone-screen.webp`) and the share card (`og.png`). `favicon.png` and
  `apple-touch-icon.png` at the root are the app's icon.

The screenshot is a placeholder (2026-11-30): a piece rolled with the Shape gen's dice on the iPhone 18 Pro
simulator. Replace it with finished artwork before launch. The privacy and support pages join this site at launch
(the wiki's Privacy page links to bgnoise.co/shadowbox/privacy/, which is not live yet).
