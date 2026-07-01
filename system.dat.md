# Main characteristics

## Purpose of the file

Initialize the game system, allowing the developer to modify generic parameters that are not specific to each game release. An example would be the game's resolution, and the position of the message window.

## What engine revisions have it?

| Version number | File present |
| :---: | :---: |
| 1 | :x: |
| 2 | :white_check_mark: |

# File structure

The file is divided onto three parts, according to to the following IDA decompilation:

_**WinMain**_
```
wsprintfA(FileName, "%s\\system.dat", "");
SystemDatFileHandler = CreateFileA(FileName, 0x80000000, 1u, 0, 3u, 0x80u, 0);
if ( SystemDatFileHandler == (HANDLE)-1 )     // if system.dat file is missing, throw error message
{
  MessageBoxA(0, &FailureReadInitializationFile, Default, 0);
  return 0;
}
ReadFile(SystemDatFileHandler, &GameIdentifier, 0x2194u, &NumberOfBytesRead, 0);
ReadFile(SystemDatFileHandler, DialogBox_Message_BackgroundFill_Enabled, 0x37F0u, &NumberOfBytesRead, 0);
ReadFile(SystemDatFileHandler, ChoiceBox_Text_Alignment, 0x6A90u, &NumberOfBytesRead, 0);
CloseHandle(SystemDatFileHandler);
```

So, we can see that file size of system.dat is hardcoded, and its always `0x2194 + 0x37F0 + 0x6A90 = 0xC414 bytes`, or in decimal, **50196 bytes**.

## 1st section

### Game identifier

- **Length:** 4 bytes
- **Type of value:** individual bytes
- **Purpose:** the general save file and save states can be interchanged between games, because they only store flags values, so in order to avoid the game from loading saves generated from other games, they include this value in the header in order to let the game know that they are *in theory* valid save files.

### Game system mode

- **Length:** 4 bytes
- **Type of value:** unsigned int
- **Purpose:** unused. Maybe it could be used at a later date for setting up demo versions of the game, but at this point in time, they have never created any.
