# Generators

Generators make FE on their own, push it into cables and feed machines within 16 blocks wirelessly, like a Collector.
They also recharge Resonance tools and the Jetpack.

!!! info "Every generator needs sound"
    A generator only runs while it hears sounds within 16 blocks. Each sound keeps it going for a few seconds (louder and closer = longer, up to 20 s).
    Put a War Drum, Gong, Wind Chime, Seismic Thumper or Vibration Turbine next to it. Fuel is only used while it runs.

| Generator | FE/t | Fuel | Coolant |
|---|---|---|---|
| <span class="chip" title="Harmonic Dynamo"><img src="../img/sonic_engineering__harmonic_dynamo.png" width="32" height="32" alt="">Harmonic Dynamo</span> | 1,024 | none | Water |
| <span class="chip" title="Thunder Resonator"><img src="../img/sonic_engineering__thunder_resonator.png" width="32" height="32" alt="">Thunder Resonator</span> | 8,192 | yes | Water |
| <span class="chip" title="Quasar Reactor"><img src="../img/sonic_engineering__quasar_reactor.png" width="32" height="32" alt="">Quasar Reactor</span> | 65,536 | yes | Lava |
| <span class="chip" title="Singularity Harmonizer"><img src="../img/sonic_engineering__singularity_harmonizer.png" width="32" height="32" alt="">Singularity Harmonizer</span> | 262,144 | yes | Lava |
| <span class="chip" title="Inferno Resonance Core"><img src="../img/sonic_engineering__inferno_resonance_core.png" width="32" height="32" alt="">Inferno Resonance Core</span> | 1,048,576 | heat | - |

Generator output can be changed in the config (`[generators]` section).

## Harmonic Dynamo

<img class="hero" src="../img/sonic_engineering__harmonic_dynamo.png" width="64" height="64" align="left" alt="">Generator. Runs while it hears sound (16 blocks). No fuel.

**Output:** 1,024 FE/t · **Stores:** 2,000,000 FE · **Range:** 16 blocks · **Needs:** Water, 2 mB/t (16,000 mB tank)

A sealed dynamo that hums a single endless note and turns it into power. Makes 1,024 FE/t with no fuel. Pushes its power into cables and feeds machines within 16 blocks wirelessly, like a Collector. It also recharges Resonance tools and the Jetpack. Like every Sonic Engineering power source it needs sound: it only runs while it hears sounds within 16 blocks, and each sound keeps it going for a few seconds (louder and closer = longer, up to 20 s). Put a War Drum, Gong, Wind Chime, Thumper or Turbine next to it to keep it running; fuel is only used while it runs. It also needs water: right-click it with a water bucket or pipe it in (tank 16,000 mB).


**Recipe**

<table class="craft"><tr><td><img src="../img/sonic_engineering__resonite_plate.png" width="32" height="32" title="Any Resonite Plate" alt=""></td><td><img src="../img/sonic_engineering__resonance_coil.png" width="32" height="32" title="Resonance Coil" alt=""></td><td><img src="../img/sonic_engineering__resonite_plate.png" width="32" height="32" title="Any Resonite Plate" alt=""></td><td></td><td></td></tr><tr><td><img src="../img/sonic_engineering__sonic_circuit.png" width="32" height="32" title="Sonic Circuit" alt=""></td><td><img src="../img/sonic_engineering__machine_casing.png" width="32" height="32" title="Machine Casing" alt=""></td><td><img src="../img/sonic_engineering__sonic_circuit.png" width="32" height="32" title="Sonic Circuit" alt=""></td><td class="arrow">→</td><td class="res"><img src="../img/sonic_engineering__harmonic_dynamo.png" width="48" height="48" alt=""></td></tr><tr><td><img src="../img/sonic_engineering__resonite_plate.png" width="32" height="32" title="Any Resonite Plate" alt=""></td><td><img src="../img/sonic_engineering__resonance_coil.png" width="32" height="32" title="Resonance Coil" alt=""></td><td><img src="../img/sonic_engineering__resonite_plate.png" width="32" height="32" title="Any Resonite Plate" alt=""></td><td></td><td></td></tr></table>
<p class="legend"><span class="chip" title="Any Resonite Plate"><img src="../img/sonic_engineering__resonite_plate.png" width="20" height="20" alt="">Any Resonite Plate</span> <span class="chip" title="Machine Casing"><img src="../img/sonic_engineering__machine_casing.png" width="20" height="20" alt="">Machine Casing</span> <span class="chip" title="Resonance Coil"><img src="../img/sonic_engineering__resonance_coil.png" width="20" height="20" alt="">Resonance Coil</span> <span class="chip" title="Sonic Circuit"><img src="../img/sonic_engineering__sonic_circuit.png" width="20" height="20" alt="">Sonic Circuit</span></p>

