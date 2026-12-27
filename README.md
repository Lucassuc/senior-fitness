# 健運動 · 活力長青 — 網站

Static site. No build step, no dependencies, no framework. Open `index.html` and it works.

```
website/
  index.html              ← all markup and copy
  assets/css/site.css     ← design tokens + every style
  assets/js/site.js       ← nav, reveals, lightbox, form (vanilla, ~13 KB)
  assets/fonts/           ← PP Neue Montreal Text 400/500 (self-hosted)
  assets/img/             ← hero, logos, 14 timeline photos, 3 navy textures
  assets/video/           ← the two short clips + poster frames
```

## Run it locally

```bash
python3 serve.py
```

Then open <http://localhost:4173>. **Use this, not `python3 -m http.server`** —
`serve.py` sends `no-store`, so what you see is always what is on disk. Plain
http.server lets the browser cache `index.html`, which repeatedly made finished
edits look like they had never happened. (A server is required either way:
`file://` breaks the Tableau embed and the form.)

## Deploy

Upload the contents of `website/` to any static host — Netlify, Vercel,
Cloudflare Pages, GitHub Pages. Drag-and-drop the folder onto Netlify Drop and
it is live; there is nothing to configure.

---


## Cache-busting — read this before you edit anything

Every local asset URL carries `?v=N`. **Bump it whenever you change that file**,
or browsers will keep serving the old copy and your change will look like it
never happened. This bit us repeatedly: the icon was corrected on disk three
times while the browser kept showing the cached original.

- CSS / JS → bump `?v=` in the two `<link>`/`<script>` tags near the top and bottom.
- A replaced photo → bump `?v=` on that one `<img src>`.
- The favicon set → browsers often ignore query strings on favicons, so those
  files are **renamed** instead (`icon-512/192/180/64.png`). Rename again if you
  ever swap the mark.
- `index.html` itself can't be versioned — that is why `serve.py` sends
  `no-store` locally, and why `website/_headers` tells Netlify/Cloudflare to
  revalidate HTML on every request while caching `/assets/*` hard. Without that
  file, returning visitors keep the old page after a deploy.

## Design system

Built on the neuemontreal reference, applied to your navy + white + photography brief.

**Light and dark alternate**, and every dark section wears the same treatment
as the 合作 screen — that combination is the look Lucas picked. Components read
mode tokens (`--ink`, `--ink-soft`, `--ink-faint`, `--rule`, `--fill`,
`--btn-bg`) which each section re-declares, so **nothing hardcodes a mode**; add
`.sec--navy` to a section and everything inside adapts.

| | |
|---|---|
| `--navy` | `#0d1a50` — dark sections |
| `--navy-900` | `#060b24` — footer |
| `--paper` / `--tint` | `#ffffff` / `#f4f5f8` — light sections |
| Soft blue-grey | `#9099c3` — labels and small accents only |
| Warmth | comes entirely from the photographs |

The hero, the marquee and `#video` run together as one continuous dark stretch,
so the hero takes the **identical** texture + light recipe as `#video`, and the
marquee is set to `#0b1235` — the composited value those two land on once their
texture layer is applied. Raw `--navy` looks conspicuously lighter between them.

Each dark section carries a very dark navy photograph (`.sec__bg[data-bg]`) at
62% plus its own off-axis radial light and the shared film grain. That is what
gives them the depth of the 合作 screen. `site.js` probes each file first, so a
missing image just leaves that section plain navy.

**Those sections must clip.** The layer's `drift` animation scales it to 1.13,
which pushes it outside its own section — unclipped it washed dark blue over the
light sections above and below, and because it animates, by a different amount
each frame. `#collab` and `.foot` use `overflow: hidden`; `#video` uses
`overflow: clip`, which clips without turning the section into a scroll
container. **Any new section with a `.sec__bg` needs one of these.**

**Type pairing.** PP Neue Montreal Text carries the Latin (dates, `01`–`04`,
labels, `LINE`/`Make`/`Notion`); Noto Serif TC carries Chinese display type;
Noto Sans TC carries Chinese body. That split is why the numerals look
different from the headlines — it is deliberate.

