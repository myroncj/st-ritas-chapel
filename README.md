# Khuxalbhorit Natalam: Christmas at St. Rita's Chapel, Carona

A Christmas web app for **St. Rita of Cascia Chapel, Carona** (parish of St. Thomas the Apostle, Aldona, Bardez, Goa).

![The hero: a paper star lantern swinging over the chapel at night](og.jpg)

It is one self-contained `index.html` with no framework, no build step and no tracking. It is written against the 2026 web platform and degrades gracefully in older browsers.

## What's on the page

| Section | What it does |
| --- | --- |
| **Hero** | A WebGL night sky with twinkling, parallax stars. A Goan paper star lantern swings on real pendulum physics and chimes when tapped. St. Rita's rose petals drift down in place of snow. The chapel is an original illustration with fairy lights. The greeting follows the season by itself: a countdown to Christmas, "Ailim Natalam" on the day, a countdown to the New Year, then New Year wishes until the season ends on 10 January. Each countdown shows the visitor's own local time. |
| **The rose that bloomed in winter** | St. Rita's winter-rose story. A rose opens petal by petal as you scroll, driven by CSS scroll-driven animations. |
| **Days of the season** | From the fourth Sunday of Advent to the Baptism of the Lord. Each day goes into Google Calendar or an `.ics` file, and a world clock shows when midnight strikes in Carona for Goans in Dubai, Doha, Kuwait, London, Lisbon, Toronto and Sydney. |
| **Every house hangs a star** | Design a Goan star (points, paper, edging, tails), then hang it over the chapel. A view transition flies it up to the hero. |
| **A plate of kuswar** | An interactive platter of ten Goan Christmas sweets, drawn in SVG and laid out with CSS trigonometry. |
| **Carols on the music box** | Silent Night, We Wish You a Merry Christmas and Jingle Bells, synthesised live with the Web Audio API: a bell-like music-box voice, a felt bass and convolution reverb. The comb's tines strike in time, the lyrics light up karaoke-style, and there is a full-screen sing-along mode that keeps the phone screen awake. |
| **Light a candle** | Write an intention and light a candle. The words never leave the device. Every candle brightens the chapel windows in the hero. |
| **Send Christmas wishes** | A greeting-card maker (Khuxalbhorit Natalam, Natalanchi Porbim, Happy Christmas or Feliz Natal) drawn on canvas, shared through the Web Share API (straight to WhatsApp on phones) or saved as a PNG. |
| **Find the chapel** | Address, directions, and a proportional timeline where St. Rita's story (1381–1900) meets Carona's (1596, 1864). |

## Web platform features used

- **Graphics:** WebGL fragment-shader sky; Canvas 2D petals and card rendering; procedural SVG for the star, rose and sweets.
- **CSS:** scroll-driven animations (`animation-timeline: view()` and `scroll()`), registered custom properties (`@property`), View Transitions, anchor positioning, `@starting-style`, `interpolate-size`, `::details-content`, `field-sizing`, customizable `<select>` (`appearance: base-select`), CSS `cos()` and `sin()`, `text-wrap: balance` and `pretty`, `:popover-open`.
- **HTML:** the Popover API (menus, toasts), invoker commands (`commandfor` / `command`), `<dialog closedby="any">`.
- **APIs:** Web Audio, Web Share Level 2 (files), Screen Wake Lock, Fullscreen, Vibration, `Intl.DateTimeFormat` and `Intl.RelativeTimeFormat` with IANA time zones.
- **App:** an installable PWA (manifest and service worker, works offline once visited) with self-hosted variable fonts.
- **Accessibility:** a hyperlegible body face, 44px+ targets, visible focus, `prefers-reduced-motion` respected throughout. Under reduced motion, the rose is shown fully open and the sky is still.

Every enhancement is feature-detected, so a browser without one of these still gets a working page.

## Adding Mass timings

All the season data sits in one JSON block near the end of `index.html`:

```html
<script type="application/json" id="chapel-data">
  ...
  {"date": "2026-12-24", "title": "Christmas Eve", "note": "...", "time": null},
```

Set `"time"` to the chapel's time in 24-hour form, for example `"time": "21:30"`. The page then shows it with the visitor's local equivalent, and calendar entries become timed events. You can edit the file right on GitHub; Pages redeploys on its own.

## Run it locally

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Live site

The site is live at **https://myroncj.github.io/st-ritas-chapel/**. GitHub Pages serves the `gh-pages` branch, and the **Publish site** workflow (`.github/workflows/publish.yml`) copies `main` to `gh-pages` on every push. Work on `main` as usual, and the site updates a minute or two later. The Open Graph image points at the live site, so WhatsApp link previews show the hero.

## Facts and sources

- The chapel's history, regular Mass times, address and feast come from [St. Rita's Chapel, Carona](https://stritachapelcarona.in/): devotion since 1764, the present chapel blessed on 28 June 1864. Its founding with a resident chaplain is also in the [St. Thomas Church, Aldona history](https://stthomaschurchaldona.com/history/). St. Thomas Church was built in 1596 on the banks of the Mapusa river.
- St. Rita (1381–1457), the winter rose and figs, beatification (1626) and canonisation (1900): [Santuario di Santa Rita da Cascia](https://santaritadacascia.org/the-saint/symbology/?lang=en), [Vatican News](https://www.vaticannews.va/en/saints/05/22/st--rita-of-cascia--agostinian.html).
- Kuswar, consoada, stars and cribs: The Goan, Gomantak Times, Herald Goa, Navhind Times, Outlook Traveller.

## Credits and licences

- Fonts: [Gloock](https://github.com/duartp/gloock) by Duarte Pires and [Atkinson Hyperlegible Next](https://github.com/googlefonts/atkinson-hyperlegible-next) by the Braille Institute, both under the SIL Open Font License (see `fonts/`).
- Carols: public-domain melodies (Gruber 1818, English traditional, Pierpont 1857) and lyrics (J. F. Young's 1859 English text of Silent Night).
- Illustrations: original SVG drawn for this site. The chapel is a stylised Goan chapel, not a survey of the real façade.

This is a community-made site, not an official parish publication.
