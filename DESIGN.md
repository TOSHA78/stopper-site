---
name: VRAKK
description: A wool-black portrait site where a bone hood frames the brake as its face, and enamel red is the only pressable color.
colors:
  wool: "#100e0c"
  bone: "#e6dccb"
  bone-paper: "#f4efe6"
  ink: "#1a120c"
  ink-soft: "#3c3229"
  enamel: "#ff2416"
  enamel-deep: "#9a1c12"
  mute: "#d9cfc0"
  dim: "#cbbfa8"
typography:
  display:
    fontFamily: "Sofia Sans Extra Condensed, Arial Narrow, Impact, sans-serif"
    fontSize: "clamp(2.15rem, 3.2vw, 6rem)"
    fontWeight: 800
    lineHeight: 0.92
    letterSpacing: "-0.03em"
  body:
    fontFamily: "Geologica, Segoe UI, sans-serif"
    fontSize: "17px"
    fontWeight: 450
    lineHeight: 1.5
  label:
    fontFamily: "Sofia Sans Extra Condensed, Arial Narrow, Impact, sans-serif"
    fontSize: "1.15rem"
    fontWeight: 700
    letterSpacing: "0.04em"
rounded:
  none: "0"
spacing:
  header: "64px"
  section: "108px"
  gutter: "28px"
  wrap: "1180px"
components:
  button-primary:
    backgroundColor: "{colors.enamel}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0 18px"
    height: "46px"
  button-primary-hover:
    backgroundColor: "#ff4a3c"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
  button-ghost:
    backgroundColor: "transparent"
    textColor: "{colors.bone-paper}"
    rounded: "{rounded.none}"
    padding: "0 18px"
  input:
    backgroundColor: "{colors.bone-paper}"
    textColor: "{colors.ink}"
    rounded: "{rounded.none}"
    padding: "0 14px"
    height: "48px"
---

# Design System: VRAKK

## Overview

**Creative North Star: "The brake is the face."**

VRAKK is a Kazan workshop for 4- and 6-piston brake kits. The site is a portrait, not a catalog grid. A bone hood stands on a wool-black ground, and the real brake assembly sits in the opening where a face would be. Scroll fades the figure and explodes the same model. Reading sections switch between that night ground and a bone sheet, the way a lit face sits inside a dark hood.

Enamel red is the brand's existing caliper red. It is a flat field for the one action that matters, not a glow and not a thin accent line. Type is a tall condensed poster face for names and prices, and a plain text face for everything a person has to read.

**Key Characteristics:**

- Wool ground, bone figure, ink on bone, enamel only for actions and the one featured kit.
- Square corners. No glass, no cyan instrument chrome, no glow.
- The 3D model is the portrait's subject. Labels stay small and out of its way.
- Prices, phone, and the request form stay obvious.

## Colors

The palette is a night portrait: a warm black room, a bone-colored figure, and one enamel red.

### Primary

