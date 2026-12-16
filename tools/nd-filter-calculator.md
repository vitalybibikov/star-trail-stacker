# ND filter calculator

> **Star Trail Stacker tool** · [startrailstacker.com/nd-filter-calculator/](https://startrailstacker.com/nd-filter-calculator/) · synced 2026-12-17
>
> The filter you need, from your shutter reading without one.

The [ND filter calculator](https://startrailstacker.com/nd-filter-calculator/) gives the neutral-density filter you need to go from your metered shutter speed without a filter to the shutter speed you want: for example 1/125 s → 8 s needs ND1000, 10 stops. It works for stills and time-lapse, and for video from a frame rate and a shutter angle (180° gives 1 / (2 × frame rate)).

## Formula

`stops = log₂(target time / unfiltered time)`. The factor is `2^stops`; the optical density is `log₁₀(factor)`. One stop is therefore OD 0.301, commonly labelled 0.3. NiSi's published conversion table shows the same stop/factor/density relationship.

## Practical limits

Real filter labels round ND512 to ND500 and ND1024 to ND1000. Strong filters can shift colour, and variable ND filters can show an X-pattern near their limit. Meter and make a test frame after fitting the real glass. Stacking filters adds their stops and their optical densities; the factors multiply.

---

This page describes [ND filter calculator](https://startrailstacker.com/nd-filter-calculator/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The tool itself runs on the site. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
