# Main characteristics

## Purpose of these files

Protect and encrypt the assets, to ensure that those cannot be tampered with.


## What engine revisions have it?

| Version number | Format used | Is it possible to avoid using it? |
| :---: | :---: | :---: |
| 1 | .odn | :x: |
| 2 | .dat | :white_check_mark: |


# ODN files

Sadly, due to the spaghetti code mess IDA generates when analyzing the latest game that features this format, it is safe to assume that there might be edge cases not taken into consideration here. Knowing that, it is better to analyze each possible type of ODN file, because some of them have their own special quirks to them. To make it easier to distinguish most of these differences, here is a table that puts every file in comparison:

| Path | Type of files | Encrypted | Differences with standard index structure |
| :---: | :---: | :---: | :---: |
| data00.odn | Images (Without alpha layer) | :x: | - |
| data01.odn| Images (With alpha layer) | :x: | Offset is relative to entire ODN |
| data02.odn | Scripts (System configuration) | :white_check_mark: | - |
| data03.odn | Scripts (In-game story) | :white_check_mark: | - |
| data04.odn | Audios (SE) | :x: | Offset is relative to entire ODN |
| data05.odn | Audios (BGM) | :x: | Offset is relative to entire ODN |
| data06.odn | Scripts (Menus) | :white_check_mark: | - |
| data07.odn | Images (Mask) | :x: | - |
| data08.odn | Images (Character names in dialog window) | :x: | Offset is relative to entire ODN |
| snd/`{first ODN files}` | Audios (Voice) | :x: | Offset is relative to entire ODN |
| snd/`{last ODN file}` | Videos | :x: | :grey_question:  |

It is worth mention that inside the `snd` folder, there are some ODN files that are straight out MPEG files, those simply have their extension changed to `odn`, probably to confuse modders.

## File structure

### Entries

- **Length:** `NumberofEntries` * (8 + 8) bytes
- **Type of value:** -
- **Purpose:** includes the list of names for each file, alongside their respective offsets. The amount of entries is not stated anywhere, so the latest entry must always follow a specific pattern.

#### Entry name

- **Length:** 8 bytes
- **Type of value:** string
- **Purpose:** includes the name of the file.

#### Entry offset

