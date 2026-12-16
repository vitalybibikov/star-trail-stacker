# Hot pixels in long exposures: what they are and how to remove them

> **Star Trail Stacker** · original page: [startrailstacker.com/hot-pixels/](https://startrailstacker.com/hot-pixels/) · synced 2026-12-16
>
> Why hot pixels show as coloured dots in long exposures and star trails, and when to remove them with dark frames, a clipped stack or a persistence repair.

A hot pixel is a photosite that gathers far more of the sensor’s own thermal signal than its neighbours, so in a long exposure it shows as a sharp red, green, blue or white dot in the same place in every frame. A warm sensor and a long exposure make more of them. You remove them with dark frames, by moving the framing between frames and stacking with a clipped mean, or with a stacker that finds them by their persistence. This page tells you which fix fits which picture.

On this page

1. [Which fix for which picture](#which-fix)
2. [What a hot pixel is](#what-it-is)
3. [Why star trails show every one](#star-trails)
4. [Dark frames](#dark-frames)
5. [Moving the framing](#dither)
6. [What this stacker does without darks](#this-stacker)
7. [Questions people ask](#questions)

## Which fix for which picture

Hot pixel fixes by kind of picture

| Picture | Fix that works | What it costs |
| --- | --- | --- |
| One nightscape frame | A spot-heal in the editor, or a dark frame subtracted | A minute of editing, or one more exposure of the same length |
| Star trails (lighten stack) | A persistence repair in the stacker, or a set of darks | Nothing with the repair; five minutes of darks at the end of the night |
| Deep sky (average of registered frames) | A clipped mean over frames that moved on the sensor, or darks | Moving the framing a little between frames, or a dark library |
| Amplifier glow on one edge or corner | Darks only | Darks at the same exposure, ISO and temperature |

## What a hot pixel is

A hot pixel is a photosite whose dark current is much higher than the rest. Every photosite collects some charge with no light at all, and the amount grows with exposure time and with the sensor’s temperature. Most stay near zero over a 30-second frame; a few climb high enough to read as a star. A dark frame shot with the cap on shows them plainly: a nearly black field with bright points that sit in the same place in every frame. In a RAW file each one is a single photosite of one colour, which is why they look red, green or blue after the colour is filled in.

![A long exposure of pale conifers, a lake and a mountain under star trails, split by a thin vertical line: the left half has had a dark frame subtracted; the right half is straight from the sensor, with fine bright specks](https://startrailstacker.com/assets/img/third-party/dark-subtraction-split.jpg)

The left half of this long exposure has had a dark frame subtracted; the right half is the sensor’s raw
output, with hot pixels as fine specks across the sky and the trees.

“Dark frame subtraction” by Spigget, adapted (resized, recompressed), via
[Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dark_frame_subtraction.jpg), licensed under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). This adaptation is offered under the same
licence.

### Hot, warm, stuck and dead

- **Hot**: bright in every long exposure, in the same place.
- **Warm**: the same fault, weaker. It shows in longer or warmer exposures and can sink into the noise in some frames. A few pixels instead flick between two levels from frame to frame.
- **Stuck**: at or near full value even in a short exposure.
- **Dead**: black whatever the light.

Observatories draw the same line by numbers: the team behind Hubble’s ACS camera calls a pixel hot above 0.14 electrons per second of dark current and warm between 0.06 and 0.14 ([ACS Data Handbook](https://hst-docs.stsci.edu/acsdhb/chapter-4-acs-data-processing-considerations/4-3-dark-current-hot-pixels-and-cosmic-rays)).

![A grey astronomical frame with a few stars, a thick black vertical line down the middle and several thin white vertical lines to its left](https://startrailstacker.com/assets/img/third-party/bad-pixels-eso.jpg)

Defects in an astronomical camera: the thick dark line is a column of “cold” pixels that did not register the starlight, and the thin white lines to its left come from hot pixels.

“Bad pixels (badcol)” by ESO, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Bad_pixels_(badcol).jpg),
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); recompressed.

### Telling one from a star

A hot pixel does not change size as you turn the focus ring, and it does not move between frames while the stars do. Look at the frames either side of a suspect dot: a star or a glint shifts with the sky or appears once, while a hot pixel stays put on the sensor.

## Why star trails show every one

A star-trail stack keeps the brightest value each pixel reached across the night. A hot pixel is bright in every frame, so the finished picture keeps it at full brightness: a sharp fixed speck that no trail runs through. A warm pixel that lit in only a few frames is kept too. If the stacker then fills the gaps between frames along each arc, it can draw that dot out into a short coloured dash. [Why trails come out dotted](https://startrailstacker.com/why-are-my-trails-dotted/) explains that fill.

## Dark frames

A dark frame is an exposure with the lens cap on at the same exposure time, ISO and temperature as your lights. Subtracting it removes the pattern the sensor adds by itself, hot pixels and glow, but it also adds the dark’s own random noise to every frame. That is why you average many darks into a master first. Shoot 10 to 20 at the end of the night, before the camera cools. [Calibration frames](https://startrailstacker.com/calibration-frames/) covers how many to take and how to shoot them, and the [Calibration lab](https://startrailstacker.com/calibration-masters/) builds a master dark from them.

Darks are not always worth it on a modern camera. Roger Clark notes that good CMOS sensors of 2014 to 2016 have a dark current under 0.02 electrons per second at 10 °C and suppress it on the sensor during the exposure, so subtracting a dark frame again adds noise ([his article](https://clarkvision.com/articles/dark-current-suppression-technology/)). That argument is about glow and pattern; single hot pixels still need a dark or a repair. Stack once with darks and once without, and keep the cleaner one.

### Long-exposure noise reduction

The camera setting does the same thing for you, one frame at a time: it shoots a second dark of equal length after every exposure and subtracts it. For a single nightscape that is fine. For a sequence it is a common cause of dotted trails, because each frame now occupies twice its exposure and the sky moves on while the camera shoots its dark. Turn it off for star trails and time-lapses.

## Moving the framing and a clipped mean

If the stars land on different pixels in each frame while the hot pixels stay put, a stacker that compares every pixel across the frames can leave out the odd one. Nudge the framing slightly between frames, or let the sky drift on a fixed tripod, then stack with a sigma-clipped mean. This stacker’s [Deep sky mode](https://startrailstacker.com/registered-deep-sky/) uses a two-pass clipped mean from eight Lights, so a satellite, a plane or a hot pixel is left out. With a perfectly tracking mount and no nudging, hot pixels line up frame after frame and the clip cannot see them; then you need darks.

## What this stacker does without darks

In Star trails mode, a pixel that stands above 4.5 times the sky’s noise in 90% or more of the frames is treated as a stuck sensor pixel and set to the median of its neighbours. The run report calls these stuck pixels; in the terms above they are hot. Only spots of four pixels or fewer count. On the first run on real frames, the persistence test alone flagged 13,967 pixels, 4.4% of the frame, and the extras were all treeline and rooftops, which are bright in every frame because they do not move. The four-pixel limit brought that back to about 30 real defects and left the landscape alone.

Warm pixels need a second test, because they are not bright in 90% of the frames. With RAW frames, each frame is checked in the sensor mosaic, where a warm pixel is one photosite standing alone above its same-colour neighbours. At the end of the stack, each site is set back to the sky around it unless the stack shows a trail, a star’s colour or a matching dot one interval along the arc there.

On a 50-frame phone night from the open MobilTelesco dataset (realme 12+ 5G, 20-second DNG frames), that repair set 18,807 warm pixels back to the sky. The coloured dashes that started at a hot pixel fell by 90% over the frame, from 3,344 to 336 above chance, and the light in the trails changed by 0.20%. On the example night of the [star-trail field guide](https://startrailstacker.com/how-to-photograph-star-trails/), 377 frames from a Sony A7C, the run reported 92 stuck pixels repaired, with no darks, flats or bias.

Amplifier glow is not a point, so neither repair touches it. If one edge of your stack glows, only darks taken at the same exposure, ISO and temperature remove it.

[Stack a night without darks →](https://startrailstacker.com/app/?mode=star-trails)

## Questions people ask

### Why are there red, green and blue dots in my star trail?

Each is a hot or warm photosite of one colour that a lighten stack kept at its brightest. Darks or a persistence repair remove them.

### Do I need dark frames for star trails?

Not if your stacker repairs hot pixels by their persistence across the sequence. Shoot a handful at the end of the night anyway if your camera runs warm or shows amplifier glow.

### Do hot pixels mean my camera is faulty?

No. Every sensor has some, and they show more on a warm night and in a long exposure. A pixel that is bright even at short shutter speeds is stuck, which is a different matter.

### How do I check my camera for hot pixels?

Put the cap on, shoot one exposure as long as your night frames at the same ISO, and look at it at 100%. Every bright dot is a hot or warm pixel; shoot a second and the same dots come back. Counts grow on a warm night and as a sensor ages.

### Is a dot in only one frame a hot pixel?

No. A dot or short line in a single frame is a cosmic-ray hit, a satellite glint or a plane, and a clipped stack or the [trail review](https://startrailstacker.com/remove-aircraft-and-satellites/) deals with it. [Satellites in star trails](https://startrailstacker.com/satellites-in-star-trails/) shows what those look like.

### Can I reuse darks from another night?

Yes, if the exposure time, ISO and sensor temperature match. That is a dark library; [Calibration frames](https://startrailstacker.com/calibration-frames/) explains how to keep one.

Measurements: the run behind the field guide’s figure (28 October 2026) and the warm-pixel test on the MobilTelesco night (28 September 2026) (Shantanusinh Parmar, [Zenodo record 15846941](https://zenodo.org/records/15846941), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), both made with this stacker.

## Read on

- [Calibration frames: darks, flats, bias, dark-flats, and when to skip them](https://startrailstacker.com/calibration-frames/)
- [Why star trails come out dotted, and the arithmetic that fixes it](https://startrailstacker.com/why-are-my-trails-dotted/)
- [How to photograph star trails](https://startrailstacker.com/how-to-photograph-star-trails/)
- [All guides](https://startrailstacker.com/guides/)

---

This article is a text copy of [Hot pixels in long exposures: what they are and how to remove them](https://startrailstacker.com/hot-pixels/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
