# Star Trail Stacker

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25326230.svg)](https://doi.org/10.5281/zenodo.25326230)

**Star Trail Stacker** is a browser-based astrophotography stacker at **[startrailstacker.com](https://startrailstacker.com/)**. It stacks star trails, nightscapes with a sharp foreground, deep sky, comets, planetary video and calibration masters in a current browser on macOS, Windows, Linux and ChromeOS, with nothing to install. The Studio never uploads your photos to stack them.

This repository holds the **guides, tool descriptions and product documentation** of Star Trail Stacker as Markdown, and it is the public place to **report a problem, ask for a feature or ask a question**. The stacker's source code is not here. Every article links to its page on [startrailstacker.com](https://startrailstacker.com/), which is the current version.

![A finished star trail over a hay field: 388 Sony RAW exposures of 15 s stacked in the browser](docs/img/walk-result.jpg)

## Contents

- [What Star Trail Stacker does](#what-star-trail-stacker-does)
- [How to use it](#how-to-use-it)
- [Guides](#guides)
- [Planning tools](#planning-tools)
- [Comparisons](#comparisons)
- [Open data](#open-data)
- [About the product](#about-the-product)
- [Glossary](GLOSSARY.md)
- [Report something](#report-something)

## What Star Trail Stacker does

| Mode | For | Guide |
|---|---|---|
| **Star trails** | A night of exposures from a fixed tripod, stacked into trails, with plane and satellite lines removed and gaps filled | [Your first star trail](https://startrailstacker.com/your-first-star-trail/) |
| **Nightscape** | A stacked sky over a sharp foreground from a fixed tripod; still stars or trails; panoramas of 2–6 panels | [Fixed-ground nightscapes](https://startrailstacker.com/fixed-ground-nightscapes/) |
| **Deep sky** | Tracked frames registered and integrated, with darks, flats and bias | [Registered deep sky](https://startrailstacker.com/registered-deep-sky/) |
| **Comet** | Frames aligned on a moving comet | [Comet stacking](https://startrailstacker.com/comet-stacking/) |
| **Planetary** | One SER, AVI, MP4 or MOV capture of a planet, the Moon or the Sun | [Planetary stacking](https://startrailstacker.com/planetary-ser-stacking/) |
| **Calibration lab** | Master darks, flats, bias and dark-flats | [Calibration masters](https://startrailstacker.com/calibration-masters/) |

Everything it does, mode by mode: [Features](product/features.md) ([on the site](https://startrailstacker.com/features/)) · what sets it apart: [What makes it different](product/what-makes-it-different.md) · plans: [Plans](docs/plans.md) ([prices](https://startrailstacker.com/pricing/)).

## How to use it

1. **Shoot** many short exposures back to back from a tripod, with the shortest gap your camera allows ([How to photograph star trails](guides/how-to-photograph-star-trails.md)).
2. **Open the [Studio](https://startrailstacker.com/app/)**, pick a mode and choose the whole folder of the night. Your first night needs no account.
3. **Read the plan card**, then press **Start**. Choose what happens to lines in the sky: keep all, remove planes (probable meteors stay) or remove all.
4. **Check** every line it removed or kept, change any of them and **Restack**.
5. **Export** a 16-bit TIFF or PNG, an 8-bit JPEG or a 32-bit FITS.

Step by step with screenshots: [Your first star trail](docs/getting-started.md) · [The six modes](docs/modes.md) · [Lines in the sky](docs/lines-and-meteors.md) · [Exporting](docs/export.md) · [Browsers, devices and files](docs/browsers-and-files.md) · [When something goes wrong](docs/troubleshooting.md)

## Guides

### Star trails

- [Your first star trail, from the night to the finished file](guides/your-first-star-trail.md) — What to shoot, what to hand over, what the tool decides for you, how to read what it says it did, and which file to open next. · [on the site](https://startrailstacker.com/your-first-star-trail/)
- [How to photograph star trails, and what the tutorials disagree about](guides/how-to-photograph-star-trails.md) — Star trail photography: where to stand, what to carry, what to set and how long to stay, from one real night with a Sony A7C, and where tutorials disagree. · [on the site](https://startrailstacker.com/how-to-photograph-star-trails/)
- [Why a plain lighten stack loses your faintest star trails](guides/star-trail-stacking.md) — Why a plain lighten stack loses faint trails when sky brightness drifts, measured on three instruments with the method, range and limits. · [on the site](https://startrailstacker.com/star-trail-stacking/)
- [Why star trails come out dotted, and the arithmetic that fixes it](guides/why-are-my-trails-dotted.md) — Why exposure intervals make dotted star trails, how the gap is computed from EXIF in seconds and pixels, and how to prevent or repair it. · [on the site](https://startrailstacker.com/why-are-my-trails-dotted/)
- [The 500 rule, and why your sensor already broke it](guides/the-500-rule.md) — The 500 rule gives the longest exposure before stars trail. On a modern sensor it is too generous and ignores where you point. How star motion actually works. · [on the site](https://startrailstacker.com/the-500-rule/)
- [Removing moving straight trails before stacking](guides/remove-aircraft-and-satellites.md) — How adjacent frames expose a moving straight line before stacking, how the detector repairs it from neighbouring sky, and what removal changes on real frames. · [on the site](https://startrailstacker.com/remove-aircraft-and-satellites/)
- [Satellites are drawing lines through your star trails](guides/satellites-in-star-trails.md) — Starlink and other mega-constellations streak every lighten stack. Why it is getting worse, why dropping bright samples kills meteors, how to remove the tracks. · [on the site](https://startrailstacker.com/satellites-in-star-trails/)
- [Sequator for Mac? Star trail stacking on a Mac, compared](guides/star-trails-on-mac.md) — Sequator has no Mac version, and StarStaX’s new 1.2 needs macOS 15.4 or later. What runs on macOS for star trails and the Milky Way, compared. · [on the site](https://startrailstacker.com/star-trails-on-mac/)

### Meteors

- [Meteor showers in 2027: when, where to look, and how to photograph them](guides/meteor-showers.md) — Every 2027 meteor shower rated for its Moon and rate, where to go for clear dark skies, where to aim the camera, which lens to use, and how to keep the meteors when you stack. · [on the site](https://startrailstacker.com/meteor-showers/)
- [Geminid meteor shower 2026: when to watch, where to look and how to photograph it](guides/geminids.md) — The Geminids peak on the night of 13–14 December 2026 (14:00 UTC on the 14th), with the Moon out of the way. Best night by region, where to look, camera settings. · [on the site](https://startrailstacker.com/geminids/)

### Nightscapes and the Milky Way

- [Nightscape stacking: a stacked sky over a sharp, fixed foreground](guides/fixed-ground-nightscapes.md) — Stack a night sky from a fixed tripod in your browser and keep the foreground sharp: how sky and ground are built apart, and what it will not invent. · [on the site](https://startrailstacker.com/fixed-ground-nightscapes/)
- [Shooting the Milky Way, and finishing it in Lightroom](guides/milky-way-and-lightroom.md) — Shoot the Milky Way from a fixed tripod, stack the sky while the ground stays sharp, then finish it in Lightroom with a sky mask, dehaze and a foreground brush. · [on the site](https://startrailstacker.com/milky-way-and-lightroom/)
- [Bringing out faint structure without inventing any](guides/bring-out-faint-structure.md) — Wavelet sharpening lifts structure by scale without lifting its noise: what it does to a real telescope frame, what it leaves alone, why the Float32 file stays. · [on the site](https://startrailstacker.com/bring-out-faint-structure/)
- [Taking the result into Lightroom, Photoshop or PixInsight](guides/into-lightroom-and-pixinsight.md) — Choose a display PNG or TIFF for a photo editor, or a supported mode’s signed Float32 FITS for scientific work. Understand which exports your run produces. · [on the site](https://startrailstacker.com/into-lightroom-and-pixinsight/)

### Deep sky, comets and planets

- [Registered deep-sky integration, and the eight-frame refusal](guides/registered-deep-sky.md) — Stack deep-sky Lights in your browser: registration, then mean, exact median or sigma-clipped mean, an eight-frame minimum for clipping, and a 32-bit FITS. · [on the site](https://startrailstacker.com/registered-deep-sky/)
- [Comet stacking, where every scientific decision is yours](guides/comet-stacking.md) — Star, comet and composite stacks from one set of Lights, why this module detects nothing and chooses nothing, and what marking every nucleus actually buys. · [on the site](https://startrailstacker.com/comet-stacking/)
- [Planetary SER stacking, and the three things it insists you choose](guides/planetary-ser-stacking.md) — Lucky imaging of Jupiter or the Moon from one SER, AVI or MP4 capture: choose the region, the reference and how many frames to keep. The Studio never uploads the video. · [on the site](https://startrailstacker.com/planetary-ser-stacking/)
- [Does drizzle help your night, or just make a bigger file](guides/does-drizzle-help-your-night.md) — Drizzle raises resolution only when your frames landed on different parts of the pixel. This measures that from your own sequence and tells you either way. · [on the site](https://startrailstacker.com/does-drizzle-help-your-night/)

### Calibration and the sensor

- [Calibration frames: darks, flats, bias, dark-flats, and when to skip them](guides/calibration-frames.md) — What light, dark, flat, bias and dark-flat frames record, how to shoot each, how many to take, and which ones a star-trail or nightscape night can skip. · [on the site](https://startrailstacker.com/calibration-frames/)
- [Calibration masters, and the groups it will not mix](guides/calibration-masters.md) — Build reusable master darks and flats in the browser: how compatibility groups form, why they are deterministic, and what a refusal looks like. · [on the site](https://startrailstacker.com/calibration-masters/)
- [Hot pixels in long exposures: what they are and how to remove them](guides/hot-pixels.md) — Why hot pixels show as coloured dots in long exposures and star trails, and when to remove them with dark frames, a clipped stack or a persistence repair. · [on the site](https://startrailstacker.com/hot-pixels/)

### Lenses and cameras

- [What your lens does to the frame, measured before anything is changed](guides/what-your-lens-does.md) — A 14 mm lens moves the edge of your frame by tens of pixels. This reads the measured coefficients for your own lens and gives the number without resampling. · [on the site](https://startrailstacker.com/what-your-lens-does/)
- [Why the stars in your corners look like seagulls](guides/coma-and-astigmatism.md) — Fast wide lenses turn corner stars into seagulls and crosses wide open. Why coma and astigmatism happen, why stacking cannot fix them, and what does. · [on the site](https://startrailstacker.com/coma-and-astigmatism/)
- [Full frame vs crop for astrophotography, honestly](guides/full-frame-vs-crop.md) — Full frame starts ahead for the Milky Way and star trails, but the gap is smaller than the forums claim and stacking narrows it further. What actually matters. · [on the site](https://startrailstacker.com/full-frame-vs-crop/)

### Sky conditions

- [Why the Milky Way disappears from most skies](guides/light-pollution.md) — The same camera under a Bortle 2 sky on La Palma and a rural European glow: what light pollution does, the Bortle scale, and how stacking recovers the sky. · [on the site](https://startrailstacker.com/light-pollution/)

### Northern lights

- [How to photograph the northern lights](guides/how-to-photograph-the-northern-lights.md) — Aurora camera settings that follow its brightness, not one recipe: shutter from NOAA hemispheric power, aperture and ISO by the exposure law, focus, phones. · [on the site](https://startrailstacker.com/how-to-photograph-the-northern-lights/)
- [Kp index now](guides/kp-index.md) — The Kp index now and for the last seven days from NOAA, the 3-day forecast, and how far south each Kp brings the aurora, with your own row marked. · [on the site](https://startrailstacker.com/kp-index/)
- [Geomagnetic storm today](guides/geomagnetic-storm.md) — Is there a geomagnetic storm today? The NOAA G-scale now and forecast, the latest SWPC warning verbatim, and what G1 to G5 means for aurora where you are. · [on the site](https://startrailstacker.com/geomagnetic-storm/)
- [Polarlichter fotografieren](guides/de-polarlichter-fotografieren.md) — Belichtungszeit, Blende, ISO und Fokus passend zur Helligkeit des Polarlichts, Tipps fürs Handy – und ab welchem Kp es in Deutschland klappt. · [on the site](https://startrailstacker.com/de/polarlichter-fotografieren/)
- [Noorderlicht fotograferen](guides/nl-noorderlicht-fotograferen.md) — Sluitertijd, diafragma, ISO en scherpstellen afgestemd op de helderheid van het noorderlicht, ook met je telefoon. En vanaf welke Kp het in Nederland lukt. · [on the site](https://startrailstacker.com/nl/noorderlicht-fotograferen/)

### Videos and the full list

- [Video guides](guides/video-guides.md) — Learn to stack RAW star trails, repair dotted lines, keep a foreground sharp and export a finished image. Watch a full-night guide and thirteen lessons with captions and chapters. · [on the site](https://startrailstacker.com/video-guides/)
- [Guides to shooting and stacking the night sky](guides/guides.md) —  · [on the site](https://startrailstacker.com/guides/)

## Planning tools

Tools on [startrailstacker.com/tools/](https://startrailstacker.com/tools/), described here:

- [Stargazing forecast: the best nights for stars, the Milky Way and star trails](tools/stargazing-forecast.md) — Your best nights for stars, the Milky Way or star trails at any place, from darkness, the Moon and the cloud forecast.
- [Star trail planner: plan star trails on the real sky](tools/star-trail-planner.md) — See the trails your camera will record from your place and night: the real sky, horizon, Moon and light pollution through your lens, with frames, gaps and card space.
- [Light pollution map: sky brightness, Bortle and darker places nearby](tools/light-pollution-map.md) — Modelled sky brightness from satellite data; to find a dark sky near you, use your location, then the darkness filter.
- [How this light pollution map is made](tools/light-pollution-map-how-it-works.md) — The data and measured accuracy behind this map: VIIRS night lights and the atlas by David Lorenz, recalibrated against 2979 Globe at Night SQM readings.
- [Northern lights tonight: aurora chances at your place](tools/northern-lights-tonight.md) — Tonight's aurora chances at your pin, live.
- [Aurora forecast map](tools/aurora-forecast.md) — NOAA's aurora oval now. Tap any place.
- [How the aurora forecast works](tools/aurora-forecast-how-it-works.md) — What each number on the aurora pages means and where it comes from: the NOAA OVATION oval, Kp, solar wind, darkness, cloud, the Moon and the ground.
- [Aurora alerts](tools/aurora-alerts.md) — Choose your location and Kp level. Get a browser alert when conditions qualify, with email as a backup if you link this device.
- [Milky Way exposure calculator (500 rule and NPF rule)](tools/milky-way-exposure-calculator.md) — How long before the stars streak, in pixels on your sensor.
- [ND filter calculator](tools/nd-filter-calculator.md) — The filter you need, from your shutter reading without one.
- [Connect Claude or Codex to Star Trail Stacker](tools/connect-agent.md) — Download the instructions, give them to Claude or Codex, and press Apply on what it proposes.

## Comparisons

How Star Trail Stacker compares with other stacking software, by platform and by job. Prices and versions were read from each product's own pages on the date stated in the article; check the linked page before you buy.

- [Astrophotography stacking software, compared by platform and by job](compare/compare.md) — Sequator, Starry Landscape Stacker, StarStaX, DeepSkyStacker, Siril and this browser stacker: price, Windows, Mac and Linux, and the job each does best. · [on the site](https://startrailstacker.com/compare/)
- [Sequator vs Star Trail Stacker](compare/vs-sequator.md) — Sequator runs only on Windows and only for non-commercial use. This browser stacker does Milky Way nightscapes and star trails on a Mac too. · [on the site](https://startrailstacker.com/vs/sequator/)
- [StarStaX vs Star Trail Stacker](compare/vs-starstax.md) — StarStaX 1.2 is a paid Mac and Windows app; its old 0.91 is no longer maintained. A browser stacker that reads RAW and repairs plane lines, compared. · [on the site](https://startrailstacker.com/vs/starstax/)
- [Starry Landscape Stacker vs Star Trail Stacker](compare/vs-starry-landscape-stacker.md) — Starry Landscape Stacker is a $39.99 Mac-only app for Milky Way nightscapes. On Windows or Linux, a browser stacker does the same job, compared here. · [on the site](https://startrailstacker.com/vs/starry-landscape-stacker/)
- [Satrelle vs Star Trail Stacker](compare/vs-satrelle.md) — Satrelle is a star-trail app for Apple-silicon Macs, $59 for Pro beyond 200 frames. On Windows, Linux or an Intel Mac, a browser stacker does the job. · [on the site](https://startrailstacker.com/vs/satrelle/)
- [Starry Sky Stacker vs Star Trail Stacker](compare/vs-starry-sky-stacker.md) — Starry Sky Stacker is a $24.99 Mac app for tracked deep-sky frames. On Windows or Linux, a browser stacker takes the same frames, side by side. · [on the site](https://startrailstacker.com/vs/starry-sky-stacker/)
- [DeepSkyStacker vs Star Trail Stacker](compare/vs-deepskystacker.md) — DeepSkyStacker is a mature open-source deep-sky stacker for Windows, Mac and Linux. Where it wins, and where a guided browser stacker is simpler to start. · [on the site](https://startrailstacker.com/vs/deepskystacker/)
- [Siril vs Star Trail Stacker](compare/vs-siril.md) — Siril is an open-source astronomy pipeline for Windows, Mac and Linux. It scripts every step; this stacker is a guided mode in a browser. · [on the site](https://startrailstacker.com/vs/siril/)
- [PixInsight vs Star Trail Stacker](compare/vs-pixinsight.md) — PixInsight costs €300 for version 1.x and, by its own FAQ, about two weeks to learn. How a guided browser stacker compares, and when PixInsight fits. · [on the site](https://startrailstacker.com/vs/pixinsight/)
- [AutoStakkert! vs Star Trail Stacker](compare/vs-autostakkert.md) — AutoStakkert! is a Windows-only planetary stacker for private use. How it compares with a browser stacker that reads SER, AVI and phone video. · [on the site](https://startrailstacker.com/vs/autostakkert/)
- [RegiStax vs Star Trail Stacker](compare/vs-registax.md) — RegiStax 6 is a Windows planetary stacker whose last update came in May 2011. How it compares with a browser stacker that reads SER, AVI and phone video. · [on the site](https://startrailstacker.com/vs/registax/)
- [Aero Timelapse star trail stacker vs Star Trail Stacker](compare/vs-aero-timelapse.md) — Two browser star-trail stackers side by side: blend modes, gap filling, plane removal, RAW and what each does that the other does not. · [on the site](https://startrailstacker.com/vs/aero-timelapse/)

## Open data

- [Star trails night, 13 August 2026](https://huggingface.co/datasets/startrailstacker/star-trails-night-2026-08-13) on Hugging Face: 405 raw frames (Sony A7C, 24 mm) of one complete star trails night, with aircraft, satellites, a meteor and car headlights left in. CC BY 4.0.
- [These guides as a dataset](https://huggingface.co/datasets/startrailstacker/star-trail-stacker-guides) on Hugging Face: all articles in one JSONL file, with the page URL of each.

## About the product

- [What Star Trail Stacker does, mode by mode](product/features.md) — Gap filling, aircraft and satellite removal, Comet and Fade trails, still-star nightscapes, panoramas, darks and flats, RAW in, 16-bit TIFF and 32-bit FITS out.
- [What a star-trail stacker should do, and most miss](product/what-makes-it-different.md) — Most stackers take the brightest pixel and stop. This one removes measured moving lines, equalises the sky in each frame and names which frame made every pixel.
- [Looks: one-tap finishes for a stacked night sky](product/looks.md) — Nine Looks in the Tone panel of the Studio: what each one sets, how it fits your picture, how Strength and Undo work, and how a Look differs from a preset, a profile or export colour.
- [What it can read, and what has actually been through it](product/what-it-can-read.md) — 
- [What it refuses to do, and the words it uses](product/what-it-refuses.md) — Every refusal this tool can put on your screen, what each one means, what to do about it — and a glossary of the terms it uses while doing it.
- [Which browsers it runs in, and what each one costs you](product/browser-support.md) — Safari, Chrome, Edge and Firefox on macOS, Windows, Linux and ChromeOS: the memory each is given, what each cannot do, and what has actually been proven where.
- [About Star Trail Stacker](product/about.md) — Who made this, what it deliberately does not do, where the measured numbers come from, and why nothing you open in it is uploaded.
- [Credits and licences](product/credits.md) — 
- [Support and contact](product/contact.md) — 

Release notes: [startrailstacker.com/changelog/](https://startrailstacker.com/changelog/)

## Report something

| You want to… | Use |
|---|---|
| Report something that went wrong | [**Report a problem**](https://github.com/vitalybibikov/star-trail-stacker/issues/new?template=bug_report.yml) |
| Report a camera or file it can't read | [**File it can't read**](https://github.com/vitalybibikov/star-trail-stacker/issues/new?template=file_not_read.yml) |
| Suggest a feature or a change | [**Feature request**](https://github.com/vitalybibikov/star-trail-stacker/issues/new?template=feature_request.yml) |
| Ask how to do something | [**Question**](https://github.com/vitalybibikov/star-trail-stacker/issues/new?template=question.yml) |
| Email us | support@startrailstacker.com |
| Report a security issue | [Privately, never in a public issue](SECURITY.md) |

### What happens to an issue

1. We read every new issue and label it: `bug`, `file-format`, `feature`, `question`, plus the mode it concerns.
2. If we need the files, we send you a private upload link for that case. **Report a problem** in the Studio sends us that run's diagnostics, not the photos.
3. When a fix ships, the issue is closed with the release that carries it, so you can see it in the [release notes](https://startrailstacker.com/changelog/).

---

© Vitali Bibikov. Except where marked otherwise, the text of this repository and the images in `docs/img/` are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/): you may reuse them, commercially too, with credit to **Star Trail Stacker** and a link to [startrailstacker.com](https://startrailstacker.com/). Third-party material and images displayed from the website are not covered. Details: [LICENSING.md](LICENSING.md).
