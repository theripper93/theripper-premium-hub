## Version 7.0.6
- Fixed Mastercrafted only counting the first stack of a given item as ingredient

## Version 7.0.5
- Added support for using Simple Quest Container pages as Inventory Actor

## Version 7.0.4
- Added features abstractions registration

## Version 7.0.3
- Fixed old items with tags not being usable for recipes

## Version 7.0.2
- New Setting: Timed Crafting Progress. Choose if advancing Timed Crafting manually or through world time

## Version 7.0.1
- Improved item style in recipe list
- Fixed Progress and Modification pages detection in "Only Craftable" filter

## Version 7.0.0
- New Recipe Manager: book tree, card grid of recipes and an inline recipe view.
- Recipe Manager tabs: All, Processes, and one per crafting type in use.
- Crafting types: alchemy, smithing, cooking, woodworking, tailoring, enchanting, jewelcrafting, scribing.
- Crafting Station region behavior: recipes can require the actor's token to stand at a station of their type.
- Minigames for all 8 crafting types; quality depends on how well they are played.
- Process pages: chain recipes into stages that unlock in order.
- Modification pages: improve existing items with level tracks, value changes and name prefixes/suffixes.
- Timed crafting queues: parallel, per actor or global, with pause, resume, finish and cancel.
- Timed crafts panel in the Recipe Manager.
- Batch crafting: craft a recipe several times at once, with checks rolled once.
- Choose which items to use when an ingredient can be paid with different items.
- Currency as an ingredient or product, with change made automatically.
- Multiple crafting checks per recipe, rolled in order, with result, successes, roll-under or level-of-success thresholds.
- Results visibility: always visible, hidden until crafted, or always hidden.
- Tabbed edit sheets for recipes, processes and modifications.
- Requires Foundry v14 and TheRipper93's System Abstraction.

## Version 6.0.5
- Fixed style issues when Recipe page was opened outside of Journal or Mastercrafted app

## Version 6.0.4
- Fixed issue with opening config form after rendering a page as embed

## Version 6.0.3
- Added interactivity to recipes embedded in other pages

## Version 6.0.2
- Fixed Category and Title Level not updating

## Version 6.0.1
- Fixed crafting requiring All tools instead of At least one

## Version 5.0.11
- Fixed crafting requiring All tools instead of At least one
- V13

## Version 6.0.0
- Updated to V14

## Version 5.0.10
- Improved compatibility with in-memory translation systems
- Uuid is now checked for compendium-imported items against source id if name check fails

## Version 5.0.8
- Restored Cauldron functionality

## Version 5.0.7
- Fixed header button in AppV1 actor sheets

## Version 5.0.6
- Only one delayed crafting processing routine can now run at once, improving robustness with multiple subsequent calls

## Version 5.0.5
- Fixed delayed crafting processing entering a loop under certain systems or conditions

## Version 5.0.4
- Added timeMultiplier and checkResult to possible macro results, see wiki for documentation
- Added inventoryActor to macro arguments, see wiki for documentation
- Fixed number of crafted items displayed in chat

## Version 5.0.3
- Fixed results not deleting from context menu
- Fixed migration failing if recipes contained deleted items
- Fixed module misbehaving if loaded in a world without actors
- Added option to specify Recipe Books folder
- Tweaked automatic Recipe Book main folder detection

## Version 5.0.2
- Fixed application not keeping scroll position
- Restored functionality: drag an item on a Recipe Book to create a new recipe with the item as result

## Version 5.0.1
- Fixed bug with delayed crafting
- Added setting for hiding crafting buttons for NPCs
- Tweaked folder visibility logic

## Version 5.0.0
- Updated to AppV2
- Books are now journals and Recipes are pages, you can manage permissions, export, import, duplicate, drag and drop as any Core journal
- Added in the UI: ingredients left in the inventory, number of craftable products
- Players can now use their character to craft and an inventory to pick ingredients from, like a party chest, a kitchen pantry or a loot stash
- Added modifiers to multiply the crafting products if the player was particularly skilled in the craft
- D&D5E system only: added skill checks and tool checks
- Added the ability to require all tags or just some tags to match an ingredient

