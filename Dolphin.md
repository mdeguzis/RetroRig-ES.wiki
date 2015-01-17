### Table of Contents
* [About Dolphin](#about)
* [Features](#features)
* [Configuration File Locations](#config)
* [Suggested System Requirements](#sysreq)
* [Games with multiple discs](#multidisc)
* [SDL Keymap codes](#sdlkeys)

<a name="about"></a>
***
###  About Dolphin
Dolphin is a free and open-source emulator of Nintendo GameCube, Wii and Triforce that runs on Windows, OS X, Linux, and Android. It was the first emulator to successfully run commercial Nintendo GameCube and Wii games, and is the only emulator capable of running commercial Wii games. Its name refers to the development codename for the GameCube.

**Using X.Org / Nouveau drivers is not supported under RetroRig-ES!**

<a name="features"></a>
***
###  Features

| In-Game Save | Save State   | Load State |  Resolution Support   |   Comments   |
|:--------------|:-----------:|:----------:|:---------------------:|:-------------|
|       X       |      X      |      X     | Handled by Emulator   |              |

<a name="config"></a>
***
###  Configuration File Locations
The configuraiton files for this component are located at:
```
/home/your_user/.retrorig-es/.dolphin-emu/
/home/your_user/.retrorig-es/.dolphin-emu/Config
```

<a name="sysreq"></a>
***
###  Suggested System Requirements
Because both Gamecube and Wii games run under Dolphin, each have different system requirements. Dolphin makes use of two processors if present! Please see the official [Dolphin FAQ](https://dolphin-emu.org/docs/faq/) for a list of the current system requirements.

<a name="multidisc"></a>
***
###  Games with multiple discs
Games with more than one disc must be swapped with the letter "C" hotkey. This will bring up a file browser window, which unfortunately means you must use a keyboard or mouse to select the second disc. I am doing my best to find a way around this. I understand this goes against my vision of having RetroRig-ES completely gamepad friendly, but it will still allow those 2 disc games to function in ROM Collection browser.

Please bear with me until I seek a solution on this.

<a name="sdlkeys"></a>
***
###  SDL Keymap codes
[SDL_keysym.h](https://github.com/mirror/dolphin-emu/blob/master/Externals/SDL/include/SDL_keysym.h) is the SDL keymap file in the Dolphin source code. You can also find a dump of the text [here](https://gist.github.com/ProfessorKaos64/341b3fb64272345e37c2). 
