In the game Ukrainian is the main language and English is the fallback.

| Which text | Where it is |
|---|---|
| A text of another mod (item, menu, death message) | [2p2rcompat: lang/uk_ua.lang](https://github.com/Akitrex1as/2p2rcompat/blob/main/resources/assets/2p2rcompat/lang/uk_ua.lang) |
| The pack's own items | `resources/contenttweaker/lang/` |
| Advancements | `resources/triumph/lang/` |
| Graphics settings menu | `resources/celeritasextra/lang/` |
| Visual effects | `resources/enhancedvisuals/lang/` |
| Instruction book | `patchouli_books/Insruction/uk_ua/` |

## Finding the key of an untranslated text

If the game shows something like `death.attack.laser_turret`, that is the key. Add a line with the translation:

```
death.attack.laser_turret=%1$s was shot by a laser turret
```

If you see an English text, open the mod's `.jar` as an archive and find the text in `assets/…/lang/en_us.lang`. The key is to the left of `=`.

## Rules

- `%s`, `%1$s`, `%d` are places where the game puts a name or a number. There must be as many as in the English line.
- `§a`, `§7` are colours, leave them alone.
- Save files in UTF-8.
- Call an item what it is called elsewhere in the game.
