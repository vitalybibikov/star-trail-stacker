# Planetary SER stacking, and the three things it insists you choose

> **Star Trail Stacker** · original page: [startrailstacker.com/planetary-ser-stacking/](https://startrailstacker.com/planetary-ser-stacking/) · synced 2026-12-16
>
> Lucky imaging of Jupiter or the Moon from one SER, AVI or MP4 capture: choose the region, the reference and how many frames to keep. The Studio never uploads the video.

Planetary takes exactly one local capture, at its best an uncompressed SER, whose fixed 178-byte header it validates before reading a single timestamp or frame sample. It then requires three explicit choices — a region, a reference frame and how many of the best frames to keep — because each of them changes what the picture is, and none of them can be inferred from the file.

On this page

1. [Why lucky imaging works](#lucky)
2. [The header, read first](#header)
3. [The three choices](#three-choices)
4. [What it refuses](#refusals)

Watch it happen: the [video guide for this mode](https://startrailstacker.com/video-guides/#planetary-video) (3:54) shows the target finder refusing the lunar limb, the rectangle typed by hand, and the ranking ledger it prints, on the real application with every count as it reported it.

A SER is the capture this guide is about. The same mode also reads one AVI whose frames are uncompressed
(8-bit grey or 24-bit BGR) or MJPEG (up to 64 MB of compressed frames), and one MP4 or MOV with an H.264 or
HEVC track that your browser can decode. Other codecs are refused by name; [the video
section below](#mp4-and-mov) says what changes.

![Jupiter’s cloud bands and Great Red Spot in a Cassini observation](https://startrailstacker.com/assets/img/showcase/jupiter-cassini.jpg)

Jupiter · [NASA/JPL/Space Science Institute](https://science.nasa.gov/photojournal/cassini-jupiter-portrait/)

## Why keeping the worst frames makes the picture worse

A planet is bright enough to expose in milliseconds, so a capture is thousands of frames rather than dozens.
The atmosphere is not steady across them: a few per cent are taken through a moment of calm air and are
genuinely sharp, most are not, and averaging all of them averages the calm ones into the turbulent ones.

So the frames are ranked and only the best fraction is stacked. That is the whole idea, and everything below
is about making the ranking mean something.

## The header is read and checked before anything else

A SER file opens with a fixed 178-byte header describing the dimensions, the pixel depth and the colour
layout. This mode **validates all of it before reading a single timestamp or frame sample** —
because a capture whose header disagrees with its contents will otherwise be read as a plausible picture of
the wrong thing, at the wrong size, in the wrong colour order.

Uncompressed MONO, RGB, or BGR where the file declares BGR. A layout it cannot name is a refusal rather than
a guess about which two channels to swap.

## The three choices, and why none of them has a default

- **A region.** An integer rectangle inside the capture, at least 7 × 7 pixels. It is required
  rather than measured because the whole ranking pass is admitted before the first frame is sampled — the
  memory a run needs is known in advance, which is what stops a thousand-frame capture from ending in a
  closed tab.
- **A reference frame**, by zero-based index. Every other frame is measured against it, so
  which one it is changes what "sharp" is measured relative to.
- **How much to keep** — Best 10%, 25%, 50%, 75% or 100%, or a share you type in — combined by mean or sigma-clipped
  mean. You may ask for more than one and compare them, which is the honest way to find out what your night's
  seeing actually was.

![Completed Planetary synthetic demonstration showing 96 SER frames used and a Jupiter-like Best 25 percent preview](https://startrailstacker.com/assets/guide-visuals/studio-planetary-result.jpg)

**A finished Planetary run.** A sample SER video of a Jupiter-like disc, ranked, registered and stacked from its sharpest 25%.

## An MP4 or MOV from a phone or a camera

Planetary also reads an MP4 or MOV with one H.264 or HEVC video track, the way phones and most cameras record
a planet or the Moon. Your browser decodes the video, on your device, and the Studio never uploads it. An audio track
beside the video is ignored. A compressed video is already a lossy picture: stacking it helps, but it is not a
SER, and the sharpest captures still come from an uncompressed recording.

Where the browser hands back the decoded Y′CbCr samples (Chrome and Edge do), they are turned into RGB here,
by one rule the result names: the matrix and range the file itself declares, or BT.601 below 720 lines and
BT.709 above. The same file then stacks to the same bytes in each of them. Firefox hands back frames it has
already converted to RGB itself, so there the colour is Firefox's, and the result says so. HEVC decodes where
the browser has a decoder for it (Safari, and Chrome or Edge with a hardware HEVC decoder); where it does not,
the file is refused by name, and the same video in H.264 is read everywhere WebCodecs exists.

## What it refuses, by name

- A region that reaches outside the capture, or is smaller than 7 × 7.
- A reference index that is not a frame of this file.
- **A sigma-clipped variant that would select fewer than eight frames.** Best 25% of a
  twenty-frame capture is five, and a spread estimated from five samples then used to discard one of them
  produces a cleaner-looking result by removing information.
- Any compressed video other than the bounded AVI/MJPEG subset and H.264 or HEVC in MP4/MOV, and any other container.
- A capture too large for the memory this device will give it — said before the run, with the sizes that
  would fit, rather than discovered by the tab closing.

## Try it on your own night

[Open Planetary in the stacker](https://startrailstacker.com/app/?mode=planetary)
Your photos are not uploaded and nothing is installed; the frames are read in your browser.

▶ **Best 30 Moon frames or all 299?** (2:30). Pick a crater and choose between two unlabelled crops. See how to select a reference in Planetary, then check whether your choice holds at a smaller size. [Watch on YouTube](https://www.youtube.com/watch?v=k-Pzavi5p_w)

## Read on

- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [What it refuses to do, and the words it uses](https://startrailstacker.com/what-it-refuses/)
- [Registered deep-sky integration, and the eight-frame refusal](https://startrailstacker.com/registered-deep-sky/)
- [Comet stacking, where every scientific decision is yours](https://startrailstacker.com/comet-stacking/)
- [RegiStax vs Star Trail Stacker](https://startrailstacker.com/vs/registax/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Planetary SER stacking, and the three things it insists you choose](https://startrailstacker.com/planetary-ser-stacking/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
