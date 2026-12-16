# Which browsers it runs in, and what each one costs you

> **Star Trail Stacker** · original page: [startrailstacker.com/browser-support/](https://startrailstacker.com/browser-support/) · synced 2026-12-16
>
> Safari, Chrome, Edge and Firefox on macOS, Windows, Linux and ChromeOS: the memory each is given, what each cannot do, and what has actually been proven where.

It runs in Safari, Chrome, Edge and Firefox on macOS, Windows, Linux and ChromeOS. The RAW decoder needs
Chrome 95, Firefox 131 or Safari 18.4 or later;
JPEG, PNG, WebP and TIFF stack in any current browser. On a phone or tablet it works the same way, camera RAW included, within a smaller memory cap: a night that does not fit at full size is made at a smaller picture size, and the plan beside Start says the size before anything is decoded.
The memory figures and browser versions below are read from the engine’s own tables when the page is
built. On a given device the tool can then move its figure, so the plan beside Start always shows the one it
will actually use.

On this page

1. [Memory per browser](#memory)
2. [What each one can do](#capabilities)
3. [What is proven where](#proven)
4. [Installing it](#install)
5. [Where the refusals come from](#refusals)

## How much memory each browser gives the tab

A browser tab is not a desktop application. It gets a slice of the machine, the size of the slice depends on
which engine is running, and when a tab grows past what the engine will tolerate it is killed — on iOS
without an error, an event, or a chance to save anything. So this tool admits each run against a stated budget
rather than from hope: before a run starts it prices the night at the size it will work at, and a night that
does not fit is made smaller or refused, with the two numbers side by side, rather than failing partway.

The memory a run is admitted against, by browser and device

| Browser or device | Run budget | Largest single buffer | Note |
| --- | --- | --- | --- |
| Chrome, Edge and other Chromium browsers on a computer | 3.0 GB | 1.5 GB |  |
| Firefox on a computer | 3.0 GB | 2.0 GB |  |
| Safari on a Mac | 2.5 GB | 2.0 GB | JPEG and WebP decode on the page rather than in the worker |
| A phone, and any tablet not listed below | **0.5 GB** | 0.5 GB | hard cap; 0.35 GB on a phone or tablet that reports 2 GB of memory or less |

Scroll the table sideways for the remaining columns.

“Run budget” is what a run is admitted against: the engine’s own buffers for that night. It
is not everything the tab uses. The page itself, the browser’s decoding buffers and, on a computer, the
helpers that decode and analyse frames in parallel come on top; those helpers are priced separately, in a
share of the memory the browser reports (at most 8 GB of it counted). So the tab can peak above the run
budget, and the figure beside Start, which covers the whole run, can be larger than this table’s.
“Largest single buffer” is the biggest piece it will ask the browser for in one allocation,
because an engine that will happily give you three gigabytes in pieces can still refuse two in one.

On phones and tablets the run budget is a hard cap, and it is set low because the page needs room beside it.
A phone that says it is Chrome is still a phone. The iPad rows apply only where the browser can remember a
run that stopped, and only to screen sizes every model of which has that much memory. On any of these
devices the row is where the device starts: its own finished runs can move it, never above a fixed ceiling
for its class, and a run that stops on it lowers it.

## What each browser can and cannot do

The rows below are runtime facts: the tool checks for each capability when it needs it and, where one is
missing, says so by name and takes a plainer path. Nothing here is a guess about a browser; it is
what the code does when the capability is absent.

Capabilities by browser, as the tool detects them

|  | Chrome, Edge | Firefox | Safari | Phones, tablets |
| --- | --- | --- | --- | --- |
| RAW decoder | 95 and later | 131 and later | 18.4 and later | the same versions, at a smaller size when needed |
| Hand over a whole folder | yes | yes | yes | where the browser offers it; otherwise select the files |
| Keep a folder for a queue of nights after the tab closes | yes | no — choose it again | no — choose it again | no — choose it again |
| Save straight to a file | yes | no — ordinary download | no — ordinary download | — |
| JPEG and WebP decode | in the worker | in the worker | on the page | — |
| Aircraft and satellite trail cleaning | 91 and later | 89 and later | 16.4 and later | — |
| Install | Install, from the menu | bookmark | Add to Dock, Safari 17 and later | not offered |

Scroll the table sideways for the remaining columns.

RAW decoder
:   The decoder is WebAssembly built with native exception handling, and the versions in the row are the first
    releases that run it. An older browser is told so by name, and everything else on the page still works: JPEG,
    PNG, WebP and TIFF stack in any current browser.

Aircraft and satellite trail cleaning
:   Trails are cleaned by comparing each frame with its neighbours in WebAssembly that uses SIMD instructions, so
    it needs Chrome 91, Firefox 89 or Safari 16.4 or later. In an older browser the night is still stacked, with
    the older line search cleaning trails instead, and the result says which one ran. The cleaner’s extra
    memory is part of the estimate the tool shows before a run. On a phone or tablet the cleaner works in
    smaller pieces to fit; where even that does not fit, the plan beside Start says the simpler cleaning will run,
    and why.

Hand over a whole folder
:   Chrome, Edge, Firefox and Safari on a computer can all be handed a whole folder from the file picker, and
    the tool then reads each frame when it needs it. The tool checks for this when the page opens; where a
    browser does not offer it, as on some phones and tablets, the folder button is hidden and you select the
    files instead — a multi-select of a night’s frames works the same way once they are in.
    One thing only Chromium browsers can do: keep the folder of a queue of nights, so the queue can continue
    after the tab is closed and opened again. Elsewhere you choose the folder again.

Save straight to a file
:   In Chromium browsers the finished picture can be written straight to a file you choose, which matters for a
    16-bit result of several hundred megabytes. Elsewhere it is assembled in memory and downloaded the ordinary
    way; the control is hidden rather than shown and refused.

JPEG and WebP decode
:   Safari’s worker can decode a bitmap but cannot paint one, so JPEG and WebP frames are handed to the
    page one at a time, painted into a detached canvas, read back and returned. Nothing is copied twice and no
    frame is kept. Camera RAW does not go through this and is unaffected.

## What is proven where, and what is not

- **Chromium and WebKit, every format.** The release gate drives the built site behind its own
  security policy, through the real worker, over every advertised raster format and every supported RAW, in
  both engines. WebKit there is the engine behind Safari, not Safari itself. Firefox is checked by hand and is
  not part of that gate: until 6 October 2026 the gate drove it as well, and since then it has not been run on
  every release.
- **Real Safari 26.5 on macOS 26.5, Apple silicon.** A recorded run rendered the Mac comparison
  page and completed a twelve-frame synthetic Star-trails sample in system Safari. It proves the journey
  completes; the frames were generated, not camera RAW.
  [What has actually been proven on a Mac](https://startrailstacker.com/star-trails-on-mac/#proven).
- **Not proven, and not claimed.** Edge is covered only as Chromium, never tested by name. No
  camera-RAW night has been timed in real Safari on this site; no such run has been timed, and until one is
  recorded this page will keep saying so. Phones and tablets: It has been tested on an iPad Pro and in phone-sized browsers on a computer; testing on a real phone is under way. In a phone-sized
  browser under the page's own phone budget, a 60-photo, 6-megapixel night ran at full size with the
  economy cleaner. No run on a physical iPhone has been measured yet, and the phone budget stays at its
  strict level until one is; iPads with 4 GB or more get a larger one, measured on an iPad Pro.

## Installing it

There is nothing to download. What the browsers call installing is a window and an icon for this site:

Safari on macOS
:   Safari 17 and later: **File › Add to Dock**. The site opens in its own window with the
    name and icon this site declares, and appears in the Dock like an application.

Chrome and Edge
:   **Install Star Trail Stacker** from the menu in the address bar, where supported.
    Installation gives the live site its own window; it does not make the tool work offline.

iPhone and iPad notifications
:   Add the site to your Home Screen from the browser’s Share menu, open it there, then choose
    **Enable browser alerts** on the [alerts page](https://startrailstacker.com/aurora-alerts/).
    Notification support is checked on the device. Email forecasts work in a normal tab.

Firefox
:   Bookmark it. Firefox does not offer desktop installation of web applications.
    [MDN’s
    installability guide](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps/Guides/Making_PWAs_installable) lists which browsers do.

What you get is still the live site. There is **no offline mode**: the installed window needs a
connection to load, exactly as the tab does. That follows from a decision made before it was a technical one
— this site keeps no offline copy of itself. An explicitly enabled aurora notification worker only
receives push messages and opens their link; it has no fetch handler, cache or photo processing.
[The data boundary](https://startrailstacker.com/privacy/) says what leaves the
tab; your photographs never do.

## Where the refusals come from

Every “cannot” on this page is a refusal the tool shows by name at the moment it applies, with
the same constants behind it. If the tool tells you a browser is too old for the RAW decoder, the versions it
names are the ones in the table above, read from the same place. [Every refusal it
can put on your screen, and what each one means](https://startrailstacker.com/what-it-refuses/).

## Read on

- [Star trail stacking on a Mac: nothing to install, honestly compared](https://startrailstacker.com/star-trails-on-mac/)
- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [What it refuses, and why](https://startrailstacker.com/what-it-refuses/)
- [What leaves the tab, and what never does](https://startrailstacker.com/privacy/)

---

This article is a text copy of [Which browsers it runs in, and what each one costs you](https://startrailstacker.com/browser-support/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
