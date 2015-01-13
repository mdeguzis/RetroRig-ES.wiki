### Table of Contents
* [About EmulationStation](#about)
* [Using EmulationStation](#using)  
1.[ The Context Menu](#r-context)    
2.[ Browsing the main screen](#r-browse)      
3.[ Importing Games / Artwork and Info](#r-import)  
4.[ Changing emulator Launch settings](#r-settings)
* [Configuration File Locations](#config)  
* [Manually editing RCB](#manual)
* [Formats](#formats)

<a name="about"></a>
***
###  About EmulationStation
EmulationStation is a graphical and themeable emulator front-end that allows you to access all your favorite games in one place, even without a keyboard. It includes a custom theming system that gives you control over how each screen looks on a per-system basis, from the system select screen to the game list.

<a name="using"></a>
***
###  Using EmulationStation

Pending...

<a name="r-context"></a>
##### The Context Menu  

Pending

<a name="r-browse"></a>
##### Browsing the main screen  

Pending

Summary of browsing actions:

<a name="r-import"></a>
##### Importing Games / Artwork and Info

Pending

<a name="r-settings"></a>
##### Changing emulator Launch settings

Pending

##### Method 1

##### Method 2

Example:

Change:  
```  
Pending
```

To:    
```  
Pending
```

Replace the second lines option when you are done.

<a name="config"></a>
***
###  Configuration File Locations
The configuraiton files for this component are located at:
```
/home/your_user/.retrorig-es/.emulationstation/es_sytems.cfg
/home/your_user/.retrorig-es/.emulationstation/es_input.cfg
/home/your_user/.retrorig-es/.emulationstation/es_log.cfg
/home/your_user/.retrorig-es/.emulationstation/es_settings.cfg
```

<a name="manual"></a>
***
### Manaully editing EmulationStation

Pending

##### Code explanation

Pending

#### Other parameters:

Pending

##### Code explanation


<a name="formats"></a>
***
### Formats
EmulationStation accepts many formats for emulators, as well as many launch flags and options. Below is how RetroRig-ES currently has these setup:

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
#### Nintendo DS  
Emulator in use: desmume (libretro)  
Emulator parameters: %ROM%   
Accepted formats for ROMs: *.nds  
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