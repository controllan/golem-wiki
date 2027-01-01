---
title: Voltworks (technology)
---

# Voltworks (technology)

[All plugins](index.md)

A technology mod in vanilla style: ore processing, power, pipes, reactors and powered gear, about 1,200 items.

**Every recipe is in the in-game guide:** `/vw` opens it, `/vw guide <name>` searches, right-click an item to see its uses. They are also in `/recipes`.

## Getting started

1. Mine. Copper ore and stone also give tin and zinc, iron ore gives nickel, osmium and lead, deep ores give the rest. Silk touch gives nothing extra.
2. Craft a Clay Kiln to smelt the new ores with coal.
3. Make tin plates, a Basic Circuit and a Basic Casing, then a Coal Generator, cables and a Crusher.
4. Grow into ore multiplication (up to five ingots from one raw ore), factories, solar and wind power, and the reactors.

Hoppers do not feed machines. Use item conduits: they take from machine outputs and from containers stood on them, and fill machine inputs and the containers beside them. Pipes carry fluids and gases, cables carry charge. Machines that touch pass charge and fluids without cables.

## Multiblocks

The controller sits in a side wall. Insides are at most 9 blocks across.

| Machine | Walls | Inside |
|---|---|---|
| Fission reactor | reactor casing or glass, any box | fuel assemblies; control rods on top of them |
| Steam turbine | turbine casing or reactor glass | a column of turbine rotors topped by a turbine coil |
| Fusion reactor | fusion frame or reactor glass, 3×3×3 inside | one fusion core and nothing else |
| Evaporation tower | evaporation casing or glass, 2×2 inside, open top, two or more high | nothing |

A fission reactor burns fissile fuel and boils water into steam for the turbine. Without water it heats, takes damage and melts down: an explosion, and radiation for about 30 minutes. A hazmat suit or a full exosuit keeps radiation out. A fusion reactor is lit once from 20M ⚡ of stored charge and burns deuterium-tritium fuel.

