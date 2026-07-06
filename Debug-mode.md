# Main characteristics

## Purpose of this feature

Help the developers debug any possible in-game, and have an exact idea of what function calls the game is using and with what parameters.


## What engine revisions have it?

| Version number | Feature present |
| :---: | :---: |
| 1 | :x: |
| 2 | :white_check_mark: |


# How to activate it

According to the following IDA decompilation:

_**WinMain**_
```
SDT_Key_Length = strlen(&SDT_Key);
if ( SDT_Key_Length )
{
  Dat_Key_Length = strlen(Dat_Key);
  SDT_Key_ShufflerByte[SDT_Key_Length] += 47 * (Dat_Key_Length / 47) - Dat_Key_Length;  // recalculate the first and last byte of sdt_key based on its length
}
SDT_Key -= strlen(Dat_Key);                 // recalculate the first byte of the sdt_key based on the length of dat_key
wsprintfA(::FileName, "%s\\%s\\%s.ini", "", "MICo_Debug", "MICo_Debug");
if ( GetFileAttributesA(::FileName) != -1 )
{
  GetPrivateProfileStringA("Debug", "DebugKey", Default, DebugKey, 0x104u, ::FileName);
  KeyDebugLength = strlen(DebugKey);
  for ( i = 0; i < KeyDebugLength; ++i )
    DebugKey[i] = (16 * DebugKey[i]) | (DebugKey[i] >> 4);    // nibble swap the DebugKey from the ini file
  DebugKeyIsInvalid = strcmp(DebugKey, &SDT_Key);
  if ( DebugKeyIsInvalid )
    DebugKeyIsInvalid = DebugKeyIsInvalid < 0 ? -1 : 1;   // normalize the value obtained from strcmp
  if ( !DebugKeyIsInvalid )                 // if the DebugKey value is valid, let the user activate the debug mode if desired
  {
    if ( ::GetPrivateProfileIntA("Debug", "DebugON", 0, ::FileName) == 1 )     // check if DebugON is set 1
      *(_DWORD *)DebugModeActivated = *(_DWORD *)DebugModeValueToBeActivated;  // activate the debug mode
```

So, to put in a more organized way, here's what one should do to activate debug mode.

**1.** Create a file called `MICo_Debug.ini` in a folder called `MICo_Debug` in the **root of the game's folder**.

**2.** Inside said initialization file, put the following text:

```
[Debug]
DebugKey=
DebugON=1
```
**3.** To get the value for `DebugKey`, one must retread the steps indicated in the decompilation above. To make it more easy to understand, we will use these values as an example:

- [**DAT key**](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#dat-key): `93 F1 94 FC 95 50 82 CC 83 7D 83 8A 83 49 83 6C 83 62 83 67 81 60 8D 82 8B 4D 82 C8 82 E9 8E 6F 96 85 82 CC 91 B8 8C B5 95 F6 89 F3 81 60`
- [**SDT encrypted key**](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#sdt-encrypted-key): `93 14 C4 D2 03 03 73 41`
- [SDT key shuffler byte](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#sdt-key-shuffler-byte): `00`


**3.1.** Calculate the string lengths of [SDT encrypted key](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#sdt-encrypted-key) and [DAT key](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#dat-key):

- DAT key length: 46 bytes
- SDT key length: 8 bytes

**3.2.** Calculate the first and last byte for the SDT key:

`SDT_Key_ShufflerByte[SDT_Key_Length] += 47 * (Dat_Key_Length / 47) - Dat_Key_Length`

Which becomes:
`SDT_Key_ShufflerByte[8] += 47 * (46 / 47) - 46 = -46 = 0x2E`

Since we know that `SDT_Key_ShufflerByte[8]` is basically the last byte for `SDT_Key`, this ends up **modifying the last byte for the SDT Key**.

Also, since the operation was ``+=``, we need to make the addition to the initial byte, which was `0x41`. In this case, we end up doing this **to obtain the last byte for the SDT Key**:

`0x41 - 0x2E = 0x13`


***


Now, **for the first byte we have to do this**:

`SDT_Key[0] -= Dat_Key_Length`

Or in other words:

`SDT_Key[0] -= 0x93 - 46 bytes = 0x93 - 0x2E = 0x65`


***


So, the resulting SDT key is `65 14 C4 D2 03 03 73 13`. 

**3.3.** Proceed to do a nibble swap to all bytes in the SDT key:

`65 14 C4 D2 03 03 73 13` to `56 41 4C 2D 30 30 37 31`

**3.4.** Convert to bytes from the SDT key to an ASCII string:

`56 41 4C 2D 30 30 37 31` to **VAL-0071**.

**3.5.** Write the obtained value in the subkey called `DebugKey` created in step 2.



***

You will know when the key is the correct one when **the game's title window includes information about the current .sdt file is being used**, assuming that DebugON is set to 1.

![](https://github.com/user-attachments/assets/0f23bed7-c1fb-4704-b3f2-6efc830f9fac)


It is worth noting, that, albeit not all games have been confirmed, but it seems to be that all of their games use their catalogue product number as their respective debug keys, rendering the whole protection kinda pointless. To know which is the catalogue of a specific product of theirs, it is recommended to check [Valkyria's online store page](https://www.ordin-shop.com), or just the game's executable name.


***


# Overview of debug features

## Ways to access them

The game features a plethora of tools to work with in-game, which can be accessed by clicking the game's icon in the title window. As per mentioned in the [system.dat](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#game-locale-is-english) page, the debug menus have not an English variant.

![](https://github.com/user-attachments/assets/1011d6b7-3f57-40a1-b91e-2c32ff4def31)


Another place where some other debug features lie present, is once again with the file `MICo_Debug.ini` created to unlock the debug mode. In fact, some configurations for the debug windows have to be done through this initialization file.