note that wand interaction is currently hardcoded.

most arcana recipe types also support specifying a `name` as a translation key, which will be displayed in research books instead of the resulting item's name.

## arcane crafting

very similar to vanilla shaped crafting recipes, but with a set of primal aspects specified similar to aspect assignment. example
```json
{  
  "type": "arcana:arcane_crafting",
  "key": {
    "W": {
      "item": "arcana:greatwood_planks"
    },
    "S": {
      "item": "arcana:arcane_stone"
    },
    "A": {
      "item": "arcana:arcanium_ingot"
    },
    "N": {
      "item": "arcana:nitor"
    },
    "C": {
      "item": "arcana:crystals/air"
    }
  },
  "pattern": [
    "ACA",
    "S S",
    "WNW"
  ],
  "result": {
    "id": "arcana:arcane_levitator"
  },
  // new section
  "aspects": [
    "15*air"
  ]
}
```

## alchemy

consists of an input ingredient, set of aspects, and result.
```json
{
  "type": "arcana:alchemy",
  "ingredient": {
    "tag": "c:glass_blocks"
  },
  "aspects": [
    "2*earth",
    "armour"
  ],
  // optional
  "research": "alchemical_glass@1",
  "result": {
    "id": "arcana:hardened_glass"
  }
}
```

## infusion

consists of a "central" ingredient (placed in the central pedestal), a list of outer ingredients (placed in outer pedestals), a set of aspects (supplied as essentia during crafting), and an instability level.
```json
{  
  "type": "arcana:infusion",
  "central": {
    "item": "arcana:emerald_necklace"
  },
  "outer_ingredients": [
    {
	    "item": "minecraft:fishing_rod"
    },
    {
      "item": "minecraft:lead"
    },
    {
      "item": "arcana:magic_mirror"
    }
  ],
  "aspects": [
    "16*greed",
    "16*fabric"
  ],
  "instability": 1,
  "result": {
    "id": "arcana:mirrored_amulet"
  }
}
```

## infusion enchantment

very similar to infusion, but the central item is not specified (because the player chooses it). a "preview" item stack is specified instead, for use in recipe viewing. the other inputs are called "base" inputs, since they are increased or multiplied as the enchantment's level increases.

it is strongly recommended to specify a name for infusion enchantment recipes.
```json
{
  "type": "arcana:infusion_enchantment",
  "enchantment": "arcana:projecting",
  "preview": {
    "id": "arcana:arcanium_ring"
  },
  "base_ingredients": [
    {
	  "item": "minecraft:phantom_membrane"
    },
    {
      "item": "arcana:crystals/air"
    }
  ],
  "base_aspects": [
    "25*void",
    "25*tool"
  ],
  "base_instability": 2,
  "name": "enchantment.arcana.projecting.recipe"
}
```
