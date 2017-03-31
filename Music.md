This page is about setting up and playing music.

To be able to play music you have to create a folder in which you store your music files in.  
Select the folder using the options menu. Click _Set Music Folder_ and use the directory chooser to select it.  
Currently the only supported music formats are _.mp3_ and _.wav_.

___

**Setup**

Inside your music folder create another one and name it for example _Fantasy_. You can create as many as you want, they are your basic scenarios. For example you can have _Fantasy_, _Science_Fiction_, Old-West, etc.  
It is recommended to not use spaces for folder names, instead use underscores (_). They will be shown as spaces inside the program.

Inside your scenario folder create anoter one for a situation (Like _Travel_).  
Your folder structure should look like this: _Music/Scenario/Situation_ e.g. _Music/Fantasy/Travel_

This is where you put your music files.  
You can customize the buttons for the situations using [resources](https://github.com/PhilInTheGaps/GM-Companion/wiki/Resources).

If you created new folders while the "GM-Companion" is running and don't want to restart the program, hit _Options -> Update Folders_. This will pause the currently playing song and sound, so simply press _Play_ to unpause them.
___

**Song List**

The song list becomes visible when a situation button is clicked. The list shows every song in the selected folder. Double clicking a song in the list makes it the currently played one.

___

**Playing music from multiple situations**

This feature is available since Beta 2.9. Situations can be combined by holding _SHIFT_ while selecting a situation.
___

**Music Options**

**Set Music Folder**  
Opens a directory chooser to select your music folder. For more information read the setup instructions above.

**Random Mode**
If true, the songs are not played in their default order, instead a random playlist is created. If the last song of the list ends, a new list is generated.

**Single Track Mode**
Default = false. If true, only one song is played. You have to press play manually to start the next song.

**AutoPlay**
If true, music starts playing when a situation button is clicked.

**FadeOut**
If true, music fades out when only a few seconds are left (By default 3). You can change this value by opening the _settings.txt_ and setting a value at _FADE_DURATION=_, though it is not recommended to use a value obove 5.

**Song List Position** (Since Beta 2.9)
Sets the position of the song list. True = right window side, False = bottom.