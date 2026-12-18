Drop and drag any image to create .png. 

## Supported formats

- **DDS:** DXT1/BC1, DXT3/BC2, DXT5/BC3, supported unsigned BC4/BC5, and several uncompressed RGB/RGBA and luminance formats.
- **TGA:** Common true-color, grayscale, palette-based, uncompressed and RLE-compressed textures.
- **Standard images:** PNG, BMP, JPEG, TIFF, GIF and ICO where supported by the Windows image decoder.
- **TEX / TEXTURE:** Files containing a supported DDS or TGA image may be recognized; generic proprietary texture containers are not guaranteed to work.

## Limitations

- BC6H, BC7, and unsupported proprietary GPU texture formats are not supported.
- Only the base image is converted; mipmaps, texture arrays, cubemap faces and additional animation frames are not exported.
- PNG output is 8 bits per color channel plus 8 bits of alpha. Higher bit-depth and HDR data are not retained.
- Drop files rather than folders. Multiple individual files can be converted in one batch.
- Very large or damaged files may fail to convert.
