# Twine Cookbook Agent Skills

Agent Skills for [Twine](https://twinery.org/) interactive fiction development, based on the [Twine Cookbook](https://twinery.org/cookbook/).

## Structure

```
twine-cookbook/
├── SKILL.md                      # Main skill definition
└── references/
    ├── harlowe.md                # Harlowe 2.0 reference
    ├── sugarcube.md              # SugarCube 2.18 reference
    ├── chapbook.md               # Chapbook 1.0 reference
    ├── snowman.md                # Snowman 1.3 reference
    └── twee-notation.md          # Twee notation & tooling
```

## Usage

Install this skill in your AI agent following the [Agent Skills specification](https://agentskills.io/specification).

## Covered Story Formats

| Format | Version | Paradigm |
|---|---|---|
| Harlowe | 2.0 | Macro-based `(macro:)` |
| SugarCube | 2.18 | Macro-based `<<macro>>` |
| Chapbook | 1.0 | Vars section + modifiers |
| Snowman | 1.3 | Underscore.js templates |

## License

Content derived from the [Twine Cookbook](https://github.com/iftechfoundation/twine-cookbook) by the IF Technology Foundation, licensed under [CC-BY-SA-4.0](https://creativecommons.org/licenses/by-sa/4.0/).