**Three rules the whole page obeys**

1. *One idea per section.* Each scroll stop makes a single point. The data
   finding gets a screen of its own; the dashboard is a separate beat; the four
   themes are one 2×2 block rather than four stops.
2. *Restrained palette.* Navy, white, off-white. Nothing else is coloured.
3. *Generous scale and space.* Display type up to `27vw`, 96px section padding
   on phones and 150px on desktop.

**One exception to "generous", and it is deliberate: the hero wordmark on
desktop.** On a phone 健運動 rises out of the bottom edge of the photo and covers
nobody. On desktop the photo is full-bleed behind it, and at the shared `15rem`
cap the wordmark reached up across the group's faces — which are the entire
argument this page makes. `--t-hero` is therefore re-declared inside the 810px
query as `clamp(4.5rem, min(27vw, 15.5svh), 13rem)`: bounded by viewport *height*
as well as width, so it stays in the band below the yellow railing on short
laptop windows too. `.hero__body` and `.hero__by` also give up some bottom
padding there for the same reason. Verified clear of the faces at 1440×760,
1440×900 and 1920×1200. If you enlarge it again, check those three.

Display headlines are split into explicit `<span class="mask">` lines so they
rise line-by-line and never break mid-phrase. **If you edit headline copy, keep
each line under ~10 Chinese characters** or it will wrap and lose the effect.

**The hero is art-directed per breakpoint.** `hero.jpeg` is 3:2 and the four
people span nearly its full width, so cropping it into a phone viewport always
lost two of them. On phones the photo therefore keeps its own aspect as a plate
below the bar; its lower edge dissolves into the navy and `健運動` is pulled up
80px so the wordmark rises out of the photograph — photo and type are one
composition, not two stacked blocks. From 810px up it returns to the full-bleed
overlay, where the wide crop already shows everyone. Two files:
`hero-mobile-1200.jpg` (centred 3:2 crop) and `hero-2000.jpg`.

The hero also carries the 支持單位 line, because that is the first thing a
prospective partner looks for and the footer is a long way down.

**The photo grid never crops.** These are group photos, and a uniform 4:5 cell
was slicing people off the edges, so every frame keeps its own aspect ratio
(intrinsic `width`/`height` on each `<img>`). One column on a phone — faces need
to be big enough to read, and that matters more than a tidy grid. From 810px up
`site.js` computes `grid-row-end` spans for a masonry layout; below that it does
nothing. **Don't reintroduce a fixed `aspect-ratio` on `.shot__img`.**

**The navy is not flat.** Grain plus a per-section light is what stops it
feeling 單調. This is the one place the build departs from the reference
system's "no gradients" rule.

**The on-page mark is `mark-320.png`, a transparent navy disc.** `logo_favicon.png`
is that disc surrounded by *opaque* white. A flood fill from the image border
strips the white page around it without touching the white figure inside, because
the figure is fully enclosed by navy — the fill can never reach it. A 0.6px blur
on the alpha keeps the disc edge smooth. See the LINE/logos note near the end of
this file for why the association logo is handled the opposite way.

The **favicons** (`icon-512/192/180/64.png`) stay filled navy squares and are
generated separately by `build-assets.sh`. Don't make those transparent: a
transparent favicon disappears against a dark browser tab, and favicons ignore
`?v=` query strings so they have to be renamed to update anyway.

## Motion

Everything is CSS transitions driven by `IntersectionObserver` — no animation
library. Reveal is `opacity + translateY(24px)` at `0.55s`, staggered via a
`--d` custom property. All of it collapses under `prefers-reduced-motion`.

The four pieces borrowed from the reference site:

- **Turning mark.** SVG `textPath` on a circle, rotating on a linear loop. It
  opens the page as the loading curtain (`.curtain .ring`, 18s) and closes it as
  a footer seal (`.seal`, 26s) — same mark, bookending the scroll.
