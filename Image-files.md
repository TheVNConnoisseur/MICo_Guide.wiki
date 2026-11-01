# Main characteristics

## Version 1

The images present don't contain any metadata at all, they simply contain the raw data of the images themselves, encoded using RLE. While one could easily make the assumption that the files are simply standard bitmaps compressed using the [BI_RLE8](https://learn.microsoft.com/en-us/windows/win32/gdi/bitmap-compression) method, that's not quite the case.

Considering that the image does not hold any metadata at all, one might think that maybe the game has to obtain said information elsewhere, but that is not necessary.
When loading the required image, **it will assume its resolution and pixel format based on the type of image loaded**, nothing more. These are all of the possible types of images you might encounter:

| Type of image | Pixel format | How to obtain the resolution |
| :---: | :---: | :---: |
| Background, CG, UI, character sprites | BGR24 | [system.ini](/TheVNConnoisseur/MICo_Guide/wiki/Initialization-file#game-resolution) |
| Character names | BGRA32 | In the system-related script files, there's a function called *SetNameSystem* that sets these values. All in all, the game always reuses the same values across multiple games. |

Something worth noting, is that these images **before being encoded**, they were in [BMP](https://learn.microsoft.com/en-us/windows/win32/gdi/bitmaps) format.


### Decoding the image

Once called a function that will try to load the file, first it'll try to [obtain the data](/TheVNConnoisseur/MICo_Guide/wiki/Container-files#odn-files) related to said image.

After all of that process has completed, the engine will decode the image using the [**run-length encoding**](https://en.wikipedia.org/wiki/Run-length_encoding) scheme. Like explained before, Microsoft supports a stream of a bitmap encoded with the RLE, but that is not quite the case here, here's a C# implementation of a RLE loop the engine does:

```csharp
int maxSizeFile;
if (HasAlphaLayer) 
    maxSizeFile = 4 * width * height; //The pixel format is BGRA32
else
    maxSizeFile = 3 * width * height; //The pixel format is BGR24, so no alpha byte is present

byte rle_Control = encodedImage[currentOffset++]; //This byte determines for the next 8 pixels if they get repeated or not
for (int bit_index = 0; bit_index < 8; bit_index++)
{
    byte pixel_B = encodedImage[currentOffset++];
    byte pixel_G = encodedImage[currentOffset++];
    byte pixel_R = encodedImage[currentOffset++];
    byte pixel_A = 0;
    if (hasAlphaLayer)
        pixel_A = encodedImage[currentOffset++];

    //Get the bit that corresponds to the current pixel, and if it's a 1, it means that the pixel gets repeated
    bool rle_HasRun = ((rle_Control >> bit_index) & 1) != 0;
    int rle_Length = 0;
    if (rle_HasRun)
        rle_Length = (encodedImage[currentOffset++] << 8) + encodedImage[currentOffset++]; //The RLE length is in big-endian 16-bit
    
    //Write the pixel to the output as many times as the rle_Length variable specifies. Note that the pixel will be drawn at least 1 time no matter what.
    for (int i = 0; i <= rle_Length; i++)
    {
        if (hasAlphaLayer)
            decodedImage.AddRange(pixel_B, pixel_G, pixel_R, pixel_A);
        else
            decodedImage.AddRange(pixel_B, pixel_G, pixel_R);

        if (decodedImage.Count >= maxSizeFile) //Ensure that the image does not exceed the expected file size bounds
            break;
    }
}
```
To make this code understandable, we'll use this as an example: `4A FF FD FD FF FE FE 00 02 FF`

**1.1.** The first thing to do, is to obtain the byte that will indicate of the following 8 pixels, which ones will be repeated, in this case being `4A`. If we convert this number to binary, we get `01001010`.

**1.2.** To analyze the given number, this is how it's done:

| Number | Outcome |
| :---: | :---: |
| 0 | Does not repeat |
| 1 | Depending on the result of later steps, it might repeat |

To know what pixel correspond to each bit, we have to read them in little endian order (the games are built using the x86 architecture). So the result here would be as follows (remember the `rle_Control` value obtained from step 1.1 is `01001010`) :

| Pixel | Bit in `rle_Control` | Can it repeat? |
| :---: | :---: | :---: |
| 1 | 0 | :x: |
| 2 | 1 | :white_check_mark: |
| 3 | 0 | :x: |
| 4 | 1 | :white_check_mark: |
| 5 | 0 | :x: |
| 6 | 0 | :x: |
| 7 | 1 | :white_check_mark: |
| 8 | 0 | :x: |

**2.** Copy the next **3 bytes** (4 if the pixel format is BGRA32) to the decoded image. In this case the output would be `FF FD FD` or `FF FD FD FF`.

**3.** Check if the decoded image has the same or higher size than the expected size for the type of image it is. These are the calculations done per [each type of image](#version-1):

| Pixel format | Expected resolution (bytes) |
| :---: | :---: |
| BGR24 | `3 * Game width * Game height` |
| BGRA32 | `4 * Game width * Game height` |
| BGRA32 (character names) | `4 * SetNameSystem_Width * SetNameSystem_Height` |

If the condition is met, no more bytes from the encoded image are processed.

**4.** Copy the next **3 bytes** (4 if the pixel format is BGRA32) to the decoded image. In this case the following pixel would be `FF FE FE` or `FF FE FE 00`.

**5.** Since we know from *step 1.2* that this pixel can repeat, we check the values of the next two bytes, `00 02` (`02 FF` if the pixel format is BGRA32), these being the HIGH and LOW parts of the RLE count, respectively. To now obtain the RLE count, we make this operation: `rle_Length = (rle_HIGH << 8) + rle_LOW`. This bit swap is done because the RLE count is a big endian value in this implementation of this compression scheme. Following the example, the operation would be `(0x00 << 8) + 0x02 = 2` or `(0x02 << 8) + 0xFF = 767` if the pixel format is BGRA32).

*The following steps must be repeated for the number of times obtained in **step 5**, unless a condition is met during step 7.*

**6.** Copy the bytes from the current pixel to the decoded image, which are the same from **step 4**, one time.

**7.** This step is the same as **step 3**, but with the addition that if the condition is met, the remaining repetitions for this pixel **are skipped**.

---

*The remaining thing to do is analyze the following 6 pixels, and then repeat the whole process again for the next 8 pixels.*