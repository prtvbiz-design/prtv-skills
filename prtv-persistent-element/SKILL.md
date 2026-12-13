---
name: prtv-persistent-element
description: Persistent elements in the PRTV (prtv.pro) digital-signage editor — an element created once on one slide and shown on all or selected slides, which does not take part in slide transitions and is not re-created when the slide changes. How to enable it (Persistent element, On all slides, Persistent on, Above all / Below all), where it lives, traps (duplicating or deleting the owner slide, hidden double copies), a load test on a TV, and the design device "static frame + animated content". Use for clocks, logo, footer, frame, ticker and any CSS animation that must run smoothly through the whole show. Triggers (RU) постоянный элемент PRTV, элемент на всех слайдах, часы на каждом слайде, постоянная рамка.
license: CC-BY-4.0
metadata:
  author: PRTV (prtv.pro)
  product: PRTV (prtv.pro) digital signage editor
  version: "1.0"
  date: "2026-12-06"
  language: en
  scope: editor UI + reading page state from DOM; no private API calls
  related: prtv-slideshow-settings, prtv-slide-settings, prtv-element-layout, prtv-template-patterns, prtv-collections, prtv-html-block-animation, prtv-widgets, prtv-agent-rules
---

# Persistent elements in the PRTV editor

A **persistent element** is created once on one slide (the owner slide) and shown on all or selected slides of the show. When the slide changes it **stays put**: it does not fade with the transition effect and is not re-created. Verified in editor v2.0.167 and on an Android TV set (December 2026).

## 1. Enabling it

1. Select an element on a slide (text and HTML blocks verified; for other types check whether the option is in the panel).
2. Left panel → "General settings" → **"Persistent element: Yes"**.
3. Two controls appear:
   - **"On all slides"** — switch, on by default;
   - **"Position"**: "Above all" (over slide content) or "Below all" (under it — for a background frame).
4. To show it on some slides only: switch off "On all slides" → **"Persistent on: Select"** → tick "Slide №…" (the list closes after each pick — reopen by clicking right of the chosen chips).

The player stacks layers in three bands: permanent "Below all" → slide elements → permanent "Above all"; depth sorts only inside a band (prtv-element-layout §3, techniques in prtv-template-patterns). So an element of one slide can sit under a persistent list and move from slide to slide — a "you are here" highlight (prtv-collections §5.2).

Size, position and content are edited only on the owner slide. The "Elements on slide" list (picture icon in the header) shows the persistent element on other slides too.

## 2. Behaviour in playback

| | Persistent element | Ordinary element on every slide |
| --- | --- | --- |
| Transition effect | Takes no part: stays while slide content fades out and in | Fades out and in with its slide |
| Page node | One for the whole show, never re-created | One per slide, created anew |
| CSS animation inside | Runs continuously, never restarts | Restarts on every slide |
| Widget in an iframe (clock, informer) | Loaded once | Loaded on every slide; the next slide mounts about 5 s before the transition, so two widgets exist for those seconds |
| Size and position | Always identical | Can drift 1–2 px or more between slides |

## 3. Load on a TV: measurement

Two identical 14-slide shows (10 s per slide, 1 s Fade), differing only in the clock: (A) one persistent HTML clock, (B) a separate block with the same clock on every slide. Android TV set (Android 14), 10 minutes of live playback per show.

| Metric | A — persistent clock | B — clock on every slide |
| --- | --- | --- |
| Janky frames | 41 % (two runs: 40.9 and 40.8 %) | 50 % |
| Median frame time | 34 ms | 40 ms |
| Missed vsync | 70–76 | 131 |
| Memory and CPU | within run-to-run spread | same |

The absolute jank level on this TV comes from WebView drawing, not from the clock; a clock on every slide adds noticeably to it.

Result: no visible difference in memory or CPU, but **noticeably smoother playback with the persistent element** — fewer dropped frames at slide changes. And no risk of the clock having a different size on different slides and "jumping" at the transition.

## 4. Design device: static frame + animated content

Because a persistent element takes no part in transitions, a show can be built from two layers:

- **a persistent information frame** — logo, clock, footer with phone, ornament, ticker, backing plate ("Below all"): stays still for the whole show;
- **animated content** — the slide's title, text, prices, photo: changes with the transition and entrance animations.

The viewer sees information changing inside a stable shell rather than whole screens flipping — the way broadcast TV graphics work. It is calmer, looks more premium and is lighter for weak set-top boxes.

In practice:
- put into the frame everything repeated identically on all slides; if one slide needs its own variant (an "Urgent notice" with its own footer), exclude that slide via "Persistent on";
- animations that must run without restarts through the whole show (a spinning mark, a ticker, a shimmer) — persistent element only;
- check that the persistent element covers no content on any slide where it is shown.

## 5. Traps

- **"Duplicate slide" on the owner slide** copies its persistent elements, and the copies stay persistent. The result is two identical elements on top of each other on every slide: invisible, but double load. Duplicate another slide, or switch "Persistent" off on the copies.
- **Deleting the owner slide** (no confirmation) removes its persistent elements from every slide.
- **Duplicating the whole show** ("Duplicate" in the slideshow list) carries persistent elements over correctly: "Persistent on" points to the new show's slides.
- Ctrl+C / Ctrl+V pastes into the corner of the current slide (10, 10); switch "Persistent" off before copying to get an ordinary element.
- A click on an iframe (clock, widget) on the canvas lands on the element underneath, usually the background. Select and delete such elements via "Elements on slide", not on the canvas.
- Checking for hidden copies: in the slide data each persistent element should have one owner (`permanent: true`, list `permanentOnSlides`); when in doubt, go through "Elements on slide" on every slide.

## 6. Reading from DOM / data (read-only)

Element fields: `permanent`, `permanentAtAll` ("On all slides"), `permanentOnSlides` (slide ids), `permanentPosition` (`TOP` = "Above all"), `slideId` (owner slide), `zIndex`. Write through the UI only.

## Related skills

prtv-slideshow-settings · prtv-slide-settings · prtv-element-layout · prtv-template-patterns · prtv-collections · prtv-html-block-animation · prtv-widgets · prtv-agent-rules
