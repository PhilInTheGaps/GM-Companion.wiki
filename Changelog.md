# Changelog

## Release 1.0.2
- **Additions**
	- Added audio cover art showcase

- **Improvements**
	- Audio Editor: When a new path for a missing file was set and the file was found, automatically try this new path with all other missing files
	- Audio Player: Sound playlists are now automatically removed when they have finished
	- Audio Player: Audio element button size is now dynamic and a full row fills all the available space
	- Audio Player: Improved performance
	- Spotify: Auth process is now done in WebEngineView instead of the default web browser
		
- **Fixes**
	- Fixed Spotify playlists not clearing when changing projects in audio editor
	- Fixed audio volume scale
	- Fixed radios crashing on Linux

## Release 1.0.1
- **Additions**
	- Added alternative menu style
	
- **Improvements**
	- Moved volume sliders into popup box and made them larger
	
- **Fixes**
	- Fixed invisible icons

## Release 1.0

- **Additions**
  - **Audio Tool**
    - All files that are actually being used in project can be exported to a folder
    - Added experimental spotify implementation
  - **Tools**
    - Added item shop tool
  - **UI**
    - Added Font Awesome icons

- **Improvements**
  - **Completely reworked UI**
  - **Audio Tool**
    - Editor now marks missing files, if the file was moved the new new folder can be set
    - Linux version now uses TagLib for meta data reading
  - **Map Tool**
    - Now has tabs, maps are now organized in subfolders
  - **Dice Tool**
    - Complete tool overhaul
    - Added visual feedback
  - **Combat Tracker**
    - Complete tool overhaul
  - **Character Tool**
    - Now only displays images of the character sheet
  - **Unit Converter**
    - Complete tool overhaul
    - Custom units can now be removed
  - **Addons**
    - Some addons are now included in the program

## Beta 3.3

- **Additions**
  - Added Combat Tracker and combined it with the dice tool
  - Added sidebar navigation, removed tab system
  - Added changelog to about dialog


- **Removals**
  - Removed Start page


- **Misc**
  - Cleaned up UI
  - Bug fixes

## Beta 3.2

- **Additions**
  - Added [AudioTool](https://github.com/PhilInTheGaps/GM-Companion/wiki/Audio-Tool) that combines the music, sound and radio tools of previous versions
  - Added option to set the font and point size of notes
  - Added loading splashscreen
  - Added logs for easier bug fixing
  - Added new character sheet system that replaces the old one
  - Added "Bonus Dice" feature to the dice tool
  - Added character sheet template feature for addons
  - Added option to show different blog entries (All entries or only entries regarding releases)


- **Improvements**
  - Ubuntu 15.05 and all newer versions are now supported
  - The program is now also available for Ubuntu i386, arm64, armhf and ppc64el systems
  - The notes directory can now be changed
  - Map Viewer now supports mouse dragging
  - Improved settings.ini grouping
  - Improved checking for updates
  - Cleaned up UI of many tools

## Beta 3.1.1

- **Additions**
  - Added notes rot13 encryption
  - Added release notes

- **Improvements**
  - Obsolete files should now be removed when updating to a newer version

- **Fixes**
  - Fixed typos in german translation

## Beta 3.1

- Added unit converter
- Added translation support (Currently only English and German)
- Added grouping feature for music
- Added a second music and sound button style
- Added option to set the amount of generated names
- Fixed glitchy window size on monitors smaller than full hd
- Custom internet radio stations can now be added
- Added Qt-StyleSheet support
- Improved (?) UI
- Added Settings-Window
- Added Notes

## Beta 3.0

- Added rss feed from the [GM-Companion blog](https://philinthegaps.github.io/GM-Companion/)
- Changed media control buttons to have icons instead of text
- Moved media controls to the bottom of the screen to save space
- Added a changelog
- Added support for webradios
- Added music controls when hovering icon in taskbar
- Added name generator
- Added character overview
- Improved Maps-Viewer with zoom function
- Greatly improved memory usage
- Added function to check for updates
- Added function to open wiki
- Added function to report bugs
