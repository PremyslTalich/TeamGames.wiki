### How to install TeamGames

1. Download [TeamGames release package](https://github.com/KissLick/TeamGames/releases)
 - See [package scheme](#teamgames-release-package-scheme) bellow
2. Extract package somewhere
 - not on the game server yet
3. Delete unwanted modules
 - In `addons/sourcemod/plugins`
4. Set ConVars in `cfg/sourcemod/teamgames/`
5. Set your `downloads.cfg`
 - See [Wiki how to](https://github.com/KissLick/TeamGames/wiki/Downloads-config)
6. Upload download files on game server and bziped files on fast download server
 - Those in `extras/`, but you can use your own (I suggest that...)
7. Upload TeamGames on game server
 - `addons/` and `cfg/` directories
8. Change map to load TeamGames and all modules at once
 - TeamGames will fill `modules.cfg`
9. Adjust your `modules.cfg`
 - See [Wiki how to](https://github.com/KissLick/TeamGames/wiki/TG-menu-&-Modules-config)
10. Reload map and done! :smiley: 

<br/>

### Some additional/optional steps:
- Set chat colors in `addons/sourcmod/configs/colorvariables`
 - See [Wiki how to](https://github.com/KissLick/TeamGames/wiki/Chat-&-ColorVariables-config)
- Create your own [Marks](https://github.com/KissLick/TeamGames/wiki/Marks) using [MoreMarks module](https://github.com/KissLick/TeamGames/wiki/MoreMarks)
- Create some [permanent fences](https://github.com/KissLick/TeamGames/wiki/Permanent-fences) on your maps to make it easier to use
- Translate TeamGames to your native language and send me your translations please :innocent: 

<br/>

### Compiling TeamGames

1. Download TeamGames source codes and copy them into your `sourcemod/scripting/` directory
1. Download all the includes and copy them into your `sourcemod/scripting/include/` directory
  - [smlib](https://github.com/bcserv/smlib)
  - [emitsoundany](https://forums.alliedmods.net/showthread.php?t=237045)
  - [scp](https://forums.alliedmods.net/showthread.php?t=198501)
  - [updater](https://forums.alliedmods.net/showthread.php?t=169095)
  - [lastrequest](https://github.com/dataviruset/sm-hosties)
  - [menu-stocks](https://github.com/KissLick/Menu-stocks)
  - [colorvariables](https://github.com/KissLick/ColorVariables)
  - [dtc](https://github.com/KissLick/DownloadTableConfig)
1. Compile source file `sourcemod/scripting/TeamGames.sp` (only this one, the other `.sp` files are included into this one)
  - This will compile TeamGames core
1. Modules (in `sourcemod/scripting/modules`) need to be compiled one by one

Right now TeamGames compiles only in old SourceMod compiler. I use `1.6.0-dev+c744b39` (Yeah I know... shame on me :innocent:) - and I didn't try newer one. However I am gonna fix the issue with newer SourceMod compiler soon.
<br/>

### TeamGames release package scheme
 ```Mask
│
├── addons // Necessary for game server
│    │
│    └── sourcemod
│         │
│         ├── configs
│         │    │
│         │    ├── colorvariables // Set your chat colors here
│         │    │
│         │    └── teamgames // Downloads, Modules (TG menu), MoreMarks, Fences configs
│         │
│         ├── plugins // TeamGames core + modules
│         │
│         └── translations // Translation files for TeamGames
│
├── cfg // Necessary for game server
│    │
│    └── sourcemod
│         │
│         └── teamgames // TeamGames (core + modules) ConVar configs
│
└── extras // Some extra files like models, materials and sounds (of course you can use your own)
	 │
     ├── prisoner team // Prisoner skins - broken -> upload fixed !!!
     ├── prisoner team bzip
     │
     ├── countdown // Countdown before game starts
     ├── countdown bzip
	 │
     ├── game start-end // Game start/end sounds
     ├── game start-end bzip
	 │
     ├── star mark // Red/Blue warden marks
     ├── star mark bzip
	 │
     ├── fence corner // Model for fence corner
     ├── fence corner bzip
     │
     ├── healthbar // HealthBar materials for game HotPotato
     ├── healthbar bzip
     │
     ├── bombtoss flag // BombToss module target/flag model
     ├── bombtoss flag bzip
     │
     ├── drunken rambo overlay // Overlay for game Drunken Rambo
     ├── drunken rambo overlay bzip
	 │
     ├── jetorebel // Czech sound for becoming a rebel
     └── jetorebel bzip
```
