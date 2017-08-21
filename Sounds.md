This page is about setting up and playing sounds.

_**This page is outdated! The newer version can be found [here](https://github.com/PhilInTheGaps/GM-Companion/wiki/Audio-Tool)!**_

To be able to play sounds you have to create a folder in which you store your sound files in.  
Select the folder using the options menu. Click _Set Sound Folder_ and use the directory chooser to select it.  
Currently the only supported sound formats are _.mp3_ and _.wav_.

___

## Setup

Inside your sound folder create another one and name it for example _Fantasy_. You can create as many as you want, they are your basic scenarios. For example you can have _Fantasy_, _Science_Fiction_, _Old-West_, etc.  
It is recommended to not use spaces for folder names, instead use underscores (_). They will be shown as spaces inside the program.

Inside your scenario folder create anoter one for a situation (Like _Battle_).  
Your folder structure should look like this: _Sounds/Scenario/Situation_ e.g. _Sounds/Fantasy/Battle_

This is where you put your sound files.  
You can customize the buttons for the situations using [resources](https://github.com/PhilInTheGaps/GM-Companion/wiki/Resources).  
Since Beta 3.0 the changes should be visible instantly.

_Beta 2.9.1 and earlier:  
If you created new folders while the "GM-Companion" is running and don't want to restart the program, hit "Options" -> "Update Folders". This will pause the currently playing song and sound, so simply press Play to unpause them._
___

## Playing sound only once
_Beta 2 feature, not yet implemented in Beta 3.0._

This feature is available since Beta 2.9. If you want to play a sound only once e.g. a door opening, but don't want to manually toggle _Single Track Mode_, simply right-click on a sound button.
___

## Sound Controls

### Play  
Unpauses sound playback.

### Pause  
Pauses sound playback.

### Rewind  
Replays current sound from the beginning.

### Next  
Skips to the next song.

### Shuffle  
_Since Beta 3.0_  
Active by default. If active, the next sound is randomly selected.  

---

## Sound Options

### Set Sound Folder  
Opens a directory chooser to select your sound folder. For more information read the setup instructions above.

---

### Random Mode  
_Beta 2 feature, for newer versions read the Sound Controls section._  
If true, the sounds are not played in their default order, instead a random playlist is created. If the last sound of the list ends, a new list is generated.

### Single Track Mode  
_Beta 2 feature, was removed in Beta 3.0._  
Default = false. If true, only one sound is played. You have to press play manually to start the next sound.

### AutoPlay  
_Beta 2 feature, was removed in Beta 3.0._  
If true, sounds start playing when a situation button is clicked.