# Main characteristics

## Version 1

| | Specifications | Hardcoded | Notes |
| :---: | :---: | :---: | :---: |
| **Container** | OGG Vorbis | :white_check_mark: | - |
| **Bits per sample** | 16 | :white_check_mark: | - |
| **Sample rate** | 44.1 KHz | :white_check_mark: | It is possible that some games might use a different sample rate. |
| **Number of channels** | 1 | :white_check_mark: | - |
| **Encoder** | [aoTuV Beta5.7](https://ao-yumi.github.io/aotuv_web/) | - | - |

## Version 2

| | Specifications | Hardcoded | Notes |
| :---: | :---: | :---: | :---: |
| **Container** | OGG Vorbis | :white_check_mark: | The DLL used also supports WAV files. |
| **Bits per sample** | 16 | :white_check_mark: | - |
| **Sample rate** | 44.1 KHz | :x: | - |
| **Number of channels** | 1-2 | :white_check_mark: | The [WAVEFORMATEX structure](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/ns-mmeapi-waveformatex) does not support more than 2 channels. |
| **Encoder** | [aoTuV Beta5.7](https://ao-yumi.github.io/aotuv_web/) | - | - |

