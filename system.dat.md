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


