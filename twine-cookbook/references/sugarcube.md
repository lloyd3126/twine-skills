# SugarCube 2.18 Reference

SugarCube is the most feature-rich Twine story format. It uses HTML-like macro tags (`<<>>`).

## Variables

### Setting Variables

```twee
:: StoryTitle
SugarCube Example

:: StoryInit
<<set $playerName to "Hero">>
<<set $health to 100>>
<<set $items to []>>

:: Start
Welcome, $playerName! You have $health HP.
```

- `$variable` — story variable (persists across passages, saved with game)
- `_variable` — temporary variable (passage-scoped)
- `:: StoryInit` — special passage that runs before the story starts. Use for initialization.
- `<<set>>` assigns values; `<<run>>` executes without output

### Showing Variables

Use `$variableName` inline. For expressions: `<<print $x + 1>>` or `<<= $x + 1>>`.

## Conditional Statements

```twee
:: Start
<<set $animal to "horse">>

<<if $animal is "dog">>
  It's a dog!
<<elseif $animal is "cat">>
  It's a cat!
<<else>>
  It's a horse!
<</if>>
```

### Operators

- `is` / `isnot` — equality (alias: `eq`, `neq`)
- `gt`, `gte`, `lt`, `lte` — comparison
- `and`, `or`, `not` — logical
- `def` / `ndef` — variable defined / not defined
- `hasOwn` — object property check

### Pattern

```twee
<<if def $variable>>Variable exists<</if>>
<<if ndef $variable>>Variable not set yet<</if>>
```

## Arrays

### Inventory System

```twee
:: StoryInit
<<set $inventory to []>>
<<set $chest to ["a shield", "a suit of armor"]>>

:: Start
Inventory: <<if $inventory.length is 0>>empty<<else>>$inventory.join(", ")<</if>>

<<link "Pick up sword">>
  <<run $inventory.push("a sword")>>
  <<goto "Start">>
<</link>>

:: hallway
<<set $inventory to $inventory.concat($chest)>>
You found: $chest.join(", ")

:: dart trap
<<if $inventory.includes("a shield")>>
  You block the dart with your shield!
<<else>>
  You are hit by a dart!
<</if>>
```

### Array Methods

Standard JavaScript array methods work:
- `.push(item)` — add to end
- `.pop()` — remove from end
- `.shift()` — remove from start
- `.unshift(item)` — add to start
- `.includes(item)` — check membership
- `.indexOf(item)` — find index
- `.splice(index, count)` — remove items
- `.concat(arr)` — merge arrays
- `.join(sep)` — join to string
- `.length` — array length

## Looping

### For Loop

```twee
<<set $arrayInventory to ["Bread", "Pan", "Book"]>>

/% C-style for loop %/
<<for _i to 0; _i lt $arrayInventory.length; _i++>>
  You have $arrayInventory[_i].
<</for>>

/% Range loop %/
<<for _item range $arrayInventory>>
  You have _item.
<</for>>
```

### Loop Variants

- `<<for init; condition; increment>>` — C-style loop
- `<<for _var range array>>` — iterate array
- `<<for condition>>` — while loop
- `<<break>>` — exit loop
- `<<continue>>` — skip iteration

## Links and Navigation

```twee
[[Go to passage]]
[[Display text->TargetPassage]]
[[TargetPassage<-Display text]]

/% Programmatic %/
<<link "Click me">><<goto "TargetPassage">><</link>>
<<link [[Display text->TargetPassage]]>><</link>>

/% With actions %/
<<link "Take sword">>
  <<run $inventory.push("sword")>>
  <<goto "NextRoom">>
<</link>>
```

## Input Widgets

```twee
/% Text input %/
<<textbox "$playerName" "Default Name">>

/% Number input %/
<<numberbox "$age" 25>>

/% Radio buttons %/
<<radiobutton "$class" "warrior">> Warrior
<<radiobutton "$class" "mage">> Mage

/% Checkbox %/
<<checkbox "$agree" false true>> I agree

/% Dropdown %/
<<listbox "$weapon">>
  <<option "Sword">>
  <<option "Bow">>
  <<option "Staff">>
<</listbox>>

/% Button %/
<<button "Submit">><<goto "Result">><</button>>
```

## Timed Content

```twee
/% Delayed text %/
<<timed 2s>>This appears after 2 seconds.<</timed>>

/% Repeated %/
<<repeat 1s>>Tick.<</repeat>>

/% Chained delays %/
<<timed 1s>>One...<<next 1s>>Two...<<next 1s>>Three!<</timed>>
```

## DOM Manipulation

```twee
/% Replace content %/
<<replace "#output">>New content<</replace>>

/% Append %/
<<append "#output">>More content<</append>>

/% Prepend %/
<<prepend "#output">>Before content<</prepend>>

/% Remove %/
<<remove "#output">>

/% Target %/
<span id="output">Original content</span>
```

## Special Passages

- `:: StoryInit` — runs once at start, use for variable initialization
- `:: StoryTitle` — story title
- `:: StoryBanner` — banner area content
- `:: StoryCaption` — sidebar caption
- `:: StoryMenu` — sidebar menu items
- `:: StoryAuthor` — author name
- `:: PassageReady` — runs before every passage render
- `:: PassageDone` — runs after every passage render
- `:: PassageHeader` — prepended to every passage
- `:: PassageFooter` — appended to every passage

## Save System

SugarCube has a built-in save system:

```twee
<<link "Save Game">><<run Save.slots.save(0, "My Save")>><</link>>
<<link "Load Game">><<run Save.slots.load(0)>><</link>>
<<link "Delete Save">><<run Save.slots.delete(0)>><</link>>
<<if Save.slots.has(0)>>Slot 0 has a save.<</if>>
```

## Custom Macros and Widgets

```twee
:: Widgets [widget]
<<widget "healthbar">>
  <<set _pct to Math.round($health / $maxHealth * 100)>>
  <div class="health-bar">
    <div class="health-fill" style="width: _pct%"></div>
  </div>
<</widget>>

:: SomePassage
<<healthbar>>
```

## CSS Styling

```twee
:: StoryStylesheet [stylesheet]
body {
  background-color: #1a1a2e;
  color: #eee;
}

#passages {
  max-width: 800px;
  margin: 0 auto;
}
```

## JavaScript

```twee
:: StoryScript [script]
// Runs once at startup
window.calculateDamage = function(attack, defense) {
  return Math.max(1, attack - defense);
};
```