- **Loading curtain.** Navy, the turning mark centred, lifts by `clip-path`
  after 1.15s. Shown once per session (`sessionStorage`), skipped entirely under
  reduced motion, and self-completing in CSS so a JS failure can't trap anyone
  behind it.
- **Pinned hero.** `.hero` is `position: sticky; top: 0` and everything after it
  is opaque with a higher stacking order, so the page slides up over a hero that
  stays put. `site.js` fades and eases the hero content back as it gets covered —
  without that the wordmark just looks guillotined.
- **Clip playback.** The two shorts autoplay muted when 25% in view and pause
  when they leave. Only Save-Data suppresses this — `prefers-reduced-motion`
  deliberately does not, because these are small muted *content* clips the
  reader scrolled to, not decorative UI motion, and the section exists to show
  people moving. If a browser refuses autoplay before any gesture, the clip is
  queued and started on the first tap/click/keypress anywhere on the page.
- **The film can always be stopped.** YouTube's own controls live inside the
  iframe and are easy to miss on a phone, so the embed carries its own × button
  (and Esc). Closing removes the iframe outright, which stops playback and
  restores the poster; it can be reopened.
- **The clips pin, side by side from 700px up, one runway each.** They originally
  shared a single sticky `.shorts-pin` that held them high with a hole underneath,
  and side by side at 375px left each frame 162px wide — short-2 is a three-panel
  montage, so at that size there was nothing to see. Now each clip is its own
  `.clip` runway. Below 700px they stack, one large frame per runway; from 700px
  up `.clips` becomes a two-column `auto` grid with `justify-content: center`, so
  the pair sits shoulder to shoulder in the middle rather than marooned at
  opposite edges of a wide screen. Both runways are the same height, so the pair
  pins and releases together.

  **No captions, deliberately.** They went through a heading-plus-paragraph, then
  a one-line label, then nothing. Both clips are from the same session and each
  carries its own burnt-in title (`拉伸十分鐘`, `運動十分鐘`, `運動後回報就有機會抽大獎哦！`),
  so any label under the frame restated text already visible inside it — and
  naming them separately split one session into two topics it doesn't have. The
  eyebrow, headline and `跟著一起動 —— 走到哪，動到哪。` directly above are the
  framing. If a caption is ever added it must go *inside* `<figure class="short">`;
  anything outside the pinned element scrolls up underneath the held frame.

  Sizing derives from **`--clip-w`**. `--clip-top` computes from the frame's real
  height, `var(--clip-w) * 16 / 9` — never from an intended height: the width caps
  (the grid column on tablet, `68svh × 9/16` on desktop) make the real height
  smaller than the svh figure suggests, and computing off the intention is what
  left the clip sitting high on an iPad. `min-height` is the length of the hold,
  not padding — the pair holds still for roughly `min-height` minus the frame's
  height.

  Measured: phone 375×812 → 320×568, pins at 146px for ~375px of scroll; tablet
  768×1024 → two 352×626 side by side, pins at 215px for ~375px; desktop 1280×800
  → two 306×544 centred with a 24px gap, pins at 138px for ~275px. The dashboard
  still does *not* pin — pinning it used to trap sideways swipes.
- **Chapter marker** (`.chapter`). A fixed pill, bottom-left, naming the section
  you are in — taken from the deso reference, which uses the same device on a
  102,000px page. It reuses the 01–04 numbering the sections already carry,
  fades in past the hero and out at the footer.
- **Photo drift.** Timeline frames translate ±14px against the scroll. Applied
  to `.shot__img`, not `.shot` (whose `data-reveal` transform transition would
  smear it) and not the `<img>` (which would need a scale to hide the edges —
  i.e. cropping, which this grid exists to avoid).
- **Marquee band** and the line-mask headline reveals, as before.

**Both clips fade to black before they end** — short-1 is dark for its last
seven seconds of twenty, which left the tile black for a third of every loop.
`data-end` on each `<video>` loops the live part only. Re-cut the clips and
those numbers can go.

`.hero` must stay `position: sticky` — an earlier `position: relative` rule for
the grain overlay silently killed the pin once already.

## Accessibility

