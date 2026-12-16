# Calibration masters, and the groups it will not mix

> **Star Trail Stacker** · original page: [startrailstacker.com/calibration-masters/](https://startrailstacker.com/calibration-masters/) · synced 2026-12-16
>
> Build reusable master darks and flats in the browser: how compatibility groups form, why they are deterministic, and what a refusal looks like.

The Calibration Lab builds reusable master frames from your darks, flats and bias frames — sorting them into compatibility groups deterministically rather than by trust, loading them one at a time so a hundred frames costs the memory of one, and refusing to combine two frames that do not describe the same sensor state.

On this page

1. [Why a master at all](#why)
2. [Groups it forms, and will not mix](#groups)
3. [One frame at a time](#one-at-a-time)
4. [The one-light preview](#preview)

This page is about what the mode does with the frames once you have them. How to shoot each kind — a dark,
a flat, a bias, a dark-flat — how many, and which a star-trail night needs at all is
[its own guide](https://startrailstacker.com/calibration-frames/).

Watch it happen: the [video guide for this mode](https://startrailstacker.com/video-guides/#calibration-lab-video) (3:59) shows darks from three nights sorted into three groups, two masters built and the group too small to clip refused, on the real application with every count as it reported it.

![Matched crops of one Sony A7C bias frame and a master bias made from many](https://startrailstacker.com/assets/img/showcase/cal-bias-single-vs-master.png)

One bias frame beside a master bias: the master keeps the sensor’s pattern and drops most of its noise.

## Why a master frame, and why keep it

A dark frame records what your sensor produces with no light at all: hot pixels, amplifier glow, the
thermal signal of that exposure at that temperature. A flat records what your optics do to an even field:
vignetting, dust on the sensor, an uneven filter. Subtracting one and dividing by the other removes both from
every Light — but a single dark carries its own noise, so subtracting one dark adds noise while removing a
pattern.

Combining twenty of them into a master keeps the pattern and averages the noise away. And because the pattern
belongs to the equipment rather than the night, a master is worth keeping and reusing until something about
the equipment changes.

## The groups it forms, and the ones it will not mix

Frames are sorted into compatibility groups **deterministically** — the same folder produces the
same groups every time, which is what makes a master reproducible rather than a thing that came out of one
particular afternoon. Two frames that do not describe the same sensor state do not go into one master, and
the refusal names what differed rather than reporting a code.

This is the quiet failure the mode exists to prevent. A dark taken at a different exposure or a different ISO
looks exactly like a usable dark, combines without complaint in most tools, and subtracts the wrong amount
from every Light of the night — leaving a picture that is wrong by a constant nobody can see and nothing can
recover.

![Calibration Lab with eight generated dark DNGs selected; the central Example only M51 flat comparison is separate](https://startrailstacker.com/assets/guide-visuals/calibration-synthetic-configured-workspace.jpg)

**Darks ready for a master.** Eight sample dark frames are selected in the Dark bucket, with the master settings beside them and an example picture in the middle.

## A hundred frames for the memory of one

Sources are loaded sequentially and folded in as they arrive, so the memory a session needs is set by the
size of one frame rather than by how many there are. That is the same property the main stacker has, and it
is the reason a browser is a reasonable place to do this at all.

## One Light, before you commit the night to it

A master can be applied to a single Light and looked at before anything else is done with it. That is the
cheapest possible check on the most expensive possible mistake: a wrong master applied to two hundred frames
costs the whole night, and applying it to one costs a moment.

What to look for is over-correction as much as under: a dark that removed too much leaves the background
darker than the sky ever was, and a flat that divided by the wrong field leaves a bright or dark ring where
the vignetting used to be.

## Try it on your own night

[Open the Calibration lab](https://startrailstacker.com/app/?mode=calibration-lab)
Your photos are not uploaded and nothing is installed; the frames are read in your browser.

▶ **Make a master bias from matching frames** (2:30). Compare the grain in a single bias frame with a median master. A separate two-file example shows where the inputs go and how to choose a method in Calibration Lab. [Watch on YouTube](https://www.youtube.com/watch?v=OQ5CqVBXnX4)

## Read on

- [Registered deep-sky integration, and the eight-frame refusal](https://startrailstacker.com/registered-deep-sky/)
- [Bringing out faint structure without inventing any](https://startrailstacker.com/bring-out-faint-structure/)
- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Calibration masters, and the groups it will not mix](https://startrailstacker.com/calibration-masters/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
