# Ford Racing 2 Jul 22 2003 Prototype
A recompiled version of the Ford Racing game compatible with modern operating systems

<p align="center">
  <img src="ICONS/bump.png" alt="Banner" width="100%">
</p>

These game files were taken from the Internet Archive. Initially, they worked exclusively on Windows XP, but now, with a few small patches, they can run natively even on more modern Windows systems.

## Requirements
To run the program, you need an  Windows operating system with at least graphics drivers that support `DirectX 8`, including `DirectPlay`. If any of these components are missing when the executable is launched, the game will prompt you to install them.

## Known Issues
Running the program without` Windows XP (Service Pack 2)` compatibility mode will result in error code `1611`: “The product will not run on this operating system.”

It is generally recommended to run the game as an `administrator` to avoid unexpected errors and crashes.

The game is based on a 60-day trial version with a digital license. Once the trial period ends, the product will no longer be available and will display an error code. This feature could have been removed, but it was left intact to avoid any issues with the DLLs. If you want to continue playing beyond that time period, go to the [More Information](https://github.com/Cichito/Ford-Racing-2-Prototype/tree/main#more-information) section.

If you start the game without the `SAVEDATA` folder in the root folder, the game will crash whenever you try to save, and you'll get error code `5579`: “error while opening savedata/autosave/autosave”

If the game somehow saves without a save file, it will display the error message: `FILE:577` "error opening file for writing savedata/autosave/autosave"

It is not recommended pressing the Windows key to return to the desktop or Alt+Tab to switch windows while the game is in the main window, as this may cause problems.

## More Information
When the program starts, it creates folders that contain files—typically licenses along with registry keys. All the folder locations are listed below.
```
C:\ProgramData\Macrovision
C:\Program Files (x86)\Common Files\Empire Interactive Shared
HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Macrovision
HKEY_LOCAL_MACHINE\SOFTWARE\Wow6432Node\Empire Interactive
```
[!](https://github.com/Cichito/Ford-Racing-2-Prototype/tree/main#known-issues) Deleting or modifying this set of folders and restarting your computer without running the game again may allow you to launch the game even if the 60-day trial has expired resetting the trial version again, enabling you to continue playing for another 60 days.

<p align="center">
  <img src="demo.png" alt="Banner" width="100%">
</p>

## Details and Differences
The files were taken from a prototype version, and there are some differences from the final retail version of the game, such as:
Unused FUKUOKA Track,
Unfinished Levels,
Cut cars like the Ford Escape and Ford Expedition,
Different UI/HUD Font,
and different musics
