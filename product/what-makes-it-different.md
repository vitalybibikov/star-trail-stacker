# What a star-trail stacker should do, and most miss

> **Star Trail Stacker** · original page: [startrailstacker.com/what-makes-it-different/](https://startrailstacker.com/what-makes-it-different/) · synced 2026-12-16
>
> Most stackers take the brightest pixel and stop. This one removes measured moving lines, equalises the sky in each frame and names which frame made every pixel.

A plain lighten stack keeps the brightest value at every pixel; this tool also compares neighbouring Lights and removes measured moving lines before stacking, equalises the sky in each frame, names the frame behind any pixel, exports a 32-bit FITS for astro software, and runs entirely in the browser. Here is what that means on a real night — where an aircraft crosses the frame, a
satellite draws a line through your stars, and the sky brightens toward the horizon — set against what a
plain lighten stack does instead. No product is named; the comparison is against the approach the category runs on.

On this page

1. [The comparison](#the-comparison)
2. [Aircraft & satellites](#aircraft)
3. [Full removal guide](https://startrailstacker.com/remove-aircraft-and-satellites/)

## Where a plain stack stops, and this tool keeps going

| On a real night… | A plain lighten stack | This tool |
| --- | --- | --- |
| An aircraft or satellite crosses a frame | Keeps the bright track — it is the maximum — so the line ends up in your picture. | **Compares neighbouring Lights before stacking, then verifies and repairs the line at full resolution**. It reports every decision. A line it judges a probable meteor is kept unless you untick Keep meteors; it does not try to tell aircraft from satellites. [How →](https://startrailstacker.com/remove-aircraft-and-satellites/) |
| The sky brightens through the night | The brightest background sets the floor, and your faintest trails sink under it. | **Equalises each frame’s sky before blending**, so a faint trail survives a sky that drifts with light pollution or the rising Moon. [Why →](https://startrailstacker.com/star-trail-stacking/) |
| The camera pauses between exposures | Leaves a dashed trail — the gaps are simply missing. | **Fills the dashes along the arc the stars travel**, using your own frames’ timing rather than a guess. [Why dotted →](https://startrailstacker.com/why-are-my-trails-dotted/) |
| You ask “where did that come from?” | Cannot say. The stack forgets which frame won each pixel. | **Names the frame behind any pixel** — click the finished picture and it tells you which exposure made that point. |
| You want the real numbers, not a picture | Hands back a JPEG or PNG and asks you to trust it. | **Exports a 32-bit FITS** alongside the picture — signed and unclamped for deep-sky, comet and planetary, and from Star trails and Nightscape when the device has the memory to keep the stack: the measured values, not a display stretch. |
| You shot more than star trails | Does one thing. | **Six modes in one place**: star trails, fixed-ground nightscapes, registered deep-sky, comet, planetary lucky-imaging and RAW calibration masters. |
| Where your photographs go | Often uploaded to a server to be processed. | **The Studio never uploads your photos.** Every frame is read and stacked in this browser tab — on Windows, Linux or a [Mac](https://startrailstacker.com/star-trails-on-mac/), with no installation. |
| How you know any of this is true | You don’t; the number is asserted. | **Every figure is measured and shown**, with the method and the limits, on frames the tool never trained on. |

## The part everyone gets wrong: aircraft and satellites

This is the difference that matters most, and it is getting worse every month. A bright satellite
train or an aircraft’s strobing trail is, by definition, the maximum at those pixels — so a
lighten stack keeps it. Removing it by throwing away the brightest samples (sigma rejection) takes your
meteors with it, because a meteor is also a one-frame bright streak.

This tool does neither. A matched filter integrates along candidate lines so a track far too faint to
see in any single pixel adds up to a detection. An optional learned network that suggested additional
places to inspect has been removed: its file failed validation on 6 September 2026, so the Studio does not
offer or download it ([why](https://startrailstacker.com/remove-aircraft-and-satellites/#second-opinion)). Every candidate line is
checked against neighbouring Lights before the stack, and the original full-resolution pixels must confirm
the line before a mask is applied. An unmasked exposure can supply the stack maximum; later arc gap repair can bridge some remaining holes. Every number is raw
detector output, and no line is given an object class the pixels cannot prove.

![An all-sky exposure with an aircraft's dashed trail outlined by the detector](https://startrailstacker.com/assets/img/showcase/aircraft-found.png)

The detector outlines an aircraft’s dashed trail under a full field of stars. Image property of Yebes Observatory, used with credit.

[Stack a night →](https://startrailstacker.com/app/)

![Generated test frame where a strict line search finds nothing until a proposal points to a track that the same check then measures.](https://startrailstacker.com/assets/guide-visuals/feature-proof/model-proposal-verification-boundary.svg)

A generated test frame: a strict line search finds nothing until a proposal points it at a track, which the same check then measures. A proposal changes where the detector looks, never what it accepts.

## Read on

- [Every feature on one page, each with its evidence](https://startrailstacker.com/features/)
- [Astrophotography stacking software, compared by platform and by job](https://startrailstacker.com/compare/)
- [Removing moving straight trails before stacking](https://startrailstacker.com/remove-aircraft-and-satellites/)
- [Satellites are drawing lines through your star trails](https://startrailstacker.com/satellites-in-star-trails/)
- [Why a plain lighten stack loses your faintest trails](https://startrailstacker.com/star-trail-stacking/)
- [Why are my star trails dotted?](https://startrailstacker.com/why-are-my-trails-dotted/)
- [What it can read — RAW, JPEG, TIFF, FITS, SER](https://startrailstacker.com/what-it-can-read/)
- [The 500 rule, and why your sensor already broke it](https://startrailstacker.com/the-500-rule/)
- [Star trail stacking on a Mac](https://startrailstacker.com/star-trails-on-mac/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [What a star-trail stacker should do, and most miss](https://startrailstacker.com/what-makes-it-different/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
