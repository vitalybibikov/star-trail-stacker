# Glossary: star trails, nightscapes and astrophotography stacking

Short answers to common night-photography questions. Each answer is the opening of a full guide on **[startrailstacker.com](https://startrailstacker.com/)** (Star Trail Stacker); follow the link for the details, pictures and sources.

## Star trail stacking

A plain lighten stack loses faint star trails when sky brightness changes between frames, because the brightest background sets the floor; equalising each frame's sky before blending removes that bias. Lighten is still a useful blend: it keeps the brightest value each pixel saw, and its measurable failure is in the sky behind the stars, not in the stars themselves.

Full guide: [startrailstacker.com/star-trail-stacking/](https://startrailstacker.com/star-trail-stacking/) · text copy in this repository: [guides/star-trail-stacking.md](guides/star-trail-stacking.md)

## Star trail photography

Put the camera on a tripod, shoot short exposures back to back with the smallest gap the camera allows, and stack them afterwards; the sky turns 15.041° an hour, so a two-hour sequence draws a 30° arc whatever else you change. Everything after that first sentence is detail, and this page gives the detail twice over: what twenty-four published guides recommend, and what one real night measured on our own files actually did.

Full guide: [startrailstacker.com/how-to-photograph-star-trails/](https://startrailstacker.com/how-to-photograph-star-trails/) · text copy in this repository: [guides/how-to-photograph-star-trails.md](guides/how-to-photograph-star-trails.md)

## Dotted star trails (gaps between frames)

Dotted or beaded star trails are exposure gaps: the interval between frames is longer than the exposure, so the shutter is closed while the sky keeps turning. They are not a stacking bug or a focus problem.

Full guide: [startrailstacker.com/why-are-my-trails-dotted/](https://startrailstacker.com/why-are-my-trails-dotted/) · text copy in this repository: [guides/why-are-my-trails-dotted.md](guides/why-are-my-trails-dotted.md)

## The 500 rule

The 500 rule gives the longest un-trailed exposure as 500 divided by focal length, but a dense modern sensor trails sooner (closer to 300, or the NPF rule), stars near the celestial pole move far slower than those on the equator, and for star trails you want the trailing the rule exists to prevent. Here is what star motion is actually doing, so you can pick an exposure on purpose.

Full guide: [startrailstacker.com/the-500-rule/](https://startrailstacker.com/the-500-rule/) · text copy in this repository: [guides/the-500-rule.md](guides/the-500-rule.md)

## Removing aircraft and satellite trails

Before stacking, the tool compares neighbouring photographs, checks each proposed line on the full-resolution original, repairs it with sky observed in the neighbouring frames, and then builds the stack once. A straight line alone cannot honestly tell an aircraft from a satellite or a meteor, so the receipt reports the measured track instead of guessing what made it.

Full guide: [startrailstacker.com/remove-aircraft-and-satellites/](https://startrailstacker.com/remove-aircraft-and-satellites/) · text copy in this repository: [guides/remove-aircraft-and-satellites.md](guides/remove-aircraft-and-satellites.md)

## Satellites in star trails

Mega-constellations like Starlink have multiplied the satellites bright enough to register in a long exposure; a plain lighten stack keeps every track, and sigma rejection removes your meteors with them. The fix is to find each track and repair its hole from a neighbouring frame, so the sky stays real. If more of your recent nights have a straight bright line ruled across the stars, you are not imagining it — here is why it is getting worse, and how to take the satellites out while keeping everything you actually pointed the camera at.

Full guide: [startrailstacker.com/satellites-in-star-trails/](https://startrailstacker.com/satellites-in-star-trails/) · text copy in this repository: [guides/satellites-in-star-trails.md](guides/satellites-in-star-trails.md)

## Meteor showers

For 2027 the best-placed of the popular meteor showers are the eta Aquariids on 6 May, the Quadrantids on 4 January and the Perseids on 13 August. The eta Aquariids peak at new Moon, which makes them extremely good in 2027 from the southern hemisphere and the tropics. The Quadrantids peak under a thin crescent, which is also good, and the Perseids’ best hours come after the Moon has set. The Geminids, the strongest shower of all, peak at full Moon in 2027; their better night is 14 December 2026, under only a crescent Moon.

Full guide: [startrailstacker.com/meteor-showers/](https://startrailstacker.com/meteor-showers/) · text copy in this repository: [guides/meteor-showers.md](guides/meteor-showers.md)

## Geminids

The Geminid meteor shower peaks on 14 December 2026 at about 14h UT, five days after new Moon, so the crescent Moon (about a quarter lit) has set by mid-evening and the rest of the night is dark. The night of 13/14 December is best for the Americas and Europe, and 14/15 December for Asia and Australasia. The radiant near Castor rises in the evening, so this is the one major shower with good rates before midnight. Below: the best night for where you live, places to watch from with our planning tools, camera settings, and how to turn the night into one picture.

Full guide: [startrailstacker.com/geminids/](https://startrailstacker.com/geminids/) · text copy in this repository: [guides/geminids.md](guides/geminids.md)

## Nightscape with a sharp foreground (fixed-ground stacking)

A nightscape here is two products, not one: the sky is stacked, the ground is built apart from it — from a reference frame, or reduced at the same pixel coordinates across several frames — and the two are joined along a sky region you mark, because a stack aligned on the stars smears the ground, and pretending otherwise is how a landscape ends up subtly melted.

Full guide: [startrailstacker.com/fixed-ground-nightscapes/](https://startrailstacker.com/fixed-ground-nightscapes/) · text copy in this repository: [guides/fixed-ground-nightscapes.md](guides/fixed-ground-nightscapes.md)

## Deep-sky stacking (registration and integration)

Deep sky registers your Lights against a reference, integrates them by mean, exact median or sigma-clipped mean, crops to the region every frame covers, and writes the result as a signed, unclamped 32-bit FITS — with sigma clipping refusing fewer than eight Lights before a single file is decoded.

Full guide: [startrailstacker.com/registered-deep-sky/](https://startrailstacker.com/registered-deep-sky/) · text copy in this repository: [guides/registered-deep-sky.md](guides/registered-deep-sky.md)

## Comet stacking

A comet moves against the stars, so one set of frames holds two subjects that cannot both be sharp — and this mode builds both stacks plus a composite from the same Lights, with every scientific decision supplied by you rather than guessed: the nucleus in each frame, which frames count for each product, and which reference each is measured against.

Full guide: [startrailstacker.com/comet-stacking/](https://startrailstacker.com/comet-stacking/) · text copy in this repository: [guides/comet-stacking.md](guides/comet-stacking.md)

## Planetary stacking (SER and video)

Planetary takes exactly one local capture, at its best an uncompressed SER, whose fixed 178-byte header it validates before reading a single timestamp or frame sample. It then requires three explicit choices — a region, a reference frame and how many of the best frames to keep — because each of them changes what the picture is, and none of them can be inferred from the file.

Full guide: [startrailstacker.com/planetary-ser-stacking/](https://startrailstacker.com/planetary-ser-stacking/) · text copy in this repository: [guides/planetary-ser-stacking.md](guides/planetary-ser-stacking.md)

## Calibration frames: darks, flats, bias, dark-flats

A finished astrophoto is several kinds of frame combined: lights of the sky, darks with the cap on at the same exposure and ISO, flats of an even surface at the same focus, and bias or dark-flats to calibrate the flats. Each removes one thing the sensor or lens added, and a star-trail night needs fewer of them than a deep-sky night does. This page says what each frame records, how to shoot it so that it actually works, how many to take and why, the arithmetic that combines them, and which of them your night needs at all. The numbers about the sensor are measured on real frames — twenty-five bias frames from the same camera as the pictures — and the exposure rules are computed from their published formulas, with the sources linked where each figure is stated.

Full guide: [startrailstacker.com/calibration-frames/](https://startrailstacker.com/calibration-frames/) · text copy in this repository: [guides/calibration-frames.md](guides/calibration-frames.md)

## Calibration masters

The Calibration Lab builds reusable master frames from your darks, flats and bias frames — sorting them into compatibility groups deterministically rather than by trust, loading them one at a time so a hundred frames costs the memory of one, and refusing to combine two frames that do not describe the same sensor state.

Full guide: [startrailstacker.com/calibration-masters/](https://startrailstacker.com/calibration-masters/) · text copy in this repository: [guides/calibration-masters.md](guides/calibration-masters.md)

## Hot pixels

A hot pixel is a photosite that gathers far more of the sensor’s own thermal signal than its neighbours, so in a long exposure it shows as a sharp red, green, blue or white dot in the same place in every frame. A warm sensor and a long exposure make more of them. You remove them with dark frames, by moving the framing between frames and stacking with a clipped mean, or with a stacker that finds them by their persistence. This page tells you which fix fits which picture.

Full guide: [startrailstacker.com/hot-pixels/](https://startrailstacker.com/hot-pixels/) · text copy in this repository: [guides/hot-pixels.md](guides/hot-pixels.md)

## Drizzle

Drizzle recovers detail finer than one pixel only when the frames landed on different parts of the pixel, and on a sequence that did not it produces an image twice the size holding exactly the same information; this measures which of those your night is and says so either way.

Full guide: [startrailstacker.com/does-drizzle-help-your-night/](https://startrailstacker.com/does-drizzle-help-your-night/) · text copy in this repository: [guides/does-drizzle-help-your-night.md](guides/does-drizzle-help-your-night.md)

## Coma and astigmatism

Coma and astigmatism smear corner stars into seagulls and crosses on a fast wide lens wide open; stacking cannot fix an optical aberration because it is identical in every frame, so the cure is at capture: stop the lens down a stop or two, or use a lens designed to hold its corners. Here is what is happening and what to do about it.

Full guide: [startrailstacker.com/coma-and-astigmatism/](https://startrailstacker.com/coma-and-astigmatism/) · text copy in this repository: [guides/coma-and-astigmatism.md](guides/coma-and-astigmatism.md)

## Full frame vs crop sensor

A full-frame sensor collects more light and a wider field, so it starts ahead for night photography, but the gap is smaller than commonly claimed, stacking many frames cuts noise far more than sensor size does, and a crop body shooting a long series and stacking it beats a full-frame single exposure. Here is what the difference actually is, and where it stops mattering.

Full guide: [startrailstacker.com/full-frame-vs-crop/](https://startrailstacker.com/full-frame-vs-crop/) · text copy in this repository: [guides/full-frame-vs-crop.md](guides/full-frame-vs-crop.md)

## What your lens does to stars

A 14 mm lens moves the edge of your frame by tens of pixels, and it does not move it the same way everywhere; this reads the measured coefficients for the lens your files name and reports the displacement in pixels, without resampling anything.

Full guide: [startrailstacker.com/what-your-lens-does/](https://startrailstacker.com/what-your-lens-does/) · text copy in this repository: [guides/what-your-lens-does.md](guides/what-your-lens-does.md)

## Bringing out faint structure

A stacked picture holds structure at every size at once, and a sharpening filter that treats them alike lifts the noise as eagerly as the detail; separating the picture by scale first means the sizes you care about can be lifted and the size that is mostly noise can be left alone.

Full guide: [startrailstacker.com/bring-out-faint-structure/](https://startrailstacker.com/bring-out-faint-structure/) · text copy in this repository: [guides/bring-out-faint-structure.md](guides/bring-out-faint-structure.md)

## Light pollution and the Bortle scale

Light pollution lifts the whole background of the sky, so faint stars and the Milky Way drop below it and vanish even though the camera works perfectly; the Bortle scale measures it, driving to a darker site helps most, and stacking a series with per-frame sky equalisation recovers much of what the glow buried. The two photographs below — same photographer, same kind of camera, a few weeks apart — show the gap, and here is what to do about it.

Full guide: [startrailstacker.com/light-pollution/](https://startrailstacker.com/light-pollution/) · text copy in this repository: [guides/light-pollution.md](guides/light-pollution.md)

## Kp index

Kp now, the next three nights, your row.

Full guide: [startrailstacker.com/kp-index/](https://startrailstacker.com/kp-index/) · text copy in this repository: [guides/kp-index.md](guides/kp-index.md)

## Geomagnetic storm

Is a storm on, and how far south?

Full guide: [startrailstacker.com/geomagnetic-storm/](https://startrailstacker.com/geomagnetic-storm/) · text copy in this repository: [guides/geomagnetic-storm.md](guides/geomagnetic-storm.md)

## Photographing the northern lights

Field guide · the settings are a law, not a table

Full guide: [startrailstacker.com/how-to-photograph-the-northern-lights/](https://startrailstacker.com/how-to-photograph-the-northern-lights/) · text copy in this repository: [guides/how-to-photograph-the-northern-lights.md](guides/how-to-photograph-the-northern-lights.md)

## Looks (one-tap finishes)

Looks are nine one-tap finishes in the Tone panel of the Studio (in Nightscape, under Whole): Neutral and eight recipes that each set brightness, contrast, saturation, star colour and light pollution. On your own finished picture a Look fits those values to it first: a dark night gets more lift, a picture with black shadows or white stars gets less contrast, and an already colourful one gets a smaller colour boost. A Strength slider then scales the result from 0 to 100%. A Look works on the picture you have already stacked, so trying one does not start a new stack, and the Studio never uploads your photos to stack them.

Full guide: [startrailstacker.com/looks/](https://startrailstacker.com/looks/) · text copy in this repository: [product/looks.md](product/looks.md)

---

Star Trail Stacker is a browser-based astrophotography stacker for star trails, nightscapes, deep sky, comets and planetary video, at [startrailstacker.com](https://startrailstacker.com/).