Single `<h1>`, ordered headings, labelled inputs, `role="alert"` errors, focus
trap and `Esc` on the menu and lightbox, visible focus rings, every tap target
≥44px, alt text on every image.

---

## Two different audiences, two different actions

The 合作 section is for organisations that have **not** worked with you yet — its
only call to action is email.

**Every email link opens Gmail's web compose, not `mailto:`.** `mailto:` does
nothing at all — silently, with no error — on a machine with no default mail
client, which is common in Chrome on desktop. That was quietly dead-ending the
contact route. All three entry points (the 合作 button, the footer address, the
menu address) now use the same Gmail compose URL, pre-filled with subject
`健運動 · 合作洽詢` and a short template for unit, location, phone and headcount.
The address beside the button is a copy button, which covers anyone who uses
something other than Gmail.

## The reservation form

Posts to the Make webhook in `assets/js/site.js` (`HOOK`, near the bottom).

It sends **form-encoded** fields — `inviter`, `date`, `time`, `place`, `note`,
`summary`, `submitted_at`, `source`. Map those to your Notion database and your
email notification. `summary` is a single pre-formatted line
(`邀請人：… ／日期：… ／時間：…`) if you would rather drop one value into the
email body.

The course form additionally sends `parent_join` (家長全程陪同人數, 0–2). It is
mapped in the Make scenario's 青年 branch to the Notion number property
家長全程陪同人數 as `{{parseNumber(ifempty(2.parent_join; "0"))}}`, and it is in
the notification email. Verified end to end on 2026-11-01 with a real POST.

`inviter` is free text, not a fixed list, so it covers any kind of partner rather
than only 督導. Five fields total, four of them required — the form is short
enough to finish on a phone in under a minute, which matters more here than
capturing every detail up front. Anything else goes in 備註.

It tries a normal CORS request first so genuine failures surface, then retries
opaquely (`mode: 'no-cors'`) because Make's webhooks do not always send CORS
headers. Either way the POST lands. **The Make scenario ends with a Webhook
response module sending `Access-Control-Allow-Origin: *`** — without that header
the first request fails at the CORS layer *after* Make has already processed it,
the retry fires, and every booking lands twice: two Notion rows, two emails.

**日期 and 時間 took three attempts. Don't undo the third one.**

`appearance: none` on `.field input` is what makes every field match, but it also
strips the browser's own date/time picker button, leaving a box that looks
type-only and does nothing when clicked. Attempt two drew an SVG calendar/clock
and called `showPicker()` on click — which fails on **macOS Safari**, where
`showPicker()` opens nothing for these types and a time input has no popup picker
at all, only a segmented spinner you have to type into. So there was still
nothing to click.

Four approaches were tried and each failed on macOS Safari, which is the browser
this gets tested in:

1. `appearance: none` alone — strips the native control. A bare box, nothing to
   click.
2. A drawn SVG icon plus `showPicker()` on click — `showPicker()` opens nothing
   for a **time** input on macOS Safari, so the icon was decorative.
3. A `<select>` of time slots — capped the range at 19:00 and put a dropdown
   chevron on one field but not the other.
4. `appearance: auto` — Chromium draws its own picker button, **macOS Safari
   draws nothing at all**. Confirmed in Safari: no calendar, no clock, no
   control on either field.

**So the site now builds its own panels** (section 10b in `site.js`), opened by a
real `<button>` inside each field. Identical in every browser and on every
device, because nothing about it is native.

- **日期** — a month calendar with `‹ ›` navigation; days before `min` are
  disabled. Picking a day closes the panel.
- **時間** — two columns, 時 `00`–`23` and 分 `00`–`59`, so all 1440 minutes of
  the day are two taps away. It closes only once the reader has picked from
  *both* columns, never on the implied `00`, and clicking a column moves the
  highlight without re-rendering so the other column keeps its scroll position.

The inputs stay `type="date"` / `type="time"` underneath, so typing still works,
and the submitted values are unchanged: `YYYY-MM-DD` and `HH:MM`. **The Make
scenario and the Notion mapping need no changes.**

