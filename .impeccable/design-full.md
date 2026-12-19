---
name: Elix Branding
description: Advertising and branding studio, Namangan. Site drawn as cut vinyl on backing liner.
colors:
  liner-cream: "#F8F3EA"
  vinyl-green: "#04341F"
  tape-mandarin: "#FD6816"
  tape-mandarin-hover: "#FF8547"
  ink: "#0A2318"
  ink-soft: "#4D6157"
  tape-ink: "#1C0B00"
  liner-night: "#04170E"
typography:
  display:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(52px, 10.6vw, 150px)"
    fontWeight: 900
    lineHeight: 0.86
    letterSpacing: "-0.05em"
    fontVariation: "'wdth' 125"
  headline:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(40px, 6vw, 84px)"
    fontWeight: 900
    lineHeight: 0.92
    letterSpacing: "-0.035em"
    fontVariation: "'wdth' 125"
  title:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(20px, 2vw, 24px)"
    fontWeight: 800
    lineHeight: 1.1
    letterSpacing: "-0.02em"
    fontVariation: "'wdth' 112"
  price:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(24px, 2.4vw, 32px)"
    fontWeight: 900
    lineHeight: 1
    letterSpacing: "-0.03em"
    fontFeature: "'tnum' 1"
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "17px"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "14px"
    fontWeight: 400
    lineHeight: 1.4
  wordmark:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "28px"
    fontWeight: 900
    lineHeight: 1
  lead:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(18px, 1.7vw, 21px)"
    fontWeight: 400
    lineHeight: 1.55
  ticket-price:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(22px, 2.3vw, 28px)"
    fontWeight: 800
    lineHeight: 1.05
  contact-number:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(34px, 7.4vw, 108px)"
    fontWeight: 900
    lineHeight: 0.95
  ui:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1
  small:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 400
    lineHeight: 1.4
  caption:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 600
    lineHeight: 1.3
rounded:
  none: "0px"
spacing:
  grid: "40px"
  gutter: "clamp(16px, 4vw, 40px)"
  section: "clamp(64px, 9vw, 112px)"
  content: "1240px"
components:
  button-tape:
    backgroundColor: "{colors.tape-mandarin}"
    textColor: "{colors.tape-ink}"
    rounded: "{rounded.none}"
    padding: "0 22px"
    height: "52px"
  button-tape-hover:
    backgroundColor: "{colors.tape-mandarin-hover}"
  button-cut:
    backgroundColor: "{colors.liner-cream}"
    textColor: "{colors.vinyl-green}"
    rounded: "{rounded.none}"
    padding: "0 20px"
    height: "52px"
  button-cut-hover:
    backgroundColor: "{colors.vinyl-green}"
    textColor: "{colors.liner-cream}"
  cut-label:
    backgroundColor: "{colors.vinyl-green}"
    textColor: "{colors.liner-cream}"
    rounded: "{rounded.none}"
    padding: "12px 16px"
  contact-close:
    backgroundColor: "{colors.vinyl-green}"
    textColor: "{colors.liner-cream}"
---

# Design System: Elix Branding

## Overview
**Creative North Star: "The Cut Sheet"**

The site is the material Elix works with every day: a sheet of plotter-cut green vinyl on cream backing paper. The backing carries a centimetre grid and a ruler; headlines and prices are solid cut vinyl; actions are held on by strips of orange transfer tape. It refuses the category's dark agency hero with a 3D sign render and its rows of equal product cards.

The client asked for minimal. Everything that is not liner, vinyl or tape is removed: no shadows, no gradients, no rounded corners, no stock photos, no icon tiles.

**Key Characteristics:**
- Square cut edges, dashed cut paths as dividers.
- Heavy expanded type as the main visual.
- Orange appears only as tape, which always means "act".

## Colors
Three client-pinned colours, each with one job.

### Primary
- **Vinyl Green** (#04341F): headlines, prices, cut labels, the full-bleed contact close.

### Secondary
- **Tape Mandarin** (#FD6816): primary action buttons, the sale tag. Never text, never decoration.

### Neutral
- **Liner Cream** (#F8F3EA): page ground. Liner sections carry a 40px measurement grid at 7% green.
- **Ink** (#0A2318) body text; **Ink Soft** (#4D6157) secondary text, ≥4.5:1 on cream.
- **Liner Night** (#04170E): dark-theme ground; vinyl and cream swap roles.

### Named Rules
**The Tape Rule.** Orange is tape, and tape is only for actions.
**The No-Purple Rule.** Purple never appears.

## Typography
**Display / Body Font:** Archivo variable (wdth 62–125, wght 400–900), system-ui fallback. One family.

- **Display** 900, wdth 125, line-height .86, tracking −.05em, up to 150px. Phones: wdth 100, 12.6vw.
- **Headline** 900, wdth 125, 40–84px.
- **Title** 800, wdth 112, 20–24px (price-row names).
- **Price** 900, wdth 112, tabular numerals.
- **Body** 400, 17px/1.55, max ~30em.

## Layout
Content max 1240px with fluid 16–40px gutters. Sections separated by full-width dashed cut lines, padded 64–112px. A 0–100 sm ruler sits above the hero; crop marks frame the hero headline. Price list is rows (name | price | actions), never cards. Breakpoints: 860px (nav hides, hero stacks), 760px (rows reflow), 700px (phone action bar), 520px (ticket stacks).

## Elevation & Depth
Flat. No shadows. Depth comes only from tape sitting over vinyl and the vinyl block of the contact close.

## Shapes
All corners square (0px). Tape buttons have ragged ends via clip-path. Crop marks are 22px L-corners, 1.5px. Cut paths are 1.5px dashed.

## Components
- **Tape button:** mandarin fill, dark text, 52px (46–48px in header and rows), ragged ends; hover lightens.
- **Cut button:** 1.5px dashed outline in green; fills green on hover.
- **Cut label:** solid green block, cream text, for group headings.
- **Ticket:** dashed box with three lead prices and the two contact actions.
- **Price row:** name and one line, price with unit, tape "Buyurtma" plus a cut call button.
- **Steps:** one green rule with ticks; the first segment is taped.
- **Phone bar:** call + Telegram, fixed at the bottom on phones, hidden while another contact action is on screen.
- **Focus:** 3px mandarin outline, 3px offset.
- **Motion:** one moment only, the tape peeling off the hero headline on load (1.5s); off under reduced motion.

## Do's and Don'ts
- Do keep prices visible and real; never invent testimonials, counts or photos.
- Do put a Telegram and a call action within one tap everywhere.
- Don't add cards, shadows, gradients, rounded corners or icon tiles.
- Don't use orange for anything but actions.
- The grid and ruler are the liner's measurement surface, not decoration; the detector's grid/stripe advisories are accepted exceptions.
