# For Modpack Makers

Sonic Engineering works in any modpack. Every number is in the config, and every recipe can be changed with KubeJS or a datapack.

## Config: `config/sonic_engineering-common.toml`

| Section | Option | Default | Notes |
|---|---|---|---|
| `[generators]` | `harmonicDynamo` | 1024 |  |
| `[generators]` | `thunderResonator` | 8192 |  |
| `[generators]` | `quasarReactor` | 65536 |  |
| `[generators]` | `singularityHarmonizer` | 262144 |  |
| `[power]` | `cableRatePerTick` | 4,000,000 | FE per tick a Resonance Cable network can move from one source |
| `[power]` | `transmitterRatePerSecond` | 100,000,000 | FE per second a Player Transmitter sends to its player |
| `[power]` | `fusionPerTick` | 4000 | FE per tick each Fusion Core uses while fusing |
| `[tools]` | `capacity` | 25,000,000 |  |
| `[tools]` | `costMultiplier` | 1.0 | Multiplies the FE every tool action costs |
| `[jetpack]` | `capacity` | 50,000,000 |  |
| `[jetpack]` | `costPerTick` | 400 | FE per tick of flight at speed 1x |
| `[jetpack]` | `speedScale` | 1.0 | Multiplies every speed level |
| `[armor]` | `capacity` | 20,000,000 |  |
| `[armor]` | `fePerDamage` | 1000 | FE spent per point of damage the shield absorbs |
| `[armor]` | `shieldPerPiece` | 0.18 | Share of incoming damage each charged piece absorbs |
| `[gadgets]` | `resonanceCellCapacity` | 10,000,000 |  |
| `[gadgets]` | `stellarCellCapacity` | 250,000,000 |  |
| `[gadgets]` | `magnetRange` | 8 |  |

## Recipe types

`crushing`, `pressing`, `sawing`, `compressing`, `centrifuging`, `smelting`, `alloying`, `crystallizing`, `fusing`, `infusing`

Every machine recipe uses one JSON format:

```json
{
  "type": "sonic_engineering:crushing",
  "inputs":  [ { "ingredient": "minecraft:cobblestone", "count": 1 } ],
  "outputs": [ { "result": { "id": "minecraft:gravel", "count": 1 }, "chance": 1.0 },
               { "result": { "id": "minecraft:flint", "count": 1 }, "chance": 0.25 } ],
  "time": 80
}
```

- `ingredient` is an item id or a tag (`#c:ores/iron`).
- `inputs`: 1 item (alloying 2, fusing up to 4, infusing: base item + essence item). `count` 1 to 64.
- `outputs`: 1 or 2, `chance` from 0 to 1.
- `time` in ticks (20 = 1 second).
- Recipe ids look like `sonic_engineering:crushing/iron_ore`. Turn on advanced tooltips (F3 + H) to see them in JEI.

## KubeJS

Every machine recipe is a normal recipe, and the mod ships KubeJS recipe schemas, so all of these work:
`event.remove({ id | type | output | input })`, `event.replaceInput`, `event.replaceOutput`, `event.custom({...})` and the short form
`event.recipes.sonic_engineering.<type>(outputs, inputs, time)`.

Put the script in `kubejs/server_scripts/` and run `/reload`. This example is also created in
`config/sonic_engineering/datapack/examples/kubejs_example.js`:

