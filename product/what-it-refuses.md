# What it refuses to do, and the words it uses

> **Star Trail Stacker** · original page: [startrailstacker.com/what-it-refuses/](https://startrailstacker.com/what-it-refuses/) · synced 2026-12-16
>
> Every refusal this tool can put on your screen, what each one means, what to do about it — and a glossary of the terms it uses while doing it.

Star Trail Stacker refuses rather than guesses whenever guessing would produce a picture that looks right and is wrong, and every refusal names itself and says what to do instead — because a tool that guesses leaves nothing downstream able to tell.

On this page

1. [Why a refusal is good](#doctrine)
2. [At the door](#at-the-door)
3. [During the run](#mid-run)
4. [Controls that switch off](#controls)
5. [The words it uses](#glossary)

![Diagram: a frame reaches a refusal that names the next usable path](https://startrailstacker.com/assets/img/diagram/refuses.svg)

A refusal is not a dead end — it names, by name, what to do instead.

## Why a refusal is the good outcome

The failure to be afraid of in this kind of tool is not the one that stops. It is the one that continues: a
set of frames from two cameras stacked into a picture that is slightly soft everywhere, a RAW file read
through the wrong decoder so a night of 160×120 thumbnails comes out looking plausible, an aircraft search
that could not tell a star trail from an aeroplane and deleted one of them. Each of those produces a file you
can open, and nothing afterwards can tell you which half is wrong.

So where this tool cannot tell, it says so and stops, with the two things a refusal owes you: what it found,
and what to do about it.

## Refusals at the door, before any pixel is read

| What you see | What it means | What to do |
| --- | --- | --- |
| These frames are not all the same size | A stack combines pixel with pixel. In Star trails, when the odd-size photos are at most a quarter of the night, they are left out automatically and the plan beside Start names them; otherwise it stops and names the files of the other size. | Look for a crop, a rotated frame, or a different aspect ratio in the set. |
| These frames are not all colour, or not all greyscale | A stack combines channel with channel; neither is silently converted into the other. | Choose one or the other. |
| These frames came from two different cameras | Two bodies mean two sensors, two noise floors and two scales. | Stack each camera's night separately. |
| This folder has both RAW files and ordinary pictures in it | One is sensor samples, the other is a developed picture. They are not the same measurement. | Pick the RAW files if you have them. |
| None of these files is an image this tool reads | Nothing in the selection matched a format it can decode. | [What it can read](https://startrailstacker.com/what-it-can-read/) lists every one, and which have had a real file through them. |

![The studio refuses one text file and accepts zero Lights, while a separate Example only photo comparison stays visible](https://startrailstacker.com/assets/guide-visuals/product-map/named-no-images-refusal.jpg)

**A refused file.** One text file was not added to the Lights, so nothing is accepted and Start stays off. The example picture in the middle stays as it was.

## Refusals during the run, which cost one frame rather than the night

- **A file whose bytes never arrived.** The handle was made when you chose the folder and the
  read happens minutes later; a cloud folder that had not finished downloading, a drive that went away, or a
  network that dropped will each do it. That frame is left out by name and the rest of the night stacks.
- **A DNG compressed with JPEG XL.** Some newer phones can write one; this decoder cannot read
  that compression yet, and says so by name. Save the phone’s RAW without JPEG XL compression.
- **Darks or flats with a phone’s linear DNG night.** A linear DNG holds no mosaic for a
  calibration master to measure, so calibration frames on such a night are refused by name.
- **An aircraft search with no exposure and no scale.** On a star-trail frame a star
  *is* a streak, and only its predicted length separates the two. With neither number in the files the
  search reports nothing rather than deleting one of them at random, and the plan beside Start says
  “Trail cleaning: timing needed” until you enter the exposure.
- **A trail with no donor.** A mask is applied only where a neighbouring frame can supply the
  sky underneath. With no donor the trail is left alone, because a hole is worse than an aeroplane.
- **A calibration FITS in the deep-sky Lights.** Named, with what to do instead.
- **Too few photos that line up for still stars.** Nightscape’s still sky needs enough frames that
  line up on the stars. With too few the card says "Too few frames line up for still stars", and the trail sky is
  still offered. A picture with too little sky is refused for still stars too.
- **Another photo that does not fit the night.** A ground photo too different from the night, turned
  to another view for example, is refused by name rather than forced onto the skyline.

## Controls that switch themselves off, and always say why

A greyed-out control with no reason reads as a bug. Two of them turn themselves off on purpose: gap filling
needs trails to fill along, so it is unavailable on a darken fold; and comet tails, which fade each trail
toward one end, need the record of which frame won each pixel, which a plain lighten does not keep. Both name their reason on the page rather
than leaving you to work it out.

## The words this tool uses

Equalised lighten
:   The default fold. Each frame's sky is brought to a common level before the maximum is taken, so one
    brightening cloud cannot win the whole picture. A plain lighten does not, which is why it loses faint
    trails.

Residual
:   A frame with its own sky model subtracted and its own noise divided out, so a pixel's value is in units
    of that frame's noise rather than in brightness. Everything the trail search does happens here.

Sigma
:   One standard deviation of the local noise. "Four sigma" means four times as far from the sky as the
    noise usually wanders.

Donor frame
:   A neighbouring exposure that can supply the sky underneath a removed trail. Without one, nothing is
    removed.

Matched filter
:   Summing along a hypothesised line instead of thresholding pixels. A faint streak that never crosses a
    threshold in any single pixel is a strong signal once its whole length is added up.

Registration
:   Measuring how far each frame moved against a reference and correcting it, so stars land on stars.

Point spread function, FWHM
:   How a point of light is smeared by the optics and the air. Its full width at half maximum, in pixels, is
    the scale that separates a star from something longer.

Drizzle
:   Placing each frame's samples onto a finer grid, which recovers detail only if the frames are dithered —
    that is, if the sky moved by fractions of a pixel between them.

Wavelet layers
:   Splitting a picture into scales, so structure a few pixels across can be strengthened without touching
    structure a hundred pixels across.

Linear, stretched
:   Linear means a pixel's number is proportional to the light that landed. Stretched means a curve has been
    applied to make the faint end visible. Measurements belong on the linear one.

Signed and unclamped
:   A pixel below the sky background keeps its negative value instead of being clipped at zero, and a bright
    star keeps its value instead of being flattened to white. Both matter to whatever processes the file next.

## Try it on your own night

[Open the app](https://startrailstacker.com/app/)
Your photos are not uploaded and nothing is installed; the frames are read in your browser.

## Read on

- [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/)
- [Taking the result into Lightroom, Photoshop or PixInsight](https://startrailstacker.com/into-lightroom-and-pixinsight/)
- [What a star-trail stacker should do, and most miss](https://startrailstacker.com/what-makes-it-different/)
- [Calibration masters, and the groups it will not mix](https://startrailstacker.com/calibration-masters/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [What it refuses to do, and the words it uses](https://startrailstacker.com/what-it-refuses/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
