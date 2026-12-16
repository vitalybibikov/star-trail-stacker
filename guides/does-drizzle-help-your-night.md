# Does drizzle help your night, or just make a bigger file

> **Star Trail Stacker** · original page: [startrailstacker.com/does-drizzle-help-your-night/](https://startrailstacker.com/does-drizzle-help-your-night/) · synced 2026-12-16
>
> Drizzle raises resolution only when your frames landed on different parts of the pixel. This measures that from your own sequence and tells you either way.

Drizzle recovers detail finer than one pixel only when the frames landed on different parts of the pixel, and on a sequence that did not it produces an image twice the size holding exactly the same information; this measures which of those your night is and says so either way.

On this page

1. [Where your frames landed](#where-landed)
2. [Dithered and still refused](#still-refused)
3. [What the measurement is](#measurement)
4. [What drizzle does](#what-drizzle-does)

## Where your frames landed inside the pixel

Each square below is one pixel, drawn large. Each mark is where one frame's sampling grid fell inside it —
what is left after the whole pixels are taken away. That leftover is the entire question: a set spread across
the square samples the sky in several places, and a set clustered in one corner samples it in one.

![One pixel drawn as a square with three marks in it, two close together near the centre and one apart.](https://startrailstacker.com/assets/img/showcase/dither-real.png)

**A real observatory sequence.** Three frames, and the telescope did dither — by
seven and sixteen whole pixels. What is left inside the pixel spreads 0.074 across and 0.207 down.

![The same square with sixteen marks evenly covering it.](https://startrailstacker.com/assets/img/showcase/dither-ideal.png)

**As well as a set can be dithered.** Sixteen frames on a grid of phases, spreading
0.280 — against the 0.289 a perfectly dithered set reaches. Synthetic, and drawn to show the target.

The left panel is measured from three B-filter EFOSC frames of NGC 2392, ESO Science Archive under CC BY 4.0.
Based on observations collected at the European Southern Observatory under ESO programme 60.A-9501(B).
The right panel is synthetic and exists to give the left one something to be compared against.

## That sequence was dithered, and it was still refused

This is the case worth understanding, because it is the one a checkbox gets wrong. The telescope moved between
exposures — genuinely, by several pixels — and the leftover phases are spread. And the answer is still no,
for a reason that has nothing to do with dithering: **three frames cannot fill a grid with four times as
many cells in it**. Most of the finer grid would have no light dropped on it at all.

So the refusal names the count, not the spread. A different night with the same dither and twenty frames would
be accepted. That distinction is only available to a tool that measures both.

## What the measurement actually is

A perfectly dithered set is spread uniformly over the pixel, and the standard deviation of a uniform spread
over a unit interval is **0.289**. That is the yardstick — not a number chosen to be reassuring.
The worse of the two axes decides, because a set dithered across and not down would come out sharper across
than down, which is not what drizzle promises.

Whole pixels are not dither. A set of frames at −3.5, 0.5 and 4.5 pixels is spread over eight pixels and lands
on exactly one phase; only the fractional part counts, and the arithmetic here throws the whole pixels away
before it measures anything.

What drizzle does, and what an empty output cell means

Fruchter and Hook, 2002, written for the Hubble Deep Field. Instead of interpolating each frame onto a finer
grid, shrink every input pixel towards its own centre and *drop* it, splitting its light between the
output cells it lands on by area. Over many frames whose sub-pixel positions differ, the output recovers
detail finer than one input pixel — because each frame sampled the scene at a different phase.

It is taken from the recorded samples, never from the aligned frame: a resampled frame has already been forced
onto one grid and has lost the very difference drizzle exists to exploit. That is also why this product could
not have offered drizzle honestly until its registration measured sub-pixel positions at all — before that,
every frame arrived in the same phase by construction.

Where few frames or a small drop size leave an output cell that no drop ever reached, the count is reported
rather than the cell being written as zero. Black speckle presented as data is worse than a picture that says
how much of it was filled in from a neighbour.

## Ask it about your own night

[Open the app](https://startrailstacker.com/app/)
Planetary mode carries the control, and the finished run says whether drizzle would have helped, with the
number.

![Generated sub-pixel footprints: a sixteen-frame set that drizzle accepts, a three-frame set it refuses, and the two-times output grid.](https://startrailstacker.com/assets/guide-visuals/feature-proof/drizzle-accepted-refused-footprints.svg)

Generated footprints: sixteen well-spread frames are accepted for drizzle, three clustered ones are refused, and the output grid is twice as fine.

## Read on

- [Registered deep-sky integration, and the eight-frame refusal](https://startrailstacker.com/registered-deep-sky/)
- [Bringing out faint structure without inventing any](https://startrailstacker.com/bring-out-faint-structure/)
- [Full frame vs crop for astrophotography, honestly](https://startrailstacker.com/full-frame-vs-crop/)
- [What it refuses to do, and the words it uses](https://startrailstacker.com/what-it-refuses/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Does drizzle help your night, or just make a bigger file](https://startrailstacker.com/does-drizzle-help-your-night/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
