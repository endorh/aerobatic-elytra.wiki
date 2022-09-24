Besides recipes, the Aerobatic Elytra mod exposes several extension points to datapacks.

In order to promote these features, document them, and provide quick templates, this mod includes some example [[bundled datapacks|Bundled Datapacks]], which can be easily installed by server operators by using 2 commands, which are only available for operators:

- `/aerobaticelytra datapack install <name>` installs the specified datapack in the server, by extracting its files from the mod jar and copying them into the `datapacks` folder of the server.
- `/datapack enable <name>` which is the vanilla command to enable the now available datapack.

You can use the first command in single player worlds with cheats enabled to easily get yourself a local copy of these datapacks, or directly browse their [source](https://github.com/endorh/aerobatic-elytra/tree/1.19/src/main/resources/data/aerobaticelytra/datapacks).

All bundled datapacks are covered more in the [[respective page|Bundled Datapacks]].

# Datapack Extension Points
## Recipes
Yes, datapacks can always edit recipes. Aerobatic Elytra introduces a few recipe types, with their own JSON spec:
- **Upgrade Recipe**
- **Ability NBT inheriting Shaped Recipe**
- **Split Recipe**
- **Creative Tab Ability Set**
- **Repair Recipe**

Additionally, it also introduces a few singleton recipe types for special recipes, which have no JSON parameters. The only thing you can do with these is replacing their associated recipes with an empty JSON to disable them:
- **Banner Recipe**
- **Crafted Upgrade Recipe**
- **Dye Recipe**
- **Join Recipe**
- **Trail Recipe**

## Loot tables
Aerobatic Elytra exposes a new loot table, allowing datapacks to replace the elytra item generated at End Ships.

This loot table is named `end_ship_elytra` and is of type `minecraft:chest`, but since the result is placed in an item frame, only the first loot roll is taken, and its stack size is forced to 1.

The default for this loot table simply includes a single entry pool for the vanilla elytra with a weight of 100.

### Loot conditions
The mod also adds a few loot conditions, which may be used in the above loot table, or as activation predicates for the abilities described later on.
- `origin_distance`
- `aerobatic_flying`
- `elytra_flying`
- `submerged`

## Abilities
Datapacks may also define their own Aerobatic Elytra Abilities, configuring their default value, display name and color, and being able to define conditional potion effects granted by Elytras with the ability.

The ability can define a set of potion effects applied, and a list of loot conditions that must be met for the effects to apply.