## Thunder Resonator

<img class="hero" src="../img/sonic_engineering__thunder_resonator.png" width="64" height="64" align="left" alt="">Generator. Runs while it hears sound; burns Voltite or Blazonite.

**Output:** 8,192 FE/t · **Stores:** 20,000,000 FE · **Range:** 16 blocks · **Needs:** Water, 10 mB/t (16,000 mB tank)

Burns Voltite and Blazonite into thunderclaps trapped in a glass coil. Makes 8,192 FE/t while it has fuel. Pushes its power into cables and feeds machines within 16 blocks wirelessly, like a Collector. It also recharges Resonance tools and the Jetpack. Like every Sonic Engineering power source it needs sound: it only runs while it hears sounds within 16 blocks, and each sound keeps it going for a few seconds (louder and closer = longer, up to 20 s). Put a War Drum, Gong, Wind Chime, Thumper or Turbine next to it to keep it running; fuel is only used while it runs. It also needs water: right-click it with a water bucket or pipe it in (tank 16,000 mB).

| Fuel | Burns for | Total power |
|---|---|---|
| <span class="chip" title="Voltite Crystal"><img src="../img/sonic_engineering__voltite_crystal.png" width="32" height="32" alt="">Voltite Crystal</span> | 80 s | 13,107,200 FE |
| <span class="chip" title="Blazonite Shard"><img src="../img/sonic_engineering__blazonite_shard.png" width="32" height="32" alt="">Blazonite Shard</span> | 40 s | 6,553,600 FE |
| <span class="chip" title="Block of Voltite"><img src="../img/sonic_engineering__voltite_block.png" width="32" height="32" alt="">Block of Voltite</span> | 800 s | 131,072,000 FE |
| <span class="chip" title="Blazonite Dust"><img src="../img/sonic_engineering__blazonite_dust.png" width="32" height="32" alt="">Blazonite Dust</span> | 20 s | 3,276,800 FE |

**Recipe**

<table class="craft"><tr><td><img src="../img/sonic_engineering__voltite_crystal.png" width="32" height="32" title="Any Voltite Gem" alt=""></td><td><img src="../img/sonic_engineering__resonance_coil.png" width="32" height="32" title="Resonance Coil" alt=""></td><td><img src="../img/sonic_engineering__voltite_crystal.png" width="32" height="32" title="Any Voltite Gem" alt=""></td><td></td><td></td></tr><tr><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td><img src="../img/sonic_engineering__harmonic_dynamo.png" width="32" height="32" title="Harmonic Dynamo" alt=""></td><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td class="arrow">→</td><td class="res"><img src="../img/sonic_engineering__thunder_resonator.png" width="48" height="48" alt=""></td></tr><tr><td><img src="../img/sonic_engineering__voltite_crystal.png" width="32" height="32" title="Any Voltite Gem" alt=""></td><td><img src="../img/sonic_engineering__resonance_coil.png" width="32" height="32" title="Resonance Coil" alt=""></td><td><img src="../img/sonic_engineering__voltite_crystal.png" width="32" height="32" title="Any Voltite Gem" alt=""></td><td></td><td></td></tr></table>
<p class="legend"><span class="chip" title="Any Voltite Gem"><img src="../img/sonic_engineering__voltite_crystal.png" width="20" height="20" alt="">Any Voltite Gem</span> <span class="chip" title="Harmonic Dynamo"><img src="../img/sonic_engineering__harmonic_dynamo.png" width="20" height="20" alt="">Harmonic Dynamo</span> <span class="chip" title="Quantum Circuit"><img src="../img/sonic_engineering__quantum_circuit.png" width="20" height="20" alt="">Quantum Circuit</span> <span class="chip" title="Resonance Coil"><img src="../img/sonic_engineering__resonance_coil.png" width="20" height="20" alt="">Resonance Coil</span></p>

## Quasar Reactor

<img class="hero" src="../img/sonic_engineering__quasar_reactor.png" width="64" height="64" align="left" alt="">Generator. Runs while it hears sound; burns Stellarite or Stellar Fuel Cells.

**Output:** 65,536 FE/t · **Stores:** 200,000,000 FE · **Range:** 16 blocks · **Needs:** Lava, 10 mB/t (16,000 mB tank)

