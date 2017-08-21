This page is about the webradio feature available since Beta 3.0.

_**This page is outdated! The newer version can be found [here](https://github.com/PhilInTheGaps/GM-Companion/wiki/Audio-Tool)!**_

_This feature is still under development and subject to change._

---

Currently there are only two webradios configured by default:  
[Radio Rivendell](https://www.radiorivendell.com/) and [MMORPG Radio](http://mmorpg-radio.de/).  

To start streaming music from a radio select it through the combo box and hit "Play".  

---

## Adding Radio Stations  

1. Set the name of the radio station
2. Paste the URL to the mp3 stream (Playlist formats like m3u are currently not supported but it is on my ToDo list)
3. (optional) Enter a description
4. Press "Add Radio"

You should now be able to select your newly added radio station through the combo box.

---

## Radio Controls  

### Play  
Unpauses the stream.

### Pause  
Pauses the stream.

---

## Metadata  
Even though metadata information for music is supported, it is not for webradios.  
As it turns out, it is trickier to implement as Qt does not seem to catch the metadata.  Maybe support for it will be added in the future using a third party library.