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
  SDT_Key_ShufflerByte[SDT_Key_Length] += 47 * (Dat_Key_Length / 0x2F) - Dat_Key_Length;  // recalculate the first and last byte of sdt_key based on its length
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
**3.** Now to get the value for `DebugKey`, one must retread the steps indicated in the decompilation above:

**3.1.** Calculate the string lengths of [SDT encrypted key](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#dat-key) and [DAT key](/TheVNConnoisseur/MICo_Guide/wiki/system.dat#dat-key)

**3.2.** 