# MBTL.BIN.Tool
Tool for extracting `.bin` archives from [MELTY BLOOD: TYPE LUMINA](https://store.steampowered.com/app/1372280/MELTY_BLOOD_TYPE_LUMINA/)

Originally developed by [Ekey](https://github.com/Ekey/MBTL.BIN.Tool), updated for MBTL Version 1.46 Build 4 by [ramency](https://github.com/ramency).

## How to use
1. Extract the zip contents into MBTL game folder, usually `C:\Program Files (x86)\Steam\steamapps\common\MELTY BLOOD TYPE LUMINA`
2. Set game folder location and unpack location in the `.bat` file at line ```MBTL.Unpacker [GAME FOLDER] [UNPACK FOLDER]```. The preset default location is `C:\Program Files (x86)\Steam\steamapps\common\MELTY BLOOD TYPE LUMINA\Unpacked_Files`
3. Run the `.bat` file and wait until all files are unpacked
   

## Description of archives
| BIN File   | Info |
|---      |--- |
| data000.bin | ___English |
| data001.bin | ___Korean |
| data002.bin | ___Region |
| data003.bin | ___S_Chinese |
| data004.bin | ___T_Chinese |
| data005.bin | BattleRes |
| data006.bin | bg   |
| data007.bin | Bgm |
| data008.bin | data |
| data009.bin | DLC |
| data010.bin | grpdat |
| data011.bin | script |
| data012.bin | se |
| data013.bin | Shader |
| data014.bin | System |
| data015.bin | ___French |
| data016.bin | ___Portuguese |
| data017.bin | ___Spanish |
| data018.bin | titleBanner |
| data019.bin | Append_0 (BattleRes) |
| data020.bin | Append_1 (grpdat) |

## Building

To build the Unpacker yourself, you'll need to have .NET Framework installed (at least version 10.0.40219.1), as well as the .NET Targeting Pack 4.7.2. With those two installed, just open solution in a code editor that supports C# / .NET and build the Project.