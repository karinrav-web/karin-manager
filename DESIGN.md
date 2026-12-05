---
name: Karin Manager
description: A photographer's daily work board, laid out like an interior designer's finishes board.
colors:
  ink: "#141414"
  ink-soft: "#55524d"
  ink-quiet: "#726e67"
  hairline: "#e6e3de"
  hairline-strong: "#cfcbc4"
  paper-soft: "#f6f5f3"
  sheet: "#ffffff"
  terracotta: "#9a4a2c"
  sage: "#6f7d5c"
  concrete: "#a29d94"
  late-red: "#b3261e"
  shoot-violet: "#6d28d9"
  shoot-violet-line: "#7c3aed"
typography:
  figure:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "44px"
    fontWeight: 300
    lineHeight: 1
    letterSpacing: "0.01em"
    fontVariation: "'wdth' 75"
  headline:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "30px"
    fontWeight: 300
    letterSpacing: "0.01em"
    fontVariation: "'wdth' 75"
  stat:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "34px"
    fontWeight: 300
    lineHeight: 1.1
    fontVariation: "'wdth' 75"
  title:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "15px"
    fontWeight: 600
  section-title:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "14px"
    fontWeight: 600
    letterSpacing: "0"
    fontVariation: "'wdth' 87"
  body:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "14px"
    fontWeight: 400
  label:
    fontFamily: "Open Sans, Rubik, sans-serif"
    fontSize: "12px"
    fontWeight: 400
    letterSpacing: "0"
rounded:
  none: "0"
  sm: "2px"
spacing:
  tile-y: "12px"
  tile-x: "14px"
  section-pad: "16px"
  gutter: "32px"
  figures-gap: "40px"
  section-gap: "44px"
  part-gap: "56px"
components:
  goal-tile:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
    padding: "12px 14px"
  lane-swatch:
    size: "16px"
    rounded: "{rounded.none}"
  button-ink:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.sheet}"
    rounded: "{rounded.sm}"
  button-outline:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.sm}"
  chip:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.sm}"
  input-cell:
    backgroundColor: "{colors.sheet}"
    textColor: "{colors.ink}"
    rounded: "{rounded.sm}"
  metric-figure:
    textColor: "{colors.ink}"
    typography: "{typography.figure}"
    padding: "12px 0 0"
  panel-soft:
    backgroundColor: "{colors.paper-soft}"
    rounded: "{rounded.sm}"
    padding: "24px 28px 28px"
  card-framed:
    backgroundColor: "{colors.sheet}"
    rounded: "{rounded.sm}"
    padding: "20px 22px"
---

# Design System: Karin Manager

**Scope.** This system currently governs the היום page (`#page-morning`) in the default skin only (no `data-skin` on `<html>`). Every rule is scoped `html:not([data-skin]) #page-morning` and its tokens live as `--fb-*` custom properties on that page. The dark skin and the רבנה skin keep their own rules and are not described here. The other pages (פרויקטים, לקוחות, כספים, הגדרות) still carry the earlier warm-beige card look; they are meant to adopt this system one page at a time.

## Overview

**Creative North Star: "The Finishes Board"**

