# Main characteristics

## Version 1

| | Specifications | Hardcoded | Notes |
| :---: | :---: | :---: | :---: |
| **Container** | OGG Vorbis | :white_check_mark: | - |
| **Bits per sample** | 16 | :white_check_mark: | - |
| **Sample rate** | 44.1 KHz | :white_check_mark: | It is possible that some games might use a different sample rate. |
| **Number of channels** | 1 | :white_check_mark: | - |
| **Encoder** | [aoTuV Beta5.7](https://ao-yumi.github.io/aotuv_web/) | - | - |
| **Decoder** | Main game executable function | - | - |

## Version 2

| | Specifications | Hardcoded | Notes |
| :---: | :---: | :---: | :---: |
| **Container** | OGG Vorbis | :x: | The DLL used also supports WAV files. |
| **Bits per sample** | 16 | :white_check_mark: | - |
| **Sample rate** | 44.1 KHz | :x: | - |
| **Number of channels** | 1-2 | :x: | The [WAVEFORMATEX structure](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/ns-mmeapi-waveformatex) does not support more than 2 channels. |
| **Encoder** | [aoTuV Beta5.7](https://ao-yumi.github.io/aotuv_web/) | - | - |
| **Decoder** | Ayame 6.0.0 | - | Also used by [SPLUSH WAVE](https://vndb.org/p4565). Check the [history of this library](#history-of-the-ayame-library) to know where it came from. |

# Decoding process

## Version 1

Once finished the [process of obtaining the file](/TheVNConnoisseur/MICo_Guide/wiki/Container-files#container-with-audio-files-1) inside the ODN file, the same function will contain a function to decode the OGG file itself.
To do that, it will create a [WAVEFORMATEX structure](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/ns-mmeapi-waveformatex) to create the PCM stream:

**PlayVoice_SNDDataXX**
```c
waveFormat[0] = 0x10001;                      // this and what comes below is for WAVEFORMATEX, wFormatTag=1 (PCM) in low word, nChannels=1 (mono) in high word
blockAlignAndBitDepth = 0x100002;             // nBlockAlign=2 (16-bit mono) in low word, wBitsPerSample=16 in high word
v26 = 0;
v28 = 0;
v29 = 0;
v30 = 0;
v31 = 0;
pWaveFormat = waveFormat;
waveFormat[1] = 44100;                        // nSamplesPerSec
avgBytesPerSec = 88200;                       // nAvgBytesPerSec = 44100 * 2
cbSize = 18;
bufferDesc[0] = 36;                           // dwSize = sizeof(DSBUFFERDESC). this and what comes below is basically for building DSBUFFERDESC on the stack
bufferDesc[1] = 98760;                        // dwFlags (DSBCAPS flags)
dsbufferSize = pcmByteLength + 16;            // dwBufferBytes = decoded PCM size + header slack for DirectSound
```

After finishing the decoding process, if the user has activated the function to **wait for the previous voice line to end in order to play the next**, the game will calculate the duration of the audio file by using the [PCM length](/TheVNConnoisseur/MICo_Guide/wiki/Container-files#entry-pcm-length). To do that, it will perform the following operation: 

```
PCM length (bytes) * 16 (bits/sample) / 441000 (samples/second)
```
This will compute the amount of **seconds** the audio track does play for.

## Version 2

For this engine, the game uses a custom DLL called Ayame, version 6. Apparently it seems to be used with game from other companies, but no information about it has surfaced. The DLL itself is pretty complex, and it handles everything needed for audio playback.
In this case, if it detects the file not being a WAVE file, it will try to load it as an OGG one, and if successful, it will try to create the following [WAVEFORMATEX structure](https://learn.microsoft.com/en-us/windows/win32/api/mmeapi/ns-mmeapi-waveformatex) to create the PCM stream:

**COggFileReader::ParseOgg**
```c
  *(_WORD *)(WAVEFORMATEX_struct + 8) = 1;      // wFormatTag (the actual struct starts at 0x08)
  *(_WORD *)(WAVEFORMATEX_struct + 10) = *(_WORD *)(v4 + 4);// nChannels
  v5 *= 2;
  *(_DWORD *)(WAVEFORMATEX_struct + 12) = *(_DWORD *)(v4 + 8);// nSamplesPerSec
  v6 = v5 * *(_DWORD *)(v4 + 8);
  *(_WORD *)(WAVEFORMATEX_struct + 20) = v5;    // nBlockAlign
  *(_DWORD *)(WAVEFORMATEX_struct + 16) = v6;   // nAvgBytesPerSec
  *(_WORD *)(WAVEFORMATEX_struct + 22) = 16;    // wBitsPerSample
```

While the resulting struct is more confusing than the one shown in the first version of the engine, what matters from here is that it only hardcodes the *bits per sample* rate, the rest is inferred from the sound file.

To close of this, in order to load the DLL it has to store it somewhere. First, it will try to load it in the **game's directory root**. If that fails, it will copy it from the game's executable resources (you can obtain the DLL through any tool like [Resource Hacker](https://www.angusj.com/resourcehacker/)) and try to save it temporarily in the *%TEMP%* folder (which is what happens) or if that path is locked, inside game's root path.

### History of the Ayame library
As expected, the library they used for audio decoding is open source, and it is called Ayame.
According to the author, called _Haniwa_, designed a library for DirectX [for making the programming of Windows programs more approachable](http://www.twin-tail.jp/contents/luna/luna.htm) called Luna, and **Ayame is the part that handles audio processing**.

Sadly, according to this [post](https://w.gpgstudy.com/forum/viewtopic.php?p=32533#p32522) from 2005, the link for the original version of that tool is long gone, alongside all of the tools made for it. The only thing that remains is the source code for the engine that succeeded Luna, called [Selene](http://www.twin-tail.jp/selene/), which does include some header files for Ayame.

After 2011, he decided to [leave the programming scene for good](http://blog.livedoor.jp/haniwa_life/), and subsequently, took down his website around that same date (or maybe left his domain expire).

---

In 2010, an user called [mirichi](https://mirichi.hatenadiary.org/entry/20100227/p1) decided to port and maintain until 2016 a wrapper for the Luna library for the game engine called [DXRuby](http://dxruby.osdn.jp/). This time [nothing was backed up from this wrapper](http://dxruby.osdn.jp/files/), and it's lost completely to time.

According to this [blog](https://ayame-lib.blog.ss-blog.jp/), in 2014, a user called [Sazanta](http://www003.upp.so-net.ne.jp/sazanta/) decided to release an updated version of the Ayame library, that'd being [version 6.0.0](http://www003.upp.so-net.ne.jp/sazanta/entertainment/Luna/Ayame.htm). It's not super clear if he was already maintaining it by his own given the README included in the tool, but a theory is that the Luna engine is what offers version 1.0.0 of the Ayame dll, and Sazanta decided to update that library by himself.