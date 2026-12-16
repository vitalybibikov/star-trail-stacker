# Why a plain lighten stack loses your faintest star trails

> **Star Trail Stacker** · original page: [startrailstacker.com/star-trail-stacking/](https://startrailstacker.com/star-trail-stacking/) · synced 2026-12-16
>
> Why a plain lighten stack loses faint trails when sky brightness drifts, measured on three instruments with the method, range and limits.

A plain lighten stack loses faint star trails when sky brightness changes between frames, because the
brightest background sets the floor; equalising each frame's sky before blending removes that bias. Lighten
is still a useful blend: it keeps the brightest value each pixel saw, and its measurable failure is in the sky
behind the stars, not in the stars themselves.

On this page

1. [The sky changes all night](#sky-brightness)
2. [What one frame decides](#one-frame)
3. [The fix, and its worth](#the-fix)
4. [Why size tracks the night](#size-tracks-night)
5. [What is measured](#measured)
6. [What it ruled out](#ruled-out)
7. [Before and after the stack](#before-after)
8. [Your first star trail](#first-trail)

## The sky is not the same brightness all night

Light pollution scatters off humidity that changes hour by hour. The moon rises. Traffic below you thins out
or picks up. A thin high cloud passes and lifts the whole background for four frames. So the sky level in
frame 1 and the sky level in frame 200 are not the same number, and on a bad night they are not close.

Now think about what *maximum* does with that. At a pixel with no star in it, the value kept is the
sky level of whichever frame had the brightest sky. Not the average. Not the typical. The worst one. And that
happens at every empty pixel, so the finished stack's background is very nearly the worst frame's sky.

A star has to beat that floor to appear. A star fainter than that sky-level difference is at risk of being
hidden wherever a brighter-background frame sets the maximum.

## How much of the stack one frame decides

This was measured rather than argued. The data is 38 real 16-second exposures from an all-sky camera in
Copenhagen — a genuinely light-polluted urban sky — published on Zenodo as record 3736793 under CC-BY-4.0.
Nothing here is simulated: the noise, the gradient, the stuck pixels and the streetlight are all real.

Share of sky pixels won by the brightest-sky frames, 38 real frames

| Share of the stack's sky pixels won by… | Measured |
| --- | --- |
| the single brightest-sky frame | 53.6% |
| the brightest four frames | 89.4% |
| what you would expect if all 38 shared it evenly | 2.6% |

Scroll the table sideways for the remaining columns.

One frame in thirty-eight decided more than half the picture. Across that night the background drifted by
seven times the frame-to-frame noise; in that measured detection comparison, stars below that drift were lost.

## The fix, and what it is worth

Colour Star Trails in Equalised lighten now balances each frame with one background offset per colour
channel and one shared frame-wide noise scale. It does not subtract a position-dependent sky surface
from the picture. Mono and other blends retain their existing methods.

**Historical measurements.** The results below used the earlier local-background method.
They have not been re-measured for the current colour method.

To put a number on it, point sources of known brightness were injected onto trajectories copied from real
tracked stars in the same data, and each method's detection threshold was calibrated separately so that both
make false detections at the same rate. Neither method can win by being noisier or more aggressively
stretched. The statistic is the faintest star that is still recovered half the time.

Historical local-background comparison: faintest recoverable star, by instrument

| Instrument and night | Sky drift | Gain over plain lighten | More real sources |
| --- | --- | --- | --- |
| Canon 5D Mark IV, 24 mm rectilinear, 32 frames, steady night | 4.1 σ | **1.34×** | +19.7% |
| ZWO all-sky camera, Copenhagen, 38 frames | 6.9 σ | **≈2×** | +15.4% |
| Sony A7S fisheye, 214 frames, unstable night | 25.7 σ | **4.48×** | +1142% |

Scroll the table sideways for the remaining columns.

**The direction replicated on all three instruments, by two independent metrics.** The size did
not: it ranges from 1.34× — about a third of a magnitude — to 4.48×, which is 1.63 magnitudes, and what it
tracks is *how unstable the sky was between frames*, not which camera took the pictures.

These historical gains varied with the measured night. The current colour method has not yet been
benchmarked with the same injection-and-recovery study. The tool's sky-drift measurement describes your
inputs; it is not a prediction of a particular recovery gain.

![Star Trails workspace with twelve generated PNGs selected and a separate Example only owner-photo comparison in the center](https://startrailstacker.com/assets/guide-visuals/studio-star-trails-intake.jpg)

**Star trails, ready to start.** Twelve sample frames are selected, with the intake and recipe controls beside them and an example picture in the middle.

![Actual app exports from the same owner Sony A7C RAW sequence: plain lighten on the left, Equalised lighten on the right, with the same crop and neutral tone](https://startrailstacker.com/assets/img/plain-vs-equalised.png)

Current app example, separate from the historical measurements above. The same owner Sony A7C RAW
sequence and crop: plain lighten on the left, Equalised lighten on the right. Cleanup and gap filling
are off, tone is neutral, and both pictures come from actual app PNG exports. Only cropped, uniformly
resized and placed side by side; no outside levels or sharpening. The change is subtle on this night;
this photograph does not measure a recovery gain.

## Why the size tracks the night and not the camera

In the historical table above, the middle column tracks the gain: a brighter frame's background can hide
faint stars when taking a plain maximum. The measured gain was smaller on the steady night and larger
on the night with greater sky drift. This relationship does not establish the gain of the current colour method.

The same relationship shows up inside a single corpus. On the all-sky camera's worst night the brightest
frame won 65.6% of the sky pixels and the plain stack found 12 real sources against 173 for the equalised
one; on its steadier night it won 51.3% and the counts were 3,574 against 4,738.

## What is measured, and what is still in doubt

Three instruments, four nights: the historical study used two independent metrics — an injection-and-recovery test at a matched
false-alarm rate, and a plain count of real point sources with nothing injected at all. Both agree in
direction every time. The corpora are public: Zenodo record 3736793 and record 3754088 for the all-sky
camera, plus a Canon and a Sony sequence, all under CC-BY-4.0.

Two results quoted on this page previously are being re-measured and are **not** settled, and
saying so is cheaper than being caught:

- **Whether 8-bit input costs anything.** Our own harness had a defect on quantised input — where
  a sky sits on a single 8-bit code, the noise estimate measured the background's curvature instead of its
  noise, which inflated every 8-bit detection threshold. The comparison is being re-run with that fixed.
- **Whether the background is better subtracted in linear light or in the values as stored.**
  Our measurement said linear light was slightly better; on two other instruments it was slightly worse.
  The difference is inside the noise on one and outside it on the others, so it is unsettled.

Neither touches the result at the top of this page. The background-equalisation gain is measured the same way
on every arm, so a threshold error that applies to all of them equally cannot manufacture it — and the
injection-free source counts, which use no threshold calibration at all, agree.

## Two things the measurement ruled out

Per-pixel outlier rejection destroys trails
:   Throwing away the brightest frame at each pixel, to remove satellites, never reached 50% recovery at any
    brightness. A star trail *is* a single-frame outlier at every pixel it crosses; for a star at the
    detection limit, brightest minus second-brightest is about 3.5 sigma, which is indistinguishable from a
    satellite. Aircraft have to be found as long thin streaks *within* one exposure instead.

Percentile and mean blends are worse, not safer
:   A 90th-percentile blend recovered 1.7% and a mean 1.0%, where the maximum recovered 31%, for the same
    reason: a trail occupies each pixel in one frame out of thirty-eight, so every statistic except the
    maximum averages it away.

## Before the stack and after it

The stack is the measured part. Around it are choices that change no measurement above.

- **Trail looks.** Comet gives every trail a bright head and a tail, Fade lets trails fade in and out,
  and Thickness makes thin trails bolder in their own colour. They are applied to the finished stack, so trying one
  needs no restack.
- **A score for every frame.** Before you start, every frame gets a score from 0 to 100, with the
  reason in words: cloud, shake, haze or soft stars. In Star trails the scores are shown; they do not leave frames out.
- **Star tools.** Smaller stars, a calmer sky, coloured fringes taken off bright stars and a green
  cast removed, on the finished picture, without stacking again.
- **Several nights.** A folder of folders becomes a queue of nights that run one after another.
- **On a phone or tablet,** the Studio offers to keep a run’s progress, so the night can carry on
  if the tab is closed. Nothing is kept unless you say yes.

## Your first star trail, step by step

1. **Pick the photos.** In Star trails, drop the night's exposures on **Drop your night's exposures here**, or use **…or choose a whole folder**. The Studio never uploads them.
2. **Read the plan card.** Just above **Stack photos** it says the picture size and how the trails will be cleaned — when it says "Trail cleaning: simple", it says why.
3. **Start.** Press **Stack photos**; one progress bar covers the whole night.
4. **Look at the picture first.** When it says "Done", the picture comes first, with what was used and what was not applied, and why, under it. A line left on it: **Remove a line**, draw along it, **Apply changes**.
5. **Export.** **Export…** then **Download TIFF**, **Download PNG** or **Download JPEG**.

[Try it on your own night](https://startrailstacker.com/app/?mode=star-trails) — the tool shows you your files' own worst case, side by side, rather
than an example of ours. Or read
[why trails come out dotted](https://startrailstacker.com/why-are-my-trails-dotted/) and
[what runs on a Mac](https://startrailstacker.com/star-trails-on-mac/).

## Read on

- [How to photograph star trails — the field guide](https://startrailstacker.com/how-to-photograph-star-trails/)
- [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/)
- [Why star trails come out dotted, and the arithmetic that fixes it](https://startrailstacker.com/why-are-my-trails-dotted/)
- [Removing moving straight trails before stacking](https://startrailstacker.com/remove-aircraft-and-satellites/)
- [What a star-trail stacker should do, and most miss](https://startrailstacker.com/what-makes-it-different/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Why a plain lighten stack loses your faintest star trails](https://startrailstacker.com/star-trail-stacking/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