## Machines

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/kiln.png" width="32" alt=""> | Clay Kiln | Smelts dusts and raw ores with coal. Needs no power. |
| <img src="assets/icons/voltworks/electric_furnace.png" width="32" alt=""> | Electric Furnace | Smelts anything a furnace can, and metal dusts. |
| <img src="assets/icons/voltworks/crusher.png" width="32" alt=""> | Crusher | Grinds ore, ingots and stone to dust. |
| <img src="assets/icons/voltworks/enrichment_chamber.png" width="32" alt=""> | Enrichment Chamber | Doubles raw ore into dust. |
| <img src="assets/icons/voltworks/press.png" width="32" alt=""> | Press | Presses ingots into plates and dense plates. |
| <img src="assets/icons/voltworks/lathe.png" width="32" alt=""> | Lathe | Turns ingots into rods, and rods into bolts. |
| <img src="assets/icons/voltworks/wire_mill.png" width="32" alt=""> | Wire Mill | Draws plates into wire. |
| <img src="assets/icons/voltworks/alloy_smelter.png" width="32" alt=""> | Alloy Smelter | Melts two materials into an alloy. |
| <img src="assets/icons/voltworks/sawmill.png" width="32" alt=""> | Sawmill | Saws logs into more planks, with sawdust. |
| <img src="assets/icons/voltworks/biomass_crusher.png" width="32" alt=""> | Biomass Crusher | Crushes plants into biomass. |
| <img src="assets/icons/voltworks/recycler.png" width="32" alt=""> | Recycler | Breaks old parts back into dust. |
| <img src="assets/icons/voltworks/electric_pump.png" width="32" alt=""> | Electric Pump | Draws water or lava from the source block below it. |
| <img src="assets/icons/voltworks/electrolyzer.png" width="32" alt=""> | Electrolyzer | Splits water, brine and heavy water into gases. |
| <img src="assets/icons/voltworks/heavy_water_plant.png" width="32" alt=""> | Heavy Water Plant | Sifts the heavy water out of water, for fusion fuel. |
| <img src="assets/icons/voltworks/purifier.png" width="32" alt=""> | Purifier | Uses oxygen to turn ore into three clumps. |
| <img src="assets/icons/voltworks/injector.png" width="32" alt=""> | Injector | Uses hydrogen chloride to turn ore into four shards. |
| <img src="assets/icons/voltworks/dissolver.png" width="32" alt=""> | Dissolver | Dissolves raw ore in sulfuric acid into a slurry. |
| <img src="assets/icons/voltworks/washer.png" width="32" alt=""> | Washer | Washes a slurry clean with water. |
| <img src="assets/icons/voltworks/crystallizer.png" width="32" alt=""> | Crystallizer | Grows ore crystals from clean slurry. |
| <img src="assets/icons/voltworks/chemical_oxidizer.png" width="32" alt=""> | Chemical Oxidizer | Turns solids into gases. |
| <img src="assets/icons/voltworks/chemical_mixer.png" width="32" alt=""> | Chemical Mixer | Joins two gases or fluids into one. |
| <img src="assets/icons/voltworks/polymer_press.png" width="32" alt=""> | Polymer Press | Turns gases and fluids into rubber and plastic. |
| <img src="assets/icons/voltworks/centrifuge.png" width="32" alt=""> | Centrifuge | Spins fuel out of uranium gas. |
| <img src="assets/icons/voltworks/irradiator.png" width="32" alt=""> | Irradiator | Breeds plutonium and polonium from reactor waste. |
| <img src="assets/icons/voltworks/quarry.png" width="32" alt=""> | Quarry | Draws ore from the deep rock, slowly, for a lot of charge. |
| <img src="assets/icons/voltworks/charging_station.png" width="32" alt=""> | Charging Station | Charges tools, tablets and suits. |
| <img src="assets/icons/voltworks/advanced_electric_furnace_factory.png" width="32" alt=""> | Advanced Electric Furnace Factory | A Electric Furnace that does 3 at once. |
| <img src="assets/icons/voltworks/elite_electric_furnace_factory.png" width="32" alt=""> | Elite Electric Furnace Factory | A Electric Furnace that does 5 at once. |
| <img src="assets/icons/voltworks/ultimate_electric_furnace_factory.png" width="32" alt=""> | Ultimate Electric Furnace Factory | A Electric Furnace that does 7 at once. |
| <img src="assets/icons/voltworks/advanced_crusher_factory.png" width="32" alt=""> | Advanced Crusher Factory | A Crusher that does 3 at once. |
| <img src="assets/icons/voltworks/elite_crusher_factory.png" width="32" alt=""> | Elite Crusher Factory | A Crusher that does 5 at once. |
| <img src="assets/icons/voltworks/ultimate_crusher_factory.png" width="32" alt=""> | Ultimate Crusher Factory | A Crusher that does 7 at once. |
| <img src="assets/icons/voltworks/advanced_enrichment_chamber_factory.png" width="32" alt=""> | Advanced Enrichment Chamber Factory | A Enrichment Chamber that does 3 at once. |
| <img src="assets/icons/voltworks/elite_enrichment_chamber_factory.png" width="32" alt=""> | Elite Enrichment Chamber Factory | A Enrichment Chamber that does 5 at once. |
| <img src="assets/icons/voltworks/ultimate_enrichment_chamber_factory.png" width="32" alt=""> | Ultimate Enrichment Chamber Factory | A Enrichment Chamber that does 7 at once. |
| <img src="assets/icons/voltworks/advanced_press_factory.png" width="32" alt=""> | Advanced Press Factory | A Press that does 3 at once. |
| <img src="assets/icons/voltworks/elite_press_factory.png" width="32" alt=""> | Elite Press Factory | A Press that does 5 at once. |
| <img src="assets/icons/voltworks/ultimate_press_factory.png" width="32" alt=""> | Ultimate Press Factory | A Press that does 7 at once. |

