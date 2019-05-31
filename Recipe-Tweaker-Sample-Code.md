Below is a sample script, written in JavaScript, to register new recipes for each vanilla recipe type through the Cotton Tweaker system. It would be placed at the location `data/cotton/tweaker/recipe_sample.js`.
```js
//Util class for getting registered stuff that's obfuscated in production
var TweakerUtils = Java.type('io.github.cottonmc.cotton.tweaker.TweakerUtils');
//The tweaker class to register into
var RecipeTweaker = Java.type('io.github.cottonmc.cotton.tweaker.RecipeTweaker');

//A shorthand to get a stick input.
var stick = "minecraft:stick";
//A shorthand to get a crafting table output
var table = TweakerUtils.createItemStack("minecraft:crafting_table", 1);

//create a recipe for four sticks in a square -> crafting table
RecipeTweaker.addShaped([stick, stick, stick, stick], table, 2, 2);

//create a pattern/dictionary set for a shaped recipe
//a pattern formatted so all slots are in-line with their position in the crafting grid
var pattern = [ '/ /',
                '/_/',
                '/ /' ];
//a map of single-character keys to ingredient values to match with the above pattern
var dict = {
    "/": stick,
    //put a # at the front of an ID to make it a tag instead of an item.
    "_": "#minecraft:wooden_slabs"
};

//create a recipe for sticks on the sides and any wooden slab in the middle to create six ladders.
RecipeTweaker.addShaped(pattern, dict, TweakerUtils.createItemStack("minecraft:ladder", 6));

//create a recipe to smelt a bottle of water into a bottle of dragon's breath.
//put a & at the front of an ID to look for a specific potion.
RecipeTweaker.addSmelting("&minecraft:water", TweakerUtils.createItemStack("minecraft:dragon_breath", 1), 200, 0.35);

//create a recipe to blast a piece of coal into a diamond. Takes 4x the fuel and time of a standard blasting operation.
RecipeTweaker.addBlasting("minecraft:coal", TweakerUtils.createItemStack("minecraft:diamond", 1), 400, 0.7);

//create a recipe to smoke a log into a block of charcoal. Takes 4x the fuel and time of a standard smoking operation.
RecipeTweaker.addSmoking("#minecraft:logs", TweakerUtils.createItemStack("minecraft:coal_block", 1), 400, 0.7);

//create a recipe to bake an apple into a golden apple on a campfire.
RecipeTweaker.addCampfire("minecraft:apple", TweakerUtils.createItemStack("minecraft:golden_apple", 1), 600, 0.7);

//get all the IDs of items in the #minecraft:logs tag.
var logs = TweakerUtils.getItemsInTag("minecraft:logs");

//create recipes to convert any type of log into any other type of log in a stonecutter, iterating over the logs tag.
for (var i = 0; i < logs.length; i++) {
    RecipeTweaker.addStonecutting("#minecraft:logs", TweakerUtils.createItemStack(logs[i], 1));
}
```