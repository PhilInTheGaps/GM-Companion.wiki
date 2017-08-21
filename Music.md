This page is about setting up and playing music.

_**This page is outdated! The newer version can be found [here](https://github.com/PhilInTheGaps/GM-Companion/wiki/Audio-Tool)!**_

To be able to play music you have to create a folder in which you store your music files in.  
Select the folder using the options menu. Click _Set Music Folder_ and use the directory chooser to select it.  
Currently the only supported music formats are _.mp3_ and _.wav_.

## Content  
[Setup](#setup)  
[Song List](#song-list)  
[Multiple Situations](#playing-music-from-multiple-situations)  
[Grouping Situations](#grouping-situations)  
[Controls](#music-controls)  
[Options](#music-options)  

___

## Setup

Inside your music folder create another one and name it for example _Fantasy_. You can create as many as you want, they are your basic scenarios. For example you can have _Fantasy_, _Science_Fiction_, _Old-West_, etc.  
It is recommended to not use spaces for folder names, instead use underscores (_). They will be shown as spaces inside the program.

Inside your scenario folder create anoter one for a situation (Like _Travel_).  
Your folder structure should look like this: _Music/Scenario/Situation_ e.g. _Music/Fantasy/Travel_

This is where you put your music files.  
You can customize the buttons for the situations using [resources](https://github.com/PhilInTheGaps/GM-Companion/wiki/Resources).  
Since Beta 3.0 the changes should be visible instantly.

_Beta 2.9.1 and earlier:  
If you created new folders while the "GM-Companion" is running and don't want to restart the program, hit _Options -> Update Folders_. This will pause the currently playing song and sound, so simply press _Play_ to unpause them._
___

## Song List

The song list becomes visible when a situation button is clicked. The list shows every song in the selected folder. Double clicking a song in the list makes it the currently played one.

Since Beta 3.1 it is also possible to disable the song list. Changing to a specific song is also possible via the title combo box.

___

## Playing music from multiple situations

This feature is available since Beta 2.9. Situations can be combined by holding _SHIFT_ while selecting a situation.
___

## Grouping Situations

*This feature will change in the future!*  
Situations can be grouped together in the options menu.  
Open the menu, head to the "Music" tab and select the scenario you want to add a group to.  
Write the name of your new group into the line edit and click "Add Group".  
Select it through the groups spinbox and click "Select folder(s) to add".  
This opens a new window where you can select all the situation folders you want to add to the group.  
When you are done, click "Save Folders".
___

## Music Controls

### Play  
If playback was paused, unpauses it.

### Pause  
Pauses music playback.

### Rewind  
Replays the current song from the beginning.

### Next  
Skips to the next song.

### Shuffle  
_Since Beta 3.0_  
Active by default. If active, the next song is randomly selected.  

---

## Music Options

### Set Music Folder  
Opens a directory chooser to select your music folder. For more information read the setup instructions above.

### Display Music Track List  
If enabled, a list of all the songs in the scenario is displayed on the right side of the screen.  
Double clicking a song plays it. The same can be achieved by selecting a song from the spinbox in the music control area.

---

### Random Mode  
_Beta 2 feature, for newer versions read the _Music Controls_ section._  
If true, the songs are not played in their default order, instead a random playlist is created. If the last song of the list ends, a new list is generated.

### Single Track Mode  
_Beta 2 feature, for newer versions read the _Music Controls_ section._  
Default = false. If true, only one song is played. You have to press play manually to start the next song.

### AutoPlay  
_Beta 2 feature, was removed in Beta 3._  
If true, music starts playing when a situation button is clicked.

### FadeOut  
_Beta 2 feature, was removed in Beta 3._  
If true, music fades out when only a few seconds are left (By default 3). You can change this value by opening the _settings.txt_ and setting a value at _FADE_DURATION=_, though it is not recommended to use a value obove 5.

### Song List Position (Since Beta 2.9)  
_Beta 2 feature, since Beta 3 the song list is always displayed on the right._  
Sets the position of the song list. True = right window side, False = bottom.