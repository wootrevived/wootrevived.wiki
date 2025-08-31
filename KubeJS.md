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
        { item: 'minecraft:netherrack', amount: 1 }, // Output item
        1000, // Consumed energy
        Fluid.of('minecraft:water', 1000), // Input fluid
        ['minecraft:sand'], // Input ingredient
        ['minecraft:stone'] // Input augment ingredient (optional argument)
    );

    // Stygian Anvil
    event.recipes.woot_revived.stygian_anvil(
        { item: 'minecraft:netherrack', amount: 1 }, // Output item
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
        { item: 'minecraft:netherrack', amount: 1 }, // Output item
        1000, // Consumed energy
        { fluid: 'minecraft:water', amount: 1000 }, // Input fluid
        ['minecraft:sand'], // Input ingredient
        ['minecraft:stone'] // Input augment ingredient (optional argument)
    );

    // Stygian Anvil
    event.recipes.woot_revived.stygian_anvil(
        { item: 'minecraft:netherrack', amount: 1 }, // Output item
        ['minecraft:sand'], // Input base ingredient
        ['minecraft:stone'], // Input first complementary ingredient (optional argument)
        ['minecraft:stone'], // Input second complementary ingredient (optional argument)
        ['minecraft:stone'], // Input third complementary ingredient (optional argument)
        ['minecraft:stone'] // Input fourth complementary ingredient (optional argument)
    );
});
```