Rules if you touch this: keep `appearance: none` on both (`auto` makes Chromium
double-draw its indicator next to ours), keep `::-webkit-calendar-picker-indicator`
hidden, and keep the `.ctl` wrapper — the panel anchors to it, not to `.field`,
which also holds the label, hint and error line.

Client-side: required-field checks on blur and submit, no dates in the past,
`長輩姓名` appears and becomes required only when 邀請人 is `代長輩詢問`, plus a
hidden honeypot (`_gotcha`) that silently drops bots.

**Send one real test booking yourself** and confirm the Notion row and the email
both arrive — that end of the pipe was never fired during the build.

## The Tableau dashboard

Your dashboard is authored on a fixed **1654 × 1169** canvas, so it can never
reflow to a phone. The page renders it at native size and scales it with a CSS
transform instead: on screens ≥810px it scales to fit exactly; on phones it
stays at 62% (readable) inside a horizontally pannable frame. Vertical swipes
still scroll the page. The iframe only loads when you scroll near it.

If you ever republish the dashboard at a different size, update `CANVAS` in
`site.js` and `--dw` / `--dh` in `site.css`.

It is also the only English content on a Chinese site. Translating the titles and
field labels in Tableau is the real fix. Until then the Chinese findings above
the frame carry the meaning, so a Chinese-only reader gets the whole argument
without reading the dashboard at all — it functions as the evidence rather than
the explanation.

The findings block runs in three steps and the order is the point: the numbers
(`.finding__lead`), then the insight they support (`.finding__turn`), then what
changed in the programme because of it (`.pullout`). It is also the one place
where numbers appear on the site outside the dashboard.

**It sits before the dashboard deliberately, not after.** The reader is
Chinese-speaking and the workbook is English, so text-first turns the dashboard
into recognisable evidence instead of a wall to get past. It also matches the
argument the section is making — claim, then proof — rather than asking the
reader to interpret raw charts on their own. And on a phone the dashboard is a
tall interactive block; anything placed after it loses most of its readers.

## Rebuilding the images

Source photos live in the parent folder. `../build-assets.sh` regenerates
everything in `assets/` (resize, compress, video posters). Uses only macOS
built-ins (`sips`, `qlmanage`) — no ImageMagick or ffmpeg needed.

Note: `association_logo.jpg` is CMYK, which browsers render unreliably. The
script converts it to sRGB PNG. Keep that conversion if you swap the file.

## The atmosphere behind 合作

`assets/img/collab-bg.jpg` — night foliage in deep navy, generated with Flux.2
Klein 9B on Comfy Cloud. The palm fronds deliberately echo the ones in the hero
photograph. 80 KB. It fades in at 62% over the navy with a 52-second drift, and
`site.js` probes the file before touching the DOM, so deleting it simply returns
the section to plain navy.

To swap it, keep to this spec:

| | |
|---|---|
| Size | ~1536 × 1024, JPEG, under ~200 KB |
| Brightness | **Must already be dark.** The one hard requirement |
| Colour | Deep navy/blue only — nothing that fights `#0d1a50` |
| Subject | Abstract or textural, no focal point, quiet in the left third where the type sits |

The brightness rule is real: the layer uses plain opacity, so a bright image
reads as a photograph behind the type rather than atmosphere. (`mix-blend-mode:
soft-light` would make it tolerant of any brightness, but it forces a stacking
context that broke compositing here — so the constraint lives in the asset.)

Prompt used, if you want variations:

> Dense tropical foliage photographed at night in deep navy blue moonlight, soft
> atmospheric haze drifting between the leaves, very dark and low contrast, no
> subject and no focal point, shadows falling to near-black in the left third,
> fine natural film grain, monochromatic midnight blue, cinematic and quiet,
> wide establishing shot

## Adding a cohort

Three places carry a cohort, and all three are lists rather than prose about
one of them, because there will keep being more. When 12/19 has run:

1. **`#syllabus`** — the open cohort's timetable is the `<ol class="syllabus">`
   under `.eyebrow--batch`. Replace it with the next cohort's, and move 12/19
   down into `<ul class="pastlist">` as one more `<li>` (newest first): a label
   and the subjects, one line.
