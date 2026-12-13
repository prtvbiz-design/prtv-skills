---
name: prtv-template-patterns
description: Designer techniques from the PRTV (prtv.pro) system templates in the Misc («Разное») category — how the player stacks layers (permanent "under all" → slide content → permanent "over all"), the four permanent-element modes and putting one slide's element above a shared frame, a PNG window over live video and widgets, one video through every slide without restarting (Fireplace), transitions with permanent layers and continuity without them (Olympics — repeated plates, a next-slide teaser, a cascade built from durations), a greeting card layer by layer, finance and news screens, a virtual studio, traps found. Use when building a greeting card, a layered holiday or promo screen, a TV channel with sections, a finance or news screen, a screen in an interior, or before copying a system template. Triggers (RU) приёмы шаблонов PRTV, постоянный элемент слои, окно в PNG над видео, открытка слои, финансовый экран, новостной канал, виртуальная студия.
license: CC-BY-4.0
metadata:
  author: PRTV (prtv.pro)
  product: PRTV digital-signage editor (prtv.pro)
  version: "1.0"
  date: "2026-12-13"
  language: en
  scope: editor UI, template preview and read-only reading of template data; no internal API calls
  related: prtv-persistent-element, prtv-element-layout, prtv-slide-settings, prtv-templates, prtv-design-mockups, prtv-widgets, prtv-html-block-animation, prtv-video
---

# Techniques from the PRTV system templates

The Misc («Разное») category of the template catalogue (prtv.pro/templates) holds nine free slideshows that PRTV designers built not as menu boards but as a showcase: greeting cards, an Olympics TV channel, a "fireplace", a virtual studio, finance and news screens. They show how an experienced designer works with layers, permanent elements and transitions. What follows is taken from the templates' own data (December 2026) and checked in the preview player.

| Template | Slides | What to look at |
|---|---|---|
| Олимпийские игры 2024 в Париже (Paris 2024 Olympics) | 41 | a TV channel with a table of contents; continuity with no transitions and no permanent elements (§4.2) |
| Музыка на 8 марта (Music for 8 March) | 4 | greeting card: a video running under a frame, "slide" transitions with permanent layers (§5.1) |
| Камин (Fireplace) | 13 | one fire video through 13 interiors without restarting (§3.2) |
| Студия (Studio) | 6 | virtual TV studio: a shared frame plus a presenter above it on chosen slides (§2) |
| Интерьер. Город (Interior. City) | 4 | live video and traffic "inside the screens" of a room, fade transition (§3) |
| Новости (News) | 26 | two slides per outlet, a permanent live stream in a frame (§6.2) |
| Финансы (Finance) | 7 | quotes plus themed feeds (§6.1) |
| Уютный Новый год (Cosy New Year) | 1 | a live clock on a painted clock face, one garland used twice (§5.2) |
| Новый год 2027 (New Year 2027) | 3 | text and garland animation in HTML blocks over a photo (§5.3) |

## 0. How to inspect a template without copying it

- Template preview: click the picture on the catalogue card; the address is `prtv.pro/templates/preview/<id>?pr=1`. Arrow keys ← → page through the slides; autoplay runs with the real durations.
- On the preview page the template data sits in the client copy and can be read without copying the template to the account:

```js
const L = Meteor.connection._mongo_livedata_collections;
const slides = L['system-slides'].find({}, {sort: {position: 1}}).fetch();
const els = L['system-slide-elements'].find({}).fetch();
// per element: type, zIndex, styles{left,top,width,height,rotateAngle,scale,opacity},
// animation{transitionType,transitionDelay,transitionDuration,transitionCount},
// permanent, permanentPosition (TOP|BOTTOM), permanentAtAll, properties
```

  Read only. In the editor of your own slideshow the same fields live in `slide-elements` (see prtv-editor-overview §4).
- In the player the DOM holds only the current slide plus the permanent elements: `[id^="slide-element-"]`; their `z-index` shows the final layer order.

## 1. How the player stacks layers

An element's «Глубина» (depth) does not act across the whole slideshow but inside one of three bands. The resulting `z-index` in the player (verified in the preview):

| Band | What goes there | z-index in the player |
|---|---|---|
| Bottom | permanent elements with position «Под всеми» (under all, BOTTOM) | depth (1, 2, …) |
| Middle | ordinary elements of the current slide | 400 + depth |
| Top | permanent elements with position «Поверх всех» (over all, TOP, the default) | 9000 + depth |

Consequences:
- A permanent "over all" element with depth 1 is still above any slide element with depth 50. The band decides; depth only sorts inside the band.
- A permanent "under all" video lies below all slide content — it shows only through transparent parts of images and empty areas of the slide.
- The slide background (colour, image) is below every band.

## 2. Four permanent-element modes