## Generators

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/coal_generator.png" width="32" alt=""> | Coal Generator | Burns coal and wood into charge. 40 ⚡/t. |
| <img src="assets/icons/voltworks/heat_generator.png" width="32" alt=""> | Heat Generator | Burns lava from its tank. More beside lava. 60 ⚡/t. |
| <img src="assets/icons/voltworks/bio_generator.png" width="32" alt=""> | Bio Generator | Burns biofuel, or biomass. 50 ⚡/t. |
| <img src="assets/icons/voltworks/gas_generator.png" width="32" alt=""> | Gas Generator | Burns hydrogen or ethene. 200 ⚡/t. |
| <img src="assets/icons/voltworks/solar_panel.png" width="32" alt=""> | Solar Panel | Makes 10 ⚡/t in daylight under open sky. |
| <img src="assets/icons/voltworks/advanced_solar_panel.png" width="32" alt=""> | Advanced Solar Panel | Makes 60 ⚡/t in daylight under open sky. |
| <img src="assets/icons/voltworks/ultimate_solar_panel.png" width="32" alt=""> | Ultimate Solar Panel | Makes 400 ⚡/t in daylight, and a tenth at night. |
| <img src="assets/icons/voltworks/wind_generator.png" width="32" alt=""> | Wind Generator | Needs open sky. Makes more the higher it stands, up to 320 ⚡/t. |
| <img src="assets/icons/voltworks/water_mill.png" width="32" alt=""> | Water Mill | Makes 8 ⚡/t for each side touching water. |

## Storage

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/basic_battery.png" width="32" alt=""> | Basic Battery | Stores 400000 ⚡. The charge slot fills items. |
| <img src="assets/icons/voltworks/basic_tank.png" width="32" alt=""> | Basic Tank | Holds 16 buckets of one fluid or gas. |
| <img src="assets/icons/voltworks/advanced_battery.png" width="32" alt=""> | Advanced Battery | Stores 1600000 ⚡. The charge slot fills items. |
| <img src="assets/icons/voltworks/advanced_tank.png" width="32" alt=""> | Advanced Tank | Holds 64 buckets of one fluid or gas. |
| <img src="assets/icons/voltworks/elite_battery.png" width="32" alt=""> | Elite Battery | Stores 6400000 ⚡. The charge slot fills items. |
| <img src="assets/icons/voltworks/elite_tank.png" width="32" alt=""> | Elite Tank | Holds 256 buckets of one fluid or gas. |
| <img src="assets/icons/voltworks/ultimate_battery.png" width="32" alt=""> | Ultimate Battery | Stores 25600000 ⚡. The charge slot fills items. |
| <img src="assets/icons/voltworks/ultimate_tank.png" width="32" alt=""> | Ultimate Tank | Holds 1024 buckets of one fluid or gas. |

## Cables, pipes and conduits

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/basic_cable.png" width="32" alt=""> | Basic Cable | Carries up to 200 ⚡/t between what it touches. |
| <img src="assets/icons/voltworks/basic_pipe.png" width="32" alt=""> | Basic Pipe | Moves up to 100 mB/t of fluid or gas. |
| <img src="assets/icons/voltworks/basic_conduit.png" width="32" alt=""> | Basic Conduit | Moves 8 items a second from outputs, and from containers stood on it. |
| <img src="assets/icons/voltworks/advanced_cable.png" width="32" alt=""> | Advanced Cable | Carries up to 1000 ⚡/t between what it touches. |
| <img src="assets/icons/voltworks/advanced_pipe.png" width="32" alt=""> | Advanced Pipe | Moves up to 400 mB/t of fluid or gas. |
| <img src="assets/icons/voltworks/advanced_conduit.png" width="32" alt=""> | Advanced Conduit | Moves 24 items a second from outputs, and from containers stood on it. |
| <img src="assets/icons/voltworks/elite_cable.png" width="32" alt=""> | Elite Cable | Carries up to 5000 ⚡/t between what it touches. |
| <img src="assets/icons/voltworks/elite_pipe.png" width="32" alt=""> | Elite Pipe | Moves up to 1600 mB/t of fluid or gas. |
| <img src="assets/icons/voltworks/elite_conduit.png" width="32" alt=""> | Elite Conduit | Moves 64 items a second from outputs, and from containers stood on it. |
| <img src="assets/icons/voltworks/ultimate_cable.png" width="32" alt=""> | Ultimate Cable | Carries up to 40000 ⚡/t between what it touches. |
| <img src="assets/icons/voltworks/ultimate_pipe.png" width="32" alt=""> | Ultimate Pipe | Moves up to 6400 mB/t of fluid or gas. |
| <img src="assets/icons/voltworks/ultimate_conduit.png" width="32" alt=""> | Ultimate Conduit | Moves 128 items a second from outputs, and from containers stood on it. |

