# Main characteristics

## Purpose of these files

Protect and encrypt the assets, to ensure that those cannot be tampered with.


## What engine revisions have it?

| Version number | Format used | Is it possible to avoid using it? |
| :---: | :---: | :---: |
| 1 | .odn | :x: |
| 2 | .dat | :white_check_mark: |


# DAT files

## File structure

According to the following IDA decompilation, this is how any file request that might be inside a .dat file is done.

# _**GetFileFromDAT**_ (POLISH FUNCTION)
```
v14(FileA, &Buffer, 4u, &NumberOfBytesRead, 0);
          DATFile_IndexSize = Buffer;           // v1 of .dat files have the index size in the 1st int of the .dat file
          Current_DATEntries_XORed = 0;         // v1 .dat files don't have their entries xor'ed
          if ( !Buffer )                        // v2 .dat files have the first 4 bytes as null ones
          {
            Current_DATEntries_XORed = 1;       // v2 .dat files have their entries xor'ed
            v14(FileA, &Buffer, 4u, &NumberOfBytesRead, 0);
            DATFile_IndexSize = Buffer;         // v2 of .dat files have the index size in the 2nd int of the .dat file
          }
          DATFile_EntriesNames_Pointer = (char *)operator new[](DATFile_IndexSize);
          DATFile_EntriesNames_CurrentEntryStartingOffset = DATFile_EntriesNames_Pointer;
          v14(FileA, DATFile_EntriesNames_Pointer, Buffer, &NumberOfBytesRead, 0);// copy to memory the entire list of dat entries, up until their actual data starts. 268 bytes * total amount of entries (we skip the first 4 bytes since those are already skipped by the buffer)
          Current_DATEntries = 0;
          Amount_DATEntries = Buffer / 268;     // 2nd int in .dat file divided by 268 bytes indicates the amount of file entries it contains
          if ( Buffer / 268 )
          {
            do
            {
              Current_FileName = &DATFile_EntriesNames_Pointer[268 * Current_DATEntries];// each file entry in the .dat file is 268 bytes long
              Current_DATEntryIsNotWanted = strcmp(Current_FileName, Wanted_FileName);// check if the currently analyzed file is the one that the game wants to load
              if ( Current_DATEntryIsNotWanted )
                Current_DATEntryIsNotWanted = Current_DATEntryIsNotWanted < 0 ? -1 : 1;// normalize the result
              if ( !Current_DATEntryIsNotWanted )
              {
                if ( a5 )
                {
                  v25 = DATFile_Path;
                  v26 = FilePath_Offset_1 - (_DWORD)DATFile_Path;
                  do
                  {
                    v27 = *v25++;
                    v25[v26 - 1] = v27;
                  }
                  while ( v27 );
                }
                else
                {

                  DataFile_Name = FindFileData.cFileName;
                  v23 = FilePath_Offset_1 - (_DWORD)FindFileData.cFileName;
                  do
                  {
                    v24 = *DataFile_Name++;
                    DataFile_Name[v23 - 1] = v24;
                  }
                  while ( v24 );
                }
                v28 = v46;
                v29 = Buffer;
                v30 = Current_DATEntries_XORed == 0;
                v31 = v41;
                *v46 = Buffer + *((_DWORD *)Current_FileName + 65) + 4;
                *v31 = *((_DWORD *)Current_FileName + 66);
                if ( !v30 )
                {
                  v37 = 0;
                  Current_FileName_Length = strlen(Current_FileName);
                  v33 = 0;
                  do
                  {
                    *((_BYTE *)&v37 + v33++) += Current_FileName[Current_FileName_Length];
                    if ( v33 == 4 )
                      v33 = 0;
                    --Current_FileName_Length;
                  }
                  while ( Current_FileName_Length );
                  LOBYTE(v37) = HIBYTE(DatEntries_Key_Seed) + v37;
                  BYTE1(v37) += BYTE2(DatEntries_Key_Seed);
                  v34 = *((_DWORD *)Current_FileName + 65);
                  BYTE2(v37) += BYTE1(DatEntries_Key_Seed);
                  HIBYTE(v37) += DatEntries_Key_Seed;
                  v35 = v41;
                  *v28 = v29 + (v37 ^ v34) + 4;
                  *v35 = v37 ^ *((_DWORD *)Current_FileName + 66);
                  *v28 += 4;
                }
                FileObtained = 1;
                Current_DATEntries = Amount_DATEntries;
              }
              DATFile_EntriesNames_Pointer = DATFile_EntriesNames_CurrentEntryStartingOffset;
              ++Current_DATEntries;
            }
            while ( Current_DATEntries < Amount_DATEntries );
```

As one can see, the game acts differently depending on the header of the .dat file, which indicates that games can support both revisions of the .dat container, if they came out when the second revision was out.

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

#### Empty bytes

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose:** indicates that this is a version 2 .dat file. It must be always 0, otherwise the game will think that it's a version 1 kind of file.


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

**1.** Following the IDA decompilation shown [previously](file-structure), the game will try to obtain the array of all the metadata that corresponds to the desired entry. That is accomplished by **comparing the name of the file in that entry with the name of the wanted file**, going one by one from the file.

**2.** Once the correct entry has been found, the game will obtain the [offset](#entry-offset) and finally, the [size](#entry-size) of said entry.

**3.** The corresponding game function that was called will utilize the parameters obtained in the previous step to extract the actual raw data of the requested file from the .dat container, and load it into memory.


### Version 2

**1.** First, the game will check if it contains an [empty first int](#empty-bytes), signifying that it is a version 2 .dat container. If those are not present, the game will fallback to the [first version](#version-1-1) procedure (unless the game was released before that this revision was used).

**2.** Following the IDA decompilation shown [previously](file-structure), the game will try to obtain the array of all the metadata that corresponds to the desired entry. That is accomplished by **comparing the name of the file in that entry with the name of the wanted file**, going one by one from the file.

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

**4.3.** `DatEntries_Key_Seed` is an integer value, meaning that its initial value would be `00 00 00 00`. Knowing that, the game what does is add `Dat_Key[Dat_Key_Length]` with the current value `DatEntries_Key_Seed[0]` and write the resulting value in the latter, **then it **substracts 1** to the current value of `Dat_Key_Length`**. Also, the game **increases by 1** the value of `DatEntries_Key_Seed_CurrentIndex`. This will be repeated until the value of `Dat_Key_Length` is 0, meaning that `Dat_Key[0]` is never processed.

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
| Dat_Key_Length | Current_FileName_Length | Calculated from [here](#entry-name-1l) |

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

**6.** 

**7.** The corresponding game function that was called will utilize the parameters obtained in the previous step to extract the actual raw data of the requested file from the .dat container, and load it into memory.