2. **`#result`** — copy `<article class="run">`, give it its own film and five
   photographs, and put it **above** the existing one. `.run + .run` draws the
   rule between them; nothing in the CSS counts cohorts.
3. **`#facts`** — 梯次時間, 總時數 and 費用 each name both cohorts explicitly.

Nothing in the copy says "the first cohort" or "this has run once" — the
headings are 歷梯紀錄 and 辦過的，都在這裡，which stay true at any number.

## 歷梯紀錄（course.html `#result`）

**The film is portrait.** `-Ob2MOWIhyo` was shot on a phone at 9:16, so
`.film--tall` overrides the 16:9 box `.film` uses on index.html. Given a 16:9
box it would sit pillarboxed between two black bars. It shares its row with the
one portrait photograph (`長輩體驗`) and the section's own copy, so a tall video
does not leave a column of white beside it. The poster is the centre 9:16 crop
of YouTube's own `maxresdefault.jpg` — the full thumbnail is that frame padded
into 16:9 with blurred side bars, which is not what you want on the page.

**The mosaic started as 21st's `olewandowski1/gallery-4`** and then lost both
of that pattern's defining moves, for reasons worth keeping:

- *Greyscale-until-hover is gone.* This design system's one source of warmth is
  the photographs — see the palette table above — and greyscaling them removed
  exactly that, leaving a wall of grey teenagers that read as an archive rather
  than as somewhere to sign up. Colour at rest, a slow 1.04 push-in on hover.
- *The 2 × 2 lead cell is gone.* In a 4 × 2 grid that cell is square, and the
  group photograph is 3:2 — it took a third off each end, which on the one
  frame whose entire point is that everyone is in it is the worst possible
  crop. The mosaic is now two rows: `.mosaic__lead` holds the two frames that
  carry the feeling at half width each, `.mosaic__rest` the four context tiles
  across. **Every cell is 3:2, which is these photographs' own ratio, so
  nothing is cropped at all.** Give any photo you add a 3:2 crop first.

The top row is the celebration at the end of 課程三 and then the group
photograph. That order is deliberate: the high-five is the only frame in the
set that answers *will this be fun*, and the certificates read as the payoff
after it. The four tiles below cover 課程一 and 課程二, wide shot and speaker
each.

Captions sit on a navy gradient scrim inside each frame rather than under it.
The four context tiles are ~274px wide, so a sentence there wraps to two lines
and covers half the photograph: those show the short `em` label only, and the
`b` sentence stays in the DOM because the lightbox reads it from there.

**`.shot` carries `grid-row-end:span var(--span,40)` from the 首頁 masonry and
that selector is not scoped to `#grid`.** Any new grid of `.shot`s must reset
`grid-row-end:auto`, or every tile claims 40 rows and the explicit rows collapse
to 0px. This cost an hour; both `.mosaic .shot` and `.run__tall .shot` do it.

The five photographs reuse `.shot` markup so **the existing lightbox picks them
up with no new JS** — it binds to `.shot button`, reads `em`/`b` out of
`.shot__meta`, and swaps `-md.jpg` for `-lg.jpg`. That is why `#lb` had to be
copied into course.html, and why the captions are visually hidden rather than
deleted: the lightbox reads them from the DOM.

## Known trade-offs

- **The two clips total ~8.6 MB.** They load only when you scroll near them,
  pause off-screen, and fall back to tap-to-play on slow or metered
  connections. Re-exporting them at a lower bitrate is the single biggest
  remaining performance win.
- **The dashboard is English-only and its red palette** sits outside the
  navy/white system. Both live in your Tableau workbook, not the site.
- The 60-second intro plays from YouTube (`youtube-nocookie`) rather than the
  local 126 MB `intro_video.mp4`, which is far too heavy to serve.

## LINE, logos and copy length

