# Registered deep-sky integration, and the eight-frame refusal

> **Star Trail Stacker** · original page: [startrailstacker.com/registered-deep-sky/](https://startrailstacker.com/registered-deep-sky/) · synced 2026-12-16
>
> Stack deep-sky Lights in your browser: registration, then mean, exact median or sigma-clipped mean, an eight-frame minimum for clipping, and a 32-bit FITS.

Deep sky registers your Lights against a reference, integrates them by mean, exact median or sigma-clipped mean, crops to the region every frame covers, and writes the result as a signed, unclamped 32-bit FITS — with sigma clipping refusing fewer than eight Lights before a single file is decoded.

On this page

1. [Three methods](#three-methods)
2. [The eight-frame refusal](#eight)
3. [Registration and the crop](#registration)
4. [Smart telescope FITS](#smart-telescope)
5. [What comes out](#out)
6. [Lens-aware alignment](#after)

Watch it happen: the [video guide for this mode](https://startrailstacker.com/video-guides/#deep-sky-video) (3:51) shows the night this mode should not be given, then five calibrated FITS frames and a recipe refused at admission, on the real application with every count as it reported it.

![The spiral arms of the Whirlpool Galaxy and its companion in a Hubble observation](https://startrailstacker.com/assets/img/showcase/m51-hubble.jpg)

M51 · [NASA, ESA, S. Beckwith (STScI), and The Hubble Heritage Team (STScI/AURA)](https://esahubble.org/images/heic0506a/)

## Three ways to combine, and they are not interchangeable

- **Mean.** The lowest noise for a given number of frames, and no protection at all: one
  satellite pass is in the result, divided by the frame count.
- **Exact median.** Not an approximation of one. Rejects an outlier in any single frame, at a
  known cost in noise against the mean.
- **Sigma-clipped mean.** Discards samples far from the local mean, then averages the rest —
  most of the median's robustness with most of the mean's noise, provided there are enough frames for the
  statistic to mean anything.

## The default: Automatic

Integration starts on Automatic. With eight or more Lights it uses the two-pass clipped mean: each Light is
read and registered twice, the first pass measures every pixel's mean and spread, and the second averages only
the samples close to it, so a satellite, a plane or a hot pixel is left out. Its memory does not grow with the
number of Lights.

With fewer than eight Lights, or when the clip would not fit your device's memory and a mean would, Automatic
uses Mean instead of refusing, and the result says which it used and why. Choosing a method yourself always
overrides it.

![Synthetic Deep Sky run with twelve Lights integrated, the star-field result and crop controls visible](https://startrailstacker.com/assets/guide-visuals/deep-sky-synthetic-result.jpg)

**A finished Deep sky run.** Twelve sample Lights registered and integrated, with the star-field result and its crop controls.

## Why sigma clipping refuses fewer than eight Lights, before reading a file

A sigma clip estimates a spread from the samples it is given and then throws away the ones that disagree with
it. On five frames that estimate is itself made of five numbers, so the clip discards whichever frame is
unluckiest and reports a tighter result — a picture that looks cleaner because information was removed, which
is the worst possible failure to ship silently.

So it refuses. And it refuses **before any file is decoded**, which is a deliberate choice about
your time: the alternative is to read forty megapixels of RAW forty times over and then explain the problem.

## Registration, and the crop nobody asks for but everybody wants

Frames are measured against a reference you choose rather than against the first frame in the folder — the
first is often the one taken while the mount was still settling, and every other frame then inherits its
errors.

After registration the frames no longer cover exactly the same sky, so the result is cropped to the region
every frame contributes to. Without that the border of the picture is built from fewer frames than the middle
and is noisier for a reason nothing on screen explains.

## Smart telescope FITS: Seestar, DWARF and similar, without darks

If your subs come from a smart telescope such as a Seestar S50, Seestar S30 Pro or DWARF 3, choose
**Smart telescope (no darks)** under “These FITS Lights are”. The app picks it for you
when the FITS header names a smart telescope and its colour pattern, and you can change it. The Lights are
stacked as the telescope saved them, with no darks, flats or bias to add, so Start is never blocked by an
empty dark bucket.

The other two choices are for other files. **Straight from the camera** is for an astronomy camera
whose own darks and flats you add. **Already processed** is for Lights you have calibrated
elsewhere and saved linear, before any stretch.

A smart telescope on an alt-azimuth mount turns the field during the night, and it moves the frame a little
between subs. After registration the edges are therefore covered by only some of the Lights. For that reason
**Crop to common overlap** is switched on when a smart telescope is detected. It stays
visible, and you can switch it off to keep the full reference-sized frame.

The choice is tested on real smart-telescope nights: Seestar S50 and S30 Pro, and DWARF 3, from 26 to 304
subs. Every sub was used.

## What comes out, and what it says about itself

The display picture is a 16-bit PNG. The integration itself is a **signed, unclamped 32-bit FITS**:
a pixel below the sky background keeps its negative value instead of being clipped at zero, and a bright star
keeps its value instead of being flattened to white. Both matter to whatever measures it next.

The header carries its own provenance — which method built it, how many frames, how many channels, whether
they were registered, and the original dimensions if it was cropped — so the next program is told rather than
left to guess. Three channels are written plane-major and labelled R, G and B.
[Which file to open where](https://startrailstacker.com/into-lightroom-and-pixinsight/) is a page of its own, because opening
the wrong one is the mistake that quietly ruins an integration.

## Lens-aware alignment, and what you can change afterwards

Deep sky lines the stars up with the lens’s own distortion where that is more accurate, so stars in the corners
of a wide lens line up more closely. Where it is not more accurate, the picture is the same as before.

Every frame gets a score from 0 to 100 before you start, with the reason in words: cloud, shake, haze or soft stars.
Frames below a threshold you can move are left out; frames you picked yourself stay in.

A finished result can be retoned, and given the star tools, without stacking again. If the device runs short of
memory, the result is not changed.

Round Stars makes stars that the lens stretched in the corners rounder, and leaves the centre of the frame as it was.

## Try it on your own night

[Open Deep sky in the stacker](https://startrailstacker.com/app/?mode=deep-sky)
Your photos are not uploaded and nothing is installed; the frames are read in your browser.

▶ **Find the spiral arms of M51 in 24 exposures** (2:51). Trace a faint spiral arm in one exposure, then in a stack of 24. Choose a reference, check the edges and compare both at the same stretch. [Watch on YouTube](https://www.youtube.com/watch?v=DLD_lLSPNU0)

## Read on

- [Calibration masters, and the groups it will not mix](https://startrailstacker.com/calibration-masters/)
- [Calibration frames: how to shoot the darks, flats and bias a stack needs](https://startrailstacker.com/calibration-frames/)
- [Bringing out faint structure without inventing any](https://startrailstacker.com/bring-out-faint-structure/)
- [Does drizzle help your night, or just make a bigger file](https://startrailstacker.com/does-drizzle-help-your-night/)
- [Comet stacking, where every scientific decision is yours](https://startrailstacker.com/comet-stacking/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Registered deep-sky integration, and the eight-frame refusal](https://startrailstacker.com/registered-deep-sky/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
