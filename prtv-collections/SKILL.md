---
name: prtv-collections
description: Collections («Подборки») in PRTV (prtv.pro) — a menu of several slideshows under one number that the viewer switches between with the TV remote. Collection vs stream vs single slideshow and when to use one (hotel room, home and district TV, kids zone, waiting area), creating and styling (tiles, covers, welcome phrase, colours, background, code, preview /set/<code>), remote navigation (OK, Back, ←→ slides, ↑↓ feeds and playlists), designing section slideshows from the «Измайлово» and «Детская» templates (contents slide with page numbers, "you are here" highlight, remote hints only where they work, feed = posts × time per post, hour-long playlist, live stream as a permanent element, technical slide), traps and a checklist. Use when building or styling a collection, making interactive TV for a guest, child or resident, or choosing between a collection and a stream. Triggers (RU) подборка PRTV, меню на телевизоре, ТВ в номере отеля, детская комната ТВ, навигация пультом.
license: CC-BY-4.0
metadata:
  author: PRTV (prtv.pro)
  product: PRTV digital-signage editor (prtv.pro)
  version: "1.0"
  date: "2026-12-13"
  language: en
  scope: the Collections section UI, collection and template preview, read-only reading of their data; no internal API calls
  related: prtv-tv-player, prtv-integrations, prtv-templates, prtv-template-patterns, prtv-persistent-element, prtv-element-layout, prtv-feed-widget, prtv-video, hotel-digital-signage
---

# Collections in PRTV

A collection is a menu screen: a title, a greeting and tiles, each tile opening its own slideshow. The viewer picks a tile with the remote and presses OK. The slideshows of a collection **do not play one after another on their own** — a person chooses them. This analysis covers the Collections section of prtv.pro, two collections of the «Верста PRTV» account and 25 system templates of the «Подборка. Измайлово» and «Подборка. Детская.» groups (December 2026).

## 1. Collection, stream or single slideshow

| Task | Use | Why |
|---|---|---|
| The viewer holds a remote and needs several sections (hotel guest, child, resident at a home TV, client in a waiting area) | **Collection** | the viewer picks the section |
| Unattended screen, content changes by hour and weekday (breakfast → lunch → evening) | **Stream** — prtv-integrations §7 | day × hour schedule, background slideshow, password, time zone |
| Unattended screen, one scenario | **Single slideshow** | a loop with no menu |

A collection without a remote is useless: the menu stays until someone presses OK. All three have a 7-digit number (e.g. `0013058`).

## 2. What a collection consists of

- **Title** and **welcome phrase** — large text above the tiles.
- **Tiles**: a 16:9 cover, a caption, a link to a slideshow.
- **Styling**: text colour, background colour, active element colour (frame of the selected tile), card background colour, card text colour; background image; "View" — Mosaic or Full screen; background "Scale" from 50% in 10% steps.
- **Code** and the address `prtv.pro/set/<code>`.
- A tile can hold only **a slideshow of your own account**: the tile has a drop-down of your slideshows. Copy a system template to the account first (every "Copy" click makes a new copy; inspect templates in the preview `prtv.pro/templates/preview/<id>?pr=1`).
- The same slideshow can run on its own number and inside a collection.

## 3. Creating and editing

1. Prepare the section slideshows (your own or template copies).
2. Side menu → **«Подборки»** (`prtv.pro/slideshows-sets`) → **«Создать подборку»**. *Not verified* whether the button asks for a name or creates an empty collection at once.
3. Editor `prtv.pro/slideshows-sets/<id>` (page title "Name (#code)", buttons «Назад» and «Предпросмотр»). The canvas in the middle looks like the viewer's screen:
   - «Название подборки» and «Приветственная фраза» are edited right on the canvas;
   - **«Добавить слайдшоу»** adds a tile;
   - clicking a tile opens its panel under the canvas: cover (image upload), **«Заголовок слайдшоу»**, the slideshow drop-down, a red **«Убрать слайдшоу»**.
4. The **«Настройки оформления»** panel — colours, background, view, scale (§2).
5. Check with **«Предпросмотр»** or `prtv.pro/set/<code>?pr=1`.
6. In the collections list each card has: an eye with the code (open), a pencil (edit), duplicate, delete.

**Tile order.** There is no drag and drop. To swap two tiles, change the slideshow, caption and cover inside them rather than removing and re-adding (a new tile goes to the end — *not verified*).