In the element panel, "general settings" block: «Постоянный элемент» (permanent, Yes/No), «На всех слайдах» (on all slides, Yes/No; with No a «Постоянный на: Выбрать» list of slides appears), «Позиция» (position: «Поверх всех» over all / «Под всеми» under all). In the data: `permanent`, `permanentAtAll`, `permanentOnSlides`, `permanentPosition`; the owner slide is `slideId`. Switching on, traps and TV load measurements — in the prtv-persistent-element skill.

| Permanent | On all slides | Position | Result | Example |
|---|---|---|---|---|
| No | — | — | an ordinary element of its slide, middle band | almost all content |
| Yes | Yes | over all | on every slide above everything: frame, logo, ticker, clock | Studio: studio PNG, logo, two tickers, the clock on the desk monitor |
| Yes | Yes | «Под всеми» | on every slide below everything: a video or music running through | Fireplace: the fire video; 8 March: a full-screen clip |
| Yes | **No** | «Поверх всех» / «Под всеми» | only on the slides picked in «Постоянный на» (in Studio — only its own), but in the top or bottom band | Studio: the presenter (slides 1 and 6), the "News. Maria Ivanova" lower third, the "Air quality" title — above the shared studio frame |

The last row is the key trick. When a shared PNG frame sits in the top band on every slide, an ordinary slide element ends up **under** it. To put one slide's own element **above** the frame (a presenter in front of the set, a caption over a plate), set «Постоянный элемент: Да», «На всех слайдах: Нет», pick the slide in «Постоянный на», set «Поверх всех» and a depth higher than the frame's. With «Под всеми» the same mode puts that slide's map or video under the shared frame, into its window.

Behaviour on a slide change (verified: same DOM node, the iframe is not recreated):
- a permanent element is not re-rendered — video and widgets do not restart, and its entrance animation plays once, at first display;
- during a "slide" transition only the slide content moves; permanent layers stay put.

Duplicates (a copy of the element on every slide at the same coordinates) behave differently: every time the slide is shown they are created anew — a video starts from the beginning, the entrance animation replays. For a logo nobody notices; for a video or a heavy widget it is a loss.

## 3. A window in a PNG over live content

The most common trick in the category: a full-frame picture with a transparent "hole" lies **above** a live element, so the live part is visible only through the window — a TV on the wall, the firebox of a fireplace, a laptop display, a studio video wall.

### 3.1. A window on one slide

1. The live element (video, traffic, widget) — depth 1–2, slightly larger than the window.
2. The 1920×1080 PNG scene with a transparent window — higher depth (Interior. City: videos 1–2, scene 3).
3. Whatever must sit above the scene (a wall clock, a caption) — higher still.

That is how in "Interior" a clip plays on the wall TV, fire burns in the fireplace, Yandex traffic shows in the laptop of the woman on the sofa, and an analogue clock hangs on the wall. The Olympics template has both variants: a clip on top of a TV picture (slides 7 and 9 — the TV screen is simply covered by the video) and a clip or iframe under a PNG with a window (slide 11; the NBC medal table on slide 4). The medal-table iframe has `scale` 1.52 × 1.77 in its data — the content is stretched, not just the box; probably the «режим масштабирования» (scaling mode) from the context menu, check in the editor.

### 3.2. One video through every slide (Fireplace)

1. The fire video — **permanent, on all slides, «Под всеми»**, 419 × 235 at one spot of the frame.
2. Each of the 13 slides is its own interior: a full-frame PNG where the fireplace opening is transparent **at exactly the same spot**.
3. On some slides a clock, calendar, weather or traffic in a frame sits on top of the interior.

The fire does not restart when the room changes: the viewer sees different living rooms with one live fireplace. Asset requirement: the window in the same coordinates on every PNG; check by overlaying them.

### 3.3. A frame over all, content in the windows (Studio, 8 March)

The shared PNG set is permanent over all; each slide's content (maps, weather, rates, a VK feed) is ordinary elements placed only in the transparent zones of the frame. Anything under an opaque part of the frame is not visible. Your own detail over the frame — with the mode from §2.

## 4. Transitions

### 4.1. Transitions with permanent layers (8 March, Interior, News)

- "Music for 8 March": a "slide" transition (`SLIDE`, `SLIDE_RIGHT` in the data), 60 s per slide. The frame, flowers and clip stay; only the content of the window slides (clock, weather, VK feed, traffic). The effect is "turning pages inside the card".
- "Interior. City": fade (`FADE`), 20 s — the room changes softly.
- "News", a series of three slides with traffic in a frame: map zoom 11 → 13 → 15 (city → district → streets), with a `ZOOM` transition on the first slide.

### 4.2. Continuity without transitions or permanent elements (Olympics)

The Olympics template has no permanent elements at all, and all 41 slides use «Без эффекта» (no transition). The smoothness comes from repetition and element animations:

