arcana's data APIs. comments are included in JSON files in arcana and in this documentation, but must not be used in data packs or other mods (unless you also implement comment handling in your build setup).

## internal aspect names

when specifying aspects in JSON files, use the following names. the `arcana:` namespace is always implicit when specifying aspects, but if using an aspect from another mod, specify its namespace (e.g. `namespace:electric`).

| internal name | in-game name | in-game description             |
| ------------- | ------------ | ------------------------------- |
| `air`         | Aer          | Air                             |
| `fire`        | Ignis        | Fire                            |
| `water`       | Aqua         | Water                           |
| `earth`       | Terra        | Earth                           |
| `order`       | Ordo         | Order                           |
| `entropy`     | Perditio     | Entropy                         |
| `life`        | Victus       | Life                            |
| `light`       | Lux          | Light                           |
| `weather`     | Atmos        | Atmosphere, Sky, Climate        |
| `crystal`     | Crystallo    | Crystal, Stability, Confinement |
| `energy`      | Potentia     | Energy                          |
| `ice`         | Gelum        | Ice                             |
| `exchange`    | Permutatio   | Exchange, Cycle                 |
| `movement`    | Kinesis      | Movement, Force                 |
| `void`        | Tenebris     | Void, Darkness                  |
| `plant`       | Herba        | Plants                          |
| `metal`       | Metallum     | Metal                           |
| `slime`       | Limus        | Slime                           |
| `tool`        | Instrumentum | Tools, Craftwork                |
| `journey`     | Itla         | Journey                         |
| `undead`      | Examinis     | Death, Undeath                  |
| `flesh`       | Corpus       | Flesh                           |
| `fabric`      | Pannus       | Fabric                          |
| `weapon`      | Telum        | Weaponry                        |
| `armour`      | Tutamen      | Armour                          |
| `mining`      | Perodio      | Mining                          |
| `flight`      | Volatus      | Flight                          |
| `mind`        | Cognito      | Mind                            |
| `senses`      | Sensus       | Senses                          |
| `machine`     | Machina      | Machinery, Industry             |
| `envy`        | Invidia      | Envy                            |
| `sloth`       | Oitiosum     | Sloth                           |
| `greed`       | Cupidias     | Greed                           |
| `wrath`       | Iracundia    | Wrath, Anger                    |
| `magic`       | Praecantatio | Magic                           |
| `taint`       | Virimus      | Mutation, Taint                 |
| `aura`        | Auram        | Aura                            |

## aspect assignment

aspects are usually assigned to items automatically via recipes (any `Recipe` that correctly implements `getResult` and `getIngredients`). aspects can also be assigned via JSON, either *overriding* aspects, or adding *additional* ones to the set that would ordinarily be assigned.

