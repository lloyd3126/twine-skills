# Chapbook 1.0 Reference

Chapbook uses a unique vars-section + modifiers system. Each passage can have a variables section (before `--`) and a text section (after `--`).

## Variables

### Setting Variables

```twee
:: Start
numberVariable: 5
wordVariable: "five"
phraseVariable: "The value"
--
{phraseVariable} is {numberVariable} and {wordVariable}.

{embed passage: "Increment number"}

:: Increment number
numberVariable: numberVariable + 1
--
{phraseVariable} is now {numberVariable}.
```

### Vars Section Rules

- Variables are set **before** the `--` separator
- Format: `variableName: expression`
- Expressions can reference other variables: `total: price * quantity`
- The vars section runs every time the passage is displayed
- Variables persist across passages automatically

### Showing Variables

Use `{variableName}` in text. For expressions: `{variableName + 1}`.

### Variable Types

- Numbers: `score: 0`
- Strings: `name: "Hero"`
- Booleans: `hasKey: true`
- Arrays: `items: ["sword", "shield"]`
- Objects: Use nested assignment or JavaScript

## Conditional Statements

```twee
:: Start
animal: "horse"
--
[if animal === "dog"]
It's a dog!

[else]
It's a horse!

[continue]
The story continues regardless.
```

### Conditional Modifiers

- `[if expression]` — show following text if true
- `[else]` — else branch
- `[unless expression]` — show if false
- `[continue]` — end conditional block, resume normal text

### Operators

Standard JavaScript operators:
- `===`, `!==` — strict equality
- `>`, `<`, `>=`, `<=` — comparison
- `&&`, `||`, `!` — logical
- `includes()` for array/string membership

## Arrays

```twee
:: Start
arrayExample: [13, 15, 17, 19]
exampleValue: arrayExample[0]
--
The first value is {exampleValue}.

The array has {arrayExample.length} items.
```

### Array Operations

Standard JavaScript array methods work in expressions and `[JavaScript]` blocks:
- `arrayExample[0]` — access by index
- `arrayExample.length` — length
- `arrayExample.includes(item)` — check membership
- `arrayExample.push(item)` — add item (in JavaScript block)
- `arrayExample.join(", ")` — join to string

## Looping

Chapbook does not have a built-in loop modifier. Use `[JavaScript]` with `write()`:

```twee
:: Start
exampleArray: [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
--
Prime numbers:

[JavaScript]
exampleArray.forEach(function(value) {
  write("<li>" + value + "</li>");
});
[continued]
```

### The `write()` Function

- `write(string)` — output HTML into the passage at the modifier's position
- Only available inside `[JavaScript]` blocks
- Can use any JavaScript logic: loops, conditionals, DOM manipulation

## Modifiers

Modifiers are Chapbook's primary extension mechanism. They appear in `[modifier]` syntax.

### Text Modifiers

```twee
[align center]
This text is centered.

[align right]
This text is right-aligned.

[note]
This is an author note, not shown to readers.
```

### Conditional Modifiers

```twee
[if hasKey]
You can unlock the door.

[unless hasKey]
The door is locked.

[continue]
```

### JavaScript Modifier

```twee
[JavaScript]
// Full JavaScript access
let result = Math.random() > 0.5 ? "heads" : "tails";
write("The coin shows: " + result);
[continued]
```

### After Modifier

```twee
[after 2 seconds]
This text appears after a 2-second delay.
```

### CSS Modifier

```twee
[CSS]
.passage {
  font-family: Georgia, serif;
  background: #2a2a2a;
}
```

## Links

```twee
[[Go to passage]]
[[Display text->TargetPassage]]

/% Reveal link (shows text in place) %/
{reveal link: "Click me", text: "Hidden content revealed!"}

/% Restart link %/
{restart link, label: "Start Over"}

/% Back link %/
{back link, label: "Go Back"}
```

## Embedding Passages

```twee
:: Start
--
Here is the main content.

{embed passage: "sidebar"}

:: sidebar
--
This content is embedded inline.
```

## Inserts

Chapbook uses `{insert name}` for dynamic content:

```twee
{embed passage: "PassageName"}
{reveal link: "label", text: "content"}
{restart link, label: "text"}
{back link, label: "text"}
{cycling link for: "variableName", choices: ["a", "b", "c"]}
{text input for: "variableName"}
{dropdown menu for: "variableName", choices: ["a", "b", "c"]}
```

## Sound and Music

```twee
:: Start
sound.effect.click.url: "click.mp3"
sound.ambient.rain.url: "rain.mp3"
--
{ambient sound: "rain"}
{sound effect: "click"}
```

## Engine Object

Access the engine state in JavaScript blocks:

```twee
[JavaScript]
// engine.state — current variable state
// engine.go(passageName) — navigate to passage
// engine.extend(objectName, properties) — add custom inserts/modifiers
[continued]
```

## Configuration

```twee
:: Start
config.body.transition.name: "fadeInOut"
config.header.center: "_{Story Title}_"
config.footer.center: "Page {passage.visits}"
config.style.page.color: "#eee"
config.style.page.link.color: "#4ea5cd"
config.style.backdrop: "#1a1a2e"
--
Story content here.
```
