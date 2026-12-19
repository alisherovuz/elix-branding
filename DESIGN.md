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

<!-- impeccable:design-map -->
Name: Elix Branding
Colors: liner-cream #F8F3EA, vinyl-green #04341F, tape-mandarin #FD6816, tape-mandarin-hover #FF8547, ink #0A2318, ink-soft #4D6157, tape-ink #1C0B00, liner-night #04170E
Fonts: Archivo (display, headline, title, price, body, label)
Type sizes: display clamp(52px, 10.6vw, 150px), headline clamp(40px, 6vw, 84px), title clamp(20px, 2vw, 24px), price clamp(24px, 2.4vw, 32px), body 17px, label 14px
Spacing: grid 40px, gutter clamp(16px, 4vw, 40px), section clamp(64px, 9vw, 112px), content 1240px
Radius: none 0px
North Star: "The Cut Sheet"
Rules:
- The Tape Rule. Orange is tape, and tape is only for actions.
- The No-Purple Rule. Purple never appears.
Don't:
- Don't add cards, shadows, gradients, rounded corners or icon tiles.
- Don't use orange for anything but actions.
Do:
- Do keep prices visible and real; never invent testimonials, counts or photos.
- Do put a Telegram and a call action within one tap everywhere.
Components (9): Tape button, Cut button, Cut label, Ticket, Price row, Steps, Phone bar, Focus, Motion
Full: .impeccable/design-full.md (read a section when you need its detail)