## Reactor and multiblock parts

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/reactor_casing.png" width="32" alt=""> | Reactor Casing | Wall of a fission or fusion reactor. |
| <img src="assets/icons/voltworks/reactor_glass.png" width="32" alt=""> | Reactor Glass | A reactor wall you can see through. |
| <img src="assets/icons/voltworks/fuel_assembly.png" width="32" alt=""> | Fuel Assembly | Holds fuel inside a fission reactor. |
| <img src="assets/icons/voltworks/control_rod.png" width="32" alt=""> | Control Rod | Sits on a fuel column and doubles what it can safely burn. |
| <img src="assets/icons/voltworks/fission_controller.png" width="32" alt=""> | Fission Controller | Runs a fission reactor: water in, steam and waste out. |
| <img src="assets/icons/voltworks/turbine_casing.png" width="32" alt=""> | Turbine Casing | Wall of a steam turbine. |
| <img src="assets/icons/voltworks/turbine_rotor.png" width="32" alt=""> | Turbine Rotor | Stacked in the middle of a turbine. |
| <img src="assets/icons/voltworks/turbine_coil.png" width="32" alt=""> | Turbine Coil | Tops a turbine's rotor column. |
| <img src="assets/icons/voltworks/turbine_controller.png" width="32" alt=""> | Turbine Controller | Runs a steam turbine: steam in, charge and water out. |
| <img src="assets/icons/voltworks/fusion_frame.png" width="32" alt=""> | Fusion Frame | Wall of a fusion reactor. |
| <img src="assets/icons/voltworks/fusion_core.png" width="32" alt=""> | Fusion Core | The magnetic bottle at the heart of a fusion reactor. |
| <img src="assets/icons/voltworks/fusion_controller.png" width="32" alt=""> | Fusion Controller | Runs a fusion reactor. Charge it to ignite, then feed it D-T fuel. |
| <img src="assets/icons/voltworks/evaporation_casing.png" width="32" alt=""> | Evaporation Casing | Wall of a thermal evaporation tower. |
| <img src="assets/icons/voltworks/evaporation_glass.png" width="32" alt=""> | Evaporation Glass | Lets the sun into an evaporation tower. |
| <img src="assets/icons/voltworks/evaporation_controller.png" width="32" alt=""> | Evaporation Controller | Runs an evaporation tower: water to brine, brine to lithium. |