aspect definition JSONs are placed in `data/<namespace>/arcana/aspects`, and can define assignments for any number of items or tags in any namespace; the filenames do not matter, and can be chosen for organisational purposes. the format looks like so:
```json
{
	// assigns 10 Ignis, 1 Aer, 1 Cognito to `namespace:some_item`
	// replaces any aspects that could have been inferred from recipes, and will be used to infer aspects for other items
	"namespace:some_item": [
		"10*fire",
		"air",
		"mind"
	],
	
	// as above, but for every item in the tag `#namespace:bunch_of_items`
	"#namespace:bunch_of_items": [
		"12*water",
		"8*undead"
	],
	
	// adds 8 Perodio to all items in the tag `#namespace:drills`, in addition to aspects inferred from recipes
	// these aspects are *not* used to infer aspects for other items, so items crafted from these drills do not have Perodio
	"+#namespace:drills": [
		"8*mining"
	]
}
```

note that arcana progression depends on items with `aura` not being naturally obtainable.

## registry mappings

some mechanics use mappings between blocks, or mappings between items. each mechanic has a corresponding folder. filenames have no effect and can be used for organisation.
```json
{
	// mapping a registry entry to another registry entry
	"minecraft:dirt": "arcana:tainted_soil",
	// or a tag to a registry entry
	"#c:ores": "arcana:tainted_hollowed_ore"
}
```

### tainting, untainting

tainting or untainting of blocks uses block registry mappings in `data/<namespace>/arcana/taint_maps` and `data/<namespace>/arcana/untaint_maps`. these maps are asymmetric (i.e. X taints into Y, but Y untaints into Z) and neither is used to infer the other.

### transmutative and purifying enchantments

drops from mobs or blocks are modified by item registry mappings in `data/<namespace>/arcana/transmutative_maps` and `data/<namespace>/arcana/purifying_maps`.

## research

research definition JSONs are defined in `data/<namespace>/arcana/research`. filenames have no effect and can be used for organisation.

research definitions may define books, categories, entries, and puzzles. books defined in all files are processed before categories defined in any file, and so on.
```json
{
	// all optional
	"books": [
		// book definitions
	],
	"categories": [
		// category definitions
	],
	"entries": [
		// entry definitions
	],
	"puzzles": [
		// puzzle definitions
	]
}
```

### book definition

books have a key, but no other properties. textures are picked based on their key.
```json
{
	"key": "arcana:crimson_scraps"
}
```

### category definition

categories have a key, exist in a book, and have some visual properties.
```json
{
  "key": "arcana:auromancy",
  // references a book key
  "in": "arcana:arcanum",
  // any texture
  "icon": "arcana:research/auromancy_cat_icon.png",
  "name": "research.arcana.category.auromancy",
  "bg": "arcana:research/bg_flow.png",
  // optional entry key; if present, the entry must be complete before the category is visible
  "requires": "arcana:auromancy"
}
```

### entry definition

entries have various properties, but many are optional.

a skeleton research entry can be generated in-game by opening a research book, pressing F3 to turn on debug features, and ctrl-clicking a free space.

```json
{
  "key": "arcana:hungry_nodes",
  "name": "research.arcana.hungry_nodes",
  // optional
  "desc": "research.arcana.hungry_nodes.desc",
  // list of items or textures; both can be mixed freely
  // when multiple are specified, they will be cycled between by default; may be modified by meta data
  "icons": [
    "arcana:nodes/hungry",
    "arcana:research/treasure_hunting.png"
  ],
  // reference to a category key
  "category": "arcana:fundamentals",
  // optional
  // parent entries that must be completed before this one. if a parent is in the same category, an arrow will be displayed from the parent entry to this one by default
  "parents": [
    // another entry key
    "arcana:wand_foci",
    // specifying a section within the entry that must be completed
    "arcana:wand_foci@2",
    // specifying visual details of the arrow. if present, they must be defined in this order
    // "~" removes the visual entirely
    // "&" removes the arrowhead, and lightens the line. used for entries that are auto-unlocked together
    // "/" reverses the arrow's shape (e.g. going horizontally-then-vertically rather than vertically-then-horizontally)
    "~&/arcana:wand_foci"
  ],
  // optional
  // list of strings for miscellanious data. may be replaced with separate properties in the future
  "meta": [
    // causes this entry to be hidden until its parents are all completed
    // if the entry has no parents, it will not be visible until the player has been given progress on it via commands or code
    "hidden",
    // the shape of the background of this entry. can be "round_base" (used by auto-unlocked entries), "square_base" (default), "hexagon_base" (used by entries describing the world), and "spiky_base" (used by category root entries)
    // can also be "tmp_base" (used by placeholder entries), but this does not have customisable colors and should not be used by other mods
    "hexagon_base",
    // the color of the background of this entry, if it is not the default white. can be "yellow_base" or "purple_base"
    // can also be "no_base" to remove the base entirely
    "purple_base",
    // if the icon is a single animated texture, specifies how many frames the animation has
    "icon_frames:13",
    // causes the player to get a toast notification when this entry is completed
    "notify",
    // causes this entry to be impossible to unlock, available for placeholders
    "locked",
    // causes this entry to be available to progress if it has no parents, used by root entries in categories
    "root",
    // causes this entry to not display a title or category icon when opened. used by "scraps" entries, which are usually obtained without a book
    "untitled",
    // the amount of warp provided by this entry. if non-zero, the entry is also displayed as "Forbidden Knowledge" with an accompanying visual
    "warping:2",
    // causes all of the icons of this entry to be rendered on top of eachother, in order
    "stacked_icons",
    // causes the first and second icon to be displayed alongside eachother, with the second displayed smaller in the corner
    // if more than two are defined, icons after the first are cycled through
    "detail_icons"
  ],
  // position of the entry within the category. XY positions are displayed in reserch books after pressing F3
  "x": -6,
  "y": 0,
  // sections inside the entry, controlling visuals and progression
  "sections": [
    {
      // optional
      // requirements for progressing past this section
      "requirements": [
        // may be an item
        "arcana:arcane_crafting_table",
        // ...a tag
        "#arcana:aspect_crystals",
        // ...multiple of those
        "2*arcana:arcane_crafting_table",
        // ...or just require the *presence* of an item without consuming it
        "0*arcana:arcane_crafting_table",
        // ...a puzzle; puzzle id inside braces, with implicit arcana namespace
        "arcana::puzzle{hungry_nodes}",
        // ...an amount of XP
        "12*arcana::xp",
        // ...a number of unique foci cast. used by the focus pouch
        "3*arcana::foci_cast",
        // ...a number of unique (non-fieldwork) puzzles solved. used by research expertise/mastery
        "5*arcana::puzzles_completed"
        // custom requirement types may be provided by mods, which use the "namespace::path{data}" format
      ],
	  // one of the following types
	  
	  
	  // formatted text. an entry should start with one of these in order to have a title
      "type": "text",
      "content": "research.arcana.hungry_nodes.text",
      
      
      // an image displayed on an entry
      "type": "image",  
      "content": "arcana:textures/research/mnemonic_dropper_diagram.png",
      
      
      // a recipe of the given type. all of these have a common format specifying a recipe ID
      "type": "crafting",
      "type": "cooking",
      "type": "arcane_crafting",
      "type": "alchemy",
      "type": "infusion", // infusion or infusion enchantment
      "content": "arcana:alchemical_metals/alchemical_iron",
      
      
      // displays a wand interaction recipe
      "type": "wand_interaction",
      "input": "minecraft:crafting_table",
      "result": "arcana:arcane_crafting_table",
      
      
      // displays all Follow Me destinations in a tag
      // uses a translation key based on the tag's ID
      "type": "locators",  
	  "tag": "arcana:simple",
	  
	  
	  // displays all aspect combinations. has no further options
	  "type": "aspect_combos",
	  
	  
	  // displays all flux sources. has no further options
	  "type": "flux_stats",
	  
	  
	  // shows a preview of a banner pattern with its associated item
	  "type": "banner_pattern_preview",
	  "pattern_item": "arcana:eldritch_banner_pattern",
	  "pattern": "arcana:eldritch"
    }
  ],
  // optional
  // extra sections that can be unlocked via commands or code
  "addenda": [
    {
      // addenda keys are their own namespace, but it is recommended to use the entry's key as part of the name for organisation
      "key": "arcana:hungry_nodes/extra",
      "name": "research.arcana.hungry_nodes.addenda.extra.name",
      "sections": [
        // as above, but addenda sections should not contain requirements
      ]
    }
  ]
}
```

### puzzle definition

puzzles have a key, description, and type, which may come with its own data and visuals. not all puzzles are displayed or used in research books; arcana typically uses `fieldwork` puzzles to store progression (rather than advancements, as some other mods do).
```json
{
	"key": "arcana:flux_build_research",
	// translation key, used when hovering over the puzzle in research books or in research notes tooltips
	// some types have default tooltips, e.g. chemistry shows "Complete the Chemistry", but these are placeholder text and should be avoided
	"desc": "puzzle.arcana.fieldwork.flux_build",
	// one of the following types
	
	
	// can only be completed by commands or code
	"type": "fieldwork",
	
	
	// the "connect aspects on a hexagonal grid" minigame
	"type": "chemistry",
	// size of the grid. should not be larger than 4
	"size": 4,
	// the aspects on the edge of the grid
	"nodes": [
		"taint",
		"senses",
		"mind"
	]
}
```

## zones

zones consist of a "density provider", which decides where the zone shows up, as well as its visual effects. gameplay effects of zones is currently hardcoded. the format is likely to change in the future, but currently looks like so:
```json
{
	"density_provider": {
		// one of the following types
		
		// appears around infested blocks. has no customisation, used by the tainted zone
		// has a hardcoded sqrt easing
		"type": "infestation",
		
		
		// appears around nodes of the given type, used by the eldritch node zone
		"type": "node_proximity",
		"node_type": "arcana:eldritch",
		// distance in blocks to the node's centre
		"max_distance": 32,
		// an easing applied to the zone's density within the distance. e.g. if max_distance is 32, easing is "quad_in", and the player is 16 blocks away from the node, then the zone's density will be (16/32)*(16/32) = 0.25
		// one of: linear, quad_in, quad_out, quad_in_out, cube_in, cube_out, cube_in_out
		// quad_in_out is recommended
		"ease": "quad_in_out"
	},
	// visual effects
	"effects": {
		// each value specified here can either specify a value directly, or provide a per-effect easing and weight. e.g. both of these are valid
		// the color of the sky, in [r, g, b] format
		"sky_color": [1, 1, 1],
		"sky_color": {
			"target": [1, 1, 1],
			// scale applied to the zone's density. e.g. if max_effect is 0.5 and the zone's density here is 1, then the sky will only be 50% tinted
			"max_effect": 1,
			// same list of options as above, applied after any easings built-in to the density provider
			"ease": "linear"
		},
		// the color of fog
		"fog_color": [1, 1, 1],
		// scale applied to the distance of fog
		"fog_distance": 0.5,
		// tint applied to all lighting when the camera is in this zone. only partially implemented, and has a much stronger effect in already-dark conditions
		"light_color": [-0.1, -0.1, -0.1],
		// an ambient particle that spawns within this zone, with frequency proportional to the zone's density at the particle's location
		// same format as biome ambient particles
		"ambient_particle": {
			"options": {
				"type": "arcana:taint_spore"
			},
			// small values will still result in dense particles
			"probability": 0.03
		}
	}
}
```

## follow me destinations

internally called "locators", which specify an item ingredient (like with recipes) and a destination (location to go to). locator files are placed in `data/<namespace>/arcana/locator`. their filenames specify their ID, which may be referenced in tags (in `data/<namespace>/tags/arcana/locator`) which themselves are referenced in research entries. the format looks like so:
```json
{
	"input": {
		// any ingredient
		"item": "minecraft:basalt"
	},
	// whether the item is consumed in locating. optional, defaults to true
	"consumed": true,
	// research required to locate using this item. optional, not currently specified
	"required_research": "arcana:tmp/follow_me_focus@1",
	"destination": {
		// one of the following types
		
		// a biome, list of biomes, or biome tag
		"type": "biome",
		"biome": "minecraft:basalt_deltas",
		
		
		// a structure, list of structures, or structure tag
		// vanilla minecraft only uses structure tags for locating with e.g. eyes of ender
		"type": "structure",
		"structure": "minecraft:ancient_city",
		
		
		// only succeeds if the input is an exploration map, used in the Treasure Hunting research entry
		"type": "exploration_map_target",
		
		
		// targets a node. "new" nodes are ones that have not been drawn from by the player
		"type": "node",
		"only_new_nodes": false
	}
}
```
