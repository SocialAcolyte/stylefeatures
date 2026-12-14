<div align="center">
  <br>
  <a href="https://socialacolyte.github.io/stylefeatures/"><img alt="StyleFeatures" src=".github/readme/wordmark.svg" width="560"></a>
  <br>
  <br>
  <h3>Tasteful components</h3>
  <p>Living web components, drawn from paintings, plates, water, cloth and stone.</p>
  <a href="https://socialacolyte.github.io/stylefeatures/"><img alt="Live: the collection" src="https://img.shields.io/badge/live-the%20collection%20%E2%86%97-141312?style=for-the-badge&labelColor=141312"></a>
  <img alt="No build step" src="https://img.shields.io/badge/build%20step-none-141312?style=for-the-badge&labelColor=141312">
  <img alt="Plain ES modules" src="https://img.shields.io/badge/plain-ES%20modules-141312?style=for-the-badge&logo=javascript&logoColor=f3f0e8&labelColor=141312">
  <img alt="Code: MIT" src="https://img.shields.io/badge/code-MIT-141312?style=for-the-badge&labelColor=141312">
</div>

<br>

<p align="center">
  <a href="https://socialacolyte.github.io/stylefeatures/"><img src=".github/readme/reel.webp" width="800" alt="kintsugi, peony-print, marbling, botticelli-primavera, mimosa-switch, koi-pond and stitch-type running in a browser"></a>
  <br>
  <sub>kintsugi · peony-print · marbling · botticelli-primavera · mimosa-switch · koi-pond · stitch-type.<br>Real pieces in a browser, tapped, dragged and scrolled. Nothing here is a video.</sub>
</p>

```
kintsugi/
├── demo.html       open this
├── kintsugi.js     the piece: one ES module
├── kintsugi.css
├── tilt.js         helpers it imports
├── sound.js
├── sounds.json
├── assets/         the dishes it breaks
├── README.md       markup and options
├── CREDITS.md      every picture and sound, with its licence
└── LICENSE         MIT, for the code
```

<sub>What one download holds. No framework, no npm, no build step: serve the folder over
`http://` and `demo.html` runs. Any library a piece leans on comes vendored inside it.</sub>

## Install

