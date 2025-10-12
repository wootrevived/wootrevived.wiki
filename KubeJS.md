# Recipes

All recipes need to be registered on a `server_scripts` javascript file.

## 1.21.x

```js
ServerEvents.recipes(event => {
    // Dye Liquifier
    event.recipes.woot_revived.dye_liquifier(
        ['minecraft:stone'], // Input ingredient
        1000, // Consumed energy
        0.5, 1, 1.5, 2 // red, yellow, blue, white multipliers (COLOR_PRODUCE_AMOUNT * MULTIPLIER)
    );

    // Fluid Infuser
    event.recipes.woot_revived.fluid_infuser(
        Fluid.of('minecraft:lava', 1000), // Output fluid
        1000, // Consumed energy
        Fluid.of('minecraft:water', 1000), // Input fluid
        ['minecraft:sand'] // Input ingredient
    );

    // Item Infuser
    event.recipes.woot_revived.item_infuser(
        { item: 'minecraft:netherrack', count: 1 }, // Output item
        1000, // Consumed energy
        Fluid.of('minecraft:water', 1000), // Input fluid
        ['minecraft:sand'], // Input ingredient
        ['minecraft:stone'] // Input augment ingredient (optional argument)
    );

    // Stygian Anvil
    event.recipes.woot_revived.stygian_anvil(
        { item: 'minecraft:netherrack', count: 1 }, // Output item
        ['minecraft:sand'], // Input base ingredient
        ['minecraft:stone'], // Input first complementary ingredient (optional argument)
        ['minecraft:stone'], // Input second complementary ingredient (optional argument)
        ['minecraft:stone'], // Input third complementary ingredient (optional argument)
        ['minecraft:stone'] // Input fourth complementary ingredient (optional argument)
    );
});
```

## 1.20.x

```js
ServerEvents.recipes(event => {
    // Dye Liquifier
    event.recipes.woot_revived.dye_liquifier(
        ['minecraft:stone'], // Input ingredient
        1000, // Consumed energy
        0.5, 1, 1.5, 2 // red, yellow, blue, white multipliers (COLOR_PRODUCE_AMOUNT * MULTIPLIER)
    );

    // Fluid Infuser
    event.recipes.woot_revived.fluid_infuser(
        { fluid: 'minecraft:lava', amount: 1000 }, // Output fluid
        1000, // Consumed energy
        { fluid: 'minecraft:water', amount: 1000 }, // Input fluid
        ['minecraft:sand'] // Input ingredient
    );

    // Item Infuser
    event.recipes.woot_revived.item_infuser(
        { item: 'minecraft:netherrack', count: 1 }, // Output item
        1000, // Consumed energy
        { fluid: 'minecraft:water', amount: 1000 }, // Input fluid
        ['minecraft:sand'], // Input ingredient
        ['minecraft:stone'] // Input augment ingredient (optional argument)
    );

    // Stygian Anvil
    event.recipes.woot_revived.stygian_anvil(
        { item: 'minecraft:netherrack', count: 1 }, // Output item
        ['minecraft:sand'], // Input base ingredient
        ['minecraft:stone'], // Input first complementary ingredient (optional argument)
        ['minecraft:stone'], // Input second complementary ingredient (optional argument)
        ['minecraft:stone'], // Input third complementary ingredient (optional argument)
        ['minecraft:stone'] // Input fourth complementary ingredient (optional argument)
    );
});
```

# Factory Mobs

All factory mobs need to be registered on a `startup_scripts` javascript file.

To access a specific you will need to use the `WootStartupEvents.registerFactoryMob(entityLocation, eventCallback)` function that take as first argument the game resource location of the mob, and as second the event callback.

## Blacklist a mob

To blacklist a mob (make it unavailable to capture and to use on a factory), use the `blacklistMob()` function from the event. Example here with the vanilla Cow.

```js
WootStartupEvents.registerFactoryMob("minecraft:cow", event => event.blacklistMob());
```

## Modify the drops

You can modify the drops by using the `registerDropsModifier(callback)` function with a callback where you will modify the properties. Example here adding stone to the items drops based on the looting enchantment value:

You can also use the function `WootStartupEvents.registerGlobalDropsModifier(callback)` to modify the drops of every mob instead of only one.

