# Version 2

## File structure

### Header

#### Unknown 1

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: unknown.

#### Unknown 2 count

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: unknown.

#### Unknown 3 count

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: unknown.

#### `Jump` label count

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: indicates how many Jump labels are in the file.

#### SDT key offset

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: indicates the offset where the key for validating the SDT file resides. It is fundamentally the same as this [one key](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#sdt-encrypted-key).

#### `Jump` label index

- **Length:** [`Jump` label count](#jump-label-count) * ([`Jump` label name](#jump-label-name) + [`Jump` label offset](#jump-label-offset)) bytes
- **Type of value:** -
- **Purpose**: is where the metadata of all labels for the SDT file resides.

##### `Jump` label name

- **Length:** -
- **Type of value:** string
- **Purpose**: indicates the name of the current label. It is terminated with a `0x00` byte.

##### `Jump` label offset

- **Length:** 4 bytes
- **Type of value:** unsigned integer
- **Purpose**: indicates the relative offset of the current label. 
## (STILL NOT KNOWN RELATIVE TO WHAT)


## How to validate a script file?

Before even thinking to see if one can test out any changes done to a script file, the game first needs to validate it, probably for avoiding modders tampering with those files.

First of all, we need to define the structure of the script file the way it loads it in-game:

### ADD MISSING ENTRIES, PROPER NAMES TO NOT UNDERSTOOD FIELDS AND COMMENTS

```c
struct Seen_Entry
{
     Seen_Entry *pNextEntry;             // offset where the next SDT entry resides
     unsigned __int16 entryNumber;       // XXXX in seenXXXX.sdt
     unsigned __int16 align;             // empty space used for alignment purposes
     unsigned int *pData;                // offset where the raw data of the SDT file resides
     unsigned int pDataSize;             // in bytes, the size of pData
     unsigned int *pUnknown1;
     unsigned int *plabelCount;          // the amount of Jump labels present in the file
     unsigned int *pLabelIndex;          // offset where the index of all Jump labels is (name and relative offset)
     unsigned int *pUnknown2Count;
     unsigned int *pUnknown2Buffer;
     unsigned int *pUnknown3Count;
     unsigned int *pUnknown3Buffer;
};
```

### UPDATE FUNCTION TOO WHEN ALL FIELDS ARE UNDERSTOOD
***InitializeGame***
```c
SDT_FileSize = GetFileSize(SDTFile_Handler, 0);
currentSDT->pDataSize = SDT_FileSize;   // store the size of the SDT file
p_SDT_FileBuffer = (unsigned int *)operator new[](SDT_FileSize);// buffer where the actual sdt file is stored
currentSDT->pData = p_SDT_FileBuffer;
ReadFile(SDTFile_Handler2, p_SDT_FileBuffer, currentSDT->pDataSize, &NumberOfBytesRead, 0);
CloseHandle(SDTFile_Handler2);
p_SDT = currentSDT->pData;              // get the offset where p_SDT_FileBuffer is
currentSDT->pUnknown1 = p_SDT;
currentSDT->pUnknown2Count = p_SDT + 1;
currentSDT->pUnknown3Count = p_SDT + 2;
currentSDT->plabelCount = p_SDT + 3;
currentSDT->pLabelIndex = p_SDT + 5;
SDTKey = (char *)p_SDT + p_SDT[4];      // get the pointer where the int at pos 16 indicates, which is the SDT key (still encrypted)
for ( n = 0; n < strlen(&SDT_Key); ++n )
  SDTKey[n] -= LOBYTE(currentSDT->pDataSize);// the LSB of the sdt file size is used for the first step of decrypting the SDT key
LengthSDTKey = strlen(&SDT_Key);
if ( LengthSDTKey )
{
  LengthDATKey = strlen(Dat_Key);
  SDTKey[LengthSDTKey - 1] += 47 * (LengthDATKey / 47) - LengthDATKey;
}
*SDTKey -= strlen(Dat_Key);             // the entire process of validating the SDT keys from the SDT files is pretty similar with the debug key
SDTIsNotValid = strcmp(&SDT_Key, SDTKey);
if ( SDTIsNotValid )
  SDTIsNotValid = SDTIsNotValid < 0 ? -1 : 1;
```
To work out this code, let's do an example with the following parameters:

- [**DAT key**](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#dat-key): `93 F1 94 FC 95 50 82 CC 83 7D 83 8A 83 49 83 6C 83 62 83 67 81 60 8D 82 8B 4D 82 C8 82 E9 8E 6F 96 85 82 CC 91 B8 8C B5 95 F6 89 F3 81 60`
- [**SDT encrypted key**](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#sdt-encrypted-key): `93 14 C4 D2 03 03 73 41`
- [**SDT key shuffler byte**](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#sdt-key-shuffler-byte): `00`

For the script file, let's use the following one:

- **File size**: 0xFF6 bytes
- [**Encrypted SDT offset**](#sdt-key-offset): 0x115

Since we know that this piece of code goes after the *WinMain* function, which is a process described for the [debug mode](/TheVNConnoisseur/MICo_Guide/wiki/Debug-mode#how-to-activate-it), we can already know that **the decrypted SDT key is going to be** `65 14 C4 D2 03 03 73 13`.

:warning: **The SDT key is not *VAL-0071*** for this example, that's just the value that with the proper bit swapping, resulted in the decrypted SDT key.

---

**1.** The first thing to is obtain the offset of the [encrypted SDT key](#sdt-key-offset) for that particular SDT file. Once that's obtained, we must calculate its length, which is **8 bytes** (this means that in the SDT file, said string is null terminated). For the sake of our example, this is the byte array that we have: `89 0A BA C8 F9 F9 69 37`.

**2.** Now, for each byte of said array we do the following operation: `currentSDT_SDTKey[n] -= LOBYTE(currentSDT->pDataSize)`. For our example, this operation would be `currentSDT_SDTKey[n] -= LOBYTE(0xFF6) = 0xF6`, giving us the byte array `93 14 C4 D2 03 03 73 41`.

**3.** After that, we **obtain the length of the DAT key**, which if we remember it is 46 bytes. With this in mind, we proceed to do the following operation: `currentSDT_SDTKey[LengthSDTKey - 1] += 47 * (LengthDATKey / 47) - LengthDATKey`, which in this example would be come `currentSDT_SDTKey[46] += 47 * (46 / 47) - 46`, or in other words, `currentSDT_SDTKey[46] -= 46`. As one can see, **this step is largely pointless with the values used by the developers**, because the length of the SDT key is not large enough to be affected by this change.

**4.** Following the trend of not important steps, there's this operation to do: `*currentSDT_SDTKey -= strlen(g_DAT_Key)`, or `*currentSDT_SDTKey -= strlen(46)`. Once again, **this step can be safely ignored**.

**5.** If the resulting SDT key (**the one shown in step 2**) is the same as with the one obtained during the ***WinMain*** function, the SDT file gets validated, and added onto the struct of SDT files, which in this case, it does.