**Covers.** The tile window is 16:9 and the image fills it with cropping. Make covers 16:9 (e.g. 640×360) and keep text away from the edges. Use one kind of caption: either baked into the image with an empty «Заголовок слайдшоу» (as in «Верста», covers 620×380), or a clean cover with the caption under it. Both means the caption twice.

**Languages.** For guests in two languages make two collections with separate codes («Верста» has a Russian one with 8 sections and an English one with 6).

## 4. What the viewer sees

- Screen: title → welcome phrase → **system line «Выберите экран и нажмите "Ок"»** → tiles. Tiles wrap into rows and are centred; 8 fit in a row at 1463 px.
- The system line **cannot be hidden** and its font does not load (known bug, editor registry #1). So do not put instructions in the welcome phrase — use it for a greeting or context. In «Верста» the phrase «Выберите раздел и нажмите ОК» duplicates the system line.
- OK opens the slideshow at the same address `/set/<code>`.
- **Back to the menu**: on the TV — the remote's Back button (from the «Верста» experience, *not verified by me*). In the browser preview Esc and Backspace do not return to the menu — test on a TV.
- Inside a slideshow (official guide «Навигация пультом ДУ»): **← →** — slides; **↑ ↓** — social feed, videos of a YouTube playlist or channel, RSS items. With a channel page link the latest video plays first and "up" shows the previous one.
- The PRTV TV app start screen has three fields: «Подборка», «Слайд-шоу», «Поток». Enter the collection code in «Подборка» (prtv-tv-player).

So there are three levels: **collection (OK) → slideshow (← →) → feed or playlist (↑ ↓)**.

## 5. Designing slideshows for a collection — template techniques

### 5.1. First slide — contents with page numbers
- «Детская»: a 3×3 grid of cards — cover, a round "N стр" badge, caption and video count; top right, a remote icon and «Влево/Вправо — Переключение слайдов». «Синий трактор» has 6 cards plus an analog clock and the title.
- «Измайлово. Отдых»: a list of places with slide numbers («2-3 сл.»).
- The page number tells how many times to press "right". At most 9 items.
- Contents slide lasts 15–45 s: without a remote the show moves on by itself.

### 5.2. Sidebar contents with a "you are here" highlight («Измайлово. Отдых», 31 slides)
Three layers in the player bands (prtv-template-patterns §1):
1. the sidebar background — permanent "Under all";
2. a translucent bar 572×48, opacity 0.7 — **an ordinary element of each slide**, placed at the height of the current item;
3. the list of items — permanent "Over all", on slides 2–31.
Each slide has its own bar, so the highlight "moves" down the list while the list text always stays above it.

### 5.3. Remote hints only where the button works
- «Вверх/Вниз — Переключение новостной ленты в соц.сетях», «— Переключение серий (видео) в плейлисте», «— Промотка сообщений RSS-канала». Remote icon + plate + text.
- Way 1: a permanent element with "On all slides: No" and "Permanent on" — selected slides («Отдых», «Официальные новости»; in «Фиксики» the icon is permanent on slides 2–3).
- Way 2: the hint as an ordinary element on the first slide of the group («Детская» — only on the first playlist slide).

### 5.4. Durations for the remote
- Info card 10–15 s; social feed 60–120 s; a «Детская» playlist **3600 s** (an hour per playlist); live and news 60–120 s.
- **Feed: slide duration = number of posts × time per post.** «Детская»: 5 posts × 24 s = 120 s or 8 × 15 s = 120 s; one post at a time, media on the left. Without a remote the show plays the whole feed and moves on.

### 5.5. "Info + feed" pair per venue («Отдых», «ТЦ»)
Info: name, phone and hours, weather, traffic map with a pin image, photo with a clock → the venue's group feed (one post at a time, 10 posts × 10 s) → the brand's YouTube playlist (↑↓). «ТЦ» uses the `ZOOM` transition between such triples.

### 5.6. Live stream as a permanent element and a technical slide («Москва 24», «Euronews», «NBC News»)
- A YouTube live stream is a permanent "Over all" element on selected slides (left 853×480 or centred); around it feeds, rates, weather, traffic and air quality change.
- The last slide, «Технический слайд», keeps the channel link: live links expire and the new one is taken from there.

### 5.7. A playlist on the whole slide
One full-screen video per slide; a `youtube.com/watch?v=…&list=…` link lets ↑↓ switch videos of the playlist. A single-video link (`youtu.be/…`) has nothing to switch.

### 5.8. One style for the whole collection
All 13 «Детская» templates share one scheme and one font pair (Russo One + Poiret One), one grid and the same hints; «Измайлово» uses a purple sidebar, Comfortaa headings and Roboto text. Moving between sections feels like one product.

## 6. Traps

- The menu system line cannot be hidden (§4) — do not duplicate it.
- Esc/Backspace in the browser do not return to the menu; test Back on a TV.
- No tile drag and drop; a tile holds only your own slideshows.
- Calendars with a hard-coded month (`cur_month 11/2020`, `11/2022`) — Izmailovo «Погода», «Киноафиша», «Автоновости», «Календарь». Check after copying.
- Twitter widgets show old posts; third-party widgets (rp5, a New Year counter from another domain) may not load.
- A YouTube live link expires — keep a technical slide.
- After deleting slides check "Permanent on": «NBC News» still holds the id of a deleted slide.
- One video on two slides («Три кота», slides 9 and 10) — check links when copying.
- A phone table made of 16–31 separate texts («Справочник») is hard to edit; use one text element per column.
- Captions go stale: "2020" on a title slide, «Новые серии 2021 года!», episode counts in brackets (playlists grow). Skip counts or keep them updated. Typos in templates («Ногодние», «Апликации») — fix in the copy.
- Feeds, playlists and groups belong to others and can close or disappear — page through every slide before launch.
- Cartoon characters and covers are third-party trademarks; for a client use the rights holders' official channels and own covers.

## 7. Checklist

1. Does the viewer have a remote? No — a stream or a single slideshow.
2. 4–9 sections, each its own slideshow on the account.
3. In each show: contents on slide 1 with the ← → hint; ↑↓ hints only on feed, playlist and RSS slides; one style.
4. Durations: info 10–15 s, feed = posts × time, playlist up to an hour.
5. 16:9 covers, one kind of caption; contrasting active-element and card colours.
6. Welcome phrase is a greeting, not an instruction.
7. Preview `/set/<code>?pr=1`; on a TV — code in «Подборка», OK, Back.
8. Check live links, calendars, feeds; language versions as separate collections.

## 8. Collection templates in the catalog

The catalog groups are sets of templates for a collection; there is no ready system collection — you build it on your account from copies.

**«Подборка. Измайлово»** — 12 templates «Изм 1. …», a district TV:
| Template | Slides | Inside |
|---|---|---|
| Отдых (Leisure) | 31 | contents, sidebar contents with highlight, info + feed pairs, playlists |
| Москва 24 | 23 | live stream as a permanent element, feeds, rates, air, traffic, technical slide |
| Euronews | 13 | centred live stream, flip clock, RSS, air, weather, Moon, technical slide |
| ТЦ (Malls) | 17 | brands: info → feed → playlist, mall maps, `ZOOM` transition |
| Справочник (Directory) | 7 | district phone numbers, `SLIDE` transition |
| Официальные новости (Official news) | 10 | permanent heading, district and prefecture RSS, OK, Telegram, VK |
| Соцсети (Social) | 10 | district groups + weather, air, traffic, clock |
| NBC News | 6 | live stream on selected slides, CNBC RSS, rates, metals |
| Погода (Weather) | 10 | weather maps, air, third-party widgets, calendar |
| Киноафиша (Cinema) | 13 | online-cinema playlists, film groups |
| Автоновости (Car news) | 14 | full-screen playlists alternating with RSS and groups |
| Календарь (Calendar) | 8 | calendar, holidays in Telegram, greetings |

**«Подборка. Детская.»** — 13 templates «Детское. …» of one scheme: slide 1 — contents (20–45 s), slide 2 — a VK or OK feed (120 s), slides 3–10 — YouTube playlists at 3600 s each. Topics: Три кота, Смешарики, Маша и Медведь, Фиксики, Синий трактор (7 slides), Союзмультфильм, drawing, crafts, games, experiments (no feed), karaoke, cooking together (no feed), lullabies.

## Not verified
- What «Создать подборку» does (a dialog or an empty collection at once); where a new tile goes.
- That the remote's Back returns to the menu on a TV — from the «Верста» experience, not verified by me.
- Whether collections are a paid feature.
- Which template feeds and playlists are alive now.