**The LINE link must be `https://line.me/R/ti/p/@217xlrbb`.** `lin.ee/OziFILE`
was tried and is wrong: on desktop it opens a "scan this QR code" page, which is
useless to someone already sitting at a computer. The `line://ti/p/@217xlrbb`
scheme is also wrong for a web page — it does nothing in a browser without the
LINE app installed. The `line.me/R/...` form is the same destination in a shape
that works everywhere: it deep-links into the app on a phone and opens a real
page on a laptop. It appears three times: the 怎麼運作 button, the phone menu and
the footer.

**Two logos, two different treatments, both deliberate.**

- `mark-320.png` (健運動) is *去背* — the white page background is flood-filled
  away so the navy badge sits on transparency. Used in the nav, the opening
  curtain and the footer seal. The favicons keep a solid background on purpose;
  a transparent favicon vanishes in a dark browser tab.
- `association-logo.png` (中華長照協會) is **not** 去背, and must not be. Their
  mark is a red heart with dark-grey type — on the navy footer it would be
  unreadable, and recolouring a partner's official logo is not ours to do. What
  was actually wrong was the *baked-in* white margin inside the PNG doubling up
  with `.foot__logo`'s padding, so the card looked ragged. The file is now
  trimmed to its ink, and `.foot__logo` supplies even padding on a white card.
  **Don't "fix" this by making it transparent.**

**Keep the copy short.** An earlier pass answered "explain more" with long
paragraphs and a reader pushed back — they do not want that level of detail
standing between them and the page. The 怎麼運作 intro is one line, each flow step
is a fragment, each form hint is a short phrase, and the findings lead-in is one
sentence. If you add copy here, cut something else.

---

## v2 layout (2026-11-13) — read this before touching either page

The director asked for a registration-first course page (busy parents, film and
報名 on screen one) and Lucas asked for 首頁 to match it. Both pages now share
one chrome, and the split between files is deliberate:

| File | Loaded by | Holds |
|---|---|---|
| `assets/css/v2.css` | both pages | bar, page switch (`.seg`), gold action (`.vbtn`), first screen (`.vhero`, `.quick`), jump row, dock, footer (`.vfoot`) |
| `assets/css/course2.css` | `course.html` only | everything else on the course page — it does **not** load `site.css` |
| `assets/css/home2.css` | `index.html` only, after `site.css` and `v2.css` | re-points `site.css` tokens at the course page's scale; adds no components |
| `assets/js/v2.js` | both pages, after `site.js` | dock, film dialog, photo viewer, the home grid's 看全部 |

- **`v2.css` class names must stay unique to it.** `site.css` owns `.nav`,
  `.hero`, `.btn`, `.foot`; reusing one of those in `v2.css` breaks 首頁.
- **`site.js` still runs on both pages** for the EN toggle and both forms. It is
  null-guarded throughout, which is why the old nav, menu, curtain and marquee
  could be removed from the markup without touching it.
- **Gold is the one accent and it means "the action"**: 報名 on the course page,
  合作洽詢 on 首頁. Do not use it for anything else.
- **The first screen is sized to keep the button visible** at 375×667 and
  1280×620. If you add a line to `.vhero__text`, re-check both.
- **Course prices** are the director's 2026-11-13 list (早鳥 3,900 → 11/30; from 12/1 renamed 預購價 3,900, no end date yet,
  原價 4,500, 舊生 3,300, 兩人同行各減 300, 家長 300, 獎助 2 位半價). They
  appear in four places: the hero `.quick`, `#prices`, the FAQ and the dock.
- **The form gained two optional fields**, `plan` and `buddy`, posted to Make
  under those names and repeated inside `summary`. The Make scenario does not
  map them yet; until it does they are readable in `summary`.
- **Cohort 1 photographs** (`assets/img/c1/`) are the director's selection and
  captions, verbatim. Her #17 (這個笑容，就是答案) is still missing.
- 首頁's photo grid shows six frames until 看全部 is pressed; all 20 remain in
  the page and in the viewer.
- **首頁 section order (2026-11-13, second pass):** 問題 → 合作內容 → 怎麼運作 →
  成效 → 影片 → 活動 → 關於 → 合作洽詢. A 承辦人 asks "what do I get" before
  "how does it work". The bar links, the phone jump row and `CHAPTERS` in
  `site.js` must stay in this same order.
