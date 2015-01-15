### Table of Contents
* [Development Cycle](#dev)
* [Current Feature Set](#current)
* [Next Release Goals](#nextup)
* [Upcoming Planned Features](#upcoming)
* [Requesting Features](#requests)

<a name="dev"></a>
***
### Development Cycle

Generally speaking "unstable" release marks are odd numbers, "stable" release marks are well...stable. The master branch is considered the most stable, but beta versions that feel "comfortable" can have these version numbers too. Sometimes, an "rc", aka a "release candidate" may show up, where I feel things are fairly good, but still need some verification.

**Version notation:**    
[0.0.0], denoting [milestone.subrelease.fixes]

For the time being, the RetroRig-ES development phases fall into place as follows:
* Release goal items and features are worked into the beta branch
* Beta is tested on fresh hardware, with minimal attention to VM's (unsupported)
* Future release goals are considered within reason
* Feature Freeze
* Pull requests and Issue tickets are addressed as best possible
* Beta <platform> is merged into Master Branch on github, aka "release day"
* Wiki is updated
* Any user issues are addressed as a result of new version
* New beta development resumes work
* The amount of time from the first step to the last above is not fixed.

<a name="current"></a>
***
### Current feature set

##### Main features

* Additional logging
* Modular design to allow any functional emulator that is gamepad friendly
* Auto-install software, emulator configs, and required components
* Many supported consoles (Please see the wiki under [installation](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Installation))
* Steam launcher integration on the main screen
* Preset Controller mappings for supported gamepads
* Save state, load state, exit emulators with gamepad
* A cobbled together "first run" state of EmulationStation
* Functions to update git repo, emulator binaries, upgrade system and more
* Automatically start EmulationStation
* Unity configuration set during config-setup to lengthen screen timeout + remove screen lock
* samba share and SSH access optoins for remote ROMs folder access
* RetroRig-ES uses it's own dotfile (.retrorig-es) so folks can still use regular ol' EmulationStation without issue

##### Settings features
* Load ROMs
* Change Gamepad type via menu
* Enable SSH support with custom port selection
* BIOS loader for emulators that require it
* BIOS checker for existing emulators
* Enable XBMC session to boot directly to XBMC without Unity (beta, unstable)
* Backup/restore old configuration folders

<a name="nextup"></a>
***
### Next Release Goals
**Note:** There are so many big changes coming to the next master branch release, that the version number will get a big bump up. Version numbers don't mean much to most, but I try to use them to denote the development stages (see "Version notation" above).

The current release is: **0.3.0**    
Next release is: **0.X.X** 

Goals for next release:

* Sega Saturn support (stable branch libretro-yabause)
* Scummvm support (tesing branch libretro-scummvm)
* Atari Jaguar support (testing branch libretro-virtualjaguar )
* Atari 7800 support (testing branch libretro-prosystem)
* Bandai Wonderswan support (stable branch libretro-beetle-wswan)
* 3DO support (testing branch libretro-4dO)
* VirtualBoy support (stable branch libretro-beetle-vb)
* Log file fixes
* Code cleanup / syntax fixes
* Package updates for PPA builds
* Bug fixes

<a name="upcoming"></a>
***
### Upcoming Planned Features
This section notes some features I would like to implement. No "release date" will be given. Some features will trickle into upcoming releases, others are merely "pipedreams" that I must look into. Please do not expect all items below to become part of RetroRig-ES. Please request features on the issues page.

* Evaluation of all libretro cores against current emulator assignments for all systems
* DosBox support (tesing branch libretro-dosbox)
* Vectrex support (testing branch libretro-vecx)
* MSX support (testing branch libretro-fmsx)
* Neo Geo Pocket (stable branch libretro-beetle-ngp)
* Support for Xbox One and Playstation 4 controllers (This likely will require kernel 3.17, maybe a manual patch?).
* Start with a core set of 8 or so emulators, allow users to enable new ones
* System/Console support for: Atari Jaguar, Sega Model 3 (arcade cabinet), Sega Model 2 (arcade cabinet)
* Reorganize emulation configuration files and move "general purpose" configurations to a general location in the repo
* Fedora support
* Keyboard support if folks want it? Intended for gamepads, but why not? Would need demand
* Gather more minions and awesome people :)
* Provide video driver switcher for emulators
* Repackage Ubuntu 14.04 LTS into a new distribution???
* Install option to send error logs libreek/developers?
* Install option to copy down documentation for tools and emulators?

<a name="requests"></a>
***
### Requesting Features

Please understand that working in new features takes time. There are other [branches](https://github.com/ProfessorKaos64/RetroRig-ES/wiki/Installation#branches) that you can checkout with git to see what I am working on, but for the most part, please submit an [issue](https://github.com/ProfessorKaos64/RetroRig-ES/issues) for requested features you may want.