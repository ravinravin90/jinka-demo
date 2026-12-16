# Style taken from www.vishvex.com

Studied on 16 Dec 2026 from the live site and its source. The closest match to this page is
https://www.vishvex.com/services/jinka.html, so layout and sizes follow that page. The contact block
follows the home page. Pixel sizes were measured in Chrome at 1440 and 390 px wide.

## Font

One font everywhere: Bricolage Grotesque, weights 200 to 800, served from our own files
(`assets/fonts/bricolage-grotesque.woff2`, 78 KB). Fallback: Segoe UI, then the system font.
It is free to use and share under the SIL Open Font License (https://scripts.sil.org/OFL).

| Text | Size rule | 1440 px | 390 px | Weight | Line height | Letter spacing |
|---|---|---|---|---|---|---|
| Page headline (h1) | clamp(2.6rem, 6.4vw, 6rem) | 92 px | 42 px | 700 | 0.98 | -0.04em |
| Big section heading (h2) | clamp(2rem, 3.9vw, 3.6rem) | 56 px | 32 px | 700 | 1.02 | -0.03em |
| Row heading (h2 in a row) | clamp(1.7rem, 2.8vw, 2.5rem) | 40 px | 27 px | 700 | 1.02 | -0.03em |
| Small heading (h3) | 1.35rem | 22 px | 22 px | 700 | 1.15 | -0.02em |
| Large statement | clamp(1.3rem, 2.2vw, 1.9rem) | 30 px | 21 px | 600 | 1.2 to 1.25 | -0.025em |
| Intro under the headline | clamp(1.0625rem, 1.35vw, 1.3rem) | 19 px | 17 px | 400 | 1.5 | 0 |
| Body | 1.0625rem | 17 px | 17 px | 400 | 1.55 | 0 |
| Small label | 0.8125rem, capitals | 13 px | 13 px | 600 | 1.55 | 0.09em |
| Step number | 2.6rem | 42 px | 42 px | 700 | 1 | -0.04em |

## Colours

| Use | Hex |
|---|---|
| Page background (warm paper) | `#F2EEE6` |
| Raised panel | `#FBF8F2` |
| Text and dark blocks (ink) | `#171512` |
| Softer text | `#2A2723` |
| Quiet text | `#645E55` |
| Thin lines | `#D6CFC2` |
| Brand colour: buttons, marks, large words only | `#D9381E` |
| Brand colour for small text | `#B02A13` |
| Brand colour on dark | `#FF8A72` |
| Text on dark | `#F2EEE6`, softer `#C9C2B6`, quiet `#B5AEA2` |
| Lines on dark | `#45403A` |
| Field background on dark | `#211E1A` |
| Footer word | `#262320` |
| Block drawing, dark | `#3D3934` `#1D1B18` `#2C2925` |
| Block drawing, light | `#FFFDF9` `#D3CCBE` `#E6E0D4` |
| Block drawing, brand | `#EE5C3F` `#B02A13` `#D9381E` |

One brand colour only. No gradients.

## Spacing and width

- Side padding: clamp(20px, 4.2vw, 64px). Content is at most 1360 px wide.
- Rows: a thin line on top, clamp(44px, 6vw, 88px) above and below, heading in the left third and
  content in the right two thirds, 60 px between them.
- Full-width dark sections: clamp(80px, 11vw, 170px) above and below.
- Everything goes to one column below 900 px.

## Corners and shadows

- Buttons and fields 6 px, panels 10 px, large dark blocks 12 px.
- Almost no shadow: a 1 px line under panels and under the scrolled header.

## Header, menu and footer

- Header fixed to the top, 68 px high (60 px below 900 px). Clear at first; gets a background and a
  thin line once the page scrolls.
- Left: red pixel "V" and the word Vishvex. Right: Security, Services, Industries, Products, Contact,
  then one small red button. A red line slides in under a link on hover.
- Below 900 px the links sit behind a "Menu" button that opens a full-screen list with 32 px links.
- Footer: ink background, a huge dark "Vishvex", services on the left, industries in the middle,
  company name, place and email on the right.

## Buttons and links

- Main button: red, white 600-weight text, 54 px high, 26 px side padding, small arrow that moves on
  hover. Turns ink on hover, or paper when it sits on a dark block. Header version is 42 px high.
- Second action: bold text with a 2 px red underline, not a second filled button.

## Pictures

- No stock photos and no icons. The only art is drawings made of stacked blocks in ink, cream and one
  red block.
- Lists use small red squares, not icons or emoji.

## Tone of the words

- Short, plain sentences. Says "you" and "we". Starts from the reader's day: "You have a written spec
  and no team to build it."
- Says who it is not for. Says what happens next: "One call, no slides."
- No big promises, no numbers without proof, no buzzwords, no exclamation marks.
- Headings are sentence case and often end with a full stop.

## Where this page differs from the main site, on purpose

- The header button says "Book a demo" and goes to the form on this page. The main site says
  "Request a call".
- The scrolled header is solid on every screen. The main site blurs what is behind it on desktop.
- Sections do not fade in on scroll, and there is no 3D scene. The page is complete as soon as it loads.
- Outlines of form fields are a little stronger (`#8C8477` on light, `#7D766B` on dark), so they are
  easier to see.
- Security is one short row with a link, below the demo. The main site puts the full four points near
  the top of each service page.
- The demo run and its stage list exist only here. They use the same colours, lines and block drawing.
- Back link on phones: 26 px of space below it. The main site uses the label's own margin.

## Jinka's own touch

Same family: the Vishvex header, menu links, font, paper and ink colours, spacing and footer layout.
These parts belong to Jinka only:

- Accent: marigold `#F2AE30`, with ink text on it. Small accent text on paper is `#8A5200`, accent on dark
  is `#F6C667`. Vishvex red `#D9381E` stays only on the V mark and the deer's heart.
- Opening block: full-width marigold. The first line of the headline is light (300), the second heavy (800).
- The deer: "jinka" is Telugu for deer. It is a blackbuck drawn with the same stacked blocks as the main
  site. In the demo run it is built a part at a time, and the red heart goes in at the last stage.
- Photos of hands at work, each with a marigold block behind it. Sources and credits: `photos.md`.
- Step numbers sit in marigold squares, and each step stands a little lower than the one before.
- The header says "Vishvex | Jinka" (only "Vishvex" on phones), and the big footer word is "Jinka".
