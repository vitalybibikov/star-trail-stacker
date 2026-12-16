# Satellites are drawing lines through your star trails

> **Star Trail Stacker** · original page: [startrailstacker.com/satellites-in-star-trails/](https://startrailstacker.com/satellites-in-star-trails/) · synced 2026-12-16
>
> Starlink and other mega-constellations streak every lighten stack. Why it is getting worse, why dropping bright samples kills meteors, how to remove the tracks.

Mega-constellations like Starlink have multiplied the satellites bright enough to register in a long exposure; a plain lighten stack keeps every track, and sigma rejection removes your meteors with them. The fix is to find each track and repair its hole from a neighbouring frame, so the sky stays real. If more of your recent nights have a straight bright line ruled across the stars,
you are not imagining it — here is why it is getting worse, and how to take the satellites out while
keeping everything you actually pointed the camera at.

On this page

1. [Why it is worse now](#getting-worse)
2. [Why a stack keeps them](#why-a-stack-keeps-them)
3. [The meteor problem](#sigma-costs-meteors)
4. [How to remove them](#how-to-remove)

## Why it is suddenly so much worse

Low-Earth-orbit mega-constellations changed the sky faster than anything in the history of the hobby.
Starlink alone has put thousands of satellites into orbit and is licensed for tens of thousands more, and it
is not the only constellation heading up. They are brightest for the hours around dusk and dawn —
exactly when a lot of people shoot — because the ground is dark while the satellite, high up, is still
lit by the sun. Over a night of exposures, each pass rules a clean straight line across your frame, and a
single bright train can cross dozens of your stacked frames.

Aircraft do the same thing with a dashed line, because their anti-collision strobe flashes tens of times a
minute. Between them, a modern all-night sequence from a busy sky can carry more artificial tracks than
meteors — and they are usually brighter.

## Why a plain stack keeps every one

A star-trail stack keeps the brightest value seen at each pixel across the night — that is how the
stars draw their arcs. A satellite track is, by construction, the brightest thing at the pixels it crosses.
So a lighten stack keeps it, perfectly, every time. There is nothing a plain maximum can do about it: the
track *is* the maximum.

## Why the usual fix deletes your meteors

The standard trick is sigma rejection: at each pixel, discard the samples that are much brighter than the
rest before combining. It does remove the satellite — and it removes your meteors and the faint end of
your real trails, because a meteor is also a one-frame bright streak that looks, statistically, exactly like
the thing you are trying to reject. You end up with a clean sky and none of the moments you stayed up for.

![An all-sky exposure with a dashed trail outlined by the detector](https://startrailstacker.com/assets/img/showcase/aircraft-found.png)

The detector integrates along candidate lines, so a track far too faint to see in any single pixel adds up to a detection and is outlined. Image property of Yebes Observatory, used with credit.

## How to remove the track and keep the sky

The right tool does not throw brightness away by statistics. It **finds the track itself** —
a matched filter integrates along candidate lines so a faint satellite adds up to a detection, and every
candidate is checked against neighbouring frames before anything is masked — and then it **repairs the hole
from a neighbouring frame**, where the same patch of sky was not crossed. The satellite disappears; the
real sky underneath is not painted or interpolated, it is the sky your camera actually recorded a moment
earlier or later. That same evidence also describes a one-frame meteor, so the tool reports and removes the
measured line without pretending it knows which object made it.

No trained model takes part: the one once offered as a second opinion was removed after its file failed
validation on 6 September 2026 ([why](https://startrailstacker.com/remove-aircraft-and-satellites/#second-opinion)). The
detector only ever **proposes**: every candidate is listed with its length, width
and score. Automatic decisions are applied before the single full-resolution stack; the finished result lets
you inspect and override every one. If keeping a particular meteor matters, mark that candidate as Keep.

[Stack a night, satellites removed →](https://startrailstacker.com/app/)

![Generated test frame showing one measured straight track with its exposure geometry, an object class left open, and a refusal when the exposure is not recorded.](https://startrailstacker.com/assets/guide-visuals/feature-proof/straight-track-classification-limit.svg)

A generated test frame: the detector measures one straight track, leaves open whether it was a satellite, and refuses to judge it when the exposure is not recorded.

## Read on

- [How to photograph star trails — the field guide](https://startrailstacker.com/how-to-photograph-star-trails/)
- [Removing moving straight trails before stacking](https://startrailstacker.com/remove-aircraft-and-satellites/)
- [What a star-trail stacker should do, and most miss](https://startrailstacker.com/what-makes-it-different/)
- [Why are my star trails dotted?](https://startrailstacker.com/why-are-my-trails-dotted/)
- [Why a plain lighten stack loses your faintest trails](https://startrailstacker.com/star-trail-stacking/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [Satellites are drawing lines through your star trails](https://startrailstacker.com/satellites-in-star-trails/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
