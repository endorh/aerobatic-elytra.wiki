The Aerobatic Elytra item supports an NBT based ability system. Different Elytras may have their own abilities, affecting their flight capabilities.

This system is mainly intended to support extension through datapacks, as well as other mods, but some core features of the mod are implemented with abilities.

### Core abilities
The following abilities are defined by the mod:
- **Fuel**: Is consumed when using thrust
- **Fuel Capacity**: Determines how much fuel the elytra can store at once
- **Speed**: Determines max thrust strength
- **Lift**: Makes it easier to maintain altitude and stability while flying
- **Aquatic**: Enables underwater flight
- **Trail**: Increases trail length (cosmetic)
- **Rocketless**: Hides the rockets from the elytra model (cosmetic)

### Effect abilities
Datapacks may create their own abilities, which can provide arbitrary potion effects to players with the Elytra, when certain loot conditions are satisfied.

One of the [[bundled datapacks|Bundled Datapacks]] provides two example effect abilities, granting players that fly underwater temporary water breathing or night vision, as long as they're using the Elytra. The datapack also includes upgrade recipes to add said abilities to already existing Elytras.

You may easily install this datapack with just two commands.

### Mod abilities
Other mods can register their own abilities. For example, the [Aerobatic Elytra Jetpack](https://www.curseforge.com/minecraft/mc-mods/aerobatic-elytra-jetpack) mod, provides `Jetpack`, `Hover`, `Hover Mining` abilities, as well as several abilities related to jetpack dashes.

## Upgrades
The default way to modify Aerobatic Elytra abilities is through the so called Upgrade Recipes, which have their own tab in [JEI](https://www.curseforge.com/minecraft/mc-mods/jei).

Upgrade recipes consist of a single ingredient, which is merged with the Elytra.
Unlike regular recipes, when you apply an upgrade recipe, if multiple recipes apply to the ingredient, all of them are applied in succession.

Upgrade Recipes are applied by holding the Elytra in your offhand and using the ingredient item in the air while sneaking.
This allows you to apply the recipe multiple times by using a full stack at a time (for example, when refueling).
The recipe won't consume more items if they don't modify the result, so you don't need to split your stack exactly to not waste rockets when refuelling.

***

Upgrade recipes may have more complex requirements than regular recipes, using NBT predicates that allow, for example, to have different recipes depending on the firework rockets' duration.

Instead of having item results, upgrade recipes only modify the abilities of the upgraded Elytra, and they can do so applying arbitrary math expressions to the current abilities of the Elytra.

Both ingredient predicates and ability modifications are displayed in the JEI tab for each recipe if you hover the controls of the recipe.

***

Additionally, to enable automation of upgrades, all upgrade recipes can also be performed in a crafting table, by placing the upgrade above the elytra. This enables other mods providing auto-crafting in different ways to upgrade Elytras, or automatically recharge fuel, although this can be disabled through datapacks.