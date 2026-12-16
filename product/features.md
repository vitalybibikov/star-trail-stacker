# What Star Trail Stacker does, mode by mode

> **Star Trail Stacker** · original page: [startrailstacker.com/features/](https://startrailstacker.com/features/) · synced 2026-12-16
>
> Gap filling, aircraft and satellite removal, Comet and Fade trails, still-star nightscapes, panoramas, darks and flats, RAW in, 16-bit TIFF and 32-bit FITS out.

From the first frame to the finished file

Six stacking modes, and every way to review, repair, blend and export the night you stacked.

The Studio never uploads your photos; the frames are read in your browser.

[Open the app](https://startrailstacker.com/app/)
[Watch each mode on a real night →](https://startrailstacker.com/video-guides/)

## New in this release

### Star trails

- [Comet, Fade and Thickness for trails](#trail-looks)
- [A colour profile in 16-bit exports](#tiff-colour)
- [Colours beyond sRGB in the linear files](#wide-gamut)
- [Queue several nights](#batch)
- [Keep progress on a phone](#keep-progress)

### Nightscape

- [Use the ground from another photo](#ground-photo)
- [Still stars over a sharp foreground](#still-stars)
- [Even out a glowing sky](#sky-background)
- [Join Nightscape panels into a panorama](#panorama)
- [A starless sky in Nightscape](#starless)

### Stars and frame scoring

- [Smaller stars and a cleaner sky, after the stack](#star-tools)
- [A score for every frame](#frame-score)
- [Retone a finished Deep sky result](#deep-sky-retone)
- [Round Stars for the corners](#round-stars)
- [Alignment that follows lens distortion](#sky-lens)

### Planes, satellites and meteors

Find aircraft and satellite lines before stacking, and review the proposed repairs. A short line in one frame only, as sharp as the stars, is labelled a probable meteor and kept unless you untick Keep meteors.

- [Keep the trails. Remove passing lines.](#aircraft)
- [Review every line. Keep the meteor.](#review)
- [Remove a line the detector missed](#remove-line)

### Mac, Windows, Linux, iPad and phone

The Studio never uploads your photos; the frames are read in your browser.

- [Which browsers it runs in, and what each one cannot do](https://startrailstacker.com/browser-support/)
- [The cameras and files it reads](https://startrailstacker.com/what-it-can-read/)

30 features · Filters need JavaScript

[![Star trails above a rural barn, made in this app from Sony A7C RAW photographs with automatic line cleanup](https://startrailstacker.com/assets/img/showcase/a7c-trail-wide.jpg)](https://startrailstacker.com/assets/img/showcase/a7c-trail-wide.jpg)

The author’s Sony A7C RAW night, processed in this app: plain lighten, medium line cleanup with foreground protection, gap filling off and neutral tone.

Star trails

## Bring faint trails out of a changing sky

Each frame’s sky background is evened out before stacking, helping faint trails survive a changing sky.

[Stack star trails](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

A plain lighten stack lets the brightest sky of the night decide what survives; here each frame's own background is taken out before the frames are combined. Click any pixel of a finished trail and it names the frame that made it.

- [Why a plain lighten stack loses faint trails, measured on three instruments](https://startrailstacker.com/star-trail-stacking/)
![The same star-trail detail at 200% after directional gap filling](https://startrailstacker.com/assets/img/showcase/gap-proof-filled.jpg)![The same star-trail detail at 200% in a plain lighten stack, with dotted trails](https://startrailstacker.com/assets/img/showcase/gap-proof-plain.jpg)Plain lightenGaps filled

The same deliberately sampled owner RAW sequence and crop at 200%; only gap filling changes. Both actual app PNG exports, neutral tone. [Vitali Bibikov · Sony A7C RAW photographs](https://startrailstacker.com/credits/)

Drag or use the arrow keys. See the full frames: [before](https://startrailstacker.com/assets/img/showcase/gap-proof-plain.jpg) · [after](https://startrailstacker.com/assets/img/showcase/gap-proof-filled.jpg).

Star trails

## Close the gaps between frames

The pause between exposures leaves gaps in every trail; the app estimates the missing sections along each star’s arc from the recorded neighbouring light.

[Fill the gaps in a night](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

Exposure and interval from your frames guide the repair, and you set how much of each gap is filled.

- [Why trails come out dotted, and how the gaps are closed](https://startrailstacker.com/why-are-my-trails-dotted/)
![The author’s Sony A7C RAW night with medium line cleanup: the red crossing track is removed](https://startrailstacker.com/assets/img/showcase/field-lines-out.jpg)![The same RAW night and crop with line cleanup off: a red track crosses the curved trails](https://startrailstacker.com/assets/img/showcase/field-lines-in.jpg)Line removal offLine removal on

The author’s Sony A7C RAW night · same crop, plain lighten, gap filling off and neutral tone; only medium line cleanup changes. Actual app PNG exports.

Drag or use the arrow keys. See the full frames: [before](https://startrailstacker.com/assets/img/showcase/field-lines-in.jpg) · [after](https://startrailstacker.com/assets/img/showcase/field-lines-out.jpg).

Star trails · Nightscape

## Keep the trails. Remove passing lines.

Find aircraft and satellite lines before stacking, and review the proposed repairs.

[Stack a night with line removal](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

Neighbouring frames are compared before anything is stacked, each proposed line is measured again on the full-resolution original, and what is replaced comes from observed neighbouring sky. In a credited Yebes Observatory test night, every one of the 3,273 masked samples matched an observed donor exactly.

- [How a line is found, verified and repaired](https://startrailstacker.com/remove-aircraft-and-satellites/)
[![Milky Way and star trails above a dark hillside, processed in this app with plain lighten and an automatic sky mask](https://startrailstacker.com/assets/img/effects/night09-after.jpg)](https://startrailstacker.com/assets/img/effects/night09-after.jpg)

Night above the hills · the author’s Sony A7C RAW frames, plain lighten, a fixed foreground and an automatic sky mask. Made in this app at its offered 2× working size; the stars trail. [Author’s photographs](https://startrailstacker.com/credits/)

[Compare sky brightness](https://startrailstacker.com/app/?mode=nightscape#example-sky-brightness)

Nightscape

## Stack the sky. Keep the ground sharp.

Keep one reference frame for the foreground, then refine the boundary that joins it to the stacked sky.

[Make a nightscape](https://startrailstacker.com/app/?mode=nightscape)

How it works & the evidence

Sky and ground are built apart, and the night's own frames are never warped to fit the ground.

- [Fixed-ground nightscapes, and the foreground it will not invent](https://startrailstacker.com/fixed-ground-nightscapes/)
[![M51 after 24 real luminance exposures were registered and integrated in this app](https://startrailstacker.com/assets/img/effects/m51-after.jpg)](https://startrailstacker.com/assets/img/effects/m51-after.jpg)

M51 · 24 exposures registered and integrated in this app [Frames: Peter Sloan · University of Bath · CC BY 4.0](https://researchdata.bath.ac.uk/1225/)

[Compare one exposure with the 24-frame stack](https://startrailstacker.com/app/?mode=deep-sky#example-integration)

Deep sky

## Align your deep-sky frames

Align Lights to a reference, combine them, and export a picture or a 32-bit FITS for further editing.

[Integrate deep-sky Lights](https://startrailstacker.com/app/?mode=deep-sky)

How it works & the evidence

Lights are registered against a reference you choose, integrated by mean, exact median or sigma-clipped mean, and written as a signed, unclamped 32-bit FITS as well as a picture. Sigma clipping refuses fewer than eight Lights before a single file is decoded.

- [The three methods, and why sigma clipping refuses fewer than eight Lights](https://startrailstacker.com/registered-deep-sky/)
[![Comet C/2022 E3 (ZTF) with its tail, aligned on the nucleus in this app](https://startrailstacker.com/assets/img/effects/comet-nucleus.jpg)](https://startrailstacker.com/assets/img/effects/comet-nucleus.jpg)

C/2022 E3 (ZTF) · 15 samples aligned on the nucleus in this app [Mike Lewinski · CC BY 3.0](https://commons.wikimedia.org/wiki/File:Jan_24,_2023_time_lapse_of_Comet_C-2022_E3_(ZTF).webm)

Comet

## Follow the comet and the stars

Mark the nucleus in each frame to create separate star and comet stacks, plus a combined image.

[Stack a comet](https://startrailstacker.com/app/?mode=comet)

How it works & the evidence

You mark the nucleus on every frame; out come a star-registered stack, a comet-registered stack and the composite on one exact grid. Nothing about a nucleus is ever guessed for you.

- [Comet stacking, where every scientific decision is yours](https://startrailstacker.com/comet-stacking/)
[![The Moon after Star Trail Stacker selected and processed 299 decoded video frames](https://startrailstacker.com/assets/img/effects/moon-best.jpg)](https://startrailstacker.com/assets/img/effects/moon-best.jpg)

Moon · 299 frames processed in this app [Justin Dolske source video · CC BY-SA 2.0 · adapted under the same licence](https://commons.wikimedia.org/wiki/File:Justin_Dolske_-_Moon.webm)

Planetary

## Choose the sharpest moments

Score a SER, a supported AVI, or an MP4/MOV with one H.264 or HEVC track, then stack the best frames from your chosen region.

[Stack a planetary capture](https://startrailstacker.com/app/?mode=planetary)

How it works & the evidence

One SER capture, one of the named AVI subsets, or one MP4/MOV with an H.264 or HEVC track is validated before a single frame is read, scored frame by frame, and the best of it is stacked. Choose a reference frame, a region and how many of the best frames to keep.

- [Planetary SER stacking, and the three things it insists you choose](https://startrailstacker.com/planetary-ser-stacking/)
[![Matched crops of one Sony A7C bias frame and a master bias made from many](https://startrailstacker.com/assets/img/showcase/cal-bias-single-vs-master.png)](https://startrailstacker.com/assets/img/showcase/cal-bias-single-vs-master.png)

One bias frame beside a master bias: the master keeps the sensor’s pattern and drops most of its noise.

Calibration lab

## Build your reusable calibration masters

Darks, flats, bias and dark-flats become reusable master FITS, built in your browser.

[Build calibration masters](https://startrailstacker.com/app/?mode=calibration-lab)

How it works & the evidence

Frames are sorted into compatibility groups deterministically and loaded one at a time, so a session needs the memory of one frame rather than of all of them.

- [Calibration masters, and the groups it will not mix](https://startrailstacker.com/calibration-masters/)
- [How to shoot the darks, flats and bias a stack needs](https://startrailstacker.com/calibration-frames/)
[![A real Sony A7C Milky Way exposure taken with a 24 mm lens on La Palma](https://startrailstacker.com/assets/img/showcase/cal-light-24mm.jpg)](https://startrailstacker.com/assets/img/showcase/cal-light-24mm.jpg)

Sony A7C · 24 mm · La Palma · the author’s photograph, rendered from RAW.

Every mode

## Start with your camera’s files

Choose JPEG, PNG, WebP, TIFF, camera RAW, FITS or SER in the modes that support them.

[Open the app](https://startrailstacker.com/app/)

How it works & the evidence

Photo modes take JPEG, PNG, WebP and TIFF; camera RAW, FITS and SER are read in the modes that support them, and the format page lists what has actually been through it. The Studio never uploads your photographs: processing happens inside your browser, and steps on our server receive only measurements, never pixels.

- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [What stays on your device, and the analytics it does send](https://startrailstacker.com/privacy/)

## After the stack: review, finish and keep a night

Star trails · Nightscape

## Review every line. Keep the meteor.

Each proposed line can be checked in its original frame, then set to Keep or Remove before you stack again.

[Review a night’s lines →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

A short line in one frame only, as sharp as the stars, is labelled a probable meteor and kept unless you untick Keep meteors.

- [What is detected, what is repaired and what stays reviewable](https://startrailstacker.com/remove-aircraft-and-satellites/)

Star trails

## Remove a line the detector missed

Draw along a line on the finished picture, check it, and apply the removal; several lines can be applied together.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

When the previous run was kept, the picture updates without running the night again; otherwise the night runs again with your marks.

- [How a line is found, verified and repaired](https://startrailstacker.com/remove-aircraft-and-satellites/)

Star trails

## Eight blends, including Javelin

Choose equalised lighten, plain lighten, darken, average, additive, multiply, subtract or Javelin, which tapers both ends of every trail.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

Equalised lighten is the recommended default: each frame’s sky is evened out before the brightest value at each pixel is kept.

- [Why a plain lighten stack loses faint trails](https://startrailstacker.com/star-trail-stacking/)

Star trails

## Turn the night into a time-lapse

Tick one box before Start and the run also writes an MP4: the trails building up, the night as it was shot, or both.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

Choose the frame rate and a shape for YouTube, Reels or a feed post, then make cover images for the post from the same run.

- [Two films and four covers from one real run, on video](https://startrailstacker.com/video-guides/)

Every mode

## Files your editor can open

Star trails and Nightscape export a 16-bit TIFF or PNG, an 8-bit JPEG and, when the device has the memory to keep the stack, a 32-bit FITS; Deep sky, Comet and Planetary export a 16-bit PNG and a signed 32-bit FITS.

[Open the app →](https://startrailstacker.com/app/)

How it works & the evidence

Deep sky also writes a signed, unclamped 32-bit FITS for further editing, and the Calibration lab writes its masters as FITS.

- [Which file to take into Lightroom or PixInsight](https://startrailstacker.com/into-lightroom-and-pixinsight/)

Every mode

## Save a night and come back to it

The Library keeps named nights in this browser: their settings, masks and frame decisions, never the photographs.

[Open the app →](https://startrailstacker.com/app/)

How it works & the evidence

Continue a night where you left it, or repeat its settings on a new set of frames; nothing starts until you press Stack photos.

- [What stays on your device, and the analytics it does send](https://startrailstacker.com/privacy/)

Star trails · Nightscape · Deep sky

## Smaller stars and a cleaner sky, after the stack

Make stars smaller, calm the noise in the sky, take coloured fringes off bright stars and remove a green cast on the finished picture, without stacking again.

[Open the app →](https://startrailstacker.com/app/)

How it works & the evidence

In Nightscape the star tools work on the sky only; the ground is untouched.

- [What's new in this release](https://startrailstacker.com/changelog/)

Star trails

## Comet, Fade and Thickness for trails

Comet gives every trail a bright head and a tail, Fade lets trails fade in and out, and Thickness makes thin trails bolder in their own colour.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

The looks are applied to the finished stack, so trying one needs no restack.

- [What's new in this release](https://startrailstacker.com/changelog/)

Nightscape

## Use the ground from another photo

Nightscape can use the ground from a frame of the same night or from a photo you add.

[Open Nightscape →](https://startrailstacker.com/app/?mode=nightscape)

How it works & the evidence

The photo is lined up on the ground and skyline for you, and you can nudge it by hand; its colour and brightness are matched to the night.

- [What's new in this release](https://startrailstacker.com/changelog/)

Nightscape

## Still stars over a sharp foreground

Nightscape can stack the sky as still, point-like stars instead of trails, with the ground kept sharp from the night's own frames.

[Open Nightscape →](https://startrailstacker.com/app/?mode=nightscape)

How it works & the evidence

If too few photos line up on the stars it says so, and the trail sky is still offered.

- [What's new in this release](https://startrailstacker.com/changelog/)

Nightscape

## Even out a glowing sky

Nightscape can remove a light dome and dark corners from the sky, keeping as much glow on the horizon as you choose.

[Open Nightscape →](https://startrailstacker.com/app/?mode=nightscape)

How it works & the evidence

The ground is untouched, and the strength can be changed without stacking again.

- [What's new in this release](https://startrailstacker.com/changelog/)

Nightscape

## Join Nightscape panels into a panorama

Join two to six finished Nightscape panels, left to right, into one wide picture in your browser.

[Open Nightscape →](https://startrailstacker.com/app/?mode=nightscape)

How it works & the evidence

The panels are kept on your device for up to 7 days until you save the panorama, and they are never uploaded.

- [What's new in this release](https://startrailstacker.com/changelog/)

Star trails · Deep sky · Comet

## A colour profile in 16-bit exports

Star trails' 16-bit TIFF carries a colour profile: sRGB, Display P3, Adobe RGB (1998), or linear Rec.2020 made from the stacked data when your device has the memory for it.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

Deep sky and Comet PNGs carry their colour profile too.

- [What's new in this release](https://startrailstacker.com/changelog/)

Star trails

## Colours beyond sRGB in the linear files

With a RAW night, Star trails' linear 16-bit TIFF and 32-bit FITS keep the colours of stars and lights that fall outside sRGB, where an sRGB file has to clip them.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

The picture on screen and the PNG are exactly as before.

- [What's new in this release](https://startrailstacker.com/changelog/)

Star trails

## Queue several nights

Queue several Star trails nights and they run one after another; a folder of folders becomes a list of nights.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

In Chrome and Edge every result is saved into one folder you choose; a phone or tablet does one night at a time.

- [What's new in this release](https://startrailstacker.com/changelog/)

Star trails · Nightscape · Deep sky

## A score for every frame

Every frame gets a score from 0 to 100 before you start, with the reason in words: cloud, shake, haze or soft stars.

[Open the app →](https://startrailstacker.com/app/)

How it works & the evidence

Deep sky and Nightscape leave out frames that score below a threshold you can move; frames you picked yourself stay in.

- [What's new in this release](https://startrailstacker.com/changelog/)

Deep sky

## Retone a finished Deep sky result

Change the tone of a finished Deep sky result and use the star tools on it without stacking again.

[Open Deep sky →](https://startrailstacker.com/app/?mode=deep-sky)

How it works & the evidence

If the device runs short of memory, the result is not changed.

- [What's new in this release](https://startrailstacker.com/changelog/)

Nightscape

## A starless sky in Nightscape

Nightscape with Still stars can make a starless version of the sky, so the sky and the stars can be edited apart.

[Open Nightscape →](https://startrailstacker.com/app/?mode=nightscape)

How it works & the evidence

It needs a still-star sky over a ground; Star trails and Deep sky do not offer it.

- [What's new in this release](https://startrailstacker.com/changelog/)

Deep sky

## Round Stars for the corners

Round Stars makes stars that the lens stretched in the corners of a Deep sky picture rounder.

[Open Deep sky →](https://startrailstacker.com/app/?mode=deep-sky)

How it works & the evidence

The centre of the frame is not changed, and nor is a picture whose lens stretched nothing.

- [What's new in this release](https://startrailstacker.com/changelog/)

Deep sky

## Alignment that follows lens distortion

Deep sky lines the stars up with the lens's own distortion where that is more accurate, so stars in the corners of a wide lens line up more closely.

[Open Deep sky →](https://startrailstacker.com/app/?mode=deep-sky)

How it works & the evidence

Where it is not more accurate, the picture is the same as before.

- [What's new in this release](https://startrailstacker.com/changelog/)

Star trails

## Keep progress on a phone

On a phone or tablet the Studio offers to keep a run's progress, so the night can carry on if the tab is closed.

[Open Star trails →](https://startrailstacker.com/app/?mode=star-trails)

How it works & the evidence

Nothing is kept unless you say yes.

- [What's new in this release](https://startrailstacker.com/changelog/)

## How it compares with a plain lighten stack

[What a star-trail stacker should do, and most miss](https://startrailstacker.com/what-makes-it-different/) sets this tool beside
a plain lighten stack, line by line, with the measurement behind each difference.
[Astrophotography stacking software, compared](https://startrailstacker.com/compare/) sets it beside the other stackers by
price, platform and the job each does best.

## Compare blends and make a film

▶ **One frame missing on the ISS: three blends compared** (3:04). Find the missing photograph in a run from orbit, restore the sequence and compare Average, Javelin and Equalised lighten on the same stars and city lights. [Watch on YouTube](https://www.youtube.com/watch?v=9ofXD2QQ5Ck)
▶ **Make two time-lapses from 240 frames** (2:32). Two orange beams go dark over a telescope at Paranal in Chile. Export the night and the growing star trails as separate films in Star Trail Stacker Pro, then cut between them in a video editor. [Watch on YouTube](https://www.youtube.com/watch?v=Tax-mj28QDc)

## Read on

- [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/)
- [The demo gallery: what each workspace starts with](https://startrailstacker.com/gallery/)
- [Which browsers it runs in, and what each one costs you](https://startrailstacker.com/browser-support/)
- [What it refuses to do, and the words it uses](https://startrailstacker.com/what-it-refuses/)
- [Connect Claude Code, Codex or Claude Desktop (MCP)](https://startrailstacker.com/connect-agent/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [What Star Trail Stacker does, mode by mode](https://startrailstacker.com/features/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
