### Table of Contents
* [About](#about)
* [Configuration File Locations](#config)
* [Video/Graphics Options](#graphics)
* [Editng the Gamepad Controls](#gamepad)
* [Further reading and documentation](#readmore)

<a name="about"></a>
***
###  About
Stella is an emulator for the Atari 2600 game console, and takes its name from the console's codename. It is open source, and runs on most major modern platforms including Amiga, Windows, Mac OS X, Linux, Windows CE/Mobile, Dreamcast, GP2X, Nintendo DS, and Wii. Stella was originally written in 1996 (and known as Stella 96) by Bradford W. Mott, and is now maintained by Stephen Anthony.

<a name="config"></a>
***
###  Configuration File Locations
The configuraiton files for this component are located at:
```
/home/your_user/.retrorig-es/.stella
```

<a name="graphics"></a>
***
### Video/Graphics Options
If you do have trouble running Stella for an Atari 2600 Game, try changing your graphical mode to "Software Renderer," vs "OpenGL. The below two lines represent both modes in the `~/.retrorig-es/.stella/stellarc` file.

**OpenGL**  
```
video = opengl
```

**Software Renderer**  
```
video = soft
```

<a name="gamepad"></a>
***
###  Editing the Gamepad Controls
If you wish to correct the gamepad controls, run `Stella` from a terminal window or through Ubuntu's GUI. Be careful when editing controls, as overlapping assignments may turn the first control assignment to "none." 

<a name="readmore"></a>
***
###  Further Reading and documentation
[Stella on Sourceforge](http://stella.sourceforge.net/)