Open a piece on [the site](https://socialacolyte.github.io/stylefeatures/) and press **Download**.
Or from the shell, by name:

```sh
curl -LO https://socialacolyte.github.io/stylefeatures/downloads/kintsugi.zip
unzip kintsugi.zip && cd kintsugi
python3 -m http.server      # then open http://localhost:8000/demo.html
```

Copy the folder into your project and keep the files together; the module finds its assets
next to itself.

## Usage

A stylesheet, an element marked with a `data-` attribute, one module. This is kintsugi: a dish
that cracks where you tap it, then mends with gold along every seam.

```html
<link rel="stylesheet" href="kintsugi.css">
<figure data-kintsugi>
  <img src="assets/hydrangea-dish.webp" alt="" width="1600" height="1592">
</figure>
<script type="module" src="kintsugi.js"></script>

<!-- already mended: the gold seams only, nothing breaks -->
<figure data-kintsugi data-state="mended" data-pieces="9">
  <img src="assets/celadon-dish.webp" alt="">
</figure>
```

Or drive it yourself:

```js
import { kintsugi } from './kintsugi.js';
const destroy = kintsugi(figure, { pieces: 18, mend: 'tap' });
figure.addEventListener('kintsugi:state', (e) => { /* e.detail.state, .from, .event */ });
destroy.strike(0.2, -0.3);   // break it, the blow at that point (dish radius = 1); no args = anywhere
destroy.mend();              // gather and gild now
destroy();                   // remove everything, the plain <img> again
```

Every piece's `README.md` has its own markup, options and events.

- **Real sources.** The paintings, plates and objects are museum and library scans, mostly
  public domain or CC0, each credited in `CREDITS.md` with its source.
- **Made in the order they were made.** A woodblock prints block by block, a watercolour goes
  pencil, washes, blooms, a tempera panel starts as bare gesso. The last frame is the original.
- **Real elements underneath.** A switch is a switch, pagination is a `<nav><ol>` of links, a
  heading is still text. Without JavaScript most fall back to the plain picture or markup.
- **Quiet by default.** Sound is off until the visitor turns it on, and most pieces calm down
  under `prefers-reduced-motion`.
- **Demo and personal sites** come with an `AGENT.md`: hand the folder to your coding agent and
  it builds the page from your own product, screens and words. Open it with `?record` and it
  plays as a film, ready to record in [Monet Shot](https://monetshot.pages.dev/).

## The collection

Every picture opens the live piece.

<!-- gallery -->
### Images & materials <sub>9</sub>

Artwork you look into: lenses, water, veils, frames.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/gold-ground"><img src=".github/readme/pieces/gold-ground.gif" alt="gold-ground"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/gold-ground"><b>gold-ground</b></a><br><sub>A Byzantine gold mosaic that glints the way the real wall does.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/hanging-tapestry"><img src=".github/readme/pieces/hanging-tapestry.gif" alt="hanging-tapestry"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/hanging-tapestry"><b>hanging-tapestry</b></a><br><sub>A woven hanging on a turned wooden rod with brass finials, hung by a cord from one nail.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/raking-light"><img src=".github/readme/pieces/raking-light.gif" alt="raking-light"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/raking-light"><b>raking-light</b></a><br><sub>A carved surface relit by a low lamp. Epigraphers read worn inscriptions and cuneiform by raking light.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/loupe"><img src=".github/readme/pieces/loupe.gif" alt="loupe"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/loupe"><b>loupe</b></a><br><sub>A round reading glass lying on a print.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/peony-print"><img src=".github/readme/pieces/peony-print.gif" alt="peony-print"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/peony-print"><b>peony-print</b></a><br><sub>Hokusai's Peonies and Canary is printed in front of you as you scroll, block by block.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/marble-relight"><img src=".github/readme/pieces/marble-relight.gif" alt="marble-relight"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/marble-relight"><b>marble-relight</b></a><br><sub>A marble head standing in the page, lit by a candle you carry.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/window-pane"><img src=".github/readme/pieces/window-pane.gif" alt="window-pane"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/window-pane"><b>window-pane</b></a><br><sub>A painting seen through a cold window on a wet day.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/ripple-pool"><img src=".github/readme/pieces/ripple-pool.gif" alt="ripple-pool"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/ripple-pool"><b>ripple-pool</b></a><br><sub>A Roman marine mosaic seen through a shallow pool of clear water, after Evan Wallace's WebGL Water.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/shadow-puppet"><img src=".github/readme/pieces/shadow-puppet.gif" alt="shadow-puppet"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/shadow-puppet"><b>shadow-puppet</b></a><br><sub>Wayang kulit, seen from the shadow side.</sub></td>
</tr>
</table>

### Objects you handle <sub>2</sub>

Things with weight that you pull, throw, spin and tear.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/kintsugi"><img src=".github/readme/pieces/kintsugi.gif" alt="kintsugi"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/kintsugi"><b>kintsugi</b></a><br><sub>A porcelain dish lying on the paper. Tap it and it cracks from where you tapped.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/moodboard"><img src=".github/readme/pieces/moodboard.gif" alt="moodboard"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/moodboard"><b>moodboard</b></a><br><sub>A pinboard for collecting pictures.</sub></td>
<td width="33%"></td>
</tr>
</table>

### Buttons <sub>5</sub>

Toggles, switches and loaders: a leaf that folds, steel that colours, a ring that knocks, a key that sends, a pen box that opens, an orbit that waits.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/qalamdan"><img src=".github/readme/pieces/qalamdan.gif" alt="qalamdan"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/qalamdan"><b>qalamdan</b></a><br><sub>A toggle switch that is a Persian pen box.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pushou"><img src=".github/readme/pieces/pushou.gif" alt="pushou"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pushou"><b>pushou</b></a><br><sub>A press button for actions that knock or ring.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/mimosa-switch"><img src=".github/readme/pieces/mimosa-switch.gif" alt="mimosa-switch"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/mimosa-switch"><b>mimosa-switch</b></a><br><sub>A switch that is one leaf of Mimosa pudica, the sensitive plant.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/telegraph-key"><img src=".github/readme/pieces/telegraph-key.gif" alt="telegraph-key"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/telegraph-key"><b>telegraph-key</b></a><br><sub>A Send button that is the Morse–Vail key of 1844.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/temper-button"><img src=".github/readme/pieces/temper-button.gif" alt="temper-button"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/temper-button"><b>temper-button</b></a><br><sub>A button with a face of ground steel.</sub></td>
<td width="33%"></td>
</tr>
</table>

### Type & text <sub>7</sub>

Words set, sewn, poured and assembled.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-calligram"><img src=".github/readme/pieces/pretext-calligram.gif" alt="pretext-calligram"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-calligram"><b>pretext-calligram</b></a><br><sub>A paragraph poured into a vessel. The text is set inside the silhouette of a real object.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/canon-tables"><img src=".github/readme/pieces/canon-tables.gif" alt="canon-tables"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/canon-tables"><b>canon-tables</b></a><br><sub>A comparison table set in the canon pages of a Gospel book.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-burn"><img src=".github/readme/pieces/pretext-burn.gif" alt="pretext-burn"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-burn"><b>pretext-burn</b></a><br><sub>A handwritten letter burning slowly from one corner as you scroll, the way paper burns.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-spiral"><img src=".github/readme/pieces/pretext-spiral.gif" alt="pretext-spiral"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-spiral"><b>pretext-spiral</b></a><br><sub>A paragraph wound onto a disc of fired clay, like the Phaistos Disc.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/drop-cap-gilt"><img src=".github/readme/pieces/drop-cap-gilt.gif" alt="drop-cap-gilt"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/drop-cap-gilt"><b>drop-cap-gilt</b></a><br><sub>An illuminated-manuscript drop cap for article openings.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-gloss"><img src=".github/readme/pieces/pretext-gloss.gif" alt="pretext-gloss"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-gloss"><b>pretext-gloss</b></a><br><sub>The glossed page: a medieval glossed Bible, a Talmud folio or a Renaissance commentary page.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-weathering"><img src=".github/readme/pieces/pretext-weathering.gif" alt="pretext-weathering"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-weathering"><b>pretext-weathering</b></a><br><sub>A paragraph cut into a block of sandstone, and three hundred years of weather, scrubbed by the scroll.</sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

### Controls & forms <sub>4</sub>

Buttons and fields that behave like the real thing.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/dragon-volvelle"><img src=".github/readme/pieces/dragon-volvelle.gif" alt="dragon-volvelle"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/dragon-volvelle"><b>dragon-volvelle</b></a><br><sub>A loader / progress indicator that is Peter Apian's lunar dragon volvelle.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/lustre-stars"><img src=".github/readme/pieces/lustre-stars.gif" alt="lustre-stars"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/lustre-stars"><b>lustre-stars</b></a><br><sub>A rating made of real Kashan lustre tiles.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/badbezan"><img src=".github/readme/pieces/badbezan.gif" alt="badbezan"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/badbezan"><b>badbezan</b></a><br><sub>A range input that is a Persian brisé fan.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/jubako"><img src=".github/readme/pieces/jubako.gif" alt="jubako"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/jubako"><b>jubako</b></a><br><sub>Tabs that are the tiers of a Japanese food box.</sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

### Rainforest <sub>1</sub>

Trees, vines, leaves and flowers that grow, drip and open as you read.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-vine"><img src=".github/readme/pieces/pretext-vine.gif" alt="pretext-vine"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pretext-vine"><b>pretext-vine</b></a><br><sub>A passionflower climbs a paragraph, and the paragraph makes room for it.</sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

### Water <sub>3</sub>

Rivers, rain, drops and fish: water you watch, touch and scroll through.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/meander"><img src=".github/readme/pieces/meander.gif" alt="meander"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/meander"><b>meander</b></a><br><sub>A river seen from above wanders across its floodplain as you scroll.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/lotus-leaf"><img src=".github/readme/pieces/lotus-leaf.gif" alt="lotus-leaf"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/lotus-leaf"><b>lotus-leaf</b></a><br><sub>Rain on a cluster of lotus leaves.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/koi-pond"><img src=".github/readme/pieces/koi-pond.gif" alt="koi-pond"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/koi-pond"><b>koi-pond</b></a><br><sub>Koi from a woodblock print swimming under water you can touch.</sub></td>
</tr>
</table>

### Watercolour <sub>3</sub>

Paintings and plates rebuilt in the order they were made: pencil, washes, blooms, the last frame the original.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/hand-colouring"><img src=".github/readme/pieces/hand-colouring.gif" alt="hand-colouring"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/hand-colouring"><b>hand-colouring</b></a><br><sub>A plate from Maria Sibylla Merian's Metamorphosis insectorum Surinamensium coloured by hand as you read.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/flower-border"><img src=".github/readme/pieces/flower-border.gif" alt="flower-border"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/flower-border"><b>flower-border</b></a><br><sub>A leaf from a Flemish book of hours, the Spinola Hours, painted in front of you as you scroll.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/wet-on-wet"><img src=".github/readme/pieces/wet-on-wet.gif" alt="wet-on-wet"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/wet-on-wet"><b>wet-on-wet</b></a><br><sub>Winslow Homer's Sloop, Nassau (1899) painted in front of you as you scroll, in the order Homer worked.</sub></td>
</tr>
</table>

### Demo sites <sub>18</sub>

Launch pages your coding agent builds from your product's own code: a scripted cursor plays your real screens. Record one in Monet Shot for your launch video.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/product-tour"><img src=".github/readme/pieces/product-tour.gif" alt="Product tour"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/product-tour"><b>Product tour</b></a><br><sub>The Monet Shot shape. Your product plays as a film.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/chapters"><img src=".github/readme/pieces/chapters.gif" alt="Chapters"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/chapters"><b>Chapters</b></a><br><sub>A long page where each feature gets its own short tour beside a few words, played as you scroll to it.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/playground"><img src=".github/readme/pieces/playground.gif" alt="Playground"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/playground"><b>Playground</b></a><br><sub>The tour plays once, then hands your product to the visitor.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/terminal"><img src=".github/readme/pieces/terminal.gif" alt="Terminal"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/terminal"><b>Terminal</b></a><br><sub>Commands typed with a human rhythm, real output streaming in, then the result opening in a window.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/split"><img src=".github/readme/pieces/split.gif" alt="Split"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/split"><b>Split</b></a><br><sub>A prompt or code typed on one side, your product reacting live on the other.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/phone"><img src=".github/readme/pieces/phone.gif" alt="Phone"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/phone"><b>Phone</b></a><br><sub>Your app in a phone, a fingertip tapping and swiping through it.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/launch-note"><img src=".github/readme/pieces/launch-note.gif" alt="Launch note"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/launch-note"><b>Launch note</b></a><br><sub>A "we just shipped this" page: one feature, one short tour, a before and after, three notes.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/chat"><img src=".github/readme/pieces/chat.gif" alt="Chat"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/chat"><b>Chat</b></a><br><sub>The page is the conversation.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/mcp"><img src=".github/readme/pieces/mcp.gif" alt="MCP"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/mcp"><b>MCP</b></a><br><sub>A spare text chat between a person and their agent, one real tool call per example.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/versus"><img src=".github/readme/pieces/versus.gif" alt="Versus"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/versus"><b>Versus</b></a><br><sub>A race: the old tangle of tabs and copy-paste in one window, your product in the other.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/deck"><img src=".github/readme/pieces/deck.gif" alt="Deck"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/deck"><b>Deck</b></a><br><sub>A keynote instead of a scroll.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/agentic"><img src=".github/readme/pieces/agentic.gif" alt="Agentic"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/agentic"><b>Agentic</b></a><br><sub>Your agent does one real task, start to finish.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/cinema"><img src=".github/readme/pieces/cinema.gif" alt="Cinema"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/cinema"><b>Cinema</b></a><br><sub>A tour loops full-bleed above the name and one line.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/reel"><img src=".github/readme/pieces/reel.gif" alt="Reel"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/reel"><b>Reel</b></a><br><sub>Five short feature tours down the page, each beside one line, each playing as you reach it.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/scrub"><img src=".github/readme/pieces/scrub.gif" alt="Scrub"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/scrub"><b>Scrub</b></a><br><sub>One tour pinned to the page; scrolling moves it forward and back through its chapters.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/stories"><img src=".github/readme/pieces/stories.gif" alt="Stories"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/stories"><b>Stories</b></a><br><sub>Phone tours with a fingertip, tapped through like stories.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/chapters-film"><img src=".github/readme/pieces/chapters-film.gif" alt="Chapters film"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/chapters-film"><b>Chapters film</b></a><br><sub>A long tour with a chapter list, captions and a transcript that follows along.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/trailer"><img src=".github/readme/pieces/trailer.gif" alt="Trailer"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/trailer"><b>Trailer</b></a><br><sub>A looping tour up top, then a grid of mini tours that play on hover and open bigger.</sub></td>
</tr>
</table>

### Personal sites <sub>10</sub>

Your own site, built by your coding agent from your real work, links and writing: a scripted cursor plays it like a film. Record one in Monet Shot to post it.

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/portfolio"><img src=".github/readme/pieces/portfolio.gif" alt="Portfolio"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/portfolio"><b>Portfolio</b></a><br><sub>Your name and one line, then your projects as a shelf of spines.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/link-in-bio"><img src=".github/readme/pieces/link-in-bio.gif" alt="Link in bio"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/link-in-bio"><b>Link in bio</b></a><br><sub>Your link-in-bio page plays as a short film.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/writer"><img src=".github/readme/pieces/writer.gif" alt="Writer"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/writer"><b>Writer</b></a><br><sub>A personal site in type: a name and one line, then the site plays itself.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/cv"><img src=".github/readme/pieces/cv.gif" alt="CV"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/cv"><b>CV</b></a><br><sub>A one-page CV on a desk where every line opens.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/speaker"><img src=".github/readme/pieces/speaker.gif" alt="Speaker"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/speaker"><b>Speaker</b></a><br><sub>Your talk is on: slides, a lower third and a running clock on an event page.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/canvas"><img src=".github/readme/pieces/canvas.gif" alt="Canvas"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/canvas"><b>Canvas</b></a><br><sub>Your whole site is one board.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/changelog"><img src=".github/readme/pieces/changelog.gif" alt="Changelog"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/changelog"><b>Changelog</b></a><br><sub>What you are doing now, then your life as release notes, newest first.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/office-hours"><img src=".github/readme/pieces/office-hours.gif" alt="Office hours"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/office-hours"><b>Office hours</b></a><br><sub>A week of your diary. A visitor picks an offer and a time.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/contact-sheet"><img src=".github/readme/pieces/contact-sheet.gif" alt="Contact sheet"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/contact-sheet"><b>Contact sheet</b></a><br><sub>Your work as a contact sheet on paper.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/scholar"><img src=".github/readme/pieces/scholar.gif" alt="Scholar"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/scholar"><b>Scholar</b></a><br><sub>Your site set as a paper: your name as the title, the abstract is your bio.</sub></td>
<td width="33%"></td>
<td width="33%"></td>
</tr>
</table>

<details>
<summary><b>Also kept</b> · 14 more, from outside the catalogue</summary>

<table>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/murmuration-v1"><img src=".github/readme/pieces/murmuration-v1.gif" alt="murmuration-v1"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/murmuration-v1"><b>murmuration-v1</b></a><br><sub>A dusk sky over a wetland with a few thousand starlings in it.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/hohmann-loader"><img src=".github/readme/pieces/hohmann-loader.gif" alt="hohmann-loader"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/hohmann-loader"><b>hohmann-loader</b></a><br><sub>A page loader drawn as an engraved plate of a Hohmann transfer from Earth to Mars.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/chladni-slider"><img src=".github/readme/pieces/chladni-slider.gif" alt="chladni-slider"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/chladni-slider"><b>chladni-slider</b></a><br><sub>Ernst Chladni's own sand figures, made again as you scroll.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/plums-and-custard"><img src=".github/readme/pieces/plums-and-custard.gif" alt="plums-and-custard"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/plums-and-custard"><b>plums-and-custard</b></a><br><sub>James Sowerby's plate of the "plums and custard" fungus, made in front of you as you scroll.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/temper-run-previous"><img src=".github/readme/pieces/temper-run-previous.gif" alt="temper-run-previous"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/temper-run-previous"><b>temper-run-previous</b></a><br><sub>A progress bar that is a ground steel chisel being tempered.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/autoscroll-drift"><img src=".github/readme/pieces/autoscroll-drift.gif" alt="autoscroll-drift"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/autoscroll-drift"><b>autoscroll-drift</b></a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/denarii"><img src=".github/readme/pieces/denarii.gif" alt="denarii"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/denarii"><b>denarii</b></a><br><sub>A bar chart counted out in Roman silver on a real cloth.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/handscroll"><img src=".github/readme/pieces/handscroll.gif" alt="handscroll"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/handscroll"><b>handscroll</b></a><br><sub>A Chinese handscroll that you read the way one is read: right to left, an arm's length at a time.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/ink"><img src=".github/readme/pieces/ink.gif" alt="ink"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/ink"><b>ink</b></a></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/khipu-button"><img src=".github/readme/pieces/khipu-button.gif" alt="khipu-button"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/khipu-button"><b>khipu-button</b></a><br><sub>A "next option" button for anything that steps through a few alternatives.</sub></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/medallion"><img src=".github/readme/pieces/medallion.gif" alt="medallion"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/medallion"><b>medallion</b></a></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/pyramid-steps"><img src=".github/readme/pieces/pyramid-steps.gif" alt="pyramid-steps"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/pyramid-steps"><b>pyramid-steps</b></a><br><sub>A stepper that lays limestone.</sub></td>
</tr>
<tr>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/stamp"><img src=".github/readme/pieces/stamp.gif" alt="stamp"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/stamp"><b>stamp</b></a></td>
<td width="33%" valign="top"><a href="https://socialacolyte.github.io/stylefeatures/#/volvelle-button"><img src=".github/readme/pieces/volvelle-button.gif" alt="volvelle-button"></a><br><a href="https://socialacolyte.github.io/stylefeatures/#/volvelle-button"><b>volvelle-button</b></a><br><sub>A button with Peter Apian's paper volvelle in it.</sub></td>
<td width="33%"></td>
</tr>
</table>

</details>
<!-- /gallery -->

## Licence

The code is MIT. The paintings, plates and sounds keep their own licences, credited with each
piece in `CREDITS.md`.

Made something with a piece? [Show us](https://github.com/SocialAcolyte/stylefeatures/issues/new?title=Made%20with%20StyleFeatures%3A%20&body=Link%3A%20%0APieces%20used%3A%20%0A).