- **Length:** 8 bytes
- **Type of value:** string
- **Purpose:** indicates the position where the actual data for said file starts, assuming that the first byte is the [start of the area where the data of all entries is located](#entries-raw-data).

### Entries raw data

- **Length:** -
- **Type of value:** signed bytes
- **Purpose:** hold the actual data for each entry, in the order where they are stated in the [index](#entries).

## How the engine extracts each file?

The game will act depending on the type of files stored in said container, which the game assumes based on the container's name. While there's no consensus between all of the games, one of the most common combinations would be this one:

| Name | Type of files |
| :---: | :---: |
| data00.odn, data01.odn, data07.odn, data08.odn | Images |
| data02.odn, data03.odn, data06.odn | Scripts |
| data04.odn, data05.odn | Audios |


**1.** On containers **that include scripts**, since they are encrypted, it will XOR all of its bytes following this little loop:

_**DecryptData02Data03ODN**_
```
DataODN_CurrentOffset = 0;
for ( i = 0xFF; DataODN_CurrentOffset < DataODN_Size; --i )
  *((_BYTE *)DataODN_Buffer + DataODN_CurrentOffset++) = i ^ DataODN_Buffer[DataODN_CurrentOffset];
```

**2.** When loading any function that requires reading any of these files, the game will already say which entry number to load. Thus, the game will jump onto the correct line that holds the [offset](#entry-offset) of said entry.

```
Entry_Metadata1 = Data06_Buffer[16 * NumberEntryRequested + 8] - 0x30;
  if ( Entry_Metadata1 >= 0x31 )
    Entry_Metadata1 = Data06_Buffer[16 * NumberEntryRequested + 8] - 0x57;
```

**3.** Following the code from the previous section, the current byte of said offset gets converted from an ASCII character to a byte that can be interpreted by assembly code, hence why we **deduct `0x30` from the given byte**. In case the value is still **equal or higher than 0x31**, which in ASCII is the number 1, the operation gets repeated but **deducing `0x57` from the given byte**; this will only happen with characters that were not initially numbers.

Once that's done, **repeat the same process for the remaining 7 bytes** of the offset.

**4.** To obtain the file size of the current entry, it needs to check the offset of the following entry. For that, the game will first jump onto the next entry offset, by skipping 16 bytes from the previous' entry offset. Once there, it will **repeat the exact same process detailed in step 3**.

After finally obtaining said offset, the actual file size of the desired file will be obtained like so:

`EntrySize = NextEntry_Offset - DesiredEntry_Offset`

**5.** Once obtained the entry's size, it needs to know where the [actual data for each entry](#entries-raw-data) starts. Depending on how what was the offset of the first entry, there are two ways to know the end of the index. If the **offset of the 1st entry is not `00000000`**, said offset will be delimiter of the index. **In case the offset of the 1st entry is `00000000`**, it will keep repeating the same process indicated in step 4, but once it sees an entry that has an offset of `66 66 66 66` (in ASCII this translates to `ff ff ff ff`) , it will assume that the end of the index has been reached.

While only the offset is required to be this way, sometimes the developers also put those same bytes inside the [entry's name](#entry-name).

# DAT files

## History

| Version | Initial game |
| :---: | :---: |
| 1 | [Kangokujou -Ingyaku no Shihai-](https://vndb.org/v20364) |
| 2 | [Masou no Ka no Snow White: Snow White and the Seven Emotions](https://vndb.org/v54503) |
| 3 | [Bitch Switch ☆ Revolution -Houkago Gyaru Bitch Sakusei Playlist-](https://vndb.org/v59025) |


## File structure

The game acts differently depending on the header of the .dat file, which can indicate how many revisions of the .dat format the game supports.

### Version 1

#### Index size

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the size in bytes of the region where the metadata of all the files included the DAT file.


#### Entries metadata

- **Length:** [Index size](#index-size) * 268 bytes
- **Purpose:** indexes all of the files that are in the container, and includes all of the necessary information to extract their corresponding data.


##### Entry name

- **Length:** 260 bytes
- **Type of value:** string
- **Purpose:** indicates the name with extension of the file in that entry. A null byte signifies the end of the actual name.


##### Entry offset

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the offset where the actual data of that entry starts, assuming that the first byte starts where the metadata of all entries ends.


##### Entry size

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the size in bytes of that entry.


#### Entries data

- **Length:** sum of all [entries sizes](#entry-size)
- **Type of value:** unsigned bytes
- **Purpose:** the actual data of all entries. They are in the same order that the metadata index holds each entry.


### Version 2

#### Encrypted container version

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the version of the encryption used. For being the 1st iteration of an encrypted .dat file, the value here must be a 0.


***
What follows is basically _ad verbatim_ the [version 1](#version-1).


#### Index size

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the size in bytes of the region where the metadata of all the files included the DAT file.


#### Entries metadata

- **Length:** [Index size](#index-size-1) * 268 bytes
- **Purpose:** indexes all of the files that are in the container, and includes all of the necessary information to extract their corresponding data.


##### Entry name

- **Length:** 260 bytes
- **Type of value:** string
- **Purpose:** indicates the name with extension of the file in that entry. A null byte signifies the end of the actual name.


##### Entry offset

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the offset where the actual data of that entry starts, assuming that the first byte starts where the metadata of all entries ends.


##### Entry size

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates the size in bytes of that entry.


#### Entries data

- **Length:** sum of all [entries sizes](#entry-size-1)
- **Type of value:** unsigned bytes
- **Purpose:** the actual data of all entries. They are in the same order that the metadata index holds each entry.


## How the engine extracts each file?

### Version 1

**1.** First of all, the game will try to obtain the array of all the metadata that corresponds to the desired entry. That is accomplished by **comparing the name of the file in that entry with the name of the wanted file**, going one by one from the file.

**2.** Once the correct entry has been found, the game will obtain the [offset](#entry-offset) and finally, the [size](#entry-size) of said entry.

**3.** The corresponding game function that was called will utilize the parameters obtained in the previous step to extract the actual raw data of the requested file from the .dat container, and load it into memory.


### Version 2

**1.** First, the game will check if it's an [encrypted container](#encrypted-container-version) and if so, check if the value given here is a 0. If the value is not a 0, the game will check the other possible revisions before defaulting back to an [unencrypted file analysis](#version-1-1l).

**2.** Now, the game will try to obtain the array of all the metadata that corresponds to the desired entry. That is accomplished by **comparing the name of the file in that entry with the name of the wanted file**, going one by one from the file.

**3.** Once the correct entry has been found, the game will obtain the [offset](#entry-offset) and finally, the [size](#entry-size) of said entry.

**4.1.** Before sending these values out, **the game needs to obtain the actual offset and size of the entry, since those are encrypted**. At boot up, the game performs the following:

**_WinMain_**
```
DatEntries_Key_Seed = 0;
Dat_Key_Length = strlen(Dat_Key);
v12 = 0;
if ( Dat_Key_Length > 0 )
{
  do
  {
   *((_BYTE *)&DatEntries_Key_Seed + DatEntries_Key_Seed_CurrentIndex++) += Dat_Key[Dat_Key_Length];
   if ( DatEntries_Key_Seed_CurrentIndex == 4 )
     DatEntries_Key_Seed_CurrentIndex = 0;
   --Dat_Key_Length;
  }
  while ( Dat_Key_Length );
}
```

**4.2.** If we assume that the [DAT key](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#dat-key) is `93 F1 94 FC 95 50 82 CC 83 7D 83 8A 83 49 83 6C 83 62 83 67 81 60 8D 82 8B 4D 82 C8 82 E9 8E 6F 96 85 82 CC 91 B8 8C B5 95 F6 89 F3 81 60`, its **length** would be `46`. It is important to remember that [DAT key](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#dat-key) is 260 bytes long, so the rest of its bytes are `0x00` and thus, it means that `Dat_Key[Dat_Key_Length]` is `0x00`.

**4.3.** `DatEntries_Key_Seed` is an integer value, meaning that its initial value would be `00 00 00 00`. Knowing that, what the game does is add `Dat_Key[Dat_Key_Length]` with the current value `DatEntries_Key_Seed[0]` and write the resulting value in the latter, **then it **substracts 1** to the current value of `Dat_Key_Length`**. Also, the game **increases by 1** the value of `DatEntries_Key_Seed_CurrentIndex`. This will be repeated until the value of `Dat_Key_Length` is 0, meaning that `Dat_Key[0]` is never processed.

Following the example, the first iteration of this loop would go like this:

- `DatEntries_Key_Seed[DatEntries_Key_Seed_CurrentIndex] += Dat_Key[Dat_Key_Length]` becomes `DatEntries_Key_Seed[0] += Dat_Key[44]`, which means that `DatEntries_Key_Seed[0] = 0x00 + 0x00 = 0x00`
- `DatEntries_Key_Seed[0] += Dat_Key[44]` becomes `DatEntries_Key_Seed[1] += Dat_Key[43]` for the next loop.

The second loop would look like this:

- `DatEntries_Key_Seed[1] += Dat_Key[43] = 0x00 + 0x60 = 0x60`
- `DatEntries_Key_Seed[1] += Dat_Key[43]` becomes `DatEntries_Key_Seed[2] += Dat_Key[42]` for the next loop.

This process gets repeated until `DatEntries_Key_Seed_CurrentIndex` reaches the value **4** (because an integer value only has 4 bytes), and in this case, said value gets set back to **0**.
Once finished the entire loop, **the resulting value for `DatEntries_Key_Seed` is `0x52E992D3 = D3 92 E9 52`**.

**5.** The entire **process indicated in step 4 gets repeated**, but with different parameters:

**_GetFileFromDAT_**
```
CurrentEntry_Key = 0;
Current_FileName_Length = strlen(Current_FileName);
CurrentEntry_Key_CurrentIndex = 0;
do
{
  *((_BYTE *)&CurrentEntry_Key + CurrentEntry_Key_CurrentIndex++) += Current_FileName[Current_FileName_Length];
  if ( CurrentEntry_Key_CurrentIndex == 4 )
    CurrentEntry_Key_CurrentIndex = 0;
  --Current_FileName_Length;
 }
while ( Current_FileName_Length );
```

| Step 4 | Step 5 | Implications of the changes |
| :---: | :---: | :---: |
| DatEntries_Key_Seed | CurrentEntry_Key | The key is only useful for the current entry, cannot be reused |
| DatEntries_Key_Seed_CurrentIndex | CurrentEntry_Key_CurrentIndex | - |
| Dat_Key_Length | Current_FileName_Length | Calculated from [here](#entry-name-1) |

Following the example from before, let's pick an entry that looks like this:

```
73 79 73 5F 4E 6F 53 6F 75 6E 64 2E 6F 67 67 00
67 00 00 00 01 00 00 00 0A 00 00 00 50 01 00 01
A8 7D F4 02 88 7B F4 02 98 99 17 01 11 00 00 00
88 7B F4 02 44 00 00 00 1D 00 00 1D 7F 00 00 00
00 00 00 00 28 3F 11 00 00 00 01 00 11 00 00 00
90 7B F4 02 DA 00 00 00 11 00 00 00 11 00 00 00
02 00 00 00 08 00 00 00 11 00 00 00 C0 00 F4 02
03 00 00 00 70 02 F4 02 02 00 00 00 00 00 00 00
84 F8 37 01 BC F8 37 01 00 23 7A 77 59 9F 75 FE
FE FF FF FF 98 F8 37 01 8B 29 7B 77 14 02 00 00
20 02 00 00 9C 65 C3 74 BD 2A 7B 77 14 02 00 00
00 00 F4 02 14 02 00 00 44 00 00 00 20 02 00 00
00 00 00 00 10 00 00 00 03 00 00 00 00 00 00 00
14 02 00 00 E0 92 1F 77 CC F8 37 01 99 F3 75 77
08 00 00 00 7D D8 C1 88 14 02 00 00 01 00 00 00
B0 ED 92 75 00 00 00 00 00 00 00 00 00 00 00 00
D0 F8 37 01 13 60 74 05 E0 74 4F 05
```
In this case, we can see that the metadata to obtain from here is as follows:

- **[Entry name](#entry-name-1):** `73 79 73 5F 4E 6F 53 6F 75 6E 64 2E 6F 67 67`, the name being _**sys_NoSound.ogg**_.
- **[Entry offset](#entry-offset-1):** `13 60 74 05`
- **[Entry size](#entry-size-1):** `E0 74 4F 05`

If we repeat the steps stated in the entire step 4, the **resulting value for `CurrentEntry_Key` is `0x32BD91FC = FC 91 BD 32`**.

**6.** Now the game combines both keys obtained in step 4 and 5 doing the following:

**_GetFileFromDAT_**
```
LOBYTE(CurrentEntry_Key) += HIBYTE(DatEntries_Key_Seed);
BYTE1(CurrentEntry_Key) += BYTE2(DatEntries_Key_Seed);
BYTE2(CurrentEntry_Key) += BYTE1(DatEntries_Key_Seed);
HIBYTE(CurrentEntry_Key) += DatEntries_Key_Seed;
```
If we remember, our values here in memory are:
- **`CurrentEntry_Key`:** `0x32BD91FC = FC 91 BD 32`
- **`DatEntries_Key_Seed`:** `0x52E992D3 = D3 92 E9 52`

Therefore, since the game is developed for x86 (a little endian architecture), this function transforms to:

```
LOBYTE(CurrentEntry_Key) += 0xD3 = 0x32 + 0xD3 = 0x105; -> 0x105 mod 256 = 0x05
BYTE1(CurrentEntry_Key) += 0x92 = 0XBD + 0x92 = 0x14F; -> 0x14F mod 256 = 0x4F
BYTE2(CurrentEntry_Key) += 0xE9 = 0x91 + 0xE9 = 0x17A; -> 0x17A mod 256 = 0x7A
HIBYTE(CurrentEntry_Key) += 0x52 = 0xFC + 0x52 = 0x14E; -> 0x14E mod 256 = 0x4E
```
In the end, we obtain the **final value for `CurrentEntry_Key`, which is `0x54F7A4E`**.

**7.** Finally, the game will decrypt both the [offset](#entry-offset-1) and [size](#entry-size-1) of the given file. To do that, the game does the following:

```
DatFileV2_EncryptedOffsetRequestedFile = *((_DWORD *)Current_FileName + 65);
DatFileV2_SizeRequestedFile = DatFile_CurrentOffset;
*DatFileV2_OffsetRequestedFile = DatFile_IndexSize + (CurrentEntry_Key ^ DatFileV2_EncryptedOffsetRequestedFile) + 4;
*DatFileV2_SizeRequestedFile = CurrentEntry_Key ^ *((_DWORD *)Current_FileName + 66);
*DatFileV2_OffsetRequestedFile += 4;
```

Remembering the information obtained previously, the [offset](#entry-offset-1) is `13 60 74 05 = 0x5746013` and the [size](#entry-size-1) is `E0 74 4F 05 = 0x54F74E0`. Now, in order to decrypt them successfully, the game will do this (in this example, `DatFile_IndexSize` is **0x58FC bytes** long):

- **Size:** `CurrentEntry_Key ^ DatFileV2_EncryptedSizeRequestedFile = 0x54F7A4E ^ 0x54F74E0 = 0xEAE`
- **Offset:** `DatFile_IndexSize + (CurrentEntry_Key ^ DatFileV2_EncryptedOffsetRequestedFile) + 4 + 4 = 0x58FC + (0x54F7A4E ^ 0x5746013) + 8 = 0x3B1A5D`


**8.** The corresponding game function that was called will utilize the parameters obtained in the previous step to extract the actual raw data of the requested file from the .dat container, and load it into memory.