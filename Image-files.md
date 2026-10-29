# Main characteristics

## Version 1

The images present don't contain any metadata at all, they simply contain the raw data of the images themselves, encoded using RLE. While one could easily make the assumption that the files are simply standard bitmaps compressed using the [BI_RLE8](https://learn.microsoft.com/en-us/windows/win32/gdi/bitmap-compression) method, that's not quite the case.

Considering that the image does not hold any metadata at all, one might think that maybe the game has to obtain said information elsewhere, but that is not necessary.
When loading the required image, **it will assume its resolution and pixel format based on the type of image loaded**, nothing more. These are all of the possible types of images you might encounter:

| Type of image | Pixel format | How to obtain the resolution |
| :---: | :---: | :---: |
| Background, CG, UI, character sprites | BGR24 | [system.ini](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#game-resolution) |
| Character names | BGRA32 | In the system-related script files, there's a function called *SetNameSystem* that sets these values. All in all, the game always reuses the same values across multiple games. |