```js
WootStartupEvents.registerFactoryMob("minecraft:cow", event => {
  event.registerDropsModifier(properties => {
    let looting = properties.getEnchantmentLevel("looting"); // or minecraft:looting
    let itemDrops = Array.from(properties.getItemDrops());
    itemDrops.push({ item: "minecraft:stone", count: looting });
    properties.setItemDrops(itemDrops);
  });
});
```

### Functions of the properties argument

#### getRawProperties()

Directly return the native object of [WootDropsProperties](https://github.com/pharuxtan/woot/blob/1.21.1/src/main/java/wootrevived/api/interfaces/WootDropsProperties.java), use it at your own risk!

#### getEnchantmentLevel(enchantmentId, handId = "MAIN_HAND")

Let you gather the enchantment level of the item used to kill the mob, either in the `MAIN_HAND` (default) or in the `OFF_HAND`.
First argument is the enchantment resource location.

#### getItemDrops()

Return the item drops as a non mutable array. Use `Array.from()` to make it mutable.

#### setItemDrops(drops)

Set the item drops from an array of item.

#### getFluidDrops()

Return the fluid drops as a non mutable array. Use `Array.from()` to make it mutable.

#### setFluidDrops(drops)

Set the fluid drops from an array of fluid.

#### getExperience()

Return the experience dropped by the entity.

#### setExperience()

Set the experience dropped by the entity. Useful if you transformed the experience to items or fluids, and don't want it to duplicate from other modifiers.

#### getLuck()

Get the simulated player luck.

#### doSimulateChargedCreeper()

Is a charged creeper simulation has happened.

#### isEnderDragonAlreadyKilled()

Is the simulated ender dragon has already been killed before.

#### isInFire()

Is the simulated mob is set in fire.

#### getFactoryTier()

Return the current factory tier the mob has been simulated in.

`"tier_1"` for Copper  
`"tier_2"` for Iron  
`"tier_3"` for Gold  
`"tier_4"` for Diamond  
`"tier_5"` for Netherite

#### getRandom()

Return the native RandomSource object.

#### getDimension()

Return the resource location of the current simulation dimension. Example: `minecraft:overworld`

## Patch the factory mob

To patch the factory mob attributes you will need to use the `factoryMobPatcher()` function. You can modify the behavior and attributes of the mob from there. When you have modified all the properties you want, you need to finish with the `patch()` function. Example here making the vanilla Cow a tier 5 (Netherite) mob.

```js
WootStartupEvents.registerFactoryMob("minecraft:cow", event => {
  event.factoryMobPatcher().tier("tier_5").patch();
});
```

### Functions of the patcher

#### modifyDrops(callback)

Callback is a two argument function, with first the current phase, and second the [properties](#functions-of-the-properties-argument).

Phases are:  
`"BEFORE_DROP_CALLBACKS"`: called just before the mob drops modifier registered from `registerDropsModifier`.  
`"AFTER_DROP_CALLBACKS"`: called right after the mob drops modifier registered from `registerDropsModifier`.  
`"AFTER_UPGRADE"`: called right after the upgrade applied their drops modifications.

#### setImportItems(items)

Set the import items for the mob, with items an array of item. You have a limit of 36 items.

#### setImportFluids(fluids)

Set the import fluids for the mob, with fluids an array of fluid. You have a limit of 8 fluids.

#### blacklist(isBlacklisted)

Set the mob to be blacklisted or not. If you want to blacklist it, faster way is to use `blacklistMob()` function from the event. Otherwise you can use this to unblacklist a mob.

#### disabledSimulation(isSimulationDisabled)

Make this true if you don't want the factory to simulate the vanilla drops of the mob so it only get the drops from your modifyDrops and drops modifiers callbacks.

#### rate(spawnTickRate)

Sets the number of ticks between simulations.

#### vitalityCost(vitalityCost)

Sets the vitality fuel cost (mB) required to simulate this mob.

#### tier(tier)

Sets the minimum factory tier required to simulate this mob.

`"tier_1"` for Copper  
`"tier_2"` for Iron  
`"tier_3"` for Gold  
`"tier_4"` for Diamond  
`"tier_5"` for Netherite

#### patch()

The final function that register your modifications