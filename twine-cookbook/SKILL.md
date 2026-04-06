---
name: twine-cookbook
description: >-
  Twine interactive fiction development skill based on the Twine Cookbook.
  Covers all 4 story formats: Harlowe, SugarCube, Chapbook, and Snowman.
  Provides Twee notation patterns, variable management, conditional logic,
  arrays, loops, passage linking, CSS styling, audio, images, modals, typewriter
  effects, timed passages, storylets, player statistics, save systems, and more.
  Use when writing Twine stories, Twee source code, or building interactive
  fiction with any Twine story format.
license: CC-BY-SA-4.0
compatibility:
  - copilot
  - claude
  - any
---

# Twine Cookbook Development Skill

## Critical Rules

1. **Always confirm the story format** before generating code. The 4 formats have completely different syntax.
2. **Twee notation** is the plain-text representation of Twine stories. Passages start with `:: PassageName`.
3. **Never mix format syntax.** Harlowe macros (`(set:)`) will not work in SugarCube (`<<set>>`), and vice versa.
4. **Variables** use `$` prefix in Harlowe/SugarCube, the vars section in Chapbook, and `s.` object in Snowman.
5. **Temporary variables** use `_` prefix in Harlowe/SugarCube. Chapbook and Snowman handle scope differently.
6. When unsure of syntax details, read the appropriate format reference file before generating code.

## Story Format Overview

| Feature | Harlowe 2.0 | SugarCube 2.18 | Chapbook 1.0 | Snowman 1.3 |
|---|---|---|---|---|
| Set variable | `(set: $x to 5)` | `<<set $x to 5>>` | `x: 5` (vars section) | `<% s.x = 5 %>` |
| Show variable | `$x` | `$x` | `{x}` | `<%= s.x %>` |
| Conditional | `(if: $x is 5)` | `<<if $x is 5>>` | `[if x === 5]` | `<% if(s.x===5){ %>` |
| Else | `(else:)` | `<<else>>` | `[else]` | `<% } else { %>` |
| End block | Auto-closed hooks | `<</if>>` | `[continue]` | `<% } %>` |
| Loop | `(for: each _i,)` | `<<for _i range>>` | `[JavaScript]` block | `<% for(...){ %>` |
| Array | `(a: 1,2,3)` | `["a","b"]` | `[1,2,3]` | `[1,2,3]` |
| Link | `[[text->passage]]` | `[[text->passage]]` | `[[text->passage]]` | `[[text->passage]]` |
| Paradigm | Macro-based | Macro-based | Vars + Modifiers | JS Templates |

## Twee Notation Basics

```twee
:: StoryTitle
My Story Title

:: StoryData
{
  "ifid": "D674C58C-DEFA-4F70-B7A2-27742230C0FC",
  "format": "Harlowe",
  "format-version": "2.0.0"
}

:: Start
This is the first passage. Go to [[next passage]].

:: next passage
You arrived here!
[[Go back->Start]]
```

- `:: PassageName` — declares a passage
- `:: PassageName [tag1 tag2]` — passage with tags
- `:: StoryTitle` — special passage for the story title
- `:: StoryData` — JSON metadata (format, IFID)
- `[[link text->PassageName]]` or `[[PassageName]]` — passage links

## Quick Start Examples

### Harlowe — Simple Story with Variables

```twee
:: StoryTitle
Harlowe Example

:: Start
(set: $name to "Adventurer")
(set: $health to 100)

Welcome, $name! You have $health HP.

(if: $health >= 50)[You feel strong. [[Enter the cave]]]
(else:)[You feel weak. [[Rest at camp]]]

:: Enter the cave
(set: $health to $health - 30)
You lost 30 HP exploring. Now at $health HP.
[[Continue->Start]]
```

### SugarCube — Inventory System

```twee
:: StoryTitle
SugarCube Inventory

:: StoryInit
<<set $inventory to []>>

:: Start
Your inventory: <<if $inventory.length is 0>>empty<<else>>$inventory.join(", ")<</if>>

<<link "Pick up sword">><<run $inventory.push("sword")>><<goto "Start">><</link>>
<<link "Pick up shield">><<run $inventory.push("shield")>><<goto "Start">><</link>>

<<if $inventory.includes("sword") and $inventory.includes("shield")>>
  [[You're ready! Enter the dungeon.->Dungeon]]
<</if>>
```

### Chapbook — Branching Dialogue

```twee
:: StoryTitle
Chapbook Dialogue

:: Start
mood: "neutral"
--
A stranger approaches you.

> [[Greet them warmly->Greet]]
> [[Ignore them->Ignore]]

:: Greet
mood: "friendly"
--
[if mood === "friendly"]
The stranger smiles and offers you a map.
[continue]

[[Take the map->Map]]

:: Ignore
mood: "hostile"
--
The stranger scowls and walks away.
[[Continue->Start]]
```

### Snowman — Dynamic Page with JavaScript

```twee
:: StoryTitle
Snowman Dynamic

:: Start
<% s.score = 0; %>
<h2>Score: <%= s.score %></h2>

<a href="javascript:void(0)" onclick="s.score += 10; window.story.show('Start')">
  Click to add 10 points
</a>

<% if (s.score >= 50) { %>
  <p>You win! [[Play again->Start]]</p>
<% } %>
```

## Format Selection Guide

- **Harlowe**: Default format. Best for beginners, simple stories. No external JS/CSS needed for basic features. Limited programmability.
- **SugarCube**: Most feature-rich. Best for complex games with inventory, saves, macros. Large community. Supports `:: StoryInit` for initialization.
- **Chapbook**: Clean separation of data (vars section) and prose. Modifier-based system. Good for narrative-focused works.
- **Snowman**: Minimal — just Underscore.js templates. Full JavaScript/jQuery control. Best for developers who want raw HTML/JS power.

## Available Reference Files

For detailed syntax, code examples, and advanced patterns for each format, read:

- `references/harlowe.md` — Harlowe 2.0 complete reference
- `references/sugarcube.md` — SugarCube 2.18 complete reference
- `references/chapbook.md` — Chapbook 1.0 complete reference
- `references/snowman.md` — Snowman 1.3 complete reference
- `references/twee-notation.md` — Twee notation and common patterns

## Cookbook Topics Index

The Twine Cookbook covers these topics (each available for all 4 formats):

**Core**: Setting/Showing Variables, Conditional Statements, Arrays, Looping
**UI**: CSS Selectors, CSS and Passage Tags, Cycling Choices, Dropdown, Google Fonts, Headers and Footers, Hidden Link, Images, Left Sidebar, Loading Screen, Modal, Passage Transitions, Style Markup, Typewriter Effect, Variable Style Styling
**Game Mechanics**: Dice Rolling, Fairmath System, Geolocation, Keyboard Events, Limiting Number Range, Lock and Key, Moving through a Dungeon, Player Statistics, Space Exploration, Static Healthbars, Storylets, Turn Counter
**System**: Audio, Date and Time, Delayed Text, Deleting Variables, External JavaScript, Modularity, Passage Events, Passages in Passages, Passage Visits, Programmatic Undo, Render Passage to Element, Saving Games, Story and Passage API, Templates, Timed Passages, Timed Progress Bars, Using Add-ons

Source: [Twine Cookbook](https://twinery.org/cookbook/) by IF Technology Foundation
