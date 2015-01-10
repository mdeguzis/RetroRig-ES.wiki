### Table of Contents
* [About ROM Collection Browser](#about)
* [Using Rom Collection Browser](#using)  
1.[ The Context Menu](#r-context)    
2.[ Browsing the main screen](#r-browse)      
3.[ Importing Games / Artwork and Info](#r-import)  
4.[ Changing emulator Launch settings](#r-settings)
* [Configuration File Locations](#config)  
* [Manually editing RCB](#manual)
* [Formats](#formats)

<a name="about"></a>
***
###  About ROM Collection Browser
With this XBMC addon you can browse and launch emulator roms and standalone games (Windows, Linux, Mac and Xbox). It will scrape game info and artwork from various online sources or imports local available game descriptions, images and videos. RCB can also parse simple text and xml files with additional game information like genre, publisher, developer, release year, etc. 

<a name="using"></a>
***
###  Using ROM Collection Browser

Using RCB is quite easy. Refer to the [gamepads](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Gamepads) section for the layout of the controller you are using. Most of it is self explanatory, but here are some hints:

<a name="r-context"></a>
##### The Context Menu  
The context button (X on the 360 controller or □ square on PS3) will bring up a list of things you can do with RCB. From here you can import games or scrape the game systems for artwork, as well as define favorite games you can easily launch from the fly-in search menu (by pressing left) There are other advanced settings here, which are best left to the developer page below.

![alt text](http://i.imgur.com/iTRY6iI.jpg "RCB Main")

<a name="r-browse"></a>
##### Browsing the main screen  
The only thing to be aware of, is if you chooose to skip the game scrapers for obtaining boxart and game information, the default large view can look a little sparse. By default, pressing down on the dpad a few times will pop up a small bar that will allow you to change the view to something you would prefer. Depending on your current view, you may have to press right on the dpad a few times to get this same menu. Pressing up will always bring down the emulator sort screen (for now).  

Summary of browsing actions
* Left - filter menu with submenus)
* Right - Game info)
* Right (twice) - Game artwork view
* Up/Down - browser games
* "C" on your keybaord, or the assigned gamepad button ([Gamepad Layouts](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Gamepads#layouts))

<a name="r-import"></a>
##### Importing Games / Artwork and Info
A common question or issue is folks not getting the proper game artwork or meta information. There are a few things you can do:
* Try a different scraper as the first one in the list when importing games
* Choose to "rescrape selected title" using the context menu (C on keybaord or see the [gamepads](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Gamepads#layouts) section for XBMC controls)
* Visit the game scraper's website, and manually search for the game. Often enough, you can simply adjust the title of the Game, and it will pull in the proper animation
* Adjust the scraping mode to a more "loose" mode that may match the title you are looking for
* Add the game art manually from file ("local" scraper option)

For **Neo Geo (AES) users**, it is best to use the "Interactive: Select Matches" mode. The default scraper should be "GiantBomb.com" (preset scraper). You will sometimes get artwork for, say Sega Saturn, or Neo Geo CD, but artwork is better than no artwork! This is what the source scraper website has uploaded. If you wish to have proper artwork, you will need to contact or work with the scraper site to get the proper artwork uploaded. Some sites allow you to upload proper artwork without trouble. You can also change the scraper to local artwork and select a file.

The current list of scraping websites (base on RCB's config.xml) is:
* [www.thegamesdb.net](http://www.thegamesdb.net)
* [www.archive.vg](http://www.archive.vg)
* [www.mobygames.com](http://www.mobygames.com)
* [www.giantbomb.com](http://www.giantbomb.com)
* [www.maws.mameworld.info](http://www.mameworld.info/)

For all other information, please see the [RCB Google Code](https://code.google.com/p/romcollectionbrowser/) page.

<a name="r-settings"></a>
##### Changing emulator Launch settings
RetroRig-ES (since 0.9.x) uses it's own "dotfile", meaning, instead of configuration files living in your user directory in areas like `~/.xbmc` or `~/.mame`, the project employs its own dotfile called `.retrorig-es`. This is done to separate our configuration files from anything the user has, avoiding confrontation and conflicting scenarios.

##### Method 1
For Ubuntu Beta Users (soon to merge to master after testing), you can use the "RetroRig-ES Settings" menu from the main screen of RetroRig-ES. Some files are text-only and require editing those files and knowledge of how to do so. Please see the [Individual Components](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Individual-Components) page for help, as well as the [Advanced Configuration](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Advanced-Configuration) wiki page. Both of those pages will expand over time.

##### Method 2
One way to tweak your settings (rather than copy files outside.retrorig-es into the ~/.retrorig-es area), is to remove the emulator params, and relaunch RCB. This time the emulator will pop up (for those that have a gui), and you can tweak your settings. Otherwise, please see the emulators standalone wiki page for configuration file locations.

Example:

Change:  
```  
<emulatorCmd>/usr/games/dolphin-emu</emulatorCmd>
<emulatorParams>-b -e "%ROM%"</emulatorParams>
```

To:    
```  
<emulatorCmd>/usr/games/dolphin-emu</emulatorCmd>
<emulatorParams></emulatorParams>
```

Replace the second lines option when you are done.

<a name="config"></a>
***
###  Configuration File Locations
The configuraiton files for this component are located at:
```
/home/your_user/.retrorig-es/.xbmc/addons/script.games.rom.collection.browser
/home/your_user/.retrorig-es/.xbmc/userdata/addon_data/script.games.rom.collection.browser
```

<a name="manual"></a>
***
### Manaully editing RCB

```
<RomCollection id="11" name="MAME">
  <useBuiltinEmulator>False</useBuiltinEmulator>
  <gameclient />
  <emulatorCmd>/usr/games/mame</emulatorCmd>
  <emulatorParams>"%ROM%"</emulatorParams>
  <romPath>/home/test/RetroRig-ES/ROMs/MAME/*.zip</romPath>
  <saveStatePath />
  <saveStateParams />
  <mediaPath type="boxfront">/home/test/RetroRig-ES/Artwork/MAME/boxfront/%GAME%.*</mediaPath>
  <mediaPath type="title">/home/test/RetroRig-ES/Artwork/MAME/title/%GAME%.*</mediaPath>
  <mediaPath type="gameplay">/home/test/RetroRig-ES/Artwork/MAME/gameplay/%GAME%.*</mediaPath>
  <mediaPath type="action">/home/test/RetroRig-ES/Artwork/MAME/action/%GAME%.*</mediaPath>
  <mediaPath type="marquee">/home/test/RetroRig-ES/Artwork/MAME/marquee/%GAME%.*</mediaPath>
  <mediaPath type="romcollection">/home/test/RetroRig-ES/Artwork/MAME/RCB/%ROMCOLLECTION%.*</mediaPath>
  <mediaPath type="cabinet">/home/test/RetroRig-ES/Artwork/MAME/cabinet/%GAME%.*</mediaPath>
```
##### Code explanation
In the example above, you will see a common block of XML you can alter for ROM Collection Browser, if you should want to use other emulators. Much of this and other information can be found on the [RCB Main Website](http://code.google.com/p/romcollectionbrowser/). 
* **useBuiltinEmulator**  
RCB Can use built in emulators, but honestly, I've never tried them extensively.
* **emulatorCmd**   
This is where you can subsite the command of you emulator you would want to use. To find out the path, type `which zsnes`, for ZSNES, as an example. Substitue your own emulator name of course.
* **emulatorParams**  
Here you can specify command line parameters, such as `--fullscreen --escape-exit "%ROM%"` for PPSSPP.
* **romPath**  
This pre-set to the root install directory, but you can change your ROM path here. Notice the ending `*.zip` line. This tells RCB what formats are accetpable to import. Each `<romPath></romPath>` should be on a sepearte line. If you were to type the formats `*.zip,*.bin` in the RCB gui, it woud show two lines, rather than one in the example.
* **saveStatePath**  
This is typically handled by the emulator but can be changed.
* **mediaPath type**  
These sections denote where box art and other marquee/graphical images can/will be stored for a given game system.

#### Other parameters:
````
<useEmuSolo>False</useEmuSolo>
<usePopen>False</usePopen>
<ignoreOnScan>False</ignoreOnScan>
<allowUpdate>True</allowUpdate>
<autoplayVideoMain>True</autoplayVideoMain>
<autoplayVideoInfo>True</autoplayVideoInfo>
<useFoldernameAsGamename>False</useFoldernameAsGamename>
<maxFolderDepth>99</maxFolderDepth>
<doNotExtractZipFiles>False</doNotExtractZipFiles>
<diskPrefix>_Disk</diskPrefix>
<imagePlacingMain>gameinfobig</imagePlacingMain>
<imagePlacingInfo>gameinfosmall</imagePlacingInfo>
<scraper name="thegamesdb.net" replaceKeyString="" replaceValueString="" />
<scraper name="archive.vg" replaceKeyString="" replaceValueString="" />
<scraper name="mobygames.com" replaceKeyString="" replaceValueString="" />
````
##### Code explanation
* **useEmuSolo**  
Solo mode means that RCB tries to quit XBMC before it launches the emulator
* **usePopen**  
Popen is just another way to launch emulators from XBMC. If you have trouble with launching emulators from RCB it is worth to try if this option helps to solve your issues. 
* **allowUpdate**  
If set to "False" RCB won't update your already imported game descriptions. All additional files (e.g. screenshots) will be imported if not already in database. 
* **autoplayVideo**  
Automatically starts video playback while browsing the game list if a video is available for the selected game. Read this guide to learn how to add videos to your Rom Collection. 
* **autoplayVideoInfo**  
Automatically starts video playback when launching the info window if a video is available for the selected game. Read this guide to learn how to add videos to your Rom Collection. 
* **useFoldernameAsGamename**  
Pretty much as described
* **maxFolderDepth**  
Default is 99. If you really have a game nested in more than 99 folders, Jay-Z is most likely the least of your problems.
* **doNotExtractZipFiles**  
This is normally false, but if you wish, you can make this true so you keep zipped files inttact
* **diskPrefix**  
I am not entirely sure what this is for.
* **imagePlacingMain**  
With the image placing options you can select which image types are shown in which image controls. Note that not all RCB skins fully support image placing. Atm only the default Confluence skin has full image placing support. 
* **imagePlacingInfo**  
Same as above, but a secondary area to change the layout.
* **scraper name**  
Here you can change the order of the scrapers or delete the ones already made. This mainly is for ordering, as you cannot just substitute a website name here.

<a name="Emulator specific configurations"></a>
***
### Formats
RCB accepts many formats for emulators, as well as many launch flags and options. Below is how RetroRig-ES currently has these setup:

#### Atari 2600
Emulator in use: Stella  
Emulator parameters: %ROM%    
Accepted formats for ROMs: *.bin  
Notes:
 
***
#### Atari Lynx
Emulator in use: Mednafen  
Emulator parameters: %ROM%    
Accepted formats for ROMs: *.lnx  
Notes:  Requires BIOS bios files, see [Mednafen](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/mednafen)

***
#### Game Boy  
Emulator in use: mednafen  
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip,*.gb   
Notes:   

***
#### Game Boy Color  
Emulator in use: mednafen  
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip,*.gbc  
Notes:  

***
#### Game Boy Advance  
Emulator in use: mednafen  
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip,*.gba   
Notes:   

***
#### MAME
Emulator in use: MAME (Ubuntu build)    
Emulator parameters: %ROM%      
Accepted formats for ROMs: *.zip  
Notes: Some games require BIOS files to be placed under RetroRig-ES/ROMs/MAME  

***
#### Neo-Geo AES
Emulator in use: MESS  
Emulator parameters: neocdz -cdrom "%ROM%"     
Accepted formats for ROMs: *.zip   
Notes: Requires BIOS files be placed under RetroRig-ES/BIOS/MESS  

***
#### Neo-Geo CDZ
Emulator in use: MESS  
Emulator parameters: neocdz -cdrom "%ROM%"     
Accepted formats for ROMs: *.cue   
Notes: Requires BIOS files be placed under RetroRig-ES/BIOS/MESS  

***
#### Nintendo 64
Emulator in use: mupen64plus  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.v64,*.z64,*.zip, *.bin 
Notes:   

***
#### Nintendo Gamecube
Emulator in use: Dolphin  
Emulator parameters: -b -e "%ROM%"     
Accepted formats for ROMs: *.iso   
Notes:  

***
#### Nintendo Entainment System
Emulator in use: mednafen  
Emulator parameters: %ROM%  
Accepted formats for ROMs: *.zip,*.nes  
Notes:   

***
#### Nintendo Wii
Emulator in use: Dolphin  
Emulator parameters: %ROM%  
Accepted formats for ROMs: *.iso 
Notes: 

***
#### Playstation Portable (PSP)  
Emulator in use: PPSSPP    
Emulator parameters: --fullscreen --escape-exit "%ROM%  
Accepted formats for ROMs: *.iso  
Notes:   

***
#### PSX / Playstation 1 (PSX/PS1)
Emulator in use: mednafen    
Emulator parameters: %ROM%  
Accepted formats for ROMs: *.cue  
Notes: You must specify .toc or .cue (with .bin or .img) file, if you use .bin directly, it will recognize how genesis/megadrive rom. Requires BIOS bios files, see [Mednafen](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/mednafen)

***
#### Playstation 2 (PSX/PS1)
Emulator in use: mednafen    
Emulator parameters: %ROM%  
Accepted formats for ROMs: *.cue, *.iso 
Notes: Requires BIOS bios files, see [PCSX2](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/PCSX2) for more

***
#### Super Nintendo Entertainment System
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *zip,*.smc
Notes:  

***
#### Sega Game Gear
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.gg
Notes:  

***
#### Sega Master System
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.sms
Notes:  

***
#### Sega 32X
Emulator in use: Gens GS  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.bin, *.32x   
Notes:  

***
#### Sega CD
Emulator in use: Gens GS  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.iso   
Notes:  

***
#### Sega Genesis
Emulator in use: Gens GS  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip,*.bin   
Notes:  

***
#### Turbographx 16
Emulator in use: mednafen  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.zip ,*.PCE 
Notes:  