A tiny star held between three rings. Feed it Stellarite Shards or Stellar Fuel Cells for 65,536 FE/t. Pushes its power into cables and feeds machines within 16 blocks wirelessly, like a Collector. It also recharges Resonance tools and the Jetpack. Like every Sonic Engineering power source it needs sound: it only runs while it hears sounds within 16 blocks, and each sound keeps it going for a few seconds (louder and closer = longer, up to 20 s). Put a War Drum, Gong, Wind Chime, Thumper or Turbine next to it to keep it running; fuel is only used while it runs. It also needs lava: right-click it with a lava bucket or pipe it in (tank 16,000 mB).

| Fuel | Burns for | Total power |
|---|---|---|
| <span class="chip" title="Stellarite Shard"><img src="../img/sonic_engineering__stellarite_shard.png" width="32" height="32" alt="">Stellarite Shard</span> | 40 s | 52,428,800 FE |
| <span class="chip" title="Stellar Fuel Cell"><img src="../img/sonic_engineering__stellar_fuel_cell.png" width="32" height="32" alt="">Stellar Fuel Cell</span> | 400 s | 524,288,000 FE |
| <span class="chip" title="Block of Stellarite"><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" alt="">Block of Stellarite</span> | 400 s | 524,288,000 FE |

**Recipe**

<table class="craft"><tr><td><img src="../img/sonic_engineering__stellarite_ingot.png" width="32" height="32" title="Any Stellarite Ingot" alt=""></td><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td><img src="../img/sonic_engineering__stellarite_ingot.png" width="32" height="32" title="Any Stellarite Ingot" alt=""></td><td></td><td></td></tr><tr><td><img src="../img/sonic_engineering__stellar_fuel_cell.png" width="32" height="32" title="Stellar Fuel Cell" alt=""></td><td><img src="../img/sonic_engineering__thunder_resonator.png" width="32" height="32" title="Thunder Resonator" alt=""></td><td><img src="../img/sonic_engineering__stellar_fuel_cell.png" width="32" height="32" title="Stellar Fuel Cell" alt=""></td><td class="arrow">→</td><td class="res"><img src="../img/sonic_engineering__quasar_reactor.png" width="48" height="48" alt=""></td></tr><tr><td><img src="../img/sonic_engineering__stellarite_ingot.png" width="32" height="32" title="Any Stellarite Ingot" alt=""></td><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td><img src="../img/sonic_engineering__stellarite_ingot.png" width="32" height="32" title="Any Stellarite Ingot" alt=""></td><td></td><td></td></tr></table>
<p class="legend"><span class="chip" title="Any Stellarite Ingot"><img src="../img/sonic_engineering__stellarite_ingot.png" width="20" height="20" alt="">Any Stellarite Ingot</span> <span class="chip" title="Quantum Circuit"><img src="../img/sonic_engineering__quantum_circuit.png" width="20" height="20" alt="">Quantum Circuit</span> <span class="chip" title="Stellar Fuel Cell"><img src="../img/sonic_engineering__stellar_fuel_cell.png" width="20" height="20" alt="">Stellar Fuel Cell</span> <span class="chip" title="Thunder Resonator"><img src="../img/sonic_engineering__thunder_resonator.png" width="20" height="20" alt="">Thunder Resonator</span></p>

## Singularity Harmonizer

<img class="hero" src="../img/sonic_engineering__singularity_harmonizer.png" width="64" height="64" align="left" alt="">Strongest generator. Runs while it hears sound; burns Stellar Fuel Cells or Harmonic Singularities.

**Output:** 262,144 FE/t · **Stores:** 2,000,000,000 FE · **Range:** 16 blocks · **Needs:** Lava, 25 mB/t (16,000 mB tank)

The final source: a singularity singing in perfect harmony. Makes 262,144 FE/t while it has fuel (Stellar Fuel Cells, Stellarite Blocks or a Harmonic Singularity). Pushes its power into cables and feeds machines within 16 blocks wirelessly, like a Collector. It also recharges Resonance tools and the Jetpack. Like every Sonic Engineering power source it needs sound: it only runs while it hears sounds within 16 blocks, and each sound keeps it going for a few seconds (louder and closer = longer, up to 20 s). Put a War Drum, Gong, Wind Chime, Thumper or Turbine next to it to keep it running; fuel is only used while it runs. It also needs lava: right-click it with a lava bucket or pipe it in (tank 16,000 mB).

| Fuel | Burns for | Total power |
|---|---|---|
| <span class="chip" title="Stellar Fuel Cell"><img src="../img/sonic_engineering__stellar_fuel_cell.png" width="32" height="32" alt="">Stellar Fuel Cell</span> | 200 s | 1,048,576,000 FE |
| <span class="chip" title="Block of Stellarite"><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" alt="">Block of Stellarite</span> | 200 s | 1,048,576,000 FE |
| <span class="chip" title="Harmonic Singularity"><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" alt="">Harmonic Singularity</span> | 3600 s | 18,874,368,000 FE |