## Powered tools and gear

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/basic_drill.png" width="32" alt=""> | Basic Drill | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/advanced_drill.png" width="32" alt=""> | Advanced Drill | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/ultimate_drill.png" width="32" alt=""> | Ultimate Drill | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/basic_chainsaw.png" width="32" alt=""> | Basic Chainsaw | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/advanced_chainsaw.png" width="32" alt=""> | Advanced Chainsaw | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/ultimate_chainsaw.png" width="32" alt=""> | Ultimate Chainsaw | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/basic_excavator.png" width="32" alt=""> | Basic Excavator | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/advanced_excavator.png" width="32" alt=""> | Advanced Excavator | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/ultimate_excavator.png" width="32" alt=""> | Ultimate Excavator | A powered tool. Charge it; it never breaks. |
| <img src="assets/icons/voltworks/vibro_blade.png" width="32" alt=""> | Vibro Blade | A powered blade. Hits as netherite while charged. |
| <img src="assets/icons/voltworks/jetpack.png" width="32" alt=""> | Jetpack | Double jump to fly while it holds charge. |
| <img src="assets/icons/voltworks/exosuit_helmet.png" width="32" alt=""> | Exosuit Helmet | Powered armour. Charge takes most of a hit. A full set keeps out radiation. |
| <img src="assets/icons/voltworks/exosuit_chestplate.png" width="32" alt=""> | Exosuit Chestplate | Powered armour. Charge takes most of a hit. A full set keeps out radiation. |
| <img src="assets/icons/voltworks/exosuit_leggings.png" width="32" alt=""> | Exosuit Leggings | Powered armour. Charge takes most of a hit. A full set keeps out radiation. |
| <img src="assets/icons/voltworks/exosuit_boots.png" width="32" alt=""> | Exosuit Boots | Powered armour. Charge takes most of a hit. A full set keeps out radiation. |
| <img src="assets/icons/voltworks/energy_tablet.png" width="32" alt=""> | Energy Tablet | A portable battery. Right-click to charge what you wear and hold. |

## Components

