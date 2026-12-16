# Sequator for Mac? Star trail stacking on a Mac, compared

> **Star Trail Stacker** · original page: [startrailstacker.com/star-trails-on-mac/](https://startrailstacker.com/star-trails-on-mac/) · synced 2026-12-16
>
> Sequator has no Mac version, and StarStaX’s new 1.2 needs macOS 15.4 or later. What runs on macOS for star trails and the Milky Way, compared.

The two tools most guides recommend for star trails, Sequator and StarTrails.de, have no Mac version. On a
Mac the real options are StarStaX for a native desktop workflow, Satrelle for a native Apple-silicon
app, Siril for deeper astrophotography, or this browser-local stacker, which equalises each frame’s sky
automatically, cleans aircraft and satellite lines, reads camera RAW, and installs nothing. The comparison
below says what each does, including where this one is weaker. It ends with what has actually been proven on
a Mac rather than assumed.

On this page

1. [What runs where](#what-runs-where)
2. [Where each one is right](#right-answer)
3. [Why Sequator will not run](#sequator)
4. [A RAW night in screenshots](#a-night-on-a-mac)
5. [What you give up](#trade-offs)

![A star-trail stack built entirely in a browser tab](https://startrailstacker.com/assets/img/showcase/a7c-trail.jpg)

A star trail built entirely in a browser tab — the same result on macOS, Windows or Linux, nothing installed.

One tool at a time, side by side: [Sequator](https://startrailstacker.com/vs/sequator/), [StarStaX](https://startrailstacker.com/vs/starstax/),
[Satrelle](https://startrailstacker.com/vs/satrelle/) and [Starry Landscape Stacker](https://startrailstacker.com/vs/starry-landscape-stacker/)
against this stacker.

## What runs where

Star trail stacking tools by platform and capability

| Tool | Runs on | Blend | Per-frame sky equalisation | RAW |
| --- | --- | --- | --- | --- |
| Sequator | **Windows only** | lighten, plus a star-trails mode | light-pollution reduction, mode-scoped | yes |
| StarTrails.de | **Windows**, plus a 2014 Linux build; no Mac | lighten | no | no |
| StarStaX | macOS 15.4 or later and Windows 10 version 2004 or later (1.2, bought once); the free 0.91 and 0.71 are no longer maintained | lighten and five other blends, with gap filling | no | yes, in 1.2 |
| Satrelle | macOS, Apple silicon only; free up to 200 frames, Pro $59 | star-trails mode that also clears planes and satellites | not documented | yes |
| Startrails Creator | macOS (current availability unverified) | lighten, with time-lapse export | no | no |
| Starry Landscape Stacker | macOS (Mac App Store, paid) | none — aligns and averages for *point* stars, not trails | no | yes |
| aerotimelapse.com | any browser | eight modes, all plain | no | no |
| Siril | macOS, Windows, Linux | general astronomical stacking | background extraction, manual | yes |
| this site | any browser | eight blends — equalised or plain lighten, darken, average, additive, multiply, subtract and the Javelin taper — in float32 linear, with aircraft and satellite lines cleaned photo by photo | **yes, per frame, automatic** | selected camera RAW: CR2, CR3, NEF, ARW, ORF, RW2, PEF, RAF; phone DNG sequences |

Scroll the table sideways for the remaining columns.

Star Trail Stacker is a subscription with a free plan: 3 finished nights a month in Star trails and Nightscape;
the paid Plus and Pro plans remove that limit ([plans](https://startrailstacker.com/pricing/)).

Primary feature references checked 27 October 2026:
[Sequator manual](https://sites.google.com/view/sequator/manual) and
[Sequator download page](https://sites.google.com/view/sequator/download),
[StarTrails.de project files](https://sourceforge.net/projects/startrails.landshade.p/files/),
[StarStaX features](https://markus-enzweiler.de/software/starstax/), [StarStaX downloads](https://starstax.net/downloads/) (read 10 December 2026),
[Satrelle](https://satrelle.com/),
[Starry Landscape Stacker](https://apps.apple.com/us/app/starry-landscape-stacker/id550326617) on the
Mac App Store,
[Aero Timelapse stacker](https://aerotimelapse.com/star-trail-stacker/), and Siril’s
[downloads](https://siril.org/download/),
[calibration](https://siril.readthedocs.io/en/stable/preprocessing/calibration.html),
[stacking](https://siril.readthedocs.io/en/stable/preprocessing/stacking.html) and
[background extraction](https://siril.readthedocs.io/en/stable/processing/background.html)
documentation. Startrails Creator is retained for historical comparison: its former US App Store listing
returned “not found” again when checked on 27 October 2026, and current availability has not
been verified.

## Where each one is the right answer

You have a Windows machine and want Sequator’s documented workflow
:   It ships an intelligent sky mask, foreground detection so the landscape is stacked separately from the sky,
    RAW input, 16-bit TIFF, light-pollution reduction and a star-trails mode. This site now covers several of
    those jobs in the browser, but Sequator remains the mature Windows choice; if you can run it, compare both.

You want a native star-trail app on an Apple-silicon Mac: Satrelle
:   Satrelle is a macOS app for Apple Silicon (M1 or newer), running macOS 12 Monterey or later. It has a
    star-trails mode, reads RAW from most cameras, and clears plane and satellite streaks as it stacks. The free
    tier stops at 200 frames per picture; Pro is a one-time purchase. This site has not yet run it on the same
    nights as its own stacker, so no quality comparison is claimed here.

You want a desktop application on macOS and a familiar workflow: StarStaX
:   Native and long-established, with gap filling and comet trails. Its new 1.2, bought once from the Mac App Store,
    needs macOS 15.4 or later and adds airplane and satellite streak removal; the free 0.91 is no longer maintained. Its star trails use a plain lighten blend, which is
    exactly the blend [the measurement on this site](https://startrailstacker.com/star-trail-stacking/) is about, and its gap fill
    has an Auto setting that measures the gap.

You want more blend modes and dark-frame handling in a browser: aerotimelapse.com
:   Free, browser-local, with gap fill, comet mode, dark frames and plane rejection. Those are real features and
    this site does not claim them as new. Its blends are plain — no per-frame background equalisation — and its
    documented plane rejection is the per-pixel temporal kind, which
    [measures badly for trails](https://startrailstacker.com/star-trail-stacking/) for a reason worth understanding: a star trail
    is itself a single-frame spike at every pixel it crosses.

You are doing serious astrophotography and will read a manual: Siril
:   Its documentation covers calibration, registration and stacking, and background extraction is a tool of
    its own. Siril offers downloads for Linux, Windows and macOS. It is a general astronomical workflow rather
    than a star-trail-only browser tool.

You want the faint end of a light-polluted night, on any machine, with nothing installed: this
:   It balances changing frame brightness before the blend and computes the gap-fill radius from your files
    instead of asking you for it. [Earlier local-background measurements ranged
    from 1.3× to 4.5× on three cameras](https://startrailstacker.com/star-trail-stacking/); those are historical results, not a measured gain for the current
    colour frame-wide method. It also finds aircraft and satellite lines by comparing each photo with its
    neighbours and repairs only the line, photo by photo, before the blend. It runs in the tab, on macOS,
    Linux, Windows or ChromeOS, and the Studio never uploads your photos.

## Why Sequator will not run on your Mac, and what people do instead

Sequator’s [download page](https://sites.google.com/view/sequator/download) says it only
supports Windows currently, and its documented desktop build is for Windows, not macOS. The guides that show it running on a Mac
are running the Windows program through a Wine wrapper such as Whisky or CrossOver, or inside a virtual
machine. That works for some people. It is also a Windows binary under translation, on Apple silicon under
two layers of it, and it is a route this site has not measured — so it is not what “runs on a
Mac” means anywhere on this page.

Two native Mac tools come up in the same forum threads, and they are not interchangeable.
**Startrails Creator** was offered as a native Mac lighten stacker
with time-lapse export, for JPEG and TIFF. **Starry Landscape Stacker** is the one most often
named as “Sequator for Mac”, and for the Milky Way it is: it aligns the sky across frames and
averages them so the stars stay *points* and the noise drops. That is the opposite of a star trail. If
you arrived here wanting trails, it is the wrong tool, however good it is at its own job.

If you need a native Mac workflow for trails, choose a cross-platform option in the table above or use this
browser tool.

## A whole RAW night on a Mac, in screenshots

These are from one real night run end to end on an Apple-silicon Mac (M4 Pro) in Chromium, the engine behind
Chrome: 407 Sony ARW files from a hay field in August, with the darks in the same folder. The full walkthrough,
step by step, is [your first star trail](https://startrailstacker.com/your-first-star-trail/).

[![The Studio reading a folder of Sony RAW files on a Mac: 142 of 407 headers read, and 18 darks found in the folder listed on the left.](https://startrailstacker.com/assets/img/r/walk-reading-raw-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-reading-raw-1100.jpg)

The ARW files are read in the tab, not converted first; the darks in the folder are recognised and set aside. The “Guest night” banner is the first night, which needs no account ([plans](https://startrailstacker.com/pricing/)).

[![The Check panel: a list of lines with their photo names, filters All 2783, Removed 2613 and Kept 170, and one kept line open in its photo labelled Kept, probable meteor.](https://startrailstacker.com/assets/img/r/walk-check-lines-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-check-lines-1100.jpg)

Every line it found, listed with the photo it came from: planes and satellites removed, probable meteors kept; each can be opened and changed before you export.

[![A split view of star trails: the first picture with clean trails on the left, and removal switched off on the right, where dotted plane lines cross the trails.](https://startrailstacker.com/assets/img/r/walk-compare-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-compare-1100.jpg)

The same night with line removal on (left) and off (right).

[![The Export sheet: 16-bit TIFF with a colour profile menu, 16-bit PNG, 8-bit JPEG and 32-bit FITS.](https://startrailstacker.com/assets/img/r/walk-export-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-export-1100.jpg)

The finished picture goes out as a 16-bit TIFF for Lightroom, Photoshop or Affinity, a 16-bit PNG, a JPEG or a 32-bit FITS. The browser saves it like any download.

## What has actually been proven on a Mac

“Works in any browser” is cheap to say. This is what has been recorded, and where each record
stops.

- **A real Safari 26.5 run on macOS 26.5, Apple silicon.** The receipt below shows this page
  rendering in system Safari, and a separate functional receipt records a twelve-frame synthetic Star-trails
  sample stacking to the end. That proves the journey completes in Safari; the sample is generated frames,
  not camera RAW.
- **A full camera-RAW night in Chromium on Apple silicon.** 407 Sony ARW files on an M4 Pro Mac,
  10 December 2026: 18 darks set aside, 388 Lights stacked, lines checked and the result exported as a 16-bit PNG.
  The screenshots above are that run. It was Chromium, not Safari.
- **Every advertised format, in WebKit.** The release gate drives the built site in Chromium
  and WebKit behind the site’s own security policy, through the real worker, over every raster
  format and every supported RAW. WebKit there is the engine behind Safari rather than Safari itself, which is why
  the Safari receipt above exists separately.
- **What Safari costs you.** The RAW decoder needs Safari 18.4 or later; older Safari still
  stacks JPEG, PNG, WebP and TIFF. Safari’s worker cannot paint a bitmap, so JPEG and WebP frames are
  decoded on the page rather than in the worker as in Chrome; RAW is unaffected. Safari can be handed a whole folder, but it
  offers no write-straight-to-file, so the result downloads the ordinary way. A run in Safari is admitted
  against 2.5 GB against 3 GB in Chrome and Firefox, and the plan states what the night needs before a run
  starts rather than failing late. Every browser’s numbers are on
  [one page](https://startrailstacker.com/browser-support/).
- **Add to Dock.** Safari 17 and later installs any site as a web app from the File menu; Chrome
  and Edge offer Install from the address bar. You get a window and an icon. It is still the live site, and
  there is no offline mode yet — the stacker keeps no copy of itself in your browser and no offline
  cache, and that is a privacy decision before it is a technical one. The only service worker on this site
  is the one aurora alerts register if you turn them on; it shows the alert and caches nothing.
- **What is not proven.** No full camera-RAW night has been timed in real Safari on this site.
  On a phone or tablet a tab gets a smaller memory limit than on a computer, because iOS kills
  a tab that grows past its limit without an error. Phones start at 0.35 to 0.5 GB and recent iPads at 1.0 to 1.5 GB,
  and each device’s limit then follows its own runs. In Star trails, Nightscape and Deep sky a night that doesn't
  fit is offered at a smaller size that does, and every night that is stepped down asks Start or Cancel before it is
  stacked. It has been tested on an iPad Pro and in phone-sized browsers on a computer; testing on a real phone is under way.

## What you give up by using a browser

Two real things, and it is better to know them now.

**Some RAW files.** Canon CR2 and CR3, Nikon NEF, Sony ARW, and compatible Fujifilm RAF are read
directly now. Olympus and OM System ORF, Panasonic RW2 and Pentax PEF are read too, and stacked two frames at a time in Chromium, Firefox and WebKit. A guided Pentax 645Z night of PEF files stacks whole in the same three browsers, in Deep sky and in Star trails (data: Wei-Hao Wang, used with his permission). A phone’s DNG night stacks whole: three 50-frame runs from a realme 12+ 5G, in the same three
browsers. A camera body’s own DNG has only bounded Node pixel proof, one file at a time. Samsung SRW and a phone’s linear DNG
(Samsung Expert RAW, Apple ProRAW) are read as well. Two classes are refused by name: Nikon High
Efficiency NEFs and legacy Fujifilm SuperCCD
files with rotated sensor geometry. For those,
export lossless 16-bit TIFF or PNG from your raw developer in
one batch. Our earlier 8-bit comparison used a broken noise estimate and
[has not been re-measured yet](https://startrailstacker.com/star-trail-stacking/); JPEG chroma subsampling also changes tiny-star colour
in the controlled browser fixture. Lossless 16-bit is the supported recommendation meanwhile.

**Memory.** A browser tab gets a bounded slice of your machine. Star trails uses a fixed set of
accumulators, while Nightscape with an automatic mask or median ground and Calibration Lab with Median or
Clipped average retain additional frame planes. Deep sky Mean streams its accumulator, while exact Median and
sigma-clipped mean retain registered Lights and may therefore be refused at a size Mean can run. Its signed
Float32 FITS export is included in the same peak. The ceiling includes the selected mode, method, dimensions and
frame count and states the estimated peak before it starts, rather than failing late in the run.

## Mac star-trail stacking questions

### Does Sequator run on a Mac?

Not natively. Sequator is Windows-only, and the guides that show it on a Mac are running the Windows program through a Wine wrapper such as Whisky or CrossOver, or in a virtual machine. That is a route this site has not measured. The native Mac options for star trails are StarStaX and Satrelle, and Star Trail Stacker, the browser-based stacker on this site, runs on a Mac in Safari or Chrome with nothing to install.

### Which star trail stackers for macOS cost nothing?

StarStaX's old 0.91 costs nothing but is no longer maintained (its new 1.2 app is a one-off purchase), and Siril is the no-cost option for broader astrophotography. Star Trail Stacker, the browser-based stacker on this site, is not one of them: it is a subscription whose free plan covers 3 finished nights a month in Star trails and Nightscape, and its paid Plus and Pro plans remove that limit.

### Is there a Sequator alternative for Mac?

Sequator itself is Windows-only. On a Mac, Starry Landscape Stacker and Satrelle's Point Stack mode build Milky Way nightscapes, StarStaX and Satrelle build star trails, and Star Trail Stacker runs in Safari or Chrome with nothing to install: its Nightscape mode stacks the sky over a sharp foreground, and its Star trails mode removes aircraft and satellite lines before the blend.

### Can I stack star trails without installing anything?

Yes. Star Trail Stacker reads, combines and encodes the images inside the browser tab, so nothing is installed and the Studio never uploads the photographs.

### Does it work in Safari?

Yes. The RAW decoder needs Safari 18.4 or later, the tab is given a 2.5 GB working budget in Safari and the page states the estimated peak before a run starts, and JPEG and WebP frames are decoded on the page rather than in a worker. A real Safari 26.5 run on macOS is recorded on this page; it proves the journey completes.

### Can I install it on my Mac like an app?

Safari 17 and later can add this site to the Dock as a web app: File, Add to Dock. Chrome and Edge offer Install from the address bar. Either gives you a window and an icon; it is still the live site, and there is no offline mode yet.

[Stack a sequence](https://startrailstacker.com/), or read
[why a plain lighten stack loses faint trails](https://startrailstacker.com/star-trail-stacking/).

![Real Safari 26.5 route rendering of the Mac comparison table, platform rows, source links, and on-page guide navigation on macOS 26.5](https://startrailstacker.com/assets/guide-visuals/mac-safari/safari-26-5-guide-render.jpg)

**This guide in Safari 26.5 on macOS, build `d4330289`.** In the same browser a 12-frame sample stack ran to the end.

## Read on

- [Astrophotography stacking software compared by platform and by job](https://startrailstacker.com/compare/)
- [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/)
- [What a star-trail stacker should do, and most miss](https://startrailstacker.com/what-makes-it-different/)
- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [Why a plain lighten stack loses your faintest star trails](https://startrailstacker.com/star-trail-stacking/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Sequator for Mac? Star trail stacking on a Mac, compared](https://startrailstacker.com/star-trails-on-mac/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