```js
// Sonic Engineering - KubeJS example
// Copy this file to kubejs/server_scripts/ and run /reload. Every Sonic Engineering machine recipe is a normal
// datapack recipe, so KubeJS can remove, replace or add them like any other recipe.
//
// Recipe types: sonic_engineering:crushing, pressing, sawing, compressing, centrifuging, smelting, alloying,
//               crystallizing, fusing, infusing
// Recipe ids:   sonic_engineering:<type>/<name>   (see them in JEI with advanced tooltips, or /kubejs dump_recipes)

ServerEvents.recipes(event => {

  // ---- remove ---------------------------------------------------------------
  event.remove({ id: 'sonic_engineering:crushing/blaze_rod' })            // one recipe
  // event.remove({ type: 'sonic_engineering:sawing' })                   // every recipe of a machine
  // event.remove({ output: 'sonic_engineering:harmonic_steel_ingot' })   // everything that makes an item
  // event.remove({ input: 'minecraft:iron_ore' })                        // everything that uses an item

  // ---- add ------------------------------------------------------------------
  // inputs: 1 item (alloying 2, fusing up to 4, infusing: base + essence)
  // outputs: 1 or 2, chance 0..1      time: ticks (20 = 1 second)
  // "ingredient" can be an item id or a tag: '#c:ores/iron'
  event.custom({
    type: 'sonic_engineering:crushing',
    inputs: [{ ingredient: 'minecraft:dirt', count: 1 }],
    outputs: [
      { result: { id: 'minecraft:clay_ball', count: 2 }, chance: 1.0 },
      { result: { id: 'minecraft:flint', count: 1 }, chance: 0.1 }
    ],
    time: 100
  }).id('mypack:crushing/dirt_to_clay')

  event.custom({
    type: 'sonic_engineering:alloying',
    inputs: [{ ingredient: 'minecraft:copper_ingot', count: 3 }, { ingredient: 'minecraft:gold_ingot', count: 1 }],
    outputs: [{ result: { id: 'minecraft:amethyst_shard', count: 4 } }],
    time: 200
  }).id('mypack:alloying/copper_gold')

  event.custom({
    type: 'sonic_engineering:fusing',
    inputs: [
      { ingredient: 'minecraft:diamond' }, { ingredient: 'minecraft:emerald' },
      { ingredient: 'minecraft:nether_star' }, { ingredient: '#c:ingots/gold', count: 4 }
    ],
    outputs: [{ result: { id: 'minecraft:beacon', count: 1 } }],
    time: 400
  }).id('mypack:fusing/beacon')

  // short form (needs KubeJS; outputs first, then inputs, then time):
  event.recipes.sonic_engineering.pressing(
    [{ result: '2x minecraft:paper' }],
    [{ ingredient: 'minecraft:sugar_cane', count: 3 }],
    60
  ).id('mypack:pressing/paper')

  // swap an ingredient in every Sonic Engineering recipe
  // event.replaceInput({ mod: 'sonic_engineering' }, 'minecraft:redstone', 'minecraft:glowstone_dust')

  // ---- replace: remove the old one, add yours with any id -------------------
  event.remove({ id: 'sonic_engineering:infusing/blaze_rod' })
  event.custom({
    type: 'sonic_engineering:infusing',
    inputs: [{ ingredient: 'minecraft:stick' }, { ingredient: 'minecraft:blaze_powder', count: 10 }],
    outputs: [{ result: { id: 'minecraft:blaze_rod' } }],
    time: 60
  }).id('mypack:infusing/cheaper_blaze_rod')

  // Crafting-table recipes of Sonic Engineering items are vanilla recipes: use event.shaped / event.shapeless
  // and event.remove({ output: 'sonic_engineering:...' }) as usual.
})

```

## Datapack (no KubeJS)

`config/sonic_engineering/datapack` is loaded as an always-on datapack in every world, single player and servers.

```text
Sonic Engineering - config datapack
=================================
This folder is loaded as an always-on datapack in every world (single player and servers).
Use it to add, replace or remove Sonic Engineering recipes without KubeJS. Run /reload in game after changes.

Where files go
  data/<any namespace>/recipe/<name>.json      new recipes (use your own namespace, e.g. data/mypack/recipe/...)
  data/sonic_engineering/recipe/<same path>.json  replaces a built-in recipe with the same path

Machine recipe format (crushing, pressing, sawing, compressing, centrifuging, alloying, crystallizing, fusing)
  {
    "type": "sonic_engineering:crushing",
    "inputs":  [ {"ingredient": "minecraft:cobblestone", "count": 1} ],
    "outputs": [ {"result": {"id": "minecraft:gravel", "count": 1}, "chance": 1.0},
                 {"result": {"id": "minecraft:flint", "count": 1}, "chance": 0.25} ],
    "time": 80
  }
  - "ingredient" is an item id or a tag ("#c:ores/iron").
  - inputs: 1 (2 for alloying, up to 4 for fusing). outputs: 1 or 2, chance from 0 to 1. time is in ticks (20 = 1 second).
  - Fusing recipes run between two Fusion Arrays: the items are thrown into the gap between the cores.

Remove a built-in recipe
  Create a file with the same path under data/sonic_engineering/recipe/ containing:
  { "neoforge:conditions": [ { "type": "neoforge:false" } ] }

Turn off ore generation
  Replace data/sonic_engineering/neoforge/biome_modifier/ores_overworld.json (or ores_nether, ores_end, fr_ores_ground,
  fr_ores_nether, fr_ores_end) with: { "type": "neoforge:none" }

Numbers (generator output, cable and transmitter speed, tool/jetpack/armor capacity, costs, magnet range)
  are in config/sonic_engineering-common.toml.

The examples folder is NOT loaded; copy a file from it into data/... to use it.

```

### Turn off ore generation

Replace `data/sonic_engineering/neoforge/biome_modifier/ores_overworld.json` (or `ores_nether`, `ores_end`, `fr_ores_ground`,
`fr_ores_nether`, `fr_ores_end`) with:

```json
{ "type": "neoforge:none" }
```

## Generator fuels

Fuels are listed on [Generators](power/generators.md). Generator output is set in the config (`[generators]`).

## Compatibility

- **Energy**: Resonance is Forge Energy. Collectors, generators, batteries and cables connect to other mods' energy blocks, and machines accept FE from them.
- **Items and fluids**: machines expose their slots and tanks to pipes, hoppers and other mods, following the side settings.
- **JEI**: every machine recipe, Fusion and Infusing have their own categories.
- **Curios**: the Jetpack can be worn in the Back slot.
- **Fractured Realms**: extra recipes and ores in its worlds, only when it is installed.