|  | Name | What it does |
|---|---|---|
| <img src="assets/icons/voltworks/silicon.png" width="32" alt=""> | Silicon | Grown from quartz dust in a furnace. The base of electronics. |
| <img src="assets/icons/voltworks/sulfur_dust.png" width="32" alt=""> | Sulfur Dust | Found in the Nether and in coal. Makes acid. |
| <img src="assets/icons/voltworks/salt.png" width="32" alt=""> | Salt | Left behind by brine. Makes chlorine. |
| <img src="assets/icons/voltworks/raw_fluorite.png" width="32" alt=""> | Raw Fluorite | Found sometimes when mining nether quartz ore. |
| <img src="assets/icons/voltworks/fluorite_dust.png" width="32" alt=""> | Fluorite Dust | Feeds uranium chemistry. |
| <img src="assets/icons/voltworks/sawdust.png" width="32" alt=""> | Sawdust | Left over from the sawmill. |
| <img src="assets/icons/voltworks/biomass.png" width="32" alt=""> | Biomass | Crushed plants. Turns into biofuel. |
| <img src="assets/icons/voltworks/rubber.png" width="32" alt=""> | Rubber | Seals pipes and insulates cables. |
| <img src="assets/icons/voltworks/plastic.png" width="32" alt=""> | Plastic | Light and tough. Made from ethene. |
| <img src="assets/icons/voltworks/carbon_fibre.png" width="32" alt=""> | Carbon Fibre | Woven carbon for blades and suits. |
| <img src="assets/icons/voltworks/yellowcake.png" width="32" alt=""> | Yellowcake | Refined uranium, ready to become a gas. |
| <img src="assets/icons/voltworks/fissile_pellet.png" width="32" alt=""> | Fissile Pellet | Reactor fuel. Wear shielding. |
| <img src="assets/icons/voltworks/fuel_rod.png" width="32" alt=""> | Fuel Rod | Pellets sealed in steel. |
| <img src="assets/icons/voltworks/plutonium_pellet.png" width="32" alt=""> | Plutonium Pellet | Bred from reactor waste. |
| <img src="assets/icons/voltworks/polonium_pellet.png" width="32" alt=""> | Polonium Pellet | A rare find when breeding plutonium. Glows. |
| <img src="assets/icons/voltworks/basic_circuit.png" width="32" alt=""> | Basic Circuit | The brain of a basic machine. |
| <img src="assets/icons/voltworks/basic_casing.png" width="32" alt=""> | Basic Casing | The frame of a basic machine. |
| <img src="assets/icons/voltworks/basic_motor.png" width="32" alt=""> | Basic Motor | Turns the moving parts of basic machines. |
| <img src="assets/icons/voltworks/advanced_circuit.png" width="32" alt=""> | Advanced Circuit | The brain of a advanced machine. |
| <img src="assets/icons/voltworks/advanced_casing.png" width="32" alt=""> | Advanced Casing | The frame of a advanced machine. |
| <img src="assets/icons/voltworks/advanced_motor.png" width="32" alt=""> | Advanced Motor | Turns the moving parts of advanced machines. |
| <img src="assets/icons/voltworks/elite_circuit.png" width="32" alt=""> | Elite Circuit | The brain of a elite machine. |
| <img src="assets/icons/voltworks/elite_casing.png" width="32" alt=""> | Elite Casing | The frame of a elite machine. |
| <img src="assets/icons/voltworks/elite_motor.png" width="32" alt=""> | Elite Motor | Turns the moving parts of elite machines. |
| <img src="assets/icons/voltworks/ultimate_circuit.png" width="32" alt=""> | Ultimate Circuit | The brain of a ultimate machine. |
| <img src="assets/icons/voltworks/ultimate_casing.png" width="32" alt=""> | Ultimate Casing | The frame of a ultimate machine. |
| <img src="assets/icons/voltworks/ultimate_motor.png" width="32" alt=""> | Ultimate Motor | Turns the moving parts of ultimate machines. |
| <img src="assets/icons/voltworks/pump.png" width="32" alt=""> | Pump | Moves fluids. |
| <img src="assets/icons/voltworks/heating_element.png" width="32" alt=""> | Heating Element | Gets very hot. |
| <img src="assets/icons/voltworks/grinding_head.png" width="32" alt=""> | Grinding Head | Teeth that crush rock. |
| <img src="assets/icons/voltworks/saw_blade.png" width="32" alt=""> | Saw Blade | A toothed steel disc. |
| <img src="assets/icons/voltworks/magnet.png" width="32" alt=""> | Magnet | Pulls on iron, and other things. |
| <img src="assets/icons/voltworks/sensor.png" width="32" alt=""> | Sensor | Measures what is around it. |
| <img src="assets/icons/voltworks/lens.png" width="32" alt=""> | Lens | Focuses light. |
| <img src="assets/icons/voltworks/laser_diode.png" width="32" alt=""> | Laser Diode | Burns with a narrow beam. |
| <img src="assets/icons/voltworks/capacitor.png" width="32" alt=""> | Capacitor | Holds a little charge. |
| <img src="assets/icons/voltworks/lead_cell.png" width="32" alt=""> | Lead Cell | A simple battery cell. |
| <img src="assets/icons/voltworks/lithium_cell.png" width="32" alt=""> | Lithium Cell | A dense battery cell. |
| <img src="assets/icons/voltworks/solar_cell.png" width="32" alt=""> | Solar Cell | Turns light into charge. |
| <img src="assets/icons/voltworks/solar_sheet.png" width="32" alt=""> | Solar Sheet | Nine cells on one backing. |
| <img src="assets/icons/voltworks/turbine_blade.png" width="32" alt=""> | Turbine Blade | One blade of a turbine or windmill. |
| <img src="assets/icons/voltworks/shielding_plate.png" width="32" alt=""> | Shielding Plate | Stops radiation. |
| <img src="assets/icons/voltworks/hazmat_fabric.png" width="32" alt=""> | Hazmat Fabric | Cloth that keeps the glow out. |
| <img src="assets/icons/voltworks/speed_upgrade.png" width="32" alt=""> | Speed Upgrade | Put in a machine: it works faster and draws more. |
| <img src="assets/icons/voltworks/energy_upgrade.png" width="32" alt=""> | Energy Upgrade | Put in a machine: it draws less. |
| <img src="assets/icons/voltworks/capacity_upgrade.png" width="32" alt=""> | Capacity Upgrade | Put in a machine: it holds more charge. |
| <img src="assets/icons/voltworks/muffling_upgrade.png" width="32" alt=""> | Muffling Upgrade | Put in a machine: it works silently. |
| <img src="assets/icons/voltworks/exosuit_plate.png" width="32" alt=""> | Exosuit Plate | Layered armour with a charge lining. |

