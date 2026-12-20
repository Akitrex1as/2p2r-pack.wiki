All of this is CraftTweaker scripts in the `scripts/` folder. The game reads them at startup, so restart it after a change.

| File | What it holds |
|---|---|
| `recipes.zs` | most recipes, and removed items |
| `planet_roles.zs` | recipes that make every planet needed |
| `progress_stages.zs`, `planet_research.zs`, `research_guide.zs` | progression stages and planet research |
| `loot.zs` | loot in chests and from fishing |
| `canned_food.zs`, `compost.zs`, `blackstone.zs` | canned food, the composter, blackstone |
| `newcontent.zs` | the pack's own items and blocks |
| `creative_tabs.zs` | creative mode tabs |

## Finding an item's name

Hold the item and type `/ct hand`. The chat shows something like `<galacticraftcore:basic_item:11>` and the name is copied.

## Examples

Remove a recipe:

```
recipes.remove(<quark:iron_plate>);
```

Add a crafting table recipe (three rows of three cells, `null` is an empty one):

```
recipes.addShaped(<quark:iron_plate> * 4, [
    [<minecraft:iron_ingot>, <minecraft:iron_ingot>, null],
    [<minecraft:iron_ingot>, <minecraft:iron_ingot>, null],
    [null, null, null]]);
```

Add an item to a chest (the number is its weight: the larger it is, the more often the item appears):

```
LootTweaker.getTable("minecraft:chests/simple_dungeon").getPool("main").addItemEntry(<futuremc:record_otherside>, 2, "p2r_record_otherside");
```

Script errors are written to `minecraft/crafttweaker.log`. Look for lines with `ERROR`.

## Keep in mind

- `recipes.zs` was created by the CT-GUI program. Start a new topic in a separate file.
- A recipe must not require an item found only on the next planet, or progress gets stuck.
- Add a `//` comment with the reason if it isn't obvious.

## Advancements

They are in `config/triumph/script/triumph/`, one `.txt` file each. For a new one, use a neighbouring file as a model. Add its title and description to `resources/triumph/lang/uk_ua.lang` and `en_us.lang`.
