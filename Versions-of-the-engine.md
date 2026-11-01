At the date of writing this page, there have been 2 main revisions of the engine. Minor revisions between file formats won't be taken into consideration here, since the game keeps updating these formats in subtle ways.

## Main differences

| Version number | [Containers](/TheVNConnoisseur/MICo_Guide/wiki/Container-files) | [Images](/TheVNConnoisseur/MICo_Guide/wiki/Image-files) | Scripts
| :---: | :---: | :---: | :---: |
| 1 | .odn | No extension | Raw text |
| 2 | .dat | .mg2 and .mal | Compiled |


## Version 1

The initial version of `MICo`, was used starting from the game [Imouto Ninshin](https://vndb.org/v2354), up till the release of [Netoraren'ai -Ai Suru Kanojo ga Musunda Midara na Keiyaku-](https://vndb.org/v19908).
This iteration of the MICo engine reeks of spaghetti code, everything is hardcoded to oblivion and there are a ton of unused functions that get replaced with functions that do the same with minute changes, even functions that plainly ignore the output done by previous functions. It makes you wonder how these games don't break down the minute something unexpected happens.

The script files are simple text files, with developer comments included, because those don't get compiled at all, simply stored inside their corresponding .odn containers.

## Version 2

The latest revision to the engine, was starting being used since [Kangokujou -Ingyaku no Shihai-](https://vndb.org/v20364). This one features a way more flexible system, and surprisingly, has a built-in debug system. This was probably done because the script files are now encrypted, although they seem to use the same syntax as with the 1st revision of the engine, so to make the life easier to the developers, the game in debug mode will log every action the game does in detail.

Another big thing is that this version of the engine does allow the game to run without the files being in .dat files, making modding much easier. Sadly, none of the files that the game actually load can be decrypted/converted to more common formats, because the game decrypts them on-the-fly no matter what.