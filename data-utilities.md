
extra utilities for non-arcana formats, like recipes or worldgen.

## ingredient types

these can be used in any recipe, using fabric's custom ingredient type system.

### enchanted book

matches enchanted books that have the specified enchantment with a minimum level, including books that have other enchantments.
```json
{
	"fabric:type": "arcana:enchanted_book",
	"enchantment": "minecraft:soul_speed",
	// optional, defaults to 1
	"level": 1
}
```

### potions

matches potions that provide a specified status effect. note that this can match multiple *potion types*.
```json
{
	"fabric:type": "arcana:potion_effect",
	"effect": "minecraft:regeneration"
}
```

## foliage and trunk placers

used for greatwood and silverwood tree generation:
- `arcana:greatwood_foliage`
- `arcana:silverwood_foliage`
- `arcana:greatwood_trunk`
- `arcana:silverwood_trunk`

## column (feature)

places a column of blocks, with a radius and height. used in crystal caverns. simplified example:
```json
{
  "type": "arcana:column",
  "config": {
    "state_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "arcana:crystal_embedded_rock"
      }
    },
    "radius": 3,
    "height": 3
  }
}
```

## spike (feature)

similar to the vanilla ice spike feature, but customisable. used in crystal caverns. simplified example:
```json
{
  "type": "arcana:spike",
  "config": {
    "replaceable": "#arcana:worldgen/crystal_formation_replaceables",
    "state_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "arcana:balanced_crystal"
      }
    },
    "height": 7
  }
}
```

## structure mushroom (feature)

places a mushroom using an NBT structure for the head, and a given blockstate for the stem. used in huge vishrooms and cordispora.  simplified example:
```json
{
  "type": "arcana:structure_mushroom",
  "config": {
    "stem_provider": {
      "type": "minecraft:simple_state_provider",
      "state": {
        "Name": "arcana:huge_vishroom_stem"
      }
    },
    "cap_structure_id": "arcana:huge_vishroom_cap",
    "stem_height": 5
  }
}
```

## nodes in structures

by NBT editing, add the tag `"arcana:actually_a_node": true` to an entity's `nbt` tag to make it a node instead. the `id` specified in the entity's `nbt` will be used for the node's type.

## exposed (placement modifier)

causes placement to fail if any neighbouring block is air. used in crystal caverns. has no arguments.
```json
{
  "type": "arcana:exposed"
}
```

## ward (structure processor)

applies warding to all blocks within the structure piece, following the given blacklist or whitelist. if neither is specified, wards all blocks. if both are specified, the whitelist takes priority. used in floral archives. simplified example:
```json
{
  "processor_type": "arcana:ward",
  // a block, list of blocks, or tag
  "whitelist": [
    "arcana:arcane_stone",
    "arcana:arcane_stone_bricks",
    "arcana:arcane_stone_tiles",
    "arcana:arcane_stone_gleaming_tiles",
    "arcana:arcane_stone_inscribed_tiles",
    "minecraft:tinted_glass"
  ],
  // alternatively:
  "blacklist": "#arcana:worldgen/do_not_ward"
}
```

## ambient light (loot condition)

filters loot based on ambient light, of a selectable type. used in silverleaf loot tables. simplified example:
```json
{
  "condition": "arcana:ambient_light",
  // one of "overall", "sky", or "block"
  "light_filter": "overall",
  "min_inclusive": 0,
  "max_inclusive": 9
}
```

## random chance once (loot condition)

filters loot based on whether the player already has matching items. used by multiple mob loot tables. simplified example:
```json
{
  "condition": "arcana:random_chance_once",
  "chance": 0.4,
  // an item, list of items, or tag
  "filter": "arcana:crimson_rites"
}
```

## tag gift (loot entry)

picks a random item from a tag, distributed at random. used in block loot tables. simplified example:
```json
{
  "type": "arcana:tag_gift",
  "tag": "arcana:mineral_gifts"
}
```

## loot swap (enchantment effect)

replaces dropped items according to an item registry mapping. currently only allows `arcana:transmutative` and `arcana:purifying` as maps. example:
```json
"effects": {
  "arcana:loot_swap": [
    {
      "mapping": "arcana:purifying",
      "chance": {
        "type": "minecraft:linear",
        "base": 0.2,
        "per_level_above_first": 0.2
      }
    }
  ]
}
```