The day is laid out the way an interior designer pins finishes to a white board: a white sheet, hairline rules, and three material samples. Hierarchy comes from scale contrast and a strict three-step emphasis: two soft-paper panels hold what matters most (the four figures and today's goal lanes), thin white frames hold the working cards (tasks, deadlines, today so far), and everything else (reels, planning) stays open on the sheet under a hairline. The only saturated shapes are small square swatches that name the three lanes. It belongs to the same world as karinravenna.com: Open Sans, condensed light for numbers and headings, black type on white.

Density is calm rather than sparse. One 32px gutter runs through every row (figures, lanes, the tasks / deadlines / today grid), and sections are separated by 44px of white. Colour is almost absent: ink and warm greys carry the page, the three materials mark which lane a project belongs to, and red appears only when something is late or urgent.

The system was built against the incumbent look of tinted cards inside tinted panels, which Karin found boxy, crowded and homemade. That rejection is the confirmed anti-reference. After the first pass Karin asked for more emphasis and chose the two soft panels herself; they are one level deep, never nested, and their tiles stay white.

**Key Characteristics:**
- White sheet, ink type, warm-grey hairlines.
- Condensed light Open Sans (width 75, weight 300) for figures and headings.
- Three material samples only: terracotta, sage, concrete.
- Red reserved for late or urgent.
- Square corners (2px), flat at rest.
- Three steps of emphasis: soft panel, thin frame, open sheet.
- One 32px gutter for every row.

## Colors

A near-monochrome ink-on-white palette with three muted material samples and one alert red.

### Primary
- **Ink** (`ink`): all primary text, figures, the rule above each metric and under each lane head, the filled primary button, hover borders, the current step of the reel bar, the edit-history bars, today's bold header numerals in the work plan, the urgent task priority. Ink also replaces the old accent: on this page `--accent` resolves to ink, so focus rings and selection follow it.

### Secondary
- **Terracotta** (`terracotta`): the לסגור היום lane swatch, and the small critical-deadline flag inside a tile.
- **Sage** (`sage`): the בעבודה היום lane swatch and the round "can finish today" flag.
- **Concrete** (`concrete`): the בלי יעד היום lane swatch.

### Tertiary
- **Late Red** (`late-red`): deadline day counts that are late. Nothing else; urgent tasks are ink.
- **Shoot Violet** (`shoot-violet`, underline `shoot-violet-line`): a deliberate exception outside the materials. It marks shoot days synced from Karin's scheduler in the work-plan header: bold violet numerals over a 2px violet underline, with no column fill. It is a calendar marker, not a material, and appears nowhere else.

### Neutral
- **Sheet** (`sheet`): page ground, tile ground, buttons, inputs.
- **Soft Ink** (`ink-soft`): secondary text, dates, metric labels, badges, high priority, the work plan's distributed / done notes, the dashed outline of the finish-date cell.
- **Quiet Ink** (`ink-quiet`): meta text, counts, empty states, non-work days, normal priority.
- **Hairline** (`hairline`): the frame of the two soft panels, tile borders, row dividers, progress-bar track, table frame.
- **Strong Hairline** (`hairline-strong`): section rules, the frame of the working cards, the figure rules inside the metrics panel, outline-button and chip borders, inputs, estimated (approximate) history bars, low priority.
- **Soft Paper** (`paper-soft`): the one quiet fill: the two emphasis panels (figures and today's goals), a stale reel row, today's header cell in the work plan, and `--accent-light`.

### Named Rules
**The Three Samples Rule.** Terracotta, sage and concrete name the three lanes. They appear as small solid squares or flags, never as tile, card or panel fills. Shoot Violet is outside this rule: a calendar marker, not a material.

**The One Alarm Rule.** Late Red marks lateness only. A deadline that is merely close stays ink, and an urgent task is bold ink.

**The Ink Priority Rule.** Task priority is an ink scale on an 8px square: urgent ink (with a bold label), high soft ink, normal quiet ink, low strong hairline. No priority is red.

## Typography

**Display Font:** Open Sans, condensed (width 75), weight 300, with Rubik and sans-serif as fallback
**Body Font:** Open Sans at normal width, with Rubik and sans-serif
**Icon Font:** Material Symbols Outlined (weight 400, unfilled), never overridden by the page font rule

**Character:** One family in two voices. The condensed light cut is the website's voice for numbers and headings; the plain cut does the work of names, buttons and meta.

### Hierarchy
- **Figure** (300, 44px, line-height 1; 38px under 768px): the four metrics at the top. Tabular numerals.
- **Headline** (300, 30px): section headings such as יעדי עריכה להיום and תכנון, 56px of air above.
- **Stat** (300, 34px): the today-so-far numbers, the edit-history totals, and the 30px deadline day counts.
- **Title** (600, 15px): lane heads.
- **Section Title** (600, 14px, width 87): card titles that open each hairline section.
- **Body** (400 / 600 for names, 14px): project names in tiles (600), task text, rows.
- **Label** (400, 12px): metric labels and meta lines, soft or quiet ink.

### Named Rules
**The Untracked Hebrew Rule.** Hebrew is never letter-spaced. Labels, card titles, the date and the work-plan title all sit at 0 tracking. Only the Latin KARIN RAVENNA wordmark is tracked.

**The Two Voices Rule.** Condensed light is for figures and headings only; anything you click or read as a sentence uses the plain cut.

## Layout

A single column page on a white sheet, organised by horizontal sections. The four figures run four across (two by two under 768px). The goal area is three equal lane columns; below 1000px they stack. Under it the tasks, deadlines and today-so-far share a three-column grid of equal height; under 768px it becomes one column. The monthly work plan is a wide hairline table that scrolls inside its own frame.

Spacing rhythm: one 32px gutter between columns in every row (28px between lanes and 20px / 16px between figures on a phone); 40px under the figures; 44px between major sections (reels, goals); 56px above a headline; 16px from a section rule to its content; soft panels padded 22px 28px 24px (figures) and 24px 28px 28px (goals); working cards padded 20px by 22px; 16px for both on a phone; tiles padded 12px by 14px with 8px between tiles.

Breakpoints: 768px (phone) and 1000px (lanes and grid collapse to one column).

## Elevation & Depth

Flat at rest. Depth comes from tone and rules, not elevation: the soft-paper panels sit one step back from the white sheet, white tiles sit on them, thin frames hold the working cards, and open sections start with a strong hairline. Hover darkens a tile border to ink; lane tiles also take a faint hover shadow, the only elevation on the page. Apart from that hover, the only `box-shadow` values on the page are inset 1px and 2px lines in the work-plan table, used as borders (a deadline cell, the shoot-day underline).

### Shadow Vocabulary
- **Tile hover** (`box-shadow: 0 1px 3px rgba(20,20,20,.06)`): lane tiles on hover only.

### Named Rules
**The Three Steps Rule.** Two soft panels mark what matters most, the figures and today's goals. Thin frames hold the working cards: tasks, deadlines, today so far. Everything else stays open on the sheet under a hairline. Panels are never nested and never tinted with a material.

## Shapes

Square. Soft panels, working cards, tiles, buttons, chips, inputs and checkboxes take a 2px corner; rules, progress bars, reel step bars, swatches, priority squares and history bars are fully square. Lane swatches are 16px squares, priority marks 8px squares, tile flags 7px. The one round form is the sage "can finish today" flag, which is round to tell it apart from the square terracotta deadline flag.

## Components

### Buttons
- **Shape:** gently squared (2px).
- **Primary (ink):** ink fill, white text. Used for the single forward action on a reel row (הבא).
- **Outline:** white or transparent ground, strong hairline border, soft ink text (התאמה אישית, הוספת משימה, reel buttons). Hover turns border and text to ink.
- **Quiet icon buttons:** task edit / delete have a transparent border until hover, then a strong hairline.
- **Focus:** 2px ink outline with 2px offset on every interactive element.

### Chips
- **Style:** transparent, strong hairline border, soft ink text, 2px corner (reel suggestions). Hover: ink border and text. On a phone they scroll in one line.

### Cards / Containers
- **Soft panel (figures, today's goals):** soft paper, 1px hairline frame, 2px corner, padded 22–24px by 28px (16px on a phone). Tiles inside stay white. An empty goals panel is hidden.
- **Working card (tasks, deadlines, today so far):** white, 1px strong-hairline frame, 2px corner, padded 20px by 22px (16px on a phone).
- **Open section (reels, planning):** no background or frame; a strong hairline on top and 16px of air.
- **Shadow Strategy:** none at rest (see Elevation & Depth).

### Inputs / Fields
- **Style:** white, strong hairline border, 2px corner, Open Sans.
- **Focus:** border turns ink, plus the global ink focus ring.

### Navigation
Out of scope for this system so far: the sidebar keeps its earlier styling, with only a hairline added on its inner edge when the היום page is showing.

### Metric Figure
Sits inside the soft figures panel. A strong-hairline rule on top, a 12px soft-ink label, then a 44px condensed light figure in ink. A small quiet-ink sub-line may follow.

### Lane Head and Goal Tile
The signature pair. A lane head is a 16px material swatch, the lane name in 15px semibold ink, and a quiet count at the far end, closed by a 1px ink rule. Under it, tiles: white, hairline border, 2px corner, 12px by 14px padding; the name in semibold, meta in quiet ink, a 3px square progress bar on a hairline track. Hover sets the border to ink and adds the faint tile-hover shadow. Finished tiles keep the same white tile under a "הושלם היום" head with a check icon.

### Deadline Row
A large condensed light day count (30px) beside the project, ink when on track or close, Late Red when late; rows divided by hairlines.

### Work Plan Grid
A hairline table that scrolls in its own frame. Day cells hold 2px-cornered inputs with strong hairline borders. Today's column: bold ink header numerals on a soft-paper header cell, no column fill. Shoot days: bold Shoot Violet numerals with a 2px violet underline, no column fill. Non-work days: quiet ink, no fill. A deadline cell has a 1px inset ink line. The estimated finish-date cell has a 1px dashed soft-ink outline inset 4px, an ink numeral and a strong-hairline input border; its legend swatch matches. The distributed / done notes are soft ink.

## Do's and Don'ts

### Do:
- **Do** keep emphasis to three steps: soft panels for the figures and today's goals, thin frames for tasks / deadlines / today so far, open hairline sections for the rest.
- **Do** keep one 32px gutter between columns in every row.
- **Do** set figures and headings in Open Sans condensed light (width 75, weight 300) with tabular numerals.
- **Do** mark the three lanes with their material as a solid square: terracotta לסגור, sage בעבודה, concrete בלי יעד.
- **Do** keep corners at 2px on tiles, buttons, chips and inputs, and square everywhere else.
- **Do** use Material Symbols Outlined for icons.
- **Do** retune the palette through the `--fb-*` variables on `#page-morning`.

### Don't:
- **Don't** put tinted cards inside tinted panels, nest panels, or add a third soft panel.
- **Don't** add shadows beyond the faint lane-tile hover.
- **Don't** letter-space Hebrew.
- **Don't** use Late Red for anything that is not late, or terracotta outside the לסגור lane and its deadline flag.
- **Don't** introduce a fourth material colour or colour a tile by its lane. Shoot Violet is a calendar marker for the work-plan header only.
- **Don't** apply these rules to the dark or רבנה skins; they keep their own blocks.