**Recipe**

<table class="craft"><tr><td><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" title="Block of Stellarite" alt=""></td><td><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" title="Harmonic Singularity" alt=""></td><td><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" title="Block of Stellarite" alt=""></td><td></td><td></td></tr><tr><td><img src="../img/sonic_engineering__quasar_reactor.png" width="32" height="32" title="Quasar Reactor" alt=""></td><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td><img src="../img/sonic_engineering__quasar_reactor.png" width="32" height="32" title="Quasar Reactor" alt=""></td><td class="arrow">→</td><td class="res"><img src="../img/sonic_engineering__singularity_harmonizer.png" width="48" height="48" alt=""></td></tr><tr><td><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" title="Block of Stellarite" alt=""></td><td><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" title="Harmonic Singularity" alt=""></td><td><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" title="Block of Stellarite" alt=""></td><td></td><td></td></tr></table>
<p class="legend"><span class="chip" title="Harmonic Singularity"><img src="../img/sonic_engineering__harmonic_singularity.png" width="20" height="20" alt="">Harmonic Singularity</span> <span class="chip" title="Quantum Circuit"><img src="../img/sonic_engineering__quantum_circuit.png" width="20" height="20" alt="">Quantum Circuit</span> <span class="chip" title="Quasar Reactor"><img src="../img/sonic_engineering__quasar_reactor.png" width="20" height="20" alt="">Quasar Reactor</span> <span class="chip" title="Block of Stellarite"><img src="../img/sonic_engineering__stellarite_block.png" width="20" height="20" alt="">Block of Stellarite</span></p>

## Inferno Resonance Core

<img class="hero" src="../img/sonic_engineering__inferno_resonance_core.png" width="64" height="64" align="left" alt="">The strongest source: needs heat and sound. Lava, magma, fire or lit campfires under it (3x3) and beside it.

**Output:** 1,048,576 FE/t · **Stores:** 8,000,000,000 FE · **Range:** 16 blocks

A molten heart that sings when it is hot. It needs heat AND sound: lava, magma blocks, fire or lit campfires under it (3x3) and beside it give heat, up to 8. At full heat it makes 1,048,576 FE/t, the most of any source. Pushes its power into cables and feeds machines within 16 blocks wirelessly, like a Collector. It also recharges Resonance tools and the Jetpack.


**Recipe**

<table class="craft"><tr><td><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" title="Harmonic Singularity" alt=""></td><td><img src="../img/sonic_engineering__singularity_harmonizer.png" width="32" height="32" title="Singularity Harmonizer" alt=""></td><td><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" title="Harmonic Singularity" alt=""></td><td></td><td></td></tr><tr><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td><img src="../img/sonic_engineering__stellarite_block.png" width="32" height="32" title="Block of Stellarite" alt=""></td><td><img src="../img/sonic_engineering__quantum_circuit.png" width="32" height="32" title="Quantum Circuit" alt=""></td><td class="arrow">→</td><td class="res"><img src="../img/sonic_engineering__inferno_resonance_core.png" width="48" height="48" alt=""></td></tr><tr><td><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" title="Harmonic Singularity" alt=""></td><td><img src="../img/sonic_engineering__singularity_harmonizer.png" width="32" height="32" title="Singularity Harmonizer" alt=""></td><td><img src="../img/sonic_engineering__harmonic_singularity.png" width="32" height="32" title="Harmonic Singularity" alt=""></td><td></td><td></td></tr></table>
<p class="legend"><span class="chip" title="Harmonic Singularity"><img src="../img/sonic_engineering__harmonic_singularity.png" width="20" height="20" alt="">Harmonic Singularity</span> <span class="chip" title="Quantum Circuit"><img src="../img/sonic_engineering__quantum_circuit.png" width="20" height="20" alt="">Quantum Circuit</span> <span class="chip" title="Singularity Harmonizer"><img src="../img/sonic_engineering__singularity_harmonizer.png" width="20" height="20" alt="">Singularity Harmonizer</span> <span class="chip" title="Block of Stellarite"><img src="../img/sonic_engineering__stellarite_block.png" width="20" height="20" alt="">Block of Stellarite</span></p>



### Inferno heat

Lava, magma blocks, fire or lit campfires **under** the core (3x3) and **beside** it give heat, up to 8. Output scales with heat; at full heat it makes 1,048,576 FE/t.
