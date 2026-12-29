---
version: 1
name: Maritime Portugal (EISAP)
description: The website of the Shipping Association of Portugal reads like an annual report. It has flat chart-paper surfaces, hairline rules instead of boxes, and square corners. Its colours are the green and red of the logo. Light serif headlines carry each page, and one red button marks the one action that matters.

colors:
  green: "#0E5A2E"          # brand green: chrome accents, link underlines, hover states
  green-dark: "#08391D"     # dark bands: inner-page heroes, membership panel
  green-darker: "#0B2416"   # home hero, footer
  green-50: "#EEF4F1"       # row hover tint
  green-200: "#C5D9CC"      # menu drawer, back layer
  green-400: "#5E9073"      # menu drawer, middle layer
  red: "#A91B1F"            # primary action only, plus the flag stripe
  red-dark: "#8C1519"       # primary action pressed / hover
  ink: "#142019"            # headlines, body, rules that open a block
  muted: "#55645B"          # secondary text, meta
  line: "#DFE5E2"           # hairlines between rows
  bg: "#FBFAF6"             # page (chart paper)
  bg-alt: "#F4F3EE"         # alternating band
  surface: "#FFFFFD"        # form fields, embedded forms
  on-dark: "#F7F5EE"        # text on green bands
  on-dark-muted: "#C3D0C8"  # secondary text on green bands

typography:
  display:   { fontFamily: "Source Serif 4 Variable, Georgia, serif", fontWeight: 300, fontSize: "clamp(42px, 5.2vw, 74px)", lineHeight: 1.04 }
  section:   { fontFamily: "Source Serif 4 Variable, Georgia, serif", fontWeight: 400, fontSize: "clamp(34px, 3.6vw, 52px)", lineHeight: 1.15 }
  title:     { fontFamily: "Source Serif 4 Variable, Georgia, serif", fontWeight: 400, fontSize: 22px, lineHeight: 1.25 }
  body:      { fontFamily: "Inter Variable, system-ui, sans-serif", fontWeight: 400, fontSize: 16px, lineHeight: 1.6 }
  lead:      { fontFamily: "Inter Variable, system-ui, sans-serif", fontWeight: 400, fontSize: 18px, lineHeight: 1.7 }
  label:     { fontFamily: "Inter Variable, system-ui, sans-serif", fontWeight: 600, fontSize: 14px, lineHeight: 1.4 }
  meta:      { fontFamily: "Inter Variable, system-ui, sans-serif", fontWeight: 400, fontSize: 14px, lineHeight: 1.5 }

rounded:
  none: 0px      # default for everything: buttons, cards, images, panels
  xs: 2px        # language toggle, chips
  full: 9999px   # portraits only

spacing:
  base: 4px
  scale: [4, 8, 12, 16, 20, 24, 32, 40, 48, 64, 88, 120]
  section: 120px   # 88px under 960px, 72px under 600px
  container: 1180px
---

# Maritime Portugal design system

The full token list lives in `src/styles/global.css` under `:root`. Use those variables and never write a colour or font by hand. This file describes how the tokens are meant to be used.

## Overview

The site is an institution, not a product. It should feel like a printed annual report or a nautical chart: calm, flat, exact. The page surface is warm chart paper (`bg`). Text is near-black ink. The brand green appears in the dark bands (hero, inner page headers, membership panel, footer) and in small accents such as link underlines and hover states.

Red appears in two places only:
- the **primary button** (one per screen, only for joining the association or registering for an event);
- the **flag stripe**, a green bar and a red bar taken from the logo.

The stripe is the site's signature. It runs along the bottom of every dark hero, along the top of the footer and down the left edge of the membership panel, and it appears as a small mark in front of section labels.

The home hero is the dot-matrix world map with animated shipping lanes running to Portugal. It is the one decorative moment on the site and nothing competes with it.

## Colour

- **Neutrals carry the page.** Use `ink` for headlines and body and `muted` for meta and secondary text. Use `line` for hairlines between rows, and an `ink` rule to open a block such as a card, a fact or a list.
- **Green** fills the dark bands and marks interaction: link underlines, hover colour, the timeline progress, list bullets.
- **Red** is spent only on the primary button and the flag stripe. On the home page that is the hero and the closing membership panel; every other button there, the header one included, is an outline. Never use it for labels, tags, dates, roles or bullets.
- All greens and green-greys share one hue (145°). A new shade changes lightness or saturation only.
- No gradients on surfaces, no glows, no coloured shadows. Two exceptions: the two-colour hard stop that draws the flag stripe, and fades to transparent (hero scrim, map edges, tab bar). Fades use several eased stops, never a plain two-stop ramp.
- Never signal something by colour alone. The next event is also named in words ("Next event · In 9 months").
- Overlapping see-through shapes are drawn solid and faded together as one group.

## Typography

