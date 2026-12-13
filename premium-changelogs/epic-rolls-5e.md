## Version 7.0.3
- Fixed duplicated icon in enrichers

## Version 7.0.1
- Added features abstractions registration

## Version 7.0.0
- `Epic Rolls 5e` is now `Epic Rolls` and it's system agnostic
- TheRipper93's System Abstraction (RSA) provides full features for all supported systems
- Unsupported systems still get a formula roll fallback

## Version 6.1.0
- Added ability to select multiple skills for Epic Rolls (shift/ctrl + click)
- Added toggle for Private Rolls
- Added configurable hotkey to open Epic Rolls window
- Added ability to open Epic Rolls window from inline rolls requests (new setting)

## Version 6.0.0
- Updated to V14

## Version 5.1.4
- Improved compatibility between Initiative rolls and certain automations
- Fixed API issue when passing Actors as full objects instead of uuids
- Removed translations

## Version 5.1.3
- Improved compatibility with legacy tools

## Version 5.1.2
- Fixed module crashing when handling items from other modules

## Version 5.1.1
- Fixed Tools in configuration window

## Version 5.1.0
- Updated to AppV2

## Version 5.0.4
- Fixed dark mode \ light mode issues with latestr dnd versions

## Version 5.0.3
- Updated button injection for latest fvtt update

## Version 5.0.2
- Removed reliance on broken dice so nice api to determine if the roll finished in favor of a more generic custom implementation that checks for the message visibility in chat

## Version 5.0.1
- Fix skill checks

## Version 5.0.0
- V13 Update

## Version 4.2.4
- Fixed blind rolls issue with latest dnd update

## Version 4.2.3
- Fixes and updates for dnd 4.1.x adv\dis and fast forward handling

## Version 4.2.2
- Updated for new roll methods in dnd 4.1

## Version 4.2.1
- Blind rolls question marks are no longer colored green\red if they are criticals or fumbles

## Version 4.2.0
- You can now roll initiative using epic rolls
- Added new "Roll Initiative" quick button in the Epic rolls recents menu (right click epic rolls button)
- Alt click the Quick roll initiative to use average initiative (owned vs non-owned tokens)

## Version 4.1.1
- Custom rolls now correctly parse attributes
- Added option for custom label

## Version 4.1.0
- Added new Custom Formula roll type

## Version 4.0.1
- Changed css paths for images to be relative

## Version 4.0.0
- V12 update

## Version 3.2.8
- Added workaround for bug in dsn api to wait for 3d rolls if 3d rolls are disabled on npcs

## Version 3.2.7
- fixed ptbr translation

## Version 3.2.6
- Updated pt-br translation
- Fixed spacing issues

## Version 3.2.5
- impreved apis

## Version 3.2.4
- added CN translation

## Version 3.2.3
- Internal api changes to preselect adv\dis

## Version 3.2.2
- Fix for hide names which was not actually fixed

## Version 3.2.1
- Roll messages now show the actor as the speaker
- Show dc and hide names now work correctly for players

## Version 3.2.0
- If an epic roll is set to allow rerolls, the epic roll will not end automatically, a button will instead appear to complete the epic roll

## Version 3.1.1
- Fixed Success condition requiring everyone to succeed instead of half when not using average
- Fixed show DC not showing dc

## Version 3.1.0
- Changed default sounds to be different from each other

## Version 3.0.9
- Improved API with queuing, routing and more - these are just internal changes to the api, the usage itself does not change
- If a user refreshes the page, the Epic roll is recovered

## Version 3.0.8
- Fix for blind rolls
- Added success status to api call

## Version 3.0.7
- Updated dice shake to lock the roll and shake for all users if one user is rolling
- Fixed macro api
- Fixed rolls getting potentially stuck

## Version 3.0.6
- Restored old setting to clean up messages after the epic roll

## Version 3.0.5
- Added Recap chat message at the end of the epic roll, by default it's GM only but can be disabled or made public in the settings!

## Version 3.0.4
- Added automatic color - the color will be picked depending on the ability of the roll
- Added button to save default roll options
- Improved the epic roll button in the chat roll options
- Improved API so modules like MidiQol can use epic rolls to request rolls

## Version 3.0.3
- Fixed missing translations
- Fixed issues with animations during outro

## Version 3.0.2
- Fixed issue with dice tray
- Fixes to some issues with dice so nice

## Version 3.0.1
- Added dice so nice support
- Fixed missing tools crashing initialization

## Version 3.0


## Version 3.0
- Massive revamp for DND 3.0
- Completely remade the module from scratch, with a new theme and interface
- You can now add arbitrary actors to the roll
- You can now have multiple contestants
- Added tool checks and death saves
- The contested roll can be different from the actors roll
- Added history of recent epic rolls

## Version 1.9.1
- Fixed manifest system compatibility

## Version 1.8
- Selecting Blind Roll will correctly execute a blind roll- Unselecting "Show Roll Results" will now send the final chat card with the results to the GM only

## Version 1.6
> - Fixed issue where rolls were not processed correctly under certain circumstances when Dice so Nice was not enabled.

## Version 1.5
Added Blind rollsAdded "hide contestant name"https://www.patreon.com/posts/79453648

