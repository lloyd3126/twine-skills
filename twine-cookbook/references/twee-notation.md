# Twee Notation Reference

Twee is the plain-text source format for Twine stories. Each Twine story can be represented as a `.twee` (or `.tw`) file.

## Passage Declaration

```twee
:: PassageName
This is the passage content.
It can span multiple lines.

:: Another Passage
Content of another passage.
```

- `::` followed by a space starts a new passage
- Everything until the next `::` is the passage content
- Passage names are case-sensitive
- Passage names can contain spaces and most characters

## Passage Tags

```twee
:: PassageName [tag1 tag2]
Content with tags.

:: Sidebar [nobr widget]
This passage has the 'nobr' and 'widget' tags.
```

- Tags are space-separated inside `[]` after the passage name
- Tags control behavior depending on the story format
- Common tags: `nobr` (no line breaks), `widget` (SugarCube), `script`, `stylesheet`

## Special Passages

### Required

```twee
:: StoryTitle
My Interactive Story

:: StoryData
{
  "ifid": "D674C58C-DEFA-4F70-B7A2-27742230C0FC",
  "format": "Harlowe",
  "format-version": "2.0.0",
  "start": "Start"
}
```

- `:: StoryTitle` — the title of the story (required)
- `:: StoryData` — JSON metadata (required for standalone Twee files)
  - `ifid` — unique UUID identifier (generate a new one per story)
  - `format` — story format name: `"Harlowe"`, `"SugarCube"`, `"Chapbook"`, `"Snowman"`
  - `format-version` — version string
  - `start` — name of the starting passage (defaults to `"Start"`)

### Format-Specific Special Passages

| Passage | Format | Purpose |
|---|---|---|
| `:: StoryInit` | SugarCube | Initialize variables at startup |
| `:: PassageReady` | SugarCube | Runs before each passage render |
| `:: PassageDone` | SugarCube | Runs after each passage render |
| `:: PassageHeader` | SugarCube | Prepended to every passage |
| `:: PassageFooter` | SugarCube | Appended to every passage |
| `:: StoryBanner` | SugarCube | Banner area content |
| `:: StoryCaption` | SugarCube | Sidebar caption |
| `:: StoryMenu` | SugarCube | Sidebar menu items |
| `:: StoryAuthor` | SugarCube | Author name |
| `:: UserScript [script]` | Snowman | JavaScript initialization |
| `:: UserStylesheet [stylesheet]` | Snowman | CSS styles |

## Links

### Basic Links

```twee
/% Simple link (display text = passage name) %/
[[Passage Name]]

/% Display text different from target %/
[[Click here->Target Passage]]
[[Target Passage<-Click here]]

/% Pipe syntax (Harlowe/SugarCube) %/
[[Click here|Target Passage]]
```

### Link Behavior

- Clicking a link navigates to the target passage
- The passage name must match exactly (case-sensitive)
- Links to non-existent passages will create broken links

## Comments

```twee
/% This is a Twee comment (works in most formats) %/

<!-- HTML comment (works in all formats) -->
```

- `/%` ... `%/` — Twee comment syntax
- `<!--` ... `-->` — HTML comment (also works)

## Styling Passages

### Using Tags for CSS

```twee
:: Dark Room [dark]
The room is pitch black.

:: StoryStylesheet [stylesheet]
[data-tags~="dark"] {
  background-color: #000;
  color: #666;
}
```

- Tag-based styling targets passages with specific tags
- SugarCube: `[data-tags~="tagname"]`
- CSS selector syntax varies slightly by format

## File Structure Best Practices

1. Put `StoryTitle` and `StoryData` at the top of the file
2. Put `StoryInit` / `UserScript` / `StoryStylesheet` next
3. Start with `:: Start` passage
4. Group related passages together
5. Use comments to separate sections

### Example Complete Twee File

```twee
:: StoryTitle
My Adventure

:: StoryData
{
  "ifid": "A1B2C3D4-E5F6-7890-ABCD-EF1234567890",
  "format": "SugarCube",
  "format-version": "2.36.1",
  "start": "Start"
}

:: StoryInit
<<set $name to "Hero">>
<<set $hp to 100>>
<<set $inventory to []>>

:: StoryStylesheet [stylesheet]
body { background: #1a1a2e; color: #eee; }

/% === GAME START === %/

:: Start
Welcome, $name!
HP: $hp

[[Enter the forest]]
[[Visit the shop]]

/% === FOREST === %/

:: Enter the forest
<<set $hp to $hp - 10>>
You venture into the dark forest. (-10 HP)

[[Go deeper]]
[[Return->Start]]

/% === SHOP === %/

:: Visit the shop
<<link "Buy Potion (10 gold)">>
  <<run $inventory.push("potion")>>
  <<goto "Visit the shop">>
<</link>>

[[Leave->Start]]
```

## Twee Compilers

Twee files need compilation to playable HTML. Common tools:

- **Tweego** — CLI compiler (most popular): `tweego -o output.html story.twee`
- **Twine 2 GUI** — import Twee files via "Import From File"
- **extwee** — Node.js-based compiler

### Tweego Usage

```bash
# Compile a single file
tweego -o story.html story.twee

# Compile multiple files
tweego -o story.html src/*.twee

# Specify format
tweego -f sugarcube-2 -o story.html story.twee

# Watch mode
tweego -o story.html -w src/
```