- **Headlines** are set in Source Serif 4. The display size is weight 300, section heads are 400, item titles are 400. The bigger the type, the lighter it gets.
- **Interface and body text** are set in Inter at **400 and 600**. Small text on the green bands uses **500**, because light text on dark looks thinner.
- Nothing is smaller than 14px, and the light 300 weight is only for serif type of 28px or more.
- Opening quote marks in titles hang in the margin (`hang()` in `src/lib.ts`).
- Labels are sentence case, never uppercase or letter-spaced. A section label is `label` in `ink`, preceded by the flag-stripe mark.
- Numbers use `tabular-nums`. Hero statistics use the serif display at weight 300.
- No italic for emphasis. No glued arrows ("Read more →").

## Layout

- The container is capped at 1180px with 32px gutters (20px on phones). On wide screens the margins grow; the measure does not.
- Sections are separated by 120px, and backgrounds alternate between `bg` and `bg-alt`.
- **Blocks open with a rule, not a box.** News items, board members, facts, affiliations and contact details each start with a 1px `ink` rule and sit on the page surface. Rows inside a block are separated by `line` hairlines.
- Grids use `minmax(0, 1fr)` tracks and 24px gaps. Columns are halves, thirds, quarters or sixths of the container, so sections share the same left edges.
- Reading columns (`.narrow`) are 756px wide and start on the same left edge as the page heading.
- Nothing scrolls sideways except the event tab bar. Full-height elements use `svh`, not `vh`.

## Shape and depth

- Corners are square (`rounded.none`) on buttons, cards, images, panels and the featured event.
- 2px corners are used only on the language toggle and chips. Full circles are used only for portraits.
- Shadows are not used. Depth comes from the green bands against the paper and from hairlines.

## Components

- **Primary button:** a red fill with light text, square corners and 600 weight. Use one per screen.
- **Secondary button:** a 1px outline in the text colour (ink on paper, light on green), square corners. In the CMS, both the "green" and the "outline" styles render as this button.
- **Text link:** ink text with a 1.5px green underline that turns green on hover.
- **News item:** an ink rule, then the date and source as meta, a serif title, a one-line summary and a "Read more" text link. There is no card background. On hover the rule and title turn green.
- **Person:** a circular portrait (104px), an ink rule, the name in serif, the role in 600 ink and the company as meta. The person is not boxed.
- **Member logos:** a hairline grid of borderless cells. Logos are greyscale at rest and turn to full colour on hover.
- **Featured event:** the event's poster or name on a flat green panel beside the details, framed by an ink rule above and a hairline below. It has no shadow or blurred background.
- **Membership panel:** a flat `green-dark` panel with the flag stripe on its left edge and the Hairline container-ship drawing on the right (hidden under 960px).

- **Layered drawer (phones and tablets):** a `green-dark` panel with two edge strips (`green-200`, `green-400`) slides in from the right as one piece while the page dims. Nothing inside it animates separately. The join button (outline) and the language toggle sit at the bottom. It closes with the cross, Escape, or a tap on the page behind.
- **Buttons in general:** labels stay on one line, so keep them under about 28 characters. On phones, buttons that don't fit side by side stack.
- **Focus ring:** always visible, 2px, following the element's own corners. Inside a clipping container it is drawn inwards.
- **Row highlight:** the hover background reaches 12px past the text on both sides.
- **Share image:** `public/images/og-en.png` and `og-pt.png` (1200×630) are used unless the page has its own photo at least 600px wide.

## Usability rules

- **Tap targets** are at least 44px high (links inside running text excepted). The language toggle looks smaller but its tap area is 44px.
- **One way to join:** every "Become a member" button leads to `/membership/#apply`, never straight to the external form.
- **No empty sections:** a block without content is not shown, and neither is its tab. Do not write "coming soon".
- **Long lists open on request:** News shows the latest year; older years are closed with their article count. Language and source filters are kept in the address.
- **Show where people are:** the event tab bar marks the section being read.
- **Answer every tap:** links and buttons have a pressed state, and embedded forms and videos say they are loading.
- **No dead ends:** articles end with related news, past events with the next one.
- **People on phones:** the portrait sits beside the name.
- The full header menu needs 1180px; below that the menu button opens the layered drawer.

## Motion

- Motion uses `transform` and `opacity` only, with a single easing curve (`--ease`) and three durations (`--dur-fast`, `--dur-med`, `--dur-slow`).
- Hover feedback is a colour change. Cards do not lift and images do not zoom.
- There is one reveal: home sections fade up once as they enter the screen. Content is visible without JavaScript, and every animation is disabled under `prefers-reduced-motion`.
- Animations never loop, except the map's shipping lanes.

## Imagery

- Use real photographs from EISAP events, ports, ships and Madeira. Frame them as square-cornered rectangles, cropped to fill.
- Never use stock illustrations, AI-generated scenes or invented logos, quotes or figures.

## Do's and don'ts

**Do**
- Open blocks with an ink rule and let whitespace do the separating.
- Keep one red button per screen.
- Set large headlines light (300) in the serif.
- Use the flag stripe as the brand signature.

**Don't**
- Don't round buttons or cards, and don't put boxes inside boxes.
- Don't add drop shadows, surface gradients, glows or blurred backgrounds.
- Don't use red for anything except the primary action and the flag stripe.
- Don't number lists of aims or objectives ("01, 02, 03").
- Don't use uppercase letter-spaced labels or emoji.
- Don't add a second decorative visual to the home hero.
