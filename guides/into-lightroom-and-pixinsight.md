# Taking the result into Lightroom, Photoshop or PixInsight

> **Star Trail Stacker** · original page: [startrailstacker.com/into-lightroom-and-pixinsight/](https://startrailstacker.com/into-lightroom-and-pixinsight/) · synced 2026-12-16
>
> Choose a display PNG or TIFF for a photo editor, or a supported mode’s signed Float32 FITS for scientific work. Understand which exports your run produces.

A finished 16-bit picture has already had a display transform applied, for Lightroom and Photoshop. In supported astro modes, a separate signed 32-bit FITS keeps the integration before that transform, for PixInsight and Siril. The files your run produces depend on its mode; opening a display picture where scientific data belongs quietly changes what you measure.

On this page

1. [Two files, not two copies](#two-files)
2. [The mistake nothing warns you about](#the-mistake)
3. [What the FITS header carries](#what-the-fits-carries)
4. [Before: what to feed it](#before)
5. [After, in Lightroom](#after-lightroom)
6. [After, in PixInsight](#after-pixinsight)

![The stacked star-trail result this tool exports](https://startrailstacker.com/assets/img/showcase/a7c-trail.jpg)

A finished star-trail picture for a photo editor. The export sheet offers it as TIFF, PNG or JPEG, and the stack behind it as FITS when the device kept it.

## Display picture and scientific integration

Star trails and Nightscape export a 16-bit TIFF or PNG, an 8-bit JPEG and, when the device has the memory to keep the stack, a 32-bit FITS; Deep sky, Comet and Planetary export a 16-bit PNG and a signed 32-bit FITS.
In Star trails and Nightscape, **Picture format** before you press Stack photos chooses the run’s own
file: 16-bit PNG by default, or an uncompressed 16-bit TIFF. The export sheet makes the other formats afterwards
from the same picture, its TIFF compressed without loss. The TIFF, PNG and JPEG carry the same oriented, toned
picture; choosing TIFF does not turn it into scientific data. Star trails’ TIFF carries the colour profile you choose, so your editor
does not have to ask. Section pictures stay PNG. You can inspect the full PNG here at 100%; open TIFF in your editor.
A format a run cannot make is shown in the sheet with the reason.

| File | What it holds | Where it belongs |
| --- | --- | --- |
| 16-bit TIFF or PNG | The integration with a display transform already applied once — black point, white point and the curve that makes it look like a photograph on a screen. | Lightroom, Photoshop, Affinity, Capture One. Anywhere you would open a finished frame. |
| 8-bit JPEG | The same finished picture in 8 bits, compressed with loss. | Posting and sharing. Not for further editing. |
| 32-bit FITS | The integration itself. Signed, so a pixel below the sky background stays below it instead of being clipped at zero, and unclamped, so a bright star keeps its value instead of being flattened to white. | PixInsight, Siril, AstroPixelProcessor, astropy. Anywhere the arithmetic is going to continue. |

## The mistake, and why nothing warns you about it

Open the PNG in PixInsight and it will load, and it will look right, and every measurement you make on it
afterwards will be wrong. A display transform is not reversible: the curve that made the faint end visible
also compressed it, so the difference between two dim pixels no longer means what it meant. Photometry on a
display-transformed image measures the curve as much as the sky.

Nothing in either program warns you, because a 16-bit PNG is a perfectly valid 16-bit PNG. The only thing that
distinguishes them is knowing which data the file carries. In modes that write a scientific FITS, it stays
separate from the display picture. A TIFF display picture has the same limitation as a PNG.

## What the FITS header tells the next program

The export carries its own provenance in the header rather than leaving the next tool to guess: which method
built it, how many frames went in, how many channels, whether the frames were registered, whether the values
are signed and unclamped, and — if the frame was cropped to the region every frame covers — what the original
dimensions were. A three-channel integration is written plane-major with the planes labelled R, G and B, which
is what PixInsight and astropy both expect.

## Before: what to feed it, and one number worth knowing

- **RAW if you have it.** The mosaic is kept rather than demosaiced, so the calibration and the
  stack happen on the sensor's own samples.
- **Lossless if you do not.** Measured on this site's own registration: JPEG costs about 1.3%
  of registration accuracy against a lossless source, and WebP costs 8.6%. Neither is fatal and the difference
  is free to avoid.
- **Do not pre-stretch in Lightroom.** A curve applied per frame before stacking is a different
  curve on each frame, and equalising the sky is precisely what this tool does for you.
- **Darks and flats go in their own slots**, not into the Lights. They are named roles and a
  calibration frame in the Lights is a named refusal rather than a silently darker picture.

## After, in Lightroom or Photoshop

Import the PNG as you would any finished frame. It is already in sRGB and already stretched, so the work left
is taste rather than repair: local contrast, colour, and whatever you want to do with the foreground. If the
sky came out flatter than you expected, that is the equalised fold doing its job — every frame's sky was
brought to a common level before the maximum, which is what stops one brightening cloud from winning the
whole picture.

Star trails’ 16-bit TIFF carries a colour profile you choose: sRGB, Display P3, Adobe RGB (1998), or linear
Rec.2020 made from the stacked data when your device has the memory for it. The profile tells Lightroom or Photoshop
which space the numbers are in, so the program no longer has to guess. Deep sky and Comet PNGs carry their colour
profile too.

## After, in PixInsight or Siril

Open the FITS. It is linear, so the first thing either program will want is a screen transfer function to see
anything at all — that is expected and it changes only the display. Deconvolution, noise reduction and
photometry all belong here, on the unstretched data, before any permanent stretch.

If you are continuing a deep-sky integration, the frames were already registered and the result is already
cropped to the region every frame covers, unless you turned that off. Registering it again against itself will
do nothing useful.

With a RAW Star trails night, the linear 16-bit TIFF and the 32-bit FITS also keep the colours of stars and lights
that fall outside sRGB, where an sRGB file has to clip them. That is the file to take into a linear workflow; the
picture on screen and the PNG are exactly as before.

## Try it on your own night

[Open the app](https://startrailstacker.com/app/)
Your photos are not uploaded and nothing is installed; the frames are read in your browser.

![Two-branch workflow sending a display-stretched 16-bit PNG to Lightroom or Photoshop and linear Float32 FITS to PixInsight or Siril](https://startrailstacker.com/assets/guide-visuals/finishing-planning/display-science-reopen-workflow.svg)

Two exports for two jobs: a display PNG for Lightroom or Photoshop, linear FITS for PixInsight or Siril.

## Read on

- [Shooting the Milky Way, and finishing it in Lightroom](https://startrailstacker.com/milky-way-and-lightroom/)
- [Bringing out faint structure without inventing any](https://startrailstacker.com/bring-out-faint-structure/)
- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Taking the result into Lightroom, Photoshop or PixInsight](https://startrailstacker.com/into-lightroom-and-pixinsight/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