## Material parts

Most metals and gems come in the same shapes. The icons show the iron version.

|  | Shape | Use |
|---|---|---|
| <img src="assets/icons/voltworks/iron_dust.png" width="32" alt=""> | Dust | Ground material. Smelt it back or alloy it. |
| <img src="assets/icons/voltworks/iron_tiny_dust.png" width="32" alt=""> | Tiny Dust | A ninth of a dust. |
| <img src="assets/icons/voltworks/iron_plate.png" width="32" alt=""> | Plate | A flat sheet for casings and armour. |
| <img src="assets/icons/voltworks/iron_dense_plate.png" width="32" alt=""> | Dense Plate | Nine plates pressed into one. |
| <img src="assets/icons/voltworks/iron_rod.png" width="32" alt=""> | Rod | A short rod for tools and gears. |
| <img src="assets/icons/voltworks/iron_long_rod.png" width="32" alt=""> | Long Rod | A long rod for rotors and frames. |
| <img src="assets/icons/voltworks/iron_bolt.png" width="32" alt=""> | Bolt | Holds parts together. |
| <img src="assets/icons/voltworks/iron_screw.png" width="32" alt=""> | Screw | Holds finer parts together. |
| <img src="assets/icons/voltworks/iron_gear.png" width="32" alt=""> | Gear | Drives larger machines. |
| <img src="assets/icons/voltworks/iron_small_gear.png" width="32" alt=""> | Small Gear | Drives fine machinery. |
| <img src="assets/icons/voltworks/iron_wire.png" width="32" alt=""> | Wire | Conducts charge. |
| <img src="assets/icons/voltworks/iron_fine_wire.png" width="32" alt=""> | Fine Wire | Thin wire for circuits. |
| <img src="assets/icons/voltworks/iron_coil.png" width="32" alt=""> | Coil | Wound wire for motors and generators. |
| <img src="assets/icons/voltworks/iron_foil.png" width="32" alt=""> | Foil | Very thin sheet for electronics. |
| <img src="assets/icons/voltworks/iron_ring.png" width="32" alt=""> | Ring | A seal or a bearing. |
| <img src="assets/icons/voltworks/iron_spring.png" width="32" alt=""> | Spring | Stores motion. |
| <img src="assets/icons/voltworks/iron_rotor.png" width="32" alt=""> | Rotor | Spins in pumps and turbines. |
| <img src="assets/icons/voltworks/iron_pipe_segment.png" width="32" alt=""> | Pipe Segment | A length of pipe. |
| <img src="assets/icons/voltworks/iron_casing_panel.png" width="32" alt=""> | Casing Panel | A wall of a machine housing. |

**Ore processing steps** (dirty dust, clump, shard, crystal) get up to five ingots from one raw ore.

**New metals:** Tin, Lead, Silver, Nickel, Zinc, Aluminium, Osmium, Uranium, Titanium, Tungsten, Platinum, Cobalt, Chromium, Iridium, Lithium, Magnesium, Bronze, Brass, Steel, Electrum, Invar, Constantan, Solder, Stainless Steel, Glowsteel, Signal Alloy, Obsidian Alloy, Titanium Alloy, Tungsten Carbide, Superalloy.

## Tools and armour

Pickaxes, axes, shovels, swords, hoes and full armour sets in: Tin, Lead, Silver, Nickel, Zinc, Aluminium, Osmium, Titanium, Tungsten, Platinum, Cobalt, Chromium, Iridium, Bronze, Brass, Steel, Electrum, Invar, Constantan, Stainless Steel, Glowsteel, Signal Alloy, Obsidian Alloy, Titanium Alloy, Tungsten Carbide, Superalloy, Hazmat Mask, Hazmat Gown, Hazmat Trousers, Hazmat.
