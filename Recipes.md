Besides the recipe to craft an Aerobatic Elytra (see [[Obtaining an Aerobatic Elytra]]), this mod adds many recipes to tweak Aerobatic Elytras.

> [!NOTE]
> All recipes from this mod play well with NBT. For example, dyeing an Elytra will keep all of its enchantments/fuel/ability/custom NBT untouched.
> You don't need to worry about that.

- [**Dye Recipe**](#dye-recipe)
  - [**Washing Dyes**](#washing-dyes)
- [**Banner Recipe**](#banner-recipe)
- [**Trail Recipe**](#trail-recipe)
- [**Splitting Wings**](#splitting-wings)
  - [**Split Recipe**](#split-recipe)
  - [**Join Recipe**](#join-recipe)
- [**Upgrade Recipes**](#upgrade-recipes)

> [!TIP]
> You may read more about dyes, banners and trails in the [[Customization]] page.

## Dye Recipe
Both, Aerobatic Elytras and Aerobatic Elytra Wings (see [splitting wings](#splitting-wings)) may be dyed in the same way as leather armor.

![Dye Recipes](https://github.com/endorh/aerobatic-elytra/blob/docs/wiki/images/recipe_dye.png?raw=true)

Combining the Elytra with any dye in a crafting table will mix the current Elytra's color with the dye's color.
If the Elytra hasn't been dyed yet, it will be completely dyed with the dye's color (instead of mixing).

If the Elytra had been imprinted with a banner (see [banner recipe](#banner-recipe)) and is dyed, it'll be treated as if it weren't dyed.

> [!TIP]
> The recipe is shapeless, and, if multiple dyes are used at once, their colors are mixed.

### Washing Dyes
Just like leather armor, you may wash any dyes from an Elytra by using it (`Right Click`) on a cauldron filled with water.
Washing an Elytra on a cauldron can also remove imprinted banners.

## Banner Recipe
If dyeing your Elytra with your favorite color (or pair of colors, one per wing (see [splitting wings](#splitting-wings))) isn't enough customization,
you may also imprint a banner on Aerobatic Elytras and Aerobatic Elytra Wings.

![Banner Recipes](https://github.com/endorh/aerobatic-elytra/blob/docs/wiki/images/recipe_banner.png?raw=true)

The banner will be printed onto the wings of the Elytra, and you'll be able to show it off to other players.

> [!NOTE]
> The item icon will change to reflect the topmost and bottommost colors of its imprinted banner, but not the shape.

***

> [!NOTE]
> Since Aerobatic Elytras are far larger than banners and shields, the banners are modified to fit the wing's shape.
> For example, border patterns will stick to the wing's border.
> 
> This is done [manually](https://github.com/endorh/aerobatic-elytra/tree/1.19/src/main/resources/assets/aerobaticelytra/textures/entity/aerobatic_elytra) and can be changed by resource packs. In general, care was put into keeping all banners' relative position around the center unchanged to avoid breaking any cool shape you may have carefully crafted into your banner by combining layers. However, some designs, in particular those that are *tied* to the bottom or the borders of the banner had to be slightly altered.
> 
> In addition, since Aerobatic Elytras are foldable, when folded, they won't be able to display the entire pattern.

![Elytras with imprinted banners](https://github.com/endorh/aerobatic-elytra/blob/docs/images/banners.png?raw=true)

## Trail Recipe
Each Aerobatic Elytra has 4 rockets attached to it, one on each wing and two on your back.

Each such rocket can be assigned a rocket star, by crafting the elytra with a rocket which has a star.
The position of the rocket in the crafting bench determines to which rocket of the Elytra will the star be assigned to.

![Trail Recipes](https://github.com/endorh/aerobatic-elytra/blob/docs/wiki/images/recipe_trail.png?raw=true)

Once assigned a star, the rockets will use its color and effects to produce a trail forever.

> [!NOTE]
> Since this is a fun feature, the star will never run out, so don't worry about it and have fun playing with your trail.

> [!TIP]
> Stars can be replaced (losing them). To remove a star from a rocket, assign to it a rocket without a star (again, you won't recover the star).

## Splitting Wings
It's possible to dye and imprint banners separately to each wing. To do so, you first need to split the wing, then customize each wing separately, and finally join the wings back together.

> [!WARNING]
> Wings can only be joined back together if they have the exact same abilities/NBT. In general, you should assume they can only be joined back with their original pair.
> 
> As with socks, don't lose the matching pair!

### Split Recipe
To split an Aerobatic Elytra, place it along a pair of scissors in a crafting bench.

Picking the right wing from the result slot will leave the left wing and the scissors in the crafting table, for you to pick up too.

![Split Recipe](https://github.com/endorh/aerobatic-elytra/blob/docs/wiki/images/jei_split_wings.png?raw=true)

You may notice that both wings look like a left wing. This is because wings can be swapped sides once rejoined, so when split alone, which side they were doesn't matter anymore.

> [!WARNING]
> If you have the [Customizable Elytra](https://www.curseforge.com/minecraft/mc-mods/customizable-elytra) mod also installed, it may add a recipe to split vanilla Elytras into vanilla wings.
> However, this recipe can also accept Aerobatic Elytras. Splitting an Aerobatic Elytra into vanilla wings like this will permanently lose any
> abilities it had.

### Join Recipe
Once you've customized your wings separately, you may join them by simply placing them side-by-side on a crafting bench.

![Join Recipe](https://github.com/endorh/aerobatic-elytra/blob/docs/wiki/images/recipe_join.png?raw=true)

Which wing will be left and right depends on which one you place left and right, so you can use this to swap wings by splitting them and rejoining them in opposite sides.

> [!NOTE]
> Naturally, each wing carries information about its rockets, so swapping the wings' position will not only swap their colors, but also the trail of their rockets.

## Upgrade Recipes
These recipes tweak the [[abilities|Abilities and Upgrades]] of an Aerobatic Elytra.
They can be applied by placing the ingredient item on top of the Elytra on a crafting bench, or in bulk mode, sneak-using a whole ingredient stack in the air while holding the Elytra in your offhand.

![Upgrade Recipes](https://github.com/endorh/aerobatic-elytra/blob/docs/wiki/images/jei_upgrades.png?raw=true)

By default, there are only 4 upgrade recipes, but datapacks/mods may add more:
- Use **Firework Rocket** of flight duration ≥ 1 to increase `Fuel` by 2
- Use **Firework Rocket** of flight duration ≥ 2 to increase `Fuel` by 2.5 (stacks with ≥ 1, so yields +4.5 fuel)
- Use **Firework Rocket** of flight duration ≥ 3 to increase `Fuel` by 2.5 (stacks with the above, so yields +7 fuel)
- Use **Shulker Shell** to increase `MaxFuel` by 20 (up to 512)

> [!TIP]
> You may read more about Upgrade Recipes on [[their own section|Abilities and Upgrades]].