1. **Sections by sport.** Within a section (sport → schedule → profiles) the background is the same photo of the venue or street, the title plate sits top left at the same coordinates, profiles have the clock top right, and the sport intro slides have the QR plate "Scan the QR code and watch the live broadcast" bottom left. A cut with no effect reads as content changing in place.
2. **A teaser button for the next slide.** At the bottom of almost every slide there is a pill with an arrow: "Tennis players' schedule in Paris →", on the schedule "Cycling →", "Canoe and kayak →". It is an image with a "fade in down" animation, 2–6 s. Viewers know what comes next and do not look away.
3. **A cascade built from durations.** Seven 254 × 528 athlete cards fly in from the right (`fly in right`) with ≈0 delay and durations of 1000, 2000 … 7000 ms: they start together and land one after another. Delay and duration in the editor are in milliseconds; the template's 1–8 ms delays are effectively zero.
4. **Athlete profile:** photo on the left "fade in left" 1.5 s, achievements card "fly in left" 2.5 s, mascot "slide in right" 1 s, all with a 500 ms delay — the elements arrive at different speeds, the largest one last.
5. **Table of contents and the remote.** Slides 1–3 are a menu with slide numbers and the hint "Slides can be switched with the arrows on the TV remote". Durations: 30 s for menus and profiles, 60 s for sections, 180 s for long schedules, 1800 s for full-screen broadcasts. The channel expects the viewer to page through it with the remote.

The price of this approach: plates and clocks are copied onto every slide (their animation replays on each showing, clock widgets reload), and a style change has to be made in dozens of places. If an element really is one for the whole channel, make it permanent.

### 4.3. Names in the data

Slide transitions in the data: `NONE`, `FADE`, `SLIDE`, `SLIDE_RIGHT`, `ZOOM` (in the editor list: «Без эффекта», «Затухание», «Сдвиг …», «Приближение»; check the exact left/right mapping in the panel). Element animations in the data: `fade in up/down/left`, `slide in left/right`, `fly in left/right/up/down`, `scale in`, `zoom in`.

## 5. A greeting card, layer by layer

### 5.1. "Music for 8 March" (bottom up)

| Band | Element | Animation |
|---|---|---|
| bottom | full-screen YouTube clip — permanent, «Под всеми» | — |
| middle | each slide its own: clock plate + analogue clock; semi-transparent (0.7) plate + weather; the same plate **rotated −90°** + VK feed; two traffic maps (zoom 11 and 15) | clock "fly in right" 10 s — drifts in slowly |
| top | pink frame #1 with round windows | "zoom in" 2 s |
| top | frame #2 (second arc) | "zoom in" 4 s — two frames open at different speeds, giving depth |
| top | bouquet in the corner | "zoom in" 0.6 s |
| top | single flowers | "fly in down/up/right" 10 s — slow floating |

Techniques: one plate serves both horizontally (under the weather) and vertically (rotated −90° under the VK feed) — one file, two uses; content is placed only in the transparent zones of the frames; the permanent layers with slow animations play once, and after that the card "lives" thanks to the clip under the frame.

Risk: if the YouTube clip is removed or does not start, the windows go black. Put a fallback image or colour under the video and check the clip before handing over.

### 5.2. "Cosy New Year" (one slide)

- full-frame photo scene — depth 1;
- a full-frame "snow" HTML block;
- **the same garland twice**: at the top shifted −406 px (its lower part shows), at the bottom at 891 px (its upper part shows). Anything beyond the 1920 × 1080 edge is cropped, so pictures can be pushed past the edge;
- **a live clock on a painted clock face:** a transparent analogue-clock widget placed exactly over the clock face of the wreath in the photo;
- weather (compact view, 30 % white background) inside a golden frame picture;
- an HTML "До Нового года" (until New Year) title and a countdown timer;
- the bottom garland is the topmost layer and overlaps the candles and mug in the photo: depth "into the frame".

### 5.3. "New Year 2027"

The greeting is set in an HTML block on a semi-transparent dark backing (`#00000069`) over a photo; above it an HTML garland (CSS animation, block shifted −110 px up) and a glitter layer. On the third slide a video (Kinescope, muted) lies under a full-frame PNG, and a garland slides in from above with "fade in up" 3.1 s, partly beyond the edge. CSS techniques for such blocks — prtv-html-block-animation.

## 6. Information screens

### 6.1. "Finance" — content

