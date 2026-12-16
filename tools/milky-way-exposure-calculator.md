# Milky Way exposure calculator (500 rule and NPF rule)

> **Star Trail Stacker tool** · [startrailstacker.com/milky-way-exposure-calculator/](https://startrailstacker.com/milky-way-exposure-calculator/) · synced 2026-12-17
>
> How long before the stars streak, in pixels on your sensor.

The [Milky Way exposure calculator](https://startrailstacker.com/milky-way-exposure-calculator/) gives the longest exposure that keeps stars round for your camera, lens and part of the sky, and hands that exposure to the [star trail planner](https://startrailstacker.com/star-trail-planner/).

## What you set

- **Focal length** (the actual focal length; do not multiply by the crop factor) and **aperture**.
- **Image width in pixels** (the uncropped file width from the camera).
- **Where in the sky:** the target declination. The Milky Way core is about −29°; 0° gives a conservative speed estimate when you are unsure. A star map lets you aim by tapping a star.

## How it works

The full and simplified NPF formulae are credited to Frédéric Michaud and the Société Astronomique du Havre ([the author's formula and conditions](https://sahavre.fr/wp/regle-npf-rule/)). The full result uses `k × (16.9N + 0.10f + 13.7p) / (f cos δ)`; the simplified NPF is `(35N + 30p) / f`, which ignores declination and tolerance. The movement readout separately projects the sidereal rate through the focal length and pixel pitch.

The older rules divide 300, 500 or 600 by your full-frame equivalent focal length; the tool uses 36 mm divided by the sensor width as the crop factor. Green extends to your NPF limit, yellow adds one pinpoint interval, then orange warns of visible trails.

## Limits

Seeing, focus, aberrations, resampling and where the frame is inspected can outweigh sub-pixel differences, so the result is a starting range, not a guarantee. The map is a geometric guide; it does not model weather, light pollution, daylight, terrain or refraction. A wide rectilinear lens stretches the corners, so check a corner at 100 %.

More: [The 500 rule, explained](https://startrailstacker.com/the-500-rule/) · [Corner stars still smeared?](https://startrailstacker.com/coma-and-astigmatism/)

---

This page describes [Milky Way exposure calculator (500 rule and NPF rule)](https://startrailstacker.com/milky-way-exposure-calculator/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The tool itself runs on the site. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
