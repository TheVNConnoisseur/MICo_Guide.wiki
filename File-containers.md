# Main characteristics

## Purpose of these files

Protect and encrypt the assets, to ensure that those cannot be tampered with.


## What engine revisions have it?

| Version number | File present | Format used |
| :---: | :---: | :---: |
| 1 | :white_check_mark: | .odn |
| 2 | :white_check_mark: | .dat |


# DAT files

# File structure

According to the following IDA decompilation, this is how any file request that might be inside a .dat file is done.

_**WinMain**_
```
DatEntries_Key_Seed = 0;
  game_title_length = strlen(Dat_Key);          // reads until 0x00 (0x2E is the length)
  v12 = 0;
  if ( game_title_length > 0 )
  {
    do
    {
      *((_BYTE *)&DatEntries_Key_Seed + v12++) += Dat_Key[game_title_length];// calculate a 4-byte checksum based from the DAT key
      if ( v12 == 4 )
        v12 = 0;
      --game_title_length;
    }
    while ( game_title_length );
  }
```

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