- **Enamel** (#ff2416): Flat fill for primary buttons, the featured kit band, selected configurator options, and the nameplate's top rule. Text on enamel is Ink (#1a120c), never white.
- **Enamel deep** (#9a1c12): Enamel used as text or a link on bone, where the bright red fails contrast.

### Neutral

- **Wool** (#100e0c): Page ground, header, the 3D stage, and the night half of a split section.
- **Bone** (#e6dccb): The hood, the hero nameplate, and the lit half of split sections (configurator sheet, request form).
- **Bone paper** (#f4efe6): Input fields and the brightest text on wool.
- **Ink** (#1a120c): Text on bone and on enamel.
- **Ink soft** (#3c3229): Secondary sentences on bone.
- **Mute** (#d9cfc0): Secondary sentences on wool only. Never place Mute on Bone.
- **Dim** (#cbbfa8): Captions and meta on wool.

### Named Rules

**The Enamel Rule.** Bright enamel is a fill, not a font color, except on wool at display size. On bone, use Enamel deep.

**The Two Grounds Rule.** A section is either wool or bone. Do not put a third background behind a component.

## Typography

**Display Font:** Sofia Sans Extra Condensed (Arial Narrow, Impact)
**Body Font:** Geologica (Segoe UI)

**Character:** The condensed face is the portrait's voice: names, prices, navigation, and button labels, set tight and usually in capitals. Geologica carries sentences, form fields, and specs. There is no monospace costume.

### Hierarchy

- **Display** (800, clamp up to 6rem, line-height 0.92): The hero wordmark only.
- **Headline** (800, clamp(2.15rem, 3.2vw, 3.35rem), line-height 0.94): Section titles. One title, no label above it.
- **Title** (800, about 2rem to 2.6rem): Kit names, the configured kit name, prices.
- **Body** (450, 17px, line-height 1.5, measure under 65ch): Explanations and form copy.
- **Label** (700, about 1.15rem, slight positive tracking, capitals): Navigation, group labels inside the configurator, button text.

### Named Rules

**The Scale Rule.** The hood mark and the hero wordmark are the large type. Everything that is a control or a caption stays near body size or the label size. Do not add a second poster line beside the model.

## Layout

The page is one column of sections inside a 1180px wrap with 28px gutters. The header is a fixed 64px wool bar. The first screen is a sticky full-viewport stage: the hood fills it, the model is centered in the face, and a bone nameplate is locked to the bottom with the wordmark, one paragraph, the enamel action, and the phone.

Below that, density changes on purpose. The configurator is a two-column sheet (night viewer, bone controls). Specification and prices are full-width rows, not equal cards. The featured kit is an enamel band. Fitment and the stopping-distance estimate are two columns. The request is a wool column beside a bone form.

Breakpoints: 1100px loosens the spec and price grids, 980px stacks the split sections, 820px opens a menu and shortens the hero scroll, 560px stacks the footer. `prefers-reduced-motion` collapses the hero to one viewport and turns off the hood's scroll fade.

## Elevation & Depth

Depth is tonal. Wool is behind, bone is in front, enamel is the action. The only shadow is the nameplate's upward shadow, `0 -18px 40px rgba(0,0,0,.28)`, so the caption separates from the portrait. Nothing glows.

### Shadow Vocabulary

- **Nameplate** (`box-shadow: 0 -18px 40px rgba(0,0,0,.28)`): Only the hero caption band.

### Named Rules

**The Flat Control Rule.** Buttons, inputs, and selected options change by a flat color swap. No blur, no outer glow, no offset block shadow.

## Shapes

Corners are square. The only curve is the hood's face opening and the hood mark itself. Borders are 1px hairlines: bone at low opacity on wool, ink at low opacity on bone. The featured kit and the primary button are solid rectangles.

## Components

### Buttons

- **Shape:** Square (0).
- **Primary:** Enamel fill, ink text, condensed capitals, min-height 46px, padding 0 18px. Hover lightens the fill to #ff4a3c. Pressed fill is #d41c10.
- **Ghost:** Transparent, 1px bone or ink outline depending on the ground. Hover fills with the opposite ground.
- **On enamel:** The button inverts to ink fill and bone text.

### Navigation

- **Style:** Fixed wool bar. Small hood mark, wordmark with enamel "KK", condensed nav links in Mute, phone, enamel "Подбор по VIN".
- **Mobile:** Links, phone, Telegram, and VIN fitment collapse into a wool menu under the bar. The burger is three hairlines.

### Inputs / Fields

- **Style:** Bone-paper fill, ink text, 1px ink border at 22% opacity, square, height 48px.
- **Focus:** Border becomes enamel. Focus ring elsewhere is a 2px enamel outline with 3px offset.
- **Error:** Enamel border, hint in Enamel deep, and a sentence that says what to fix.

### The portrait

- **Hood:** A bone silhouette, full viewport, with a face opening at center. Scroll sets `--x` and fades the hood out as the assembly explodes.
- **Nameplate:** Bone band, enamel 3px rule on top, wordmark, one paragraph, primary action, phone.
- **3D:** Transparent canvas over the hood. Warm key light, a low enamel rim, no cyan. The same models drive the hero and the configurator.

### Price rows

- **Style:** Three horizontal bands. Name, spec list, price, and action each have a column. The middle kit is a solid enamel band with ink text.
- **Do not** put a label in its own block above the kit name.

## Do's and Don'ts

### Do:

- **Do** keep the real 3D models interactive, and light them warm.
- **Do** keep enamel as a flat fill for the primary action and the featured kit.
- **Do** set body copy in Geologica and names, prices, and buttons in Sofia Sans Extra Condensed.
- **Do** keep the phone, Telegram, prices, and the lead endpoint exactly as published.

### Don't:

- **Don't** add a cyan grid, glass panels, glow, glitch, or a monospace "technical" voice.
- **Don't** put a small uppercase label above a heading.
- **Don't** put Mute (#d9cfc0) on Bone (#e6dccb).
- **Don't** set white text on enamel.
- **Don't** replace the hood mark with a copy of the Watch Dogs logo.
