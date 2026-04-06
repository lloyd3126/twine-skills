# Snowman 1.3 Reference

Snowman is a minimal story format that provides Underscore.js templates and jQuery. It outputs raw HTML and gives full JavaScript control.

## Template Syntax

- `<% code %>` — execute JavaScript (no output)
- `<%= expression %>` — output escaped expression
- `<%- expression %>` — output unescaped HTML

## Variables

### Setting Variables

```twee
:: Start
<% s.numberVariable = 5; %>
<% s.wordVariable = "five"; %>
<% s.phraseVariable = "The value"; %>

<%= s.phraseVariable %> is <%= s.numberVariable %> and <%= s.wordVariable %>.

<% s.numberVariable++; %>
Now it's <%= s.numberVariable %>.
```

### The `s` Object

- `s` is the global state object (alias for `window.story.state`)
- All story variables live on `s`: `s.health`, `s.name`, `s.inventory`
- `s` persists across passages
- Access anywhere in templates or script passages

### Initialization

```twee
:: UserScript [script]
(function () {
  var s = window.story.state;
  s.inventory = [];
  s.health = 100;
  s.name = "Hero";
}());
```

- `:: UserScript [script]` — runs JavaScript before the story starts
- Use IIFE to avoid polluting global scope

## Conditional Statements

```twee
:: Start
<% s.animal = "horse"; %>

<% if (s.animal === "dog") { %>
  It's a dog!
<% } else if (s.animal === "cat") { %>
  It's a cat!
<% } else { %>
  It's a horse!
<% } %>
```

Standard JavaScript conditionals: `if/else if/else`, ternary `? :`, `switch/case`.

## Arrays

### Inventory System

```twee
:: UserScript [script]
(function () {
  var s = window.story.state;
  s.inventory = [];
  s.chest = ['a shield', 'a suit of armor'];
  s.chestOpen = false;
}());

:: Header
<p>You are carrying:
<% if (s.inventory.length === 0) { %>
  nothing.
<% } else { %>
  <%= s.inventory.join(', ') + '.' %>
<% } %>
</p>

:: Start
<%= window.story.render("Header") %>
<hr />
<% s.inventory.push('a sword'); %>
You pick up a sword.

[[Continue to hallway->hallway]]

:: hallway
<%= window.story.render("Header") %>
<hr />
<% if (!s.chestOpen) { %>
  <% s.inventory = s.inventory.concat(s.chest); %>
  <% s.chestOpen = true; %>
  You open the chest and find: <%= s.chest.join(', ') %>.
<% } else { %>
  The chest is empty.
<% } %>

:: dart trap
<%= window.story.render("Header") %>
<hr />
<% if (s.inventory.includes('a shield')) { %>
  You block the dart with your shield!
<% } else { %>
  You are hit by a dart!
<% } %>
```

### Array Methods

All standard JavaScript array methods work:
- `.push()`, `.pop()`, `.shift()`, `.unshift()`
- `.includes()`, `.indexOf()`, `.find()`, `.filter()`
- `.map()`, `.forEach()`, `.reduce()`
- `.splice()`, `.slice()`, `.concat()`
- `.join()`, `.sort()`, `.reverse()`

## Looping

### Three Approaches

```twee
:: Start
<% s.inventory = ["Bread", "Pan", "Book"]; %>

<%/* Approach 1: Standard for loop */%>
<% for (var i = 0; i < s.inventory.length; i++) { %>
  You have <%= s.inventory[i] %>.<br>
<% } %>

<%/* Approach 2: Underscore _.each() */%>
<% _.each(s.inventory, function(item) { %>
  You have <%= item %>.<br>
<% }); %>

<%/* Approach 3: jQuery $.each() */%>
<% $.each(s.inventory, function(index, item) { %>
  You have <%= item %>.<br>
<% }); %>
```

Also available: `for...of`, `for...in`, `.forEach()`, `.map()`, `while`, `do...while`.

## Links and Navigation

```twee
/% Standard Twine links %/
[[Go to passage]]
[[Display text->TargetPassage]]

/% Programmatic navigation %/
<a href="javascript:void(0)" onclick="window.story.show('TargetPassage')">Click me</a>

/% Using jQuery %/
<button class="go-btn" data-target="TargetPassage">Go</button>

:: UserScript [script]
$(document).on('click', '.go-btn', function() {
  window.story.show($(this).data('target'));
});
```

## Rendering Passages

```twee
/% Embed another passage's content %/
<%= window.story.render("Header") %>

/% Useful for reusable components like headers, footers, sidebars %/
```

- `window.story.render("PassageName")` — returns the rendered HTML of a passage
- Use this for headers, footers, and reusable content blocks

## Story API

```twee
:: UserScript [script]
// window.story — the Story object
window.story.name           // story name
window.story.state           // the 's' object
window.story.passage         // current passage name
window.story.history         // array of visited passage names

window.story.show("name")   // navigate to passage
window.story.render("name") // render passage to HTML string

// window.passage — current Passage object
window.passage.name          // passage name
window.passage.tags          // passage tags array
window.passage.source        // raw passage source
```

## Special Passages

- `:: UserScript [script]` — JavaScript that runs at startup
- `:: UserStylesheet [stylesheet]` — CSS styles

```twee
:: UserStylesheet [stylesheet]
body {
  background: #1a1a2e;
  color: #eee;
  font-family: Georgia, serif;
}

#passage {
  max-width: 700px;
  margin: 2em auto;
}

a {
  color: #4ea5cd;
}
```

## jQuery and Underscore.js

Snowman includes jQuery and Underscore.js:

```twee
:: Start
<div id="output">Loading...</div>

<button id="roll">Roll Dice</button>

:: UserScript [script]
$(document).on('click', '#roll', function() {
  var result = _.random(1, 6);
  $('#output').text('You rolled: ' + result);
});
```

### Useful Underscore.js Functions

- `_.random(min, max)` — random integer
- `_.sample(array)` — random element
- `_.shuffle(array)` — shuffle array
- `_.contains(array, value)` — check membership
- `_.template(string)` — compile template
- `_.each(list, fn)` — iterate
- `_.map(list, fn)` — transform
- `_.filter(list, fn)` — filter
- `_.extend(dest, src)` — merge objects

## Dynamic HTML Patterns

Since Snowman outputs raw HTML, you can build any UI:

```twee
:: Start
<% s.hp = 75; s.maxHp = 100; %>
<% var pct = Math.round(s.hp / s.maxHp * 100); %>

<div class="health-bar" style="width: 200px; background: #333; border: 1px solid #666;">
  <div style="width: <%= pct %>%; background: <%= pct > 50 ? '#4caf50' : '#f44336' %>; height: 20px;"></div>
</div>
<p>HP: <%= s.hp %> / <%= s.maxHp %></p>
```
