# RegiStax vs Star Trail Stacker

> **Star Trail Stacker** · original page: [startrailstacker.com/vs/registax/](https://startrailstacker.com/vs/registax/) · synced 2026-12-17
>
> RegiStax 6 is a Windows planetary stacker whose last update came in May 2011. How it compares with a browser stacker that reads SER, AVI and phone video.

RegiStax 6 is a Windows stacker for the Moon, the Sun and the planets, known for its wavelet sharpening; its author ended development with update 6.1.0.8 in May 2011. Star Trail Stacker’s Planetary mode stacks one SER, AVI or MP4 capture in a browser on Windows, Mac, Linux or ChromeOS, then offers wavelet sharpening and deconvolution on the result. Below the Pro plan Planetary is a 12-frame preview; the Pro plan opens it fully.

On this page

1. [Side by side](#side-by-side)
2. [Wavelets](#wavelets)
3. [A short history](#history)
4. [Questions people ask](#questions)
5. [Choose RegiStax if](#choose-them)
6. [Choose Star Trail Stacker if](#choose-this)

## Side by side

RegiStax and Star Trail Stacker compared

| Feature | RegiStax 6 | Star Trail Stacker |
| --- | --- | --- |
| Price | No charge | A subscription: the free and Plus plans give a 12-frame preview of Planetary; the paid Pro plan opens all six modes with no monthly limit. [Plans](https://startrailstacker.com/pricing/) |
| Runs on | Windows; Linux through Wine 1.3.17 or later | Any current browser: Windows, Mac, Linux, ChromeOS, and tablets and phones at a smaller working size; nothing installed |
| Status | Update 6.1.0.8 of 6 May 2011 “marks the end of development for RegiStax” | Maintained, updated from this site |
| Input | AVI and SER video, and BMP, JPG, TIFF and FITS images; no DSLR RAW, and images up to about 3000×2000 pixels | Uncompressed SER, AVI and MJPEG AVI, MP4 and MOV |
| Frame choice | Up to 2000 alignment points, graded from weak to strong; one quality estimator; up to 8 processor cores | A region, a reference frame and how many of the best frames to keep, chosen by you; up to 20 local alignment points |
| Sharpening | Wavelet layers set by hand, with denoising and linked wavelets; also sharpens a single image stacked elsewhere | Wavelet presets (Gentle, Moderate, Strong); Richardson-Lucy deconvolution only when the frame holds enough stars to measure a point spread function |

Read on 8 December 2026 from [RegiStax’s site](https://www.astronomie.be/registax/), its [downloads](https://www.astronomie.be/registax/download.html), its [version 6 notes](https://www.astronomie.be/registax/previewv6-0.html), its [version 6 notes](https://www.astronomie.be/registax/previewv6.html) and its [Linux guide](https://www.astronomie.be/registax/linux.html). Not affiliated with RegiStax; the name is used for comparison only and belongs to its owner.

[Try Planetary on your own video →](https://startrailstacker.com/app/?mode=planetary)

![The Moon after this app selected and processed 299 decoded video frames](https://startrailstacker.com/assets/img/effects/moon-best.jpg)

The Moon, the best of 299 video frames stacked in Planetary mode, from [Justin Dolske’s Moon video](https://commons.wikimedia.org/wiki/File:Justin_Dolske_-_Moon.webm) ([CC BY-SA 2.0](https://creativecommons.org/licenses/by-sa/2.0/)); this derivative is offered under the same licence.

## Wavelets, the reason people still install it

Wavelet sharpening splits the stacked picture into layers by the size of the detail, so a crater rim a few pixels wide can be lifted without lifting the whole disc. In RegiStax it is the step after the stack, with a slider for each layer. Planetary mode here offers three fixed sets of weights instead of sliders, and the finished run reports the exact weights and the measured noise of every layer. The finest layer of any exposure is very nearly pure noise, which is why none of the presets lifts it far. The 32-bit FITS export keeps the stacked samples unsharpened, so you can still sharpen elsewhere.

RegiStax’s author later built a separate program, waveSharp, on RegiStax 6’s wavelet section. It runs on Windows and on Linux, with no Mac build. Its third version is marked final as of February 2026, on [its Codeberg archive](https://codeberg.org/Corbee/waveSharp3.0).

![A thin crescent Moon with sharp craters along the terminator and the dark oval of Mare Crisium towards the lower right](https://startrailstacker.com/assets/img/guides/planetary/moon-crescent-registax-gill.jpg)

A crescent Moon on 16 January 2021 by Kevin M. Gill: a stack of 80 shots processed in PiPP, RegiStax and two photo editors, with RegiStax as one step in a chain of programs. Photo: Kevin M. Gill, [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/), via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Moon_-_January_16_2021.png), converted to JPEG.

## A short history

RegiStax is the work of Cor Berrevoets in the Netherlands; version 6 was built by [a small international team](https://www.astronomie.be/registax/about.html) with him. Its [download page](https://www.astronomie.be/registax/download.html) still lists versions 2 to 6, which makes a compact history of amateur planetary imaging software.

RegiStax releases on its download page

| Version | Release on the download page | Date |
| --- | --- | --- |
| RegiStax 2 | 2.2 | 22 September 2003 |
| RegiStax 3 | 3.0.1.23 | 28 January 2005 |
| RegiStax 4 | 4.0.1.1 | 20 November 2006 |
| RegiStax 5 | first release, then 5.1.9.2 | 21 March 2009; 28 April 2010 |
| RegiStax 6 | 6.1.0.0, then 6.1.0.8 | 2 April 2011; 6 May 2011 |

Version 6 added a batch processing module, denoising wavelet filters and linked wavelets. It can also build its own dark frame and flat field from a loaded AVI. It dropped statistical stacking and kept a single quality estimator.

## Questions people ask

### Is RegiStax still developed?

No. Its site says the May 2011 update 6.1.0.8 “marks the end of development for RegiStax”, and that update is applied over RegiStax 6.1.0.0 from April 2011.

### Does RegiStax run on a Mac?

Its site offers Windows installers and a guide for running RegiStax 6 on Linux under Wine; its site lists no Mac version. This stacker’s Planetary mode runs in Safari or Chrome on a Mac.

### Can RegiStax stack DSLR RAW files?

Not version 6: its notes say it does not support RAW DSLR files and handles images up to about 3000×2000 pixels. For RAW frames of the night sky, this stacker’s [Deep sky](https://startrailstacker.com/registered-deep-sky/) and Star trails modes read camera RAW directly (Deep sky is a 12-frame preview below the Pro plan).

### Can I stack a phone video of the Moon?

This stacker reads MP4 and MOV with H.264, or HEVC where the browser decodes it; fragmented MP4, WebM and 10-bit video are refused by name. [What Planetary takes](https://startrailstacker.com/planetary-ser-stacking/).

## Choose RegiStax if

- You are on Windows and know its wavelet sliders well.
- You want to set every wavelet layer by hand.
- You want to sharpen a single image you stacked in another program.
- You batch-process many captures.
- Your captures are AVI or SER files and fit its size limit.

## Choose Star Trail Stacker if

- You are on a Mac, Linux or ChromeOS.
- Your capture is an MP4 or MOV from a phone or a camera ([what it reads](https://startrailstacker.com/what-it-can-read/)).
- You want fixed sharpening presets with a report of the exact weights and the noise of every layer.
- You want one tool for the planets and the rest of the night sky.

Nothing is installed, and stacking never uploads your photographs; it runs on a laptop, a desktop, a tablet or a phone.

## Read on

- [Planetary SER stacking](https://startrailstacker.com/planetary-ser-stacking/)
- [AutoStakkert! vs Star Trail Stacker](https://startrailstacker.com/vs/autostakkert/)
- [Bringing out faint structure without inventing any](https://startrailstacker.com/bring-out-faint-structure/)
- [All stacking software, compared by platform and by job](https://startrailstacker.com/compare/)

---

This article is a text copy of [RegiStax vs Star Trail Stacker](https://startrailstacker.com/vs/registax/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
