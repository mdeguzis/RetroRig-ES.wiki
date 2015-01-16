### Controller Layout: Playstation 3 Sixaxis Controller

* [3DO (beta only)](#3do)
* [Atari 2600](#at2600)
* [Atari Lynx](#lynx)
* [Bandai Wonderswan (beta only)](#wswan)
* [Gamecube](#gamecube)
* [GB](#gb)
* [GBA](#gba)
* [GBC](#gbc)
* [MAME](#mame)
* [Neo Geo CDZ](#neocdz)
* [Neo Geo AES](#neoaes)
* [NES](#nes)
* [Nintendo 64](#n64)
* [Nintendo DS](#nds)
* [Playstation 2](#ps2)
* [Playstation Portable](#psp)
* [PS1/PSX](#ps1)
* [ScummVM (beta only)](#svm)
* [Sega CD/32X](#cd32x)
* [Sega Game Gear](#gg)
* [Sega Genesis](#gen)
* [Sega Master System](#sms)
* [SNES](#snes)
* [TurboGraphx 16](tb16)
* [Virtual Boy (beta only)](#vb)
* [Wii](#wii)
* [XBMC](#xbmc)

<a name="3do"></a>
***
#### 3DO
This emulator is currently being implemented in the beta branch(s) and is not yet complete!!!
````
Primary Control: dpad
A (□ square)
B (× cross)
C (△ triangle)
L (R1)
R (L2)
Options (Select)
Pause (Start)
Quick Save State (not supported at the moment)
Quick Load State (not supported at the moment)
````

<a name="at2600"></a>
***
#### Atari 2600
````
Primary Control: Joystick
Paddle Game Control: Joystick left/right
Fire (× cross)
Booster top trigger (○ circle)
Select (Start)
Reset (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="lynx"></a>
***
#### Atari Lynx
This emulator is currently being implemented in the beta branch(s) and is not yet complete!!!
```
Primary control: Dpad
B (inner) (× cross)
A (outer) (○ circle)
Option 1 (upper): R1
Option 2 (lower): R2
Pause (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="wswan"></a>
***
#### Bandai Wonderswan
This emulator is currently being implemented in the beta branch(s) and is not yet complete!!!
```
Primary control: Dpad
B (× cross)
A (○ circle)
Pause (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="gamecube"></a>
***
#### Gamecube
**DualShock Controller USB Users:**  
The joystick detection, using SDL and xboxdrv seems to very off with how it's centered in the gamepad setup screen. There isn't much I can do about this yet, other than highly suggest you purchase a relatively cheap [bluetooth adapter](http://www.amazon.com/gp/product/B007Q45EF4/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1) from a online retailer, such as Amazon. Detection using PS3 over bluetooth, and the sixad service works fine.
````
Primary Control: Joystick
A (× cross)
B (□ square)
Y (△ triangle)
X (○ circle)
Z (R1)
L (L2)
R (R2)
Start (Start)
Swap Discs (Keyboard "C") - unfortunately, this requires a keyboard or mouse for now
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
Exit emulator (PS Button)
````

<a name="gb"></a>
***
#### GB
````
Primary Control: Dpad
B (× cross)
A (○ circle)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="gbc"></a>
***
#### GBC
````
Primary Control: Dpad
B (× cross)
A (○ circle)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="gba"></a>
***
#### GBA
````
Primary Control: Dpad  
A (○ circle)
B (× cross)
Shoulder L (L1)
Shoulder R (R1)
Start (Start)  
Select (Select)  
Exit emulator (PS Button)  
Quick Save State (Left-Thumbstick click)  
Quick Load State (Right-Thumstick click)  
````

<a name="mame"></a>
***
#### MAME

A note on player "save/load" buttons. There has to be some kind of limitation somewhere with a gamepad. Saves must occur by entering a number 0-9. Also, until I figure out how to preset the PS3 P2-P4 buttons (maybe a selection during install), P1 is supported only. Pressing R2 will bring up the config screen where you can configure more controls. It's possible the "N/A" that MESS/MAME lists fills with the proper entry when a controller connects. Until I confirm this (I only have 1 controller), I will not preset these.

#### Please note!!!
The joystick is disabled for movement on PS3 Controllers over USB connections **only**. The driver (hid_sony) seems to not want to play nice with some emulators, which for now, seems to be MAME/MESS. The Dpad is completely fine.

````
Primary Control: Joystick or Dpad
UI Navigation: Dpad
Config Menu, in game (R2)
Pause Game (L2)
P1-P4 Button 1 (× cross)
P1-P4 Button 2 (○ circle)
P1-P4 Button 3 (□ square)
P1-P4 Button 4 (△ triangle)
P1-P4 Button 5 (L1)
P1-P4 Button 6 (R1)
P1-P4 Start (Start)
P1-P4 Select (Select)
Pause (Start)
Select (Select)
Exit (Guide)
UI Cancel (Guide)
UI Select (A)
UI Page UP (LB)
UI Page Down (RB)
1 Player Start (Start)
2 Player Start (Start)
3 Player Start (Start)
4 Player start (Start)
P1 Coin Insert (R1)
P2 Coin Insert (R1)
P3 Coin Insert (R1)
P4 Coin Insert (R1)
Volume Up: Right joystick up
Volume Up: Right joystick down
Quick Save State (Left-Thumbstick click), requires slot number 0-9!
Quick Load State (Right-Thumstick click), requires slot number 0-9!
````

<a name="neocdz"></a>
***
#### Neo Geo CDZ

A note on player "save/load" buttons. There has to be some kind of limitation somewhere with a gamepad. Saves must occur by entering a number 0-9. Also, until I figure out how to preset the PS3 P2-P4 buttons (maybe a selection during install), P1 is supported only. Pressing R2 will bring up the config screen where you can configure more controls. It's possible the "N/A" that MESS/MAME lists fills with the proper entry when a controller connects. Until I confirm this (I only have 1 controller), I will not preset these.

#### Please note!!!
The joystick is disabled for movement on PS3 Controllers over USB connections **only**. The driver (hid_sony) seems to not want to play nice with some emulators, which for now, seems to be MAME/MESS. The Dpad is completely fine.
````
Primary Control: Joystick or Dpad
Config Menu, in game (R2)
UI Navigation: Dpad
UI Cancel (PS Button)
UI Select (× Cross)
UI Page UP (L1)
UI Page Down (R1)
Pause Game (L2)
P1 Start (Start)
P1 Select (Select)
P1 Button 1 (× Cross)
P1 Button 2 (○ Circle)
P1 Button 3 (□ Square)
P1 Button 4 (△ Triangle)
P1 Exit (Guide)
1 Player Start (Start)
2 Player Start (Start) 
Volume Up: Right joystick up
Volume Up: Right joystick down
Save State (Left-Thumbstick click), requires slot number 0-9!
Load State (Right-Thumstick click), requires slot number 0-9!
````

<a name="neoaes"></a>
***
#### Neo Geo AES

A note on player "save/load" buttons. There has to be some kind of limitation somewhere with a gamepad. Saves must occur by entering a number 0-9. Also, until I figure out how to preset the PS3 P2-P4 buttons (maybe a selection during install), P1 is supported only. Pressing R2 will bring up the config screen where you can configure more controls. It's possible the "N/A" that MESS/MAME lists fills with the proper entry when a controller connects. Until I confirm this (I only have 1 controller), I will not preset these.

#### Please note!!!
The joystick is disabled for movement on PS3 Controllers over USB connections **only**. The driver (hid_sony) seems to not want to play nice with some emulators, which for now, seems to be MAME/MESS. The Dpad is completely fine.
````
Primary Control: Joystick or Dpad
Config Menu, in game (R2)
UI Navigation: Dpad
UI Cancel (PS Button)
UI Select (× Cross)
UI Page UP (L1)
UI Page Down (R1)
Pause Game (L2)
P1 Start (Start)
P1 Select (Select)
P1 Button 1 (× Cross)
P1 Button 2 (○ Circle)
P1 Button 3 (□ Square)
P1 Button 4 (△ Triangle)
P1 Exit (Guide)
1 Player Start (Start)
2 Player Start (Start) 
Volume Up: Right joystick up
Volume Up: Right joystick down
Save State (Left-Thumbstick click), requires slot number 0-9!
Load State (Right-Thumstick click), requires slot number 0-9!
````

<a name="nes"></a>
***
#### NES
````
Primary Control: Dpad
A (○ circle)
B (× cross)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="n64"></a>
***
#### Nintendo 64
````
Primary Control: Joystick
Dpad enabled
A (× cross)
B (□ square)
C Buttons (Right Joystick)
L (L1)
R (R1)
Z Trigger (R2)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="nds"></a>
***
#### Nintendo DS

````
Primary Control: Joystick, Dpad
Stylus Control: Joystick
Stylus Click: R2
A (× cross)
B (○ circle)
X (△ triangle)
Y (□ square)
L (L1)
R (R1)
Start (Start)
Select (Select)
Exit emulator (Guide)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="ps2"></a>
***
#### Playstation 2
````
Primary Control: Joystick, Dpad
△ triangle (△ triangle)
□ square (□ square)
× cross (× cross)
○ circle (○ circle)
L1 (L1)
R2 (RR)
R2 (R2)
L2 (L2)
Start (Start)
Select (Select)
Exit emulator (PS Button) - exit occurs roughly 2 seconds after button is pressed.
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="psp"></a>
***
#### PSP
````
Primary Control: Joystick
Dpad enabled
△ triangle (△ triangle)
□ square (□ square)
× cross (× cross)
○ circle (○ circle)
L (L1)
R (RR)
Fullscreen toggle (R2)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="ps1"></a>
***
#### PS1
**DualShock Controller Notes:**
Mednafen does not officially support save or laod states, and also, due to the Dualshock analog configuration using those stick button presses, this function is disabled. The PS button still exits the game as expected.

To swap between the digital pad and the Dualshock analog mode, You have to use a combination of buttons to toggle it instead. When Select, Start, and all four shoulder buttons are held down for about 1 second, the mode will toggle. Games that support the DualShock configuration from the start, should* default already to the correct mode. If not, you can try to toggle to it.
````
Primary Control: DualShock Analog / Digital Pad
△ triangle (△ triangle)
□ square (□ square)
× cross (× cross)
○ circle (○ circle)
L1 (L1)
R2 (RR)
L2 (L2)
R2 (R2)
L3 (Left Joystick Click)
R3 (Right Joystick Click)
Start (Start)
Select (Select)
Exit emulator (PS Button)
````

<a name="svm"></a>
***
#### ScummVM

````
Primary Control: Dpad
Click/OK (○ circle)
Highlight in ScummVM menu (× cross)
In-Game ScummVM menu (Start)
Exit emulator (PS Button)
Quick Save State (not supported)
Quick Load State (not supported)
````

<a name="cd32x"></a>
***
#### Sega CD/32X
This configuration uses the 6-button controller type.
````
Primary Control: Dpad
A (○ circle)
B (× cross)
C (□ square)
X (L1)
Y (△ Triangle)
Z (R1)
Mode (L2)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="gg"></a>
***
#### Sega Game Gear
````
Primary Control: Dpad
Button 1 (× cross)
Button 2 (○ circle)
Start (Start)   
Exit emulator (PS Button)  
Quick Save State (Left-Thumbstick click)  
Quick Load State (Right-Thumstick click)  
````

<a name="gen"></a>
***
#### Sega Genesis System
This configuration uses the 6-button controller type.
````
Primary Control: Dpad
A (○ circle)
B (× cross)
C (□ square)
X (L1)
Y (△ Triangle)
Z (R1)
Mode (L2)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="sms"></a>
***
#### Sega Master System
````
Primary Control: Dpad
Fire 1/Start (× cross)
B (○ circle)
Pause (Start)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="snes"></a>
***
#### SNES
````
Primary Control: Dpad
A (○ circle)
B (× cross)
X (□ square)
Y (△ triangle)
Start (Start)
Select (Select)
Exit emulator (PS Button)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
````

<a name="tb16"></a>
***
#### TurboGraphx 16
**Note:** This layout uses the "[PC Engine Duo Controller](http://www.libregeek.org/wp-content/uploads/2014/06/turbographx16-PC-Engine-Duo.jpg)"
````
Primary Control: Dpad
Mode Select (L2)
Run (Start)
Select (Select)
I (○ Circle )
II (× Cross )
III (□ Square)
IV (L1)
V (△ Triangle)
VI (R1)
Exit emulator (PS Button)  
Quick Save State (Left-Thumbstick click)  
Quick Load State (Right-Thumstick click)  
````


<a name="vb"></a>
***
#### Virtual Boy
This emulator is currently being implemented in the beta branch(s) and is not yet complete!!!
````
Primary Control: Dpad
A (× cross)
C (○ circle)
Z (R1)
L (L1)
R (R1)
Select (Select)
Start (Start)
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
Exit emulator (PS Button)
````

<a name="wii"></a>
***
#### Wii
**Note**: Only the Gamecube controller, and by consequence, Gamecube controller-enabled games are supported at this time. 

**DualShock Controller USB Users:**  
The joystick detection, using SDL and xboxdrv seems to very off with how it's centered in the gamepad setup screen. There isn't much I can do about this yet, other than highly suggest you purchase a relatively cheap [bluetooth adapter](http://www.amazon.com/gp/product/B007Q45EF4/ref=oh_aui_detailpage_o00_s00?ie=UTF8&psc=1) from a online retailer, such as Amazon. Detection using PS3 over bluetooth, and the sixad service works fine.

````
Primary Control: Joystick
A (× cross)
B (□ square)
Y (△ triangle)
X (○ circle)
Z (R1)
L (L2)
R (R2)
Start (Start)
Swap Discs (Keyboard "C") - unfortunately, this requires a keyboard or mouse for now
Quick Save State (Left-Thumbstick click)
Quick Load State (Right-Thumstick click)
Exit emulator (PS Button)
````

<a name="xbmc"></a>
#### XBMC Navigation
Due to the dpad and triggers being mapped as buttons, the entire XML keyboard mapping file had to be rewritten.

##### General
````
Primary Control: Dpad
Back (○ circle)
Context Menu (□ square)
Full Screen, Menu on home screen (△ triangle)
Scroll Up (L1)
Scroll Down (R1)
````
##### Media
````
Volume Up (Right joystick up)
Volume Down (Right joystick down)
Pause (× cross)
Stop (□ square)
Fullscreen (△ triangle)
Skip next (R1)
Codec Info (○ circle)
Show Time (Dpad Down)
Info (Dpad up)
OSD (Start)
Analog Fast forward (R2)
Analog Rewind (L2)
BigStepForward (dpad up)
BigStepBack (dpad down)
StepBack (dpad left)
StepForward (dpad right)
````