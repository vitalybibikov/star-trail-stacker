# Your first star trail, from the night to the finished file

> **Star Trail Stacker** · original page: [startrailstacker.com/your-first-star-trail/](https://startrailstacker.com/your-first-star-trail/) · synced 2026-12-16
>
> What to shoot, what to hand over, what the tool decides for you, how to read what it says it did, and which file to open next.

A star trail is one long arc built from many short exposures, and the job comes down to this: shoot a sequence with the shortest gap your camera allows, hand the folder over, let the tool read the interval and the exposure out of the files, and open the result.

On this page

1. [On the night](#on-the-night)
2. [Pick the photos](#hand-it-over)
3. [Plan card and Start](#what-it-decides)
4. [The finished picture](#reading-it)
5. [Check what it removed](#check-lines)
6. [Remove a line it missed](#mark-missed)
7. [Export](#next)
▶ **Your first star trails, from 128 pictures** (2:22). Follow one bright star from the first shot to a stack of 128 frames, finish with the Pearl look and check the saved PNG against the branches. [Watch on YouTube](https://www.youtube.com/watch?v=jtxWq8ErInk)

[Find chapters for every video guide](https://startrailstacker.com/video-guides/).

![A finished star-trail stack: concentric arcs about the pole over a dark horizon](https://startrailstacker.com/assets/img/showcase/a7c-trail.jpg)

The finished trail — a whole night of exposures stacked into the arcs the sky drew.

Not been out yet? [How to photograph star trails](https://startrailstacker.com/how-to-photograph-star-trails/) is the field side of this: where to stand, what to carry, what to set, and how the published tutorials disagree with each other.

## 1. On the night

Put the camera on something that will not move for an hour, point it where you want the arcs, and take
exposures back to back until you are cold. Two numbers decide how the trails look, and only one of them is
about the sky.

[Preview the pole, trail length, interval and card space before you go outside →](https://startrailstacker.com/star-trail-planner/)

- **The exposure** sets how long each piece of arc is. Twenty to thirty seconds is a common
  starting point on a wide lens.
- **The gap between exposures** is the one that ruins pictures. The sky keeps turning while
  the shutter is closed, so every gap is a break in the arc. An intervalometer set to fire the moment the
  previous frame finishes is the whole trick. In-camera long-exposure noise reduction is the usual culprit: it takes
  a dark frame as long as each exposure after every shot, so the shutter is closed about half the night. [Why trails come out dotted](https://startrailstacker.com/why-are-my-trails-dotted/) has the arithmetic.
- **RAW if you can.** Not for quality alone — the sensor's own samples are what the calibration
  and the stack are built for. [What it can read](https://startrailstacker.com/what-it-can-read/) says which formats have had a
  real file through them.
- **Do not change anything mid-sequence.** Focus, aperture, ISO and framing all stay put. The
  tool will notice if they did not and say so, but it cannot undo it.
- **A handful of dark frames** at the end — same exposure, same ISO, lens cap on — cost five
  minutes and remove the sensor's own hot pixels. They go in their own slot, not in with the Lights.

## 2. Pick the photos

The screenshots below are one real night from start to finish: 407 Sony ARW files from a hay field in August,
stacked in a browser tab on a Mac.

Open the app in **Star trails**. The first card says "Add your night's photos": drop the folder
on the page, or use **Choose a folder** or **Choose frames**. Choosing the folder rather
than the files is the easy way to get every frame. The Studio never uploads your photos — they are read and stacked
in this browser — and nothing is installed, [in any current desktop browser](https://startrailstacker.com/browser-support/).
A Drive, OneDrive or Dropbox folder that syncs to your computer is just a folder and can be chosen like any other;
if its files are kept online-only, they are read only as your sync app fetches them.

[![The Studio reading a folder of Sony RAW files: 142 of 407 headers read, the Lines in the sky choice on the card, and a list of 18 darks found in the folder on the left.](https://startrailstacker.com/assets/img/r/walk-reading-raw-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-reading-raw-1100.jpg)

The RAW headers are read in the tab. Darks that were in the same folder are recognised and set aside on their own. The “Guest night” banner is the first night, which needs no account ([plans](https://startrailstacker.com/pricing/)).

Darks shot at the end of the night can stay in the folder: they are recognised and moved to Darks, with an
**Undo** if that was wrong. A frame shot at other settings — here one exposure at ISO 4000 and 20 s
— is left out by name because the darks do not match it; remove the darks and it is stacked too.

If a frame turns out to be unreadable when its turn comes — a cloud file that never downloaded, a drive that went away
— that frame is left out by name and the rest of the night still stacks.

More than one night? Choose a folder of folders and each becomes a night in a queue that runs one after another.

## 3. Read the plan card, then Start

The interval, the exposure, the gap in seconds, the image scale and therefore the gap-fill radius in pixels all come out of
the frames themselves. You are not asked for any of them. Before anything is stacked, the plan card shows what it
found: how many Lights, the exposure and ISO, the sky time from the first frame to the last, and
the size of the result. It also warns about what will show in the picture, such as frames missing in four places,
so the trails will be dotted there ([why that happens](https://startrailstacker.com/why-are-my-trails-dotted/)).

[![The plan card: 388 Lights, 15 s each, ISO 5000, 2 h 1 min of sky, 18 darks, the Lines in the sky choice, warnings about the left-out frame and missing frames, and a Frame quality list with a score per frame.](https://startrailstacker.com/assets/img/r/walk-plan-card-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-plan-card-1100.jpg)

The plan before the run: what the files say, what will be left out and why, and a score with a reason for every frame. The “Guest night” banner is the first night, which needs no account ([plans](https://startrailstacker.com/pricing/)).

Every frame gets a score from 0 to 100, with the reason in words: cloud, shake, haze or soft stars.
Star trails shows the scores; it does not leave frames out because of them.

Two choices are worth a moment:

- **Lines in the sky.** **Keep all** stacks every frame as it is,
  **Remove planes** takes out aircraft and satellites and keeps lines it labels probable meteors,
  and **Remove all** takes out every line, meteors included.
  [How removal works](https://startrailstacker.com/remove-aircraft-and-satellites/).
- **The blend.** Equalised lighten is the default: it evens out frame-wide brightness
  changes before taking the maximum. Localised clouds still need frame-quality review. Darken makes
  the opposite picture — the sky with the moving things taken out.

Then press **Stack photos**. One progress bar covers the whole night, and an early preview says plainly that lines are not removed yet.

[![A star trail in progress, labelled Quick preview, lines not removed yet.](https://startrailstacker.com/assets/img/r/walk-run-preview-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-run-preview-1100.jpg)

An early preview while it stacks. Keep the tab in front until it is done.

## 4. The finished picture comes first

When the night is done, the status says "Done" and the picture itself is the first thing on the screen. The
**Recipe** beside it is a receipt rather than a congratulation: **Frames used** (here 388 of 389,
because of the frame left out), the exposure the picture adds up to, and the switches that were on, such as
**Join dotted trails** and **Aircraft & satellites**. Nothing is dropped silently.

[![The finished star trail next to the Recipe panel: Equalised lighten, Frames used 388 of 389, Exposure 388 times 15 s equals 1 h 37 min, Join dotted trails and Aircraft and satellites switched on.](https://startrailstacker.com/assets/img/r/walk-done-recipe-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-done-recipe-1100.jpg)

The finished stack and its recipe: what went in, and what was switched on.

Click any pixel of a finished trail and it names the frame that made it. That is **Inspect**, and it also
marks a spot where a gap between exposures was filled in rather than photographed.

## 5. Check what it removed

Open **Check**. Every line it found is listed with the photo it came from, filtered into
**Removed** and **Kept**. A line kept as a "probable meteor" is the stacker's guess
from the line's track, so open a few and judge. On this night the list held 2,783 entries, because a plane that
crosses three photos is three rows.

[![The Check panel: a list of lines with their photo names, filters All 2783, Removed 2613 and Kept 170, and one kept line open in its photo with the label Kept, probable meteor.](https://startrailstacker.com/assets/img/r/walk-check-lines-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-check-lines-1100.jpg)

Every line, in the photo it came from. Each row can be opened, kept or removed.

Open a removed line to see it in its own photo, the mask that marks the pixels to be replaced, and the next photo
at the same spot. The fill is rebuilt from neighbouring photos like that one.

[![Three crops of the same patch of sky: a bright straight line in one photo, the mask over it, and the next photo with no line.](https://startrailstacker.com/assets/img/r/walk-one-line-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-one-line-1100.jpg)

One removed line: the photo, the mask, and the next photo at the same spot.

If you disagree with a row, press **Keep** or **Remove** on it, then **Restack**.
The change waits until you restack, so collect several first.

To see what removal did to the whole picture, restack once with **Aircraft & satellites** switched off
and open **Compare** against the first picture.

[![A split view of star trails: on the left the first picture with clean trails, on the right the picture with removal off, where dotted plane lines cross the trails.](https://startrailstacker.com/assets/img/r/walk-compare-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-compare-1100.jpg)

Compare: removal on (left of the divider) and off (right), on the same night.

## 6. Remove a line it missed

If a line is still in the picture, open **Lines**, press **Mark missed** and drag along it, or
click both ends. The stacker looks for the same line in the photos it came from and asks
**Remove** or **Not a line**. **Apply changes**
then restacks with it removed. The [line guide](https://startrailstacker.com/remove-aircraft-and-satellites/#remove-a-line) has the details.

[![A dashed orange line drawn along a faint streak on the finished picture, with a popup offering Remove and Not a line.](https://startrailstacker.com/assets/img/r/walk-mark-missed-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-mark-missed-1100.jpg)

A faint streak marked by hand: Remove takes it out at the next restack, Not a line leaves it.

Then try a look: Comet gives every trail a bright head and a tail, Fade lets trails fade in and out, and Thickness
makes thin trails bolder in their own colour. They are applied to the finished stack, so trying one needs no restack.

[![The Trails panel with Solid, Comet and Fade looks, Comet selected, a graph of trail brightness over the night, head at the end, tail length 50 percent, and a thickness slider.](https://startrailstacker.com/assets/img/r/walk-trails-comet-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-trails-comet-1100.jpg)

The trail looks change the finished picture without stacking it again.

## 7. Export

Press **Export**: the sheet offers the picture as a 16-bit TIFF, a 16-bit PNG or an 8-bit JPEG, and the
stack itself as a 32-bit FITS when your device had the memory to keep it. The TIFF, PNG and JPEG are the same toned
picture for a photo editor; the FITS holds the stack before that toning. [Which file goes where](https://startrailstacker.com/into-lightroom-and-pixinsight/) is a page of its own.

[![The Export sheet: 16-bit TIFF with a colour profile menu, 16-bit PNG, 8-bit JPEG and 32-bit FITS, each with a download button.](https://startrailstacker.com/assets/img/r/walk-export-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-export-1100.jpg)

Export: TIFF with a colour-profile menu, PNG, JPEG or FITS.

You choose the 16-bit TIFF’s colour profile: sRGB (no profile embedded, as above), Display P3, Adobe RGB (1998),
or linear Rec.2020 made from the stacked data when your device has the memory for it.

[![The finished star trail: concentric circles around the celestial pole over a dark hay field with wrapped bales and a lit tree line.](https://startrailstacker.com/assets/img/r/walk-result-1100.jpg)](https://startrailstacker.com/assets/img/r/walk-result-1100.jpg)

The night in this guide: 388 exposures of 15 s, exported as a 16-bit PNG and scaled down, with no other edits. The trails are dotted where frames were missing, and one faint streak, a probable meteor, was kept.

## Start now

[Open the app](https://startrailstacker.com/app/)
[Plan another night →](https://startrailstacker.com/star-trail-planner/)
There is a sample night on the page if you have not shot one yet.

![First-run workflow mapping capture, local folder choice, inspection, configuration, streaming run, receipt review and a PNG or TIFF export.](https://startrailstacker.com/assets/guide-visuals/feature-proof/first-star-trail-local-workflow.svg)

The whole first run on one page, with the three places to check the run’s receipt.

▶ **TIFF, PNG or JPEG: a blind comparison** (2:23). One file is about twenty times the size of another. Try to tell three exports of one edit from Chile apart at the same resolution before reading the labels. [Watch on YouTube](https://www.youtube.com/watch?v=04uUw-CUtLE)

## Read on

- [How to photograph star trails — the field guide](https://startrailstacker.com/how-to-photograph-star-trails/)
- [Why a plain lighten stack loses your faintest star trails](https://startrailstacker.com/star-trail-stacking/)
- [Why star trails come out dotted, and the arithmetic that fixes it](https://startrailstacker.com/why-are-my-trails-dotted/)
- [Removing moving straight trails before stacking](https://startrailstacker.com/remove-aircraft-and-satellites/)
- [Taking the result into Lightroom, Photoshop or PixInsight](https://startrailstacker.com/into-lightroom-and-pixinsight/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
