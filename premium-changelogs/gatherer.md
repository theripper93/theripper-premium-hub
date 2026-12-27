## Version 6.0.3
- Added `Keep Linked Tiles Together` to Gathering Nodes

## Version 6.0.2
- Added features abstractions registration

## Version 6.0.1
- Added option to Gatherer pages config: Gather Mode, Roll or Choose. Roll draws from the table as usual, Choose lets the user select which item they're going for.

## Version 6.0.0
- Added multiple checks per page, all of which must succeed
- Added a Pulls per Character limit
- Added respawn modes: full reset or one pull regained per interval
- Added an option for failed attempts to use a pull
- Added critical successes with bonus pulls, a quantity multiplier and a critical margin
- Added a Mishap Table drawn on failure
- Added Player Visibility: show odds, hide odds or hide items until gathered
- Added Gatherer Node region behavior: a Gather button appears for tokens inside the region
- Added six minigames: Classic, Fishing, Mining, Herbalism, Hunting and Harvesting
- Added Harvest by Creature Type with weighted random pages and pulls per type
- Added a Harvest button above defeated creatures once combat is over
- Requires Foundry v14 and TheRipper93's System Abstraction.

## Version 5.0.3
- Fixed Gathering spots not updating on API calls
- Fixed Gathering spots not resetting on time advancement

## Version 5.0.2
- Fixed style when Gatherer page is used as embed

## Version 4.2.5
- Fixed text results not showing in chat
- FoundryVTT v13

## Version 5.0.1
- Fixed text results not showing in chat

## Version 5.0.0
- Updated to V14

## Version 4.2.4
- Improved compatibility with automations
- Fixed Ctrl/Alt + Click for automatic dis/adv
- Removed translations

## Version 4.2.3
- Fixed items not being added to inventory

## Version 4.2.2
- Improved compatibility between specific quantities per item and multiple items per draw

## Version 4.2.1
- Fixed gathering not working until the linked table is updated

## Version 4.2.0
- Added possibility to set individual quantities for table results/items

## Version 4.1.9
- Harvest Resource Value checks for resource < value only if resource is negative.
- Checks with positive resource (like HP > 0) has been reverted to value = resource to keep backward compatibility

## Version 4.1.8
- Changed Harvest Resource Value check to pass if resource <= value instead of resource = value
- This will accomodate systems that allow negative resources (like HP)

## Version 4.1.7
- Fixed error message

## Version 4.1.6
- Improved compatibility with legacy tools

## Version 4.1.5
- Improved robustness in tool parsing

## Version 4.1.4
- Gatherer pages can now be embedded using the @Embed enricher

## Version 4.1.3
- Fixed modifiers activation order

## Version 4.1.2
- Changed buttons handling for increased module compatibility
- Readded header in edit window
- Improved edit window styling

## Version 4.1.1
- Fixed compendium migration not working

## Version 4.1.0
- Updated to AppV2
- Migrated from using Text journal page to Custom Gatherer Type journal page
- Added support for nested tables
- Added support for non-item table results (eg: actors, text)
- Added option to alter quantity based on DC result

## Version 4.0.2
- Fix ability checks in dnd5e

## Version 4.0.1
- Fixed issue with roll table results not in compendiums

## Version 4.0.0
- V13 Update

## Version 3.0.9
- updated roll tool logic for latest dnd version

## Version 3.0.8
- added gathering api

## Version 3.0.7
- Expression field will use an existing macro if a macro name is provided

## Version 3.0.6
- Fixed harmless error upon gathering

## Version 3.0.5
- Fixed some issues with GM data forwarding which failed to update the remaining draws on harvestable tokens

## Version 3.0.4
- Fixed issue with harvesting logic running for both player and gm causing an (harmless) error

## Version 3.0.3
- Forgot to remove dependency from manifest

## Version 3.0.2
- Removed socketlib dependency in favor of internal library

## Version 3.0.1
- Added workaround for rolling module bugs

## Version 3.0.0
- V12 update

## Version 2.3.7
- Fixed quotes in image css

## Version 2.3.6
- Fixed missing quotes in image url preventing files with spaces from working

## Version 2.3.5
- Added setting to configure system item quantity

## Version 2.3.4
- updated tool check logic

## Version 2.3.3
- Fixed issue with image path with special characters not showing

## Version 2.3.2
- updated for new better rolltables version

## Version 2.3.1
- added CN translation

## Version 2.3
- Fixed resource path for harvesting creatures not working correctly

## Version 2.2
- Small fix for deprecated method

## Version 2.1
- When harvesting, if no resource path is set , gatherer will allow the harvest operation

## Version 2.0
- Added new `Gatherer` header button to non-player-owned actors
- You can now assign a gatherer page to an actor, if the actor can be harvested players will be able to gather resources from it
- Added hotkey (Shift+G) to gather resources from an actor

## Version 1.6
- Added pre gather hook