- **The one-minute film stays in the 影片 section**, capped at 720px — it was
  considered for the first screen and left out: a first screen has about three
  seconds, and a still photograph plus three facts reads faster than a film
  nobody has pressed yet.
- **Below 900px the first-screen picture is sized from the screen's height**
  (`25svh`), not from its own width, and a phone held sideways gets the
  side-by-side layout. Checked with the button on screen at 320×500, 375×550,
  540×660, 768×1024, 844×390, 1024×600, 1280×620 and 1920×1000.
- **Cohort 1's 跳起來 frame was replaced** by the 長輩體驗 frame (water bottles
  strapped on): the jump was part of the ageing experience, not 動作訓練, and
  its caption misdescribed it. `09-jump-*.jpg` is still in `assets/img/c1/`.
- **2026-11-16 · director's second pass, plus a whole-page word cut.** Course
  page only. 獎助 is now **清寒獎助**; you apply by choosing it in the form
  and explaining why under 為什麼想參加. 家長陪同 is capped at **2** because
  the room is small. 你會得到 has three items: 長輩體驗裝 was cohort 1
  content and is not in cohort 2. A two-level **pathway** sits under it
  (`#path`: 學員 → 助教 after three certificates, courses free from then on).
  There is deliberately no 講師 level until one has an entry rule. The syllabus
  heading is now cohort 2's 頂尖運動員的自我養成. 永恩小作所 is back as the
  fourth placement site. The director's placement Google Form was linked from
  the 8-hour row and the FAQ (look-only) until 2026-11-25, when every link
  to it was removed while she edits it; re-link only on Lucas's word. Choosing 清寒獎助 reveals a required reason box,
  posted as `aid_reason` and repeated in `summary`. **Make does not map
  `aid_reason` yet.**

- **2026-11-25 · 青年樂齡 rename, 實習 and 師資.** The course is now
  **青年樂齡運動教練培訓** on both pages (EN: Youth Senior Fitness Coach); the
  8 hours are **青年樂齡運動教練實習** and earn the **實習證明** (still stated as
  issued by the 協會 — confirm with the director). `#intern` writes out the
  director's 實習課程表 (image kept at `assets/img/internship-schedule.webp`,
  linked, not shown: unreadable on a phone). It replaces the old "帶 10 分鐘
  再陪伴、煮飯、烏克麗麗" description. Her 「升學加分」 is deliberately not on
  the page. `#team` lists 宋國峰, 廖貫廷 and 丁中怡 as text — no photos yet.
  Play buttons on every video poster now appear only on hover/focus; a small
  ▶ by the caption marks the video at rest and on phones.
- **2026-11-25 · 4＋8.** Lucas: the course is 4 小時學科 ＋ 8 小時實習 (4 場 × 2 小時), not 半天. Every place that said 半天/a morning, or just 學科課程, now says 4 小時; the 時數 fact adds 共 12 小時.
- **2026-12-26 · first real internship photo.** `#gain` on the course page now opens with one full-width photograph from the 2026-12-19 session (`DSC07744`, in `../8hr elders training photo/`). Exported by hand, not by `build-assets.sh`: gamma 0.84 to lift the exposure, then two crops in `assets/img/intern/` — `class-1219-wide-*` (16:9 from x66 y142, 1520×855, used from 900px up) and `class-1219-phone-*` (4:3 from x122 y0, 1432×1074). The wide file stops at 1520px because the source crop is that size. `.gain` is three columns on desktop so the row under the photo has no empty cell. The four 示意 photos in `#internShow` are unchanged and still labelled as such.
- **2026-12-27 · the English header fits on phones.** The gold button ran off the right edge in English (4px on the course page and 19px on the home page at 375px wide). `v2.css` now drops the Chinese letter-spacing from the header in English, tightens its padding below 430px, and hides the "Daily Ten" name until 540px. Below 375px both languages get slightly tighter gaps. When a header label changes, check 320, 360, 375, 480 and 1080px in both languages.
