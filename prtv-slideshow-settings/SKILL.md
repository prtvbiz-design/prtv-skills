---
name: prtv-slideshow-settings
description: Slideshow-level controls in the PRTV (prtv.pro) digital-signage editor — the eight header icons, the Slideshow settings panel (name, cover, group, orientation, venue type, slide previews, password, interaction before start, radio, address, fonts, screen burn-in protection, offline image, slide size), Defaults with Apply to all, Canvas settings, preview window and offline package export. Use when configuring a whole slideshow for a TV, sign or menu board — burn-in protection ("rainbow"), autostart without a remote, default address for clocks and weather, canvas size, common durations and transitions. Triggers (RU) настройки слайд-шоу PRTV, профилактика матрицы, радуга, выгорание экрана, применить для всех.
license: CC-BY-4.0
metadata:
  author: PRTV (prtv.pro)
  product: PRTV (prtv.pro) digital signage editor
  version: "1.0"
  date: "2026-12-06"
  language: en
  scope: editor UI + reading page state from DOM; no private API calls
  related: prtv-slide-settings, prtv-persistent-element, prtv-element-layout, prtv-editor-overview, prtv-tv-player, prtv-collections, prtv-widgets, prtv-agent-rules
---

# Slideshow settings in the PRTV editor

A PRTV slideshow has three levels: **slideshow** → slide → element. This skill covers the top level — everything set once for the whole show. Slides are in prtv-slide-settings, elements in prtv-element-layout, persistent elements in prtv-persistent-element. Verified in editor v2.0.167 (December 2026).

## 1. Editor header — eight icons

| # | Icon | Opens |
| --- | --- | --- |
| 1 | Gear | Slideshow settings (section 2) |
| 2 | Brush | Defaults — duration, transition, styles of new slides and elements (section 3) |
| 3 | Grid | Canvas settings — editor only (section 4) |
| 4 | Eye | Preview: a separate 1280×720 browser window with `prtv.pro/<code>?pr=1`. Changes nothing |
| 5 | USB drive | Offline package export for USB playback. Clicking starts a download |
| 6 | Picture | "Elements on slide (N)" — layer list with type and depth; the reliable way to select an element hidden under others |
| 7–8 | Arrows | Undo / redo |

The first click on an icon right after page load is sometimes lost — click again.

## 2. Slideshow settings (gear), top to bottom

| Field | Options | Effect |
| --- | --- | --- |
| Name | text | Show name in the list and catalogue |
| Cover | image | Picture of the show in the list, catalogue and collection tile. Not shown in playback |
| Group | list | Folder in the slideshow list |
| Screen orientation | Landscape / Portrait | Canvas orientation |
| Venue type | Apartment, Retail store, Residential entrance, Hotel, Food service, Business centre/office, Medical, Educational, Government, Other | Category of the show. No effect on playback |
| Slide previews | No / Yes | Thumbnails in the editor's bottom strip |
| Password | text | Password for the show |
| Interaction before start | No / Yes | When Yes, playback waits for any key or click and shows "Press any key or click anywhere to start". Needed by browsers to autoplay video with sound |
| Radio station, volume | list, % | Background radio |
| Address | field, map picker | Default address for clocks, weather, traffic and air-quality widgets |
| Additional fonts | list | Fonts loaded with the show |
| Screen burn-in protection | No / Yes + 3 parameters | The "rainbow" (section 5) |
| Offline image | image | Picture the player shows with no network |
| Slide width / height | numbers | Canvas size in px; 0 = 1920×1080. At the very bottom of the panel — scroll down |

**Do not enable "Interaction before start" on TVs and kiosks without a keyboard** — the screen will wait on the prompt until someone presses a remote button.

## 3. Defaults (brush)

Panel note: values apply to new slides and elements.

- **Slide display:** duration (s), transition effect, transition duration (s), hide progress bar, progress bar colours.
- **Slide styles:** background colour, background image or video, mute, background fit.
- **Element styles:** background, opacity, font, size, text colour.

**"Apply to all" fires without confirmation** and rewrites duration and transition on every slide. Check values first on a production show; on test shows it is a quick way to align timing.

## 4. Canvas settings (grid)

Show grid, sticky elements, sticky borders, highlight edges, guides. Editor only, no effect on playback. Snapping makes dragged elements stick to neighbours — finish positioning with arrow keys (1 px per press, Shift = 10 px, about one second between presses).

## 5. Screen burn-in protection ("rainbow")

Editor hint: periodically shows a coloured band moving across the screen to prevent pixel burn-in when static content is displayed for a long time.

| Parameter | Options | Default |
| --- | --- | --- |
| Band width | 10, 20, 30, 40, 50, 60, 70 px | 10 px |
| Pass duration | 3, 5, 8, 10, 15 s | 3 s |
| Interval between passes | 6 min, 1, 2, 3, 6, 12, 24 h | 6 min |

What it looks like: a narrow vertical band of seven rainbow colours sweeps left to right over the whole show. The first pass runs a few seconds after start, then on the interval. Slides, transitions and clocks keep running; only the band area is covered.

How to choose:
- the default 6-minute interval is too frequent for screens people sit in front of — they will notice; use 1–3 h;
- a narrow fast band (10 px, 3 s) is barely visible; a wide slow band (40–70 px, 8–15 s) exercises pixels harder but is seen;
- menus and boards that hold one picture for hours — a wide slow band every 3 h (see prtv-tv-player); dark-background shows with changing slides — a narrow band every 1–3 h or none at all: the screen owner decides.

A one-pixel image shift against burn-in does almost nothing on a dark background — do not build it into the show; the rainbow is the tool for this.

## 6. Reading settings from the DOM / show data (read-only)

To confirm a setting was saved, do not trust the panel — reload the page and reopen it. Show data keys: `orientation`, `slideWidth`/`slideHeight`, `renderSlidesPreview`, `requestInitialInteraction`, `location`, `previewImage`, `offlineImage`, `address`, `activeFonts`, `isRainbowEnabled`, `rainbowWidth`, `rainbowSpeed`, `rainbowInterval` (hours: 0.1 = 6 min), `defaultValues.slideDisplayConfig`. Write through the UI only.

## Do not

- Press "Apply to all" on a production show without checking the values.
- Enable "Interaction before start" on TVs or signs without a remote.
- Use a 6-minute rainbow interval where people sit in front of the screen.
- Build a one-pixel shift into the show against burn-in — use the rainbow.
- Press the USB-drive icon unless you want the package download.

## Related skills

prtv-slide-settings · prtv-persistent-element · prtv-element-layout · prtv-editor-overview · prtv-widgets · prtv-agent-rules