| Slide | Content |
|---|---|
| 1 | Central Bank of Russia rates (USD, EUR, AMD, BYN, CNY, GBP, TRY, UZS…) — fortraders widget |
| 2 | dashboard: currency crosses against the rouble (Investing.com), Investing news RSS, technical analysis (forex, commodities, indices, stocks), precious metals at the CBR rate, rouble on the interbank market; 7 s per slide |
| 3 | four quadrants: commodities (Brent, WTI, gas, sugar, coffee, corn, soybeans, cotton), indices (DJI, S&P 500), interbank currency pairs, precious metals |
| 4 | Forbes Russia Telegram + oil price bottom right |
| 5 | "Oil and Capital" VK and RSS + oil price |
| 6 | three oil Telegram channels + oil price |
| 7 | Vedomosti and RBC Telegram, the Telegram logo between the headers |

Structure: quotes first (1–3), then themed feeds: business → oil industry → business press. On slides 4–6 the oil price stays at one spot (duplicates, not a permanent element) — the anchor of the screen. Each column header is a dark-blue semi-transparent bar image, the source name (Jura, 50 px, white) and the network icon (VK, RSS, Telegram); feeds and the widget have 0.8 opacity over a photo of an oil rig; a data-source logo sits over a corner of the widget.

What not to repeat:
- the fortraders quote widgets draw a table of their own size in the top-left corner of a large white box (on slides 1 and 3 most of the box is empty). Fit the box to the table or use a widget that stretches to the block (prtv-widgets, «Курсы валют» in the left panel);
- the forexprostools technical-analysis widgets do not load in the preview (error icon) — check every third-party widget;
- 7 elements on a slide shown for 7 seconds cannot be read; a dense screen needs 20–30 s;
- long Telegram posts in small type are unreadable from 3 m — show headlines on a TV (prtv-informer-rss, prtv-feed-widget);
- the "Finance" catalogue preview (four charts EUR/RUB, USD/RUB, EUR/USD, Brent) does not match the template content.

### 6.2. "News"

- Permanent over all: a YouTube live stream (Euronews) top right and a wooden frame picture around it (frame depth 1, video 3, both permanent). The slide layouts keep that corner free; the exception, a mistake, is slides 6 and 9, where a clock sits in that corner and is covered by the video.
- Each outlet gets two slides in a row: Telegram and VK or Odnoklassniki. The outlet logo is at the same spot on both slides, the background is a themed photo; feeds on a semi-transparent dark backing (`rgba(0,0,0,0.26–0.45)`).
- Between blocks — "air": weather and calendar for 120 s, air quality, clocks and rates for 30 s; at the end the traffic series 11 → 13 → 15 (§4.1).

### 6.3. "Studio"

The TV-studio set is a permanent PNG over all, with windows for the video wall and monitors. The windows show the slides' content: traffic maps, air quality, weather, rates. Permanent over all: logo, bottom plate and two tickers, the clock ("Moscow") on the desk monitor. The presenter and captions use the "permanent, not on all slides" mode (§2). The small monitor under the ceiling is a permanent "under all" video. A template mistake: that clip exists in five copies (two permanent + three ordinary) — five YouTube players for one tiny screen.

## 7. Traps found in the category

- **A calendar with a hard-coded month.** In "Fireplace" the calendar widget URL has `cur_month=11/2022` — it shows December 2022. Rebuild the widget code without a fixed month.
- **Third-party widgets die** (Investing technical analysis in "Finance"); third-party widgets do not stretch to the box (fortraders; the traffic map in the frame on slide 3 of "Fireplace" fills only part of the frame, the rest is grey).
- **YouTube shows its own buttons and title** for the first seconds (visible in the fireplace and in the "Interior" TV). For a window in a set use a clip without player chrome (prtv-video).
- **YouTube live streams and clips disappear** — a 2024 template with broadcast links may show placeholders a year later.
- **Duplicates instead of a permanent element** — video and widgets restart on every slide, extra load on the TV.
- **Text fonts not in the slideshow's font list.** In the Olympics template texts are set in Gilroy and Montserrat while the slideshow's additional fonts are Roboto, Open Sans, Play. After copying, check that the font really shows on the TV.

## 8. Build checklist for these techniques

- [ ] Decided which elements are shared by the whole slideshow: they are permanent, not copies.
- [ ] Each permanent element has its band: over all (frame, logo, ticker) or «Под всеми» (a video or music running through).
- [ ] Elements that must sit above the shared frame on one slide only are "permanent, not on all slides", with depth above the frame.
- [ ] PNG windows: the transparent zone at the same coordinates in every scene, the live element slightly larger than the window.
- [ ] The transition chosen with the permanent layers in mind: "slide" to change content inside a still frame, fade to change the scene, none when repeated plates carry the continuity.
- [ ] The next slide is announced (teaser button) if the channel is long.
- [ ] Entrance animations fit within the slide duration; milliseconds, not seconds.
- [ ] Every widget and clip checked in the preview: loads, fills its box, no stale dates.

## Related skills

prtv-persistent-element · prtv-element-layout · prtv-slide-settings · prtv-templates · prtv-design-mockups · prtv-widgets · prtv-video · prtv-html-block-animation · prtv-editor-overview
