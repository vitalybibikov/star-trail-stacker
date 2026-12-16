# What your lens does to the frame, measured before anything is changed

> **Star Trail Stacker** · original page: [startrailstacker.com/what-your-lens-does/](https://startrailstacker.com/what-your-lens-does/) · synced 2026-12-16
>
> A 14 mm lens moves the edge of your frame by tens of pixels. This reads the measured coefficients for your own lens and gives the number without resampling.

A 14 mm lens moves the edge of your frame by tens of pixels, and it does not move it the same way everywhere; this reads the measured coefficients for the lens your files name and reports the displacement in pixels, without resampling anything.

On this page

1. [The shape of the problem](#the-shape)
2. [The number, in pixels](#the-number)
3. [Why it corrects only the saved picture](#why-not-fix)
4. [Where the coefficients come from](#where-from)

## The shape of the problem

The grid on the left is what a pinhole would record. The grid on the right is the same grid through a
Samyang 14 mm f/2.8 — the archetypal Milky Way lens — using the coefficients published in the Lensfun
database. The two are drawn by the same code the tool uses to answer the question about your lens.

![A perfectly square eight-by-eight grid, as a pinhole camera would record it.](https://startrailstacker.com/assets/img/showcase/distortion-pinhole.png)

**A pinhole.** Straight lines stay straight, everywhere in the frame.

![The same grid bent by a 14 mm lens: bulging outward near the middle of each edge and pinched at the corners.](https://startrailstacker.com/assets/img/showcase/distortion-samyang.png)

**The same grid at 14 mm.** Bulging outward part of the way out, and pulled back in
further out. That reversal is why one number cannot describe this lens.

This is what the published measurements say the lens does;
the tool reports the same numbers for your own frames and changes no pixels.
Coefficients from the Lensfun lens database, CC BY-SA 3.0.

## The number, on a 24-megapixel frame

Those two pictures are the same fact stated twice. Here it is as pixels, which is the form a photographer can
act on — the displacement of a point at each distance from the centre of a 6000 × 4000 frame:

- **+42.4 px** at four tenths of the way to the edge — pushed outward
- **+25.8 px** at eight tenths
- **exactly zero** at the halfway point of the short side, where the two effects cancel
- **−29.2 px** beyond it, now pulled inward
- **−56.9 px** further out still, which is the worst of it
- **−22.6 px** in the very corner, coming back

![Lensfun PTLens curve showing the Samyang 14 millimetre lens displacement changing from outward to inward across a 6000 by 4000 frame](https://startrailstacker.com/assets/guide-visuals/planning/lens-projection-displacement.svg)

**What the Samyang 14 mm’s correction does across the frame.** The curve uses the published Lensfun PTLens coefficients; radius 1 is half the short side and 1.803 is the corner.

Against a star whose whole image is about three pixels across, a fifty-seven pixel displacement is not
subtle. And the sign changes twice, which is the part that matters: this is a moustache, not a barrel, and a
correction with one coefficient cannot describe it at all.

## Why it measures first and corrects only the saved picture

Correcting distortion means resampling every frame onto a corrected grid, and that was measured here rather
than assumed. Doing it improved the geometric error by 17.4% and 42.9% in sensor pixels — and dropped the
detector's recall of Starlink passes from 7 in 10 to 2 in 10, because resampling smears the very tracks the
search integrates along.

So the honest order is to search the recorded pixels first and undistort afterwards, and that is what Star trails
and Nightscape now do. The frames, the line search and the stack all keep the geometry the camera recorded; only
the files you save can be corrected, once, through the same Lensfun calibration this page reads. The correction is
off until you choose it, and you choose how the frame is kept: cropped to the largest rectangle with no empty
corner, or whole, with the corners the correction opens left black.

It is refused, with the reason named, when for example your files name no lens or the database has no calibration for it, when
the night mixes lenses or focal lengths, when the body’s crop is not the calibration’s, and on a
fisheye night with a picture circle.

Deep sky is the exception, because its registration resamples every Light once anyway. There the stars are lined up
through the lens’s own distortion where that is more accurate, so stars in the corners of a wide lens line up more
closely; where it is not more accurate, the picture is the same as before.

Deep sky also has [Round Stars](https://startrailstacker.com/features/#new): it makes stars that the lens stretched in the corners
rounder, and leaves the centre of the frame as it was.

Where the coefficients come from, and when there are none

The Lensfun database holds 1,520 lenses and 6,430 distortion calibrations, measured against test charts by the
people who own the lenses. It is fetched only when your files actually name a lens, and it is about 81 KB over
the wire.

It will decline more often than you expect, and each refusal is a different thing:

- **Your files name no lens.** Normal, not a fault: a manual wide-angle has no electrical
  contacts, so the body has nothing to write. Many cameras record `----`.
- **Nobody has calibrated it.** The database says which lenses it holds; yours may not be one.
- **Your focal length is outside the calibrated range.** A zoom is measured at a few focal
  lengths and nowhere else. The nearest is used only if it is close; beyond that the answer is a refusal,
  because interpolating would mean inventing coefficients nobody fitted.
- **Two lenses share your focal length and aperture.** That is an ambiguity, and picking one of
  them would be a coin toss presented as a measurement.

Applying one lens's calibration to a different lens does not fail — it quietly bends the picture the wrong
way, and the photographer blames the tool. A frame left uncorrected is honest; that is why the refusals are
there.

## Try it on your own night

[Open the app](https://startrailstacker.com/app/)
Drop a folder in and the note appears beside the inspection, if your files name a lens it knows.

## Read on

- [Why the stars in your corners look like seagulls](https://startrailstacker.com/coma-and-astigmatism/)
- [Full frame vs crop for astrophotography, honestly](https://startrailstacker.com/full-frame-vs-crop/)
- [The 500 rule, and why your sensor already broke it](https://startrailstacker.com/the-500-rule/)
- [Does drizzle help your night, or just make a bigger file](https://startrailstacker.com/does-drizzle-help-your-night/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [What your lens does to the frame, measured before anything is changed](https://startrailstacker.com/what-your-lens-does/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