## Version 4.0.6
- updated context menus to the new non jquery ones

## Version 4.0.5
- Updated content link to use default styling

## Version 4.0.4
- Changed order of operation so it's now possible to change productData item quantity directly in a macro

## Version 4.0.3
- Fixed issue with notifications preventing chat message from beeing created when crafting

## Version 4.0.2
- Fixed missing header controls

## Version 4.0.1
- Fixed import dialog

## Version 3.0.7
- Improved item fetching safety for edge cases

## Version 3.0.6
- Added better error handling for broken items

## Version 3.0.5
- Added compatibility for AppV2 item sheets

## Version 3.0.4
- Dropping an item on top of an item in a recipe will place it in the same box as that item instead of requiring to drop the item in the empty area of a box

## Version 3.0.3
- Added api endpoint for the cauldron application under ui.RecipeApp.CauldronApp

## Version 3.0.2
- Tooltips with item names now also have item quantity in case it's too much to be displayed by the quantity input

## Version 3.0.1
- Fixed cauldron matching logic for similar recipes

## Version 3.0.0
- V12 update

## Version 2.6.5
- Fixed quotes in image css

## Version 2.6.4
- Arguments can now be passed to the the condition macro

## Version 2.6.3
- More number parsing

## Version 2.6.2
- Added number parsing for tagged items

## Version 2.6.1
- Added CN translation

## Version 2.6.0
- Added header button to display in-progress crafting

## Version 2.5.5
- Fixed issue when loading items from compendiums under certain circumstances

## Version 2.5.4
- Fix for item consumption duplication on tagged ingridients

## Version 2.5.3
- reupload due to wrong upload

## Version 2.5.2
- Fix for an issue with loading items in the previous update

## Version 2.5.1
- Attempt at less agressive preloading to speed up Mastercrafted load times on slow servers

## Version 2.5
- Added new Tags system for generic ingridients

## Version 2.4
- Added new "Resource Items" - You can now configure ingridients that consume resources (such as spell slots \ Gold coins etc..)

## Version 2.3
- Added field for custom item quantity path for unsupported systems

## Version 2.2
- Fixed issue that would not let players discover recipes with the cauldron under certain conditions

## Version 2.0
- Expanded macro interface to allow for more manipulation of the crafting process, see the wiki for details- More informative messages for errors

## Version 1.7.9
<@&975747410678657125>**More QOL:**> - Searching for an ingredient name will filter for recipes that use that ingredient (or produce that result)> - Items that have a match for a recipe will have the mastercrafted button in their header buttons, clicking it will open the recipe manager with that item as a search term> - Item piles now have the crafting button (so you can use vaults as storage and craft directly from them for example)> - The mastercrafted recipe list is preloaded on startup to prevent long loading times the first time you open the application

## Version 1.7.8
Added new QOL feature, drag and dropping an item onto a book will create a new recipe with the same name and image as the item and add the item as the recipe result.

## Version 1.7.7
> - Fixed critical bug that reset the interface when attempting to edit a recipe.

## Version 1.7.6
> - Added filter button to searchbar to filter for only craftable recipes>> - Craftable recipes now have their image highlighted

## Version 1.7.5
Added customizable crafting sounds per book\recipeAdded Translationshttps://www.patreon.com/posts/79452700

## Version 1.0
*V10 Only*A simple yet effective crafting module for any system, create books, recipes, export and share! Make recipes with different outcomes or that can require alternate ingredients! Set permissions to specific players, require tools to craft and more!**Check out my 20+ FREE Modules as well as all my 15+ Premium ones here:** https://theripper93.com/**Check the post: **https://www.reddit.com/r/FoundryVTT/comments/x406ue/mastercrafted_a_system_agnostic_crafting_system/

