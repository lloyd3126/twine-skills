# Harlowe 2.0 Reference

Harlowe is Twine's default story format. It uses a macro-based syntax with parentheses.

## Variables

### Setting Variables

```twee
:: Start
(set: $numberVariable to 5)
(set: $wordVariable to "five")
(set: $phraseVariable to "The value")
$phraseVariable is $numberVariable and $wordVariable.

(set: $numberVariable to $numberVariable + 1)
$phraseVariable is $numberVariable and $wordVariable.
```

- `$variable` — story variable (persists across passages)
- `_variable` — temporary variable (passage-scoped)
- `(set:)` assigns values; `(put:)` is an alternative

### Showing Variables

Simply use `$variableName` inline in passage text.

## Conditional Statements

```twee
:: Start
(set: $animal to "horse")

(if: $animal is "dog")[It's a dog!]
(else:)[It's a horse!]
```

### Conditional Macros

- `(if: condition)[content]` — display content if true
- `(else:)[content]` — else branch
- `(else-if: condition)[content]` — else-if branch
- `(unless: condition)[content]` — display if false

### Operators

- `is` / `is not` — equality
- `>`, `<`, `>=`, `<=` — comparison
- `and`, `or`, `not` — logical
- `contains` — check if collection contains value
- `is in` — check if value is in collection

## Arrays

```twee
:: Start
(set: $inventory to (a:))
(set: $chest to (a: "a shield", "a suit of armor"))
(set: $inventory to $inventory + (a: "a sword"))

Your inventory: (print: $inventory)

(if: $inventory contains "a sword")[You have a sword!]
```

### Array Operations

- `(a: item1, item2)` — create array (alias: `(array:)`)
- `$arr + (a: item)` — add item
- `$arr - (a: item)` — remove item
- `$arr contains item` — check membership
- `$arr's length` — array length
- `$arr's 1st` / `$arr's last` — access elements (1-indexed)

## Looping

```twee
:: Start
(set: $inventory to (a: "Bread", "Pan", "Book"))

(for: each _item, ...$inventory)[
  You have _item.
]
```

### Loop Syntax

- `(for: each _var, ...array)[content]` — iterate over array
- `(for: _i range 1, 10)[content]` — numeric range
- `_var` inside the hook accesses current item

## Hooks and Changers

Harlowe uses **hooks** `[content]` and **changers** that modify hooks:

```twee
(if: $show)[This text appears conditionally.]
(text-colour: red)[This text is red.]
(transition: "dissolve")[This fades in.]
```

### Common Changers

- `(text-colour: color)` / `(color: color)`
- `(text-style: style)` — "bold", "italic", "underline", etc.
- `(font: name)` — set font
- `(transition: name)` — "dissolve", "shudder", "pulse", etc.
- `(click: "text")[replacement]` — click interaction
- `(link: "text")[content]` — inline clickable link

## Links

```twee
[[Go to passage]]
[[Display text->TargetPassage]]
[[TargetPassage<-Display text]]
(link: "Click me")[(goto: "TargetPassage")]
```

## Data Types

- Numbers: `5`, `3.14`
- Strings: `"hello"`
- Booleans: `true`, `false`
- Arrays: `(a: 1, 2, 3)`
- Datamaps: `(dm: "key", "value", "key2", "value2")`
- Datasets: `(ds: 1, 2, 3)` (unique values)

## Datamaps (Objects)

```twee
(set: $player to (dm: "name", "Hero", "hp", 100, "level", 1))
$player's name has $player's hp HP.
(set: $player's hp to $player's hp - 10)
```

## Live/Updating Content

```twee
(set: $timer to 10)
(live: 1s)[
  (set: $timer to $timer - 1)
  Timer: $timer
  (if: $timer <= 0)[(stop:)(goto: "Times Up")]
]
```

## Useful Macros

- `(print: value)` — display a value
- `(goto: "passage")` — navigate programmatically
- `(display: "passage")` — embed passage content
- `(prompt: "question", "default")` — text input
- `(confirm: "question")` — yes/no dialog
- `(num: string)` — parse string to number
- `(str: number)` — convert to string
- `(random: min, max)` — random integer
- `(either: ...values)` — random selection
- `(history:)` — array of visited passage names
- `(passage:)`— current passage datamap
- `(save-game: "slot")` / `(load-game: "slot")` — save system
