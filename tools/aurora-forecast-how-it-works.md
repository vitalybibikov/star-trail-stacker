# How the aurora forecast works

> **Star Trail Stacker** · original page: [startrailstacker.com/aurora-forecast/how-it-works/](https://startrailstacker.com/aurora-forecast/how-it-works/) · synced 2026-12-16
>
> What each number on the aurora pages means and where it comes from: the NOAA OVATION oval, Kp, solar wind, darkness, cloud, the Moon and the ground.

Each aurora verdict here combines NOAA's live oval, the Kp forecast, the dark hours, MET Norway's cloud, the Moon and the ground's darkness at your pin.

The [Tonight](https://startrailstacker.com/northern-lights-tonight/), [Map](https://startrailstacker.com/aurora-forecast/) and [Kp & storms](https://startrailstacker.com/kp-index/) views keep to the numbers. This page is what each of them means, where it comes from, and where it stops being true.

- [Tonight's verdict](#verdict)
- [The map](#map)
- [Camera settings](#camera)
- [Questions](#faq-title)
- [Sources and privacy](#sources)

### The oval, over you and on your horizon

NOAA's OVATION model gives the chance of aurora **overhead** in each one-degree cell. Aurora sits about 110 km up, so a bright arc 600 km toward the pole still stands 7° above your horizon. The verdict walks from your pin toward the magnetic pole and reports the best cell it finds, with its elevation — which is why a city that reads 0 % overhead can still be told to look north.

### Kp, and the Kp you need

Kp (0–9) is the planetary geomagnetic index. The oval's edge reaches about 66° magnetic latitude at Kp 0 and 48° at Kp 9. Your **magnetic** latitude is what matters, and it differs from the map's: Michigan at 46° N is magnetically further north than Ireland at 53° N. The threshold shown is the Kp at which the oval is **overhead**, from NOAA's table and your AACGM-v2 magnetic latitude, the corrected coordinates aurora boundaries are published in; NOAA's table is a rule of thumb, so read it as ±1. The Kp card also gives the Kp at which the aurora first shows on your own horizon.

### Dark enough

Aurora is faint. Civil twilight (Sun above −6°) hides all but a storm; nautical and astronomical twilight count for a quarter to three quarters; full night, the Sun at −18° or below, counts for all of it. The night timeline's first lane is that ramp, in your pin's own time zone — printed, never assumed. Its four lanes are Sky (daylight, twilight, dark), Aurora (the oval's strength each hour), Cloud and Moon; the best window is the run of hours framed in green.

### Cloud, by layer

Low and medium cloud is a wall; a thin high veil dims. The forecast is MET Norway's, hourly for two days then six-hourly, and the card names the hour it read. No forecast means the verdict assumes clear and says so.

### The Moon is a discount, not a veto

A full Moon high in the sky washes out faint aurora and does nothing to a G3 curtain — the October 2024 G4 storm was photographed across Europe and North America under a first-quarter Moon. The Moon factor bottoms at half, never zero.

### Ground darkness

The sky tile is the sky brightness of the ground you stand on, from this site's [light pollution map](https://startrailstacker.com/light-pollution-map/) (2 979 measured SQM readings behind its calibration). A 5° arc is invisible from a city park and obvious from a dark field 40 km north — the map finds that field. The place pages name three sites a photographer would drive to, each with its measured ground darkness and its own verdict; their coordinates are approximate: a viewpoint, a shore, a car park.

### Solar wind: the next hour

The oval brightens when the solar wind's magnetic field points south (**Bz** negative) and blows fast. NOAA propagates the L1 measurement to Earth; that is 30–60 minutes of warning before Kp catches up. Sustained Bz below −5 nT with speed above 500 km/s is the classic loading signature.

### Four horizons, honestly

The grid speaks for the next 90 minutes; the geospace model for the next hour; the forecaster's 3-day Kp for tonight and two more; the 27-day outlook for a trip. Each hour on the strip says which one it used.

### What OVATION is

NOAA's Oval Variation, Assessment, Tracking, Intensity and Online Nowcasting model turns the solar wind measured at L1 into a probability of aurora over each one-degree cell, 30–90 minutes ahead, every five minutes. It is the best short-term picture there is, and it is a probability of aurora **overhead** — these pages add the horizon geometry so they answer for places under the oval's edge and well south of it. The glow is NOAA OVATION, sampled between cells the same way the verdict samples it; the dashed line is the viewline for tonight's forecast Kp.

### What the dashed line is

The viewline: the magnetic latitude the oval's edge reaches at the night's forecast Kp, from NOAA's table (Kp 5 → 56°, Kp 7 → 52°, Kp 9 → 48°). Aurora can be seen on the horizon from up to ~1000 km further toward the equator than the line.

### Now versus tonight

The grid is now. The 3-day forecast is the forecaster's Kp in three-hour bins; "tonight" on the strip is the largest of the bins over your dark hours, and the Kp view quotes the forecaster's own sentence about why.

### Hemispheric power

Gigawatts deposited into each hemisphere by precipitating particles: the oval's total brightness. Under 20 GW the aurora is a camera-only grey arc; over 100 GW it is a storm you photograph at 1–2 s.

### The 27-day outlook

The Sun rotates in ~27 days, so a coronal hole that gave a storm last month tends to give one again. The Kp view's 27-day chart is NOAA's largest daily Kp; the bars drawn bright are days that reach your pin.

### Three hours, thirteen stations, one number

Kp is derived from the K index at thirteen observatories between 44° and 60° magnetic latitude, each rating the largest deviation of its magnetometer over a three-hour UTC window on a quasi-logarithmic 0–9 scale — a range index, not an average. The planetary value is the mean of the thirteen standardised K values, in thirds: 4−, 4o, 4+ are 3.67, 4.00, 4.33.

### Estimate, observed, final

The Kp chip is a one-minute *estimate* from a subset of stations; the seven-day strip is NOAA's observed three-hour value from eight of them; the German Research Centre for Geosciences in Potsdam computes the official Kp from all thirteen a day or two later (its feed cannot be read from a browser, so it is not shown). On a quiet day they agree to a third; in a storm the estimate can run a full step high or low.

### Why "Kp 5" and no aurora both happen

A three-hour average can be 5 because of a twenty-minute substorm at 01:00 UTC that was over before your sky got dark. Kp says how much energy went in; it says nothing about **when** in the window or **where** on the oval. That is what the OVATION grid and the solar wind are for.

### How the Kp table is made

NOAA's rule of thumb: the geomagnetic latitude the oval's equatorward edge reaches at each Kp. That column is NOAA's own, from [Tips on viewing the aurora](https://www.spaceweather.gov/content/tips-viewing-aurora). The two city columns come from the model behind every "If Kp N happens" on these pages (the oval's band in AACGM-v2 magnetic latitude and the height of its light): each city appears in the row where the model first shows the aurora on its horizon, and again where it first puts it overhead. The marked row is where the model first puts the aurora overhead at your pin, or, if it never does, where it first shows on your horizon.

Latitude decides it — magnetic latitude. The oval is a ring around the magnetic pole, which sits over Canada's Arctic islands, so Europe and the eastern United States are magnetically further south than their maps suggest and western Canada further north. Kp moves the ring's edge; it does not move you. Kp 9 is the top of the scale, not of the storm: red aurora, which the model leaves out, has been photographed from Catalonia at Kp 8+ on 10 October 2024, and from Puglia and Florida at Kp 9 on 10 May 2024.

### The G scale

NOAA's storm scale is Kp renamed: G1 is Kp 5, G2 Kp 6, G3 Kp 7, G4 Kp 8, G5 Kp 9. NOAA rates it G1 (minor, Kp 5) to G5 (extreme, Kp 9). The scale and its effects are on [NOAA's space weather scales](https://www.spaceweather.gov/noaa-scales-explanation). The 10–11 May 2024 storm reached Kp 9 (G5); the 11–12 November 2025 storm was a G4. [Whether one is in effect now is here.](https://startrailstacker.com/geomagnetic-storm/)

### Forecast Kp is a forecaster's judgement

The three-day table is written by a human at SWPC three times a day from coronal-hole and CME timing, and they publish their rationale in a sentence. The Kp view quotes that sentence verbatim, because "Kp 5 expected" and "Kp 5 expected if the CME arrives on time" are different nights.

### What to watch instead, for the next hour

Bz and speed in the solar wind at Earth. When Bz turns sharply south and stays there, the oval brightens within an hour, whatever Kp was at the last three-hour mark. The Tonight and Map views show both.

### What makes one

A geomagnetic storm is a disturbance of Earth's magnetic field driven by the solar wind. A coronal mass ejection — a billion tonnes of plasma thrown off the Sun — arrives one to three days after it leaves, and if its magnetic field points south when it hits, it couples to Earth's and the storm begins. Fast streams from coronal holes give smaller, more predictable storms that recur every 27 days as the hole rotates back.

### Watch, warning, alert

SWPC issues a **watch** when a CME is on its way (days ahead, by level), a **warning** when the field is expected to reach a Kp within hours, and an **alert** when it has. The storm view quotes the latest of these and names which.

### The reference nights

**10–11 May 2024**: G5, Kp 9, the strongest storm since 2003; aurora photographed from Florida, Spain and Mexico, red overhead across the northern United States and Europe. **11–12 November 2025**: G4, with aurora reported from the southern United States and southern Europe. **10–11 October 2024**: G4, photographed under a first-quarter Moon — the night that shows the Moon is a discount, not a veto.

### Why a storm at noon is a wasted storm

The oval brightens on the night side of Earth. A G3 that peaks at 14:00 your time can be over by dusk, and Europe and America rarely share a storm's best hour. The Tonight view times the storm against your dark hours; the storm view only says whether one exists.

### What it does to your gear

Nothing to a camera. GPS on your phone may wander by tens of metres during G3+; a compass app is fine (the field's direction moves by fractions of a degree, not by the ten degrees the photographs suggest).

### Solar cycle 25

The cycle peaked in 2024–25; the declining phase that follows has historically given the largest storms (the great storms of 2003 came three years after maximum). The 27-day outlook is the near term; the years 2026–28 are the medium term.

## The camera's starting settings

NOAA's hemispheric power measures activity across the hemisphere, not brightness at your pin. The exposure starting points do not guarantee a sighting; check the local viewing window and sky, then adjust a test photo. Bright, moving aurora smears at anything over about 4 s: open the aperture or raise ISO rather than lengthen the shutter. [The photography guide](https://startrailstacker.com/how-to-photograph-the-northern-lights/) goes further, and the [planner](https://startrailstacker.com/star-trail-planner/) turns the settings into a sequence.

### Can I see the northern lights tonight?

It depends on four things at your location: whether the aurora oval reaches your horizon (NOAA's OVATION grid now, the Kp forecast for later), whether it is dark enough (the Sun below −6°, fully dark below −18°), whether low cloud covers the dark hours, and how much Moon is up. The card on this page computes all four for your pin and gives the hours they line up.

### What Kp do I need to see the aurora?

It is set by your magnetic latitude, not your map latitude. In the model these pages use, the aurora is overhead from about Kp 0–1 in Tromsø, Fairbanks and Yellowknife, Kp 2–3 in Reykjavík, Rovaniemi and Anchorage, Kp 4–5 on the Canadian prairies and in Oslo, Stockholm and Shetland, Kp 6–7 in Inverness, Edinburgh, Copenhagen, Seattle and Toronto, and Kp 8–9 in Chicago, Berlin, Warsaw, Boston and New York. London, Paris and Washington DC sit just past the Kp 9 edge: the model puts the green aurora in their northern sky, not overhead. The strongest storms run past Kp 9, the top of the scale: on 10–11 May 2024 red aurora was seen overhead across much of Europe and photographed as far south as Spain, Italy and Florida. The Kp index page lists the cities at each Kp and gives the Kp for your own pin, including where it first shows on your horizon.

### Why does the page say 0 % overhead but still tell me to look north?

OVATION's number is the chance of aurora directly overhead in your one-degree cell. Aurora sits about 110 km up, so a bright arc 600 km toward the pole still stands about 7° above your horizon. The page walks toward the magnetic pole and reports the best cell it finds, with its elevation and bearing.

### Does the Moon ruin the northern lights?

It dims faint aurora and does little to a strong display: the 10–11 October 2024 G4 storm was photographed under a first-quarter Moon. The verdict treats the Moon as a discount that bottoms at half, never as a veto.

### Where does the cloud forecast come from?

MET Norway's Locationforecast (CC BY 4.0), hourly for two days and six-hourly after, read by your browser for your pin rounded to two decimals. Low and medium cloud are treated as a wall; a high veil as a dimmer.

### Is anything about my location uploaded?

The pin is kept in your address bar and your browser's local storage. It is sent, rounded, to MET Norway to fetch the cloud forecast, and nowhere else. There is no account. The aurora grid is asked first of this site's own copy at /api/aurora/ovation and of NOAA if that copy fails; neither request carries your pin.

## Sources and privacy

The aurora grid is asked first of this site's own copy at `/api/aurora/ovation`, refreshed from NOAA every five minutes, and of NOAA directly if that copy is missing or old. Everything else is read by your browser directly from [NOAA SWPC](https://www.spaceweather.gov/) (public domain): the 1-minute estimated Kp, the geospace model's hourly prediction, the 3-day and 27-day forecasts, the propagated solar wind, hemispheric power, NOAA scales and alerts.

Cloud and temperature: [MET Norway Locationforecast](https://api.met.no/) (CC BY 4.0), which receives your pin rounded to two decimals — the only place it goes. Ground darkness: this site's [light pollution atlas](https://startrailstacker.com/light-pollution-map/how-it-works/). Magnetic latitude: AACGM-v2 at 110 km (IGRF-14). Times are shown in the pin's own zone from an offline table. Coastlines on the disc: Natural Earth.

The pin stays in your browser (the address bar and local storage); there is no account and nothing is uploaded. The separate [aurora alerts](https://startrailstacker.com/aurora-alerts/) ask for your address and location only if you choose to subscribe. NOAA's own aurora pictures are at [spaceweather.gov](https://www.spaceweather.gov/communities/aurora-dashboard-experimental); these pages draw their own from the same grid so a tap can read the value under it.

---

This article is a text copy of [How the aurora forecast works](https://startrailstacker.com/aurora-forecast/how-it-works/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
