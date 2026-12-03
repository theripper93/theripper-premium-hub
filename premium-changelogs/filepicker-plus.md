## Version 6.1.2
- Audio preview is now a choice: off, on hover, or a play/stop button on each sound
- Added Audio Preview Max Duration to stop previews after a set number of seconds

## Version 6.1.1
- updated to use lbwrapper if present for window resizing

## Version 6.1.0
- drag and drop images now works on token layer and sounds in sounds layer
- added right click menu on file with previous copy url option and place on scene \ set as background
- filepicker can now be resized with a handle instead of the resize options
- improved previews

## Version 6.0.1
- Fixed multiple Apply buttons in forms

## Version 6.0.0
- Updated to V14

## Version 5.0.8
- more improvements to sidebar injection

## Version 5.0.7
- moved sidebar injection to later hook

## Version 5.0.6
- Fixes to styles and sizing for core css changes

## Version 5.0.5
- Fixed issue with sidebar picker activating while the tab was inactive

## Version 5.0.4
- Added localization

## Version 5.0.3
- Changed file picker type to any

## Version 5.0.2
- Fixed issues with latest foundry release and filepicker reopening

## Version 5.0.1
- Fixed layout issues with folders without subfolders

## Version 5.0.0
- Filepicker+ reborn. Scrapped and rewritten from scratch for V13. Some minor features are missing but the bulk is there, including improved fixes to the audio previews getting stuck.

## Version 4.3.3
- Swapped browser native clipboard helper with foundry one for better compatibility

## Version 4.3.2
- Added missing lib wrapper requirement to manifest

## Version 4.3.1
- Added workaround to escape key closing sidebar filepicker

## Version 4.3
- Added anonymus crossorigin to video previews to avoid issues with chrome caching and other modules

## Version 4.2
- Fixed coloring on some labels beeing invisible

## Version 4.1
- If the sidebar file picker is in a folder which contains folders but no files, the folder view will be forced to be expanded

## Version 4.0
- V12 update

## Version 3.11
- Fixed button placement issue

## Version 3.10
- Added image\video size to preview tooltips
- Video previews are now sized correctly

## Version 3.9
- Improvements to grid view and style
- Fixed issue where the file list could not be the whole size of the filepicker window
- Right clicking the sidebar picker button will open a new filepicker
- Filepicker can now be resized vertically

## Version 3.8.1
- Fixed filepicker window not minimizing correctly

## Version 3.8
- Fixed theme colors for Favourites and Grid Size input

## Version 3.5
- Added new recursive file upload. Dropping a folder on the FilePicker will now recreate the folder and subfolder structure of the dropped data!https://streamable.com/vqwa3g

## Version 2.4
> Fixed some styling>> Added option to disable Filepicker+ Color theme (useful if you have a themed module or system and having issues)

## Version 2.1
- Fixed Escape issues with sidebar picker and other minor bugs**NEW:**> *You can now drop Tokens and Sounds directly to the canvas:*>> If you drop an **image** while on the **token layer** it will be dropped as a **Token**! The size of the token is determined by the "Asset Grid Size" field (eg, 100 will make the token 1x1, 200 2x2 etc...)>> Dropping a **sound** will create it on the scene, The sound will be created with a Diameter equal to the "Asset Grid Size" (in units). Eg. With a asset grid size of 100 the sound will be created with a 50ft radius.>> If you have an input selected (for example the token image in the token config) Selecting a file in the sidebar picker will set that text input to the clicked fileDownload: https://www.patreon.com/posts/74214151

