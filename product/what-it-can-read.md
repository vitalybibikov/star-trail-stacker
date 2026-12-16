# What it can read, and what has actually been through it

> **Star Trail Stacker** · original page: [startrailstacker.com/what-it-can-read/](https://startrailstacker.com/what-it-can-read/) · synced 2026-12-16
>
> Every file type Star Trail Stacker accepts, what it does with each, and which of them a real file has been through rather than only a test file.

Choose the mode first: photo modes take ordinary images, several modes take supported camera RAW, Deep sky
and Comet take scientific FITS under strict conditions, and Planetary takes the SER and AVI types listed below.
No file is accepted just because its name looks familiar.

On this page

1. [Why the column exists](#why-the-column)
2. [Every file type](#table)
3. [Cameras measured on](#cameras)
4. [Lenses](#lens-database)
5. [What it writes](#writes)
6. [What it refuses](#refusals)

[**JPEG · PNG · TIFF · WebP**Rendered pictures](#format-jpeg)
[**Camera RAW**Named cameras and encodings](#format-dng)
[**FITS**Scientific image conditions](#format-fits)
[**SER · AVI**Supported planetary families](#format-ser)
[**MP4 · MOV**Browser decoder conditions](#format-video)

![Diagram: RAW, raster, FITS and SER families all read on your own device](https://startrailstacker.com/assets/img/diagram/formats.svg)

Every family is inspected on your own device; the tables separate what works now from a broader compatibility promise.

## Formats by mode

Accepted inputs in the current product. Detailed conditions and named refusals follow below.

| Mode | Accepted now | Important limit |
| --- | --- | --- |
| Star trails | JPEG, PNG, TIFF, WebP and supported camera RAW | One sequence of a single kind; named RAW encodings are refused rather than guessed. |
| Star trails, several nights | A folder of folders, one night per folder | The nights run one after another; a phone or tablet does one night at a time. |
| Nightscape | Ordinary pictures and supported camera RAW | A fixed tripod and an explicit sky/ground region are required. |
| Nightscape, another photo | One more picture for the ground: camera RAW, TIFF, JPEG or PNG, or a frame of the same night | It is lined up on the ground and skyline; a photo too different from the night is refused by name. |
| Panorama | Two to six finished Nightscape panels, left to right | Kept on your device for up to 7 days until you save the panorama; never uploaded. |
| Deep sky | Ordinary pictures, supported camera RAW and FITS Lights | A FITS Light must be linear data: mono, labelled R/G/B planes, or a colour mosaic whose header names its Bayer pattern, as smart telescopes save them. |
| Comet | JPEG, PNG, TIFF, WebP and FITS you confirm is calibrated linear data | Camera RAW and calibration roles are not accepted in Comet yet. |
| Calibration lab | Governed RAW calibration frames and the named master-frame path | Roles and compatible groups are explicit; filenames never assign a role. |
| Planetary | Uncompressed SER, bounded AVI/DIB and AVI/MJPEG, and MP4/MOV with one H.264 or HEVC video track | MP4/MOV is decoded by the browser (HEVC only where it has the decoder); fragmented MP4, WebM, AV1, VP9 and 10-bit video are refused by name. |

## Why there is a column for that at all

A support list is easy to write and easy to be wrong about. Code that accepts a file extension is not the same
thing as a file of that kind having been read, and the gap between the two is where people lose an evening.
So every row below says which of three things is true:

- **A real file.** Something photographed by an instrument outside this project, with a licence
  and a source, has been through this path and the result was checked.
- **A test file.** We build the file ourselves, on every run of our tests, and read it
  back. That catches a decoder that breaks; it cannot catch a camera that writes something we did not imagine.
- **Never run.** The code accepts it and nothing has ever been read. It may work. Nobody here
  knows. This shrank on 2026-08-19 when a real Sony ARW night was first read, and again as camera-created CR2,
  CR3, NEF, ORF, RW2 and PEF files were; no container this page accepts is left in it.

## Every file type, and what has been through it

Read from the code that accepts these files and from the real and test files that have been through it.

| You give it | What happens | Verified on |
| --- | --- | --- |
| JPEG | Decoded by the browser, then treated as 8-bit samples. | **A real file.** Ten all-sky frames from Yebes Observatory (2021, credited), and single frames from a Nikon D300, a Canon EOS 5D Mark II and a Samsung NX1000, all under Creative Commons licences. Fixtures as well, on every test run. |
| PNG | Decoded by this site's own reader, 8 and 16 bit. | **A real file.** The 925 tiles of an independently published streak corpus. Fixtures as well, on every test run. |
| TIFF | Decoded by this site's own reader. | **A test file**, on every test run, in a real browser. |
| WebP | Decoded by the browser. | **A test file**, on every test run, in a real browser. Measured to cost 8.6% of registration accuracy against a lossless source, which is the reason to prefer one. |
| DNG | LibRaw compiled to WebAssembly, 845 KB, fetched only when a RAW file is actually dropped. The mosaic is kept rather than demosaiced. A phone writes no preview the tool can read, so each frame is looked at from its own sensor data before the stack, which reads the file twice. | **Real phone sequences, stacked.** Three night runs of 50 frames each from a realme 12+ 5G phone on a tripod, at 30 and 20 seconds a frame, stack whole in Star trails in Chromium, Firefox and WebKit at the full 4096×3072 mosaic, turned upright as the phone recorded them. The three browsers compute the same pixels. In Deep sky, all 50 Lights of one run register and integrate in all three browsers. An 8-frame burst from a Nexus 6P stacks in Star trails; Deep sky refuses it, because its 0.1-second frames hold too few stars to register. These are phone DNGs, a 10-bit colour mosaic, not the DNG a camera body writes: five of those, from a Leica M9, a Pentax K-7, a Ricoh GR, a Samsung GX10 and a Blackmagic URSA 4K, have only bounded Node pixel proof, one file at a time. The phone's own lens-shading correction, the four gain maps each of these files carries, is applied to every frame before anything else reads it. It lifts a corner of a frame from 28–43% of the sky the centre records to 53–79%, so the corners are brighter but not flat. Test files we build still cover the exact black level a Canon EOS R6 Mark III reports, the Fujifilm case where black is zero and so is every per-channel value, and a 6×6 X-Trans array. A phone’s linear DNG, the kind Samsung Expert RAW and Apple ProRAW write, is read too: real files from a Galaxy S22 Ultra, a Galaxy S21 Ultra and an iPhone 12 Pro finish whole six-frame Star trails and Nightscape nights in our test runner, with grey within 1.5% of each phone’s own preview. A DNG compressed with JPEG XL is refused by name, and so are darks or flats on a linear night. The frames are [“MobilTelesco: A Smartphone based Astrophotography Dataset”](https://zenodo.org/records/15846941) by Shantanusinh Parmar (2025), via Zenodo, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), and the [HDR+ Burst Photography Dataset](https://hdrplusdata.org/dataset.html) by Samuel W. Hasinoff and colleagues at Google (SIGGRAPH Asia 2016), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). |
| ARW (Sony) | Recognised as a RAW container before TIFF — the order matters, because it is a valid TIFF at the byte level and a TIFF decoder would happily stack a night of thumbnails without an error. Then handed to LibRaw. | **A real file, and three tracked nights.** Frames from one night with a Sony A7C (ILCE-7C), a genuine 15-second night sequence at ISO 5000 on a 24 mm f/1.4, every one decoded to its full 6024×4024 mosaic with no error — a body in no other corpus here. Three tracked Sony nights register every Light and integrate in Deep sky: twelve 177 s Lights of the Milky Way from an A7R, twelve 297 s Lights of M42 from an A1 on a guided telescope, and sixteen 30 s Lights of M8 and M20 from a 61-megapixel A7R IV, at the half-size 3681×2460, 4330×2892 and 4784×3188 a browser admits. The A7R night's own 24 bias frames, 18 darks and 16 flats calibrate it, although its flats were taken with the camera held another way and its lens records no aperture. With its 3 darks the A1 night needs 2.27 GB, and WebKit calibrates it as well as Chromium. Its twilight flats are refused by name, because the night has no bias or dark-flats to correct them with. Data: Wei-Hao Wang, used with his permission. |
| CR2, CR3, NEF | Recognised as RAW containers before TIFF, the same way, and handed to the same LibRaw build. A dark counts as the Lights' exposure when it is within 2% of it, as a camera's bulb timer records it. A photosite the flats never lit, such as a masked strip inside the frame a camera declares, is left as the Light recorded it rather than divided by an empty flat, and the result says how many there were. | **Real matrix, and whole nights.** Camera-created CC0 CR2, CR3 and NEF files decode to finite non-empty pixel planes. Twenty-three 60 s Lights of Orion rising over the Mauna Kea observatories, from a Canon EOS 5D Mark II on a fixed tripod, stack whole in Star trails at the full 5634×3752 mosaic, with and without the night's own 22 darks. Bias frames from another 5D Mark II at ISO 1600 are refused by name against these ISO 800 Lights. This body's two focal-plane resolutions disagree by 1.5%, so its image scale is taken from its published 6.41 µm pixel pitch instead. The aircraft search now runs on its files: on this night it finds three lines and removes none, keeping the one that runs along the stars for review. The camera faced about 87° from the sky's pole; the image scale says such a frame turns at 0.05× the sidereal rate, as these stars do, so that slow turn about an axis far outside the frame is taken as the sky's and the trails' gaps are filled about it. Three tracked Nikon nights register every Light and integrate in Deep sky: nine 305 s Lights of the Milky Way and twenty 183 s Lights of the California Nebula from a 36-megapixel D800, and ten 180 s Lights of Scorpius from a D810A, at the half-size 3689×2490 and 3690×2464 a browser admits. Each night's own bias frames and darks calibrate it, and the first night's flats as well. In Firefox and WebKit the 5D Mark II night in Star trails and the D810A night in Deep sky give the same pixels as in Chromium. Data: Wei-Hao Wang, used with his permission. |
| RAF (Fujifilm) | Recognised as a RAW container before TIFF and handed to the same LibRaw build. The capture time, exposure, focal length and sensor size are read from the camera's own JPEG inside the file, so a GFX on a lens has a measured image scale. A medium-format GFX is read like any other Bayer camera: whether a night fits is decided by the browser's memory budget, not by the camera's name. A GFX100S records the full 16-bit range, so its colour balance lowers all three channels together rather than clipping its brightest stars. | **Two whole GFX nights.** Twenty 240 s Lights of Orion and eighteen of the winter Milky Way from a Fujifilm GFX 50R on a tracking mount each register and integrate in Deep sky in Chromium, Firefox and WebKit, at the half-size 4140×3104 a browser admits of its 8280×6208 mosaic, and the three browsers compute the same pixels. Sixteen Lights of NGC 7000 from a 102-megapixel GFX100S on a guided telescope register 16 of 16 in Deep sky in Chromium and Firefox, at the half-size 5831×4373, and the two browsers compute the same pixels. WebKit cannot hold that night at half: it needs 2.98 GB where WebKit allows 2.5 GB. So it offers a quarter, each output pixel a 4×4 group of photosites averaged by colour: at 2915×2186 the night needs 1.16 GB and registers 16 of 16 in WebKit. With its own 13 darks the GFX 50R Orion night needs 2.47 GB, and Chromium and WebKit calibrate it, register 20 of 20 and compute the same pixels. With its darks the GFX100S night is refused at half: built photosite by photosite, its masters alone need 3.63 GB. At a quarter they are built in the 4×4 bin instead, and the night then needs 1.68 GB, and Chromium and WebKit calibrate it, register 16 of 16 and compute the same pixels. The only CC0 RAF, a legacy Fujifilm S5000, is still refused by name as `non_rectilinear_geometry` before pixel access. Data: Wei-Hao Wang, used with his permission. |
| ORF (Olympus, OM System) | Recognised from its own bytes before TIFF and handed to the same LibRaw build. The capture time, exposure and focal length are read from the file and the sensor size from the Olympus maker note, so the gap between frames and the image scale are measured rather than assumed. | **Real files, stacked.** Two camera-created CC0 pairs, from an Olympus E-M1 Mark II and an E-M10 Mark IV, each stack two frames at a time in Chromium, Firefox and WebKit at the full 5240×3912 and 5200×3904 mosaic. |
| RW2 (Panasonic) | Recognised from its own bytes before TIFF and handed to the same LibRaw build. The capture time and exposure are read from the file and the 35 mm equivalent from the camera's own embedded JPEG, so the gap between frames and the image scale are measured rather than assumed. | **Real files, stacked.** Two camera-created CC0 pairs, from a Panasonic Lumix GH5S and a Lumix S5 IIX, each stack two frames at a time in Chromium, Firefox and WebKit at the full 3704×2776 and 6008×4008 mosaic. |
| SRW (Samsung) | A big-endian TIFF container whose maker LibRaw reads, handed to the same LibRaw build. Three of its decoders cover the NX series: the uncompressed NX100, the NX300, and the 12- and 14-bit NX1 and NX500. | **Real files, whole nights in our test runner.** Seven CC0 files from an NX100, an NX300, an NX1 and an NX500 decode, and six-frame Star trails and Nightscape nights from the NX100, NX300 and NX500 finish. Browser runs of a Samsung night are still to come. |
| PEF (Pentax) | Plain TIFF at the byte level, told apart from a TIFF by the maker LibRaw reads, and handed to the same LibRaw build. Its capture time, exposure and 35 mm equivalent are ordinary EXIF, so the gap between frames and the image scale are measured. A camera on a telescope records no focal length, and the image scale is then left unknown rather than assumed. | **Real files, stacked, and a whole guided night.** Two camera-created CC0 pairs stack two frames at a time in Chromium, Firefox and WebKit: a Pentax K-3 Mark III at its full 6224×4160 mosaic, and a 36-megapixel K-1 Mark II at the half-size 3688×2466 its memory budget admits in a browser, binned from the real mosaic rather than read from a preview. One night from a Pentax 645Z on a guided telescope goes through whole. Twenty 300 s Lights of M42 and twenty of NGC 7822 each register 20 of 20 in Deep sky in Chromium, Firefox and WebKit, at the half-size 4192×3104 a browser admits of its 8384×6208 mosaic, and the three browsers compute the same pixels. Twenty 20 s Lights stack in Star trails in the same three browsers. The photographer logged an airplane in two of the NGC 7822 Lights: a plain Mean keeps both trails, at 11 and 23 times the stack's noise along their paths, and Automatic integration leaves neither above half the noise. With the night's own 45 bias frames, 5 darks and 25 flats the NGC 7822 Lights need 2.38 GB, and Chromium calibrates them and registers 20 of 20. The M42 Lights' darks are refused by name: two of the thirteen ran 356 s and 347 s against 300 s Lights. Data: Wei-Hao Wang, used with his permission. |
| FITS (deep sky and comet) | Read by this site's own reader, including 16 and 32 bit and the HIERARCH keyword convention. Colour subs from smart telescopes such as Seestar and DWARF stack without darks: see [smart telescope FITS](https://startrailstacker.com/registered-deep-sky/#smart-telescope). | **A real file.** Twelve exposures of NGC 2392 taken with EFOSC2 on the ESO 3.6 m at La Silla, from the public science archive. |
| SER (planetary) | Uncompressed mono, RGB, or BGR where the file says so, with an explicit region and reference frame. | **A real file.** A lunar capture from the PlanetarySystemStacker sample set. |
| AVI (planetary) | Bounded AVI/DIB and AVI/MJPEG paths only. The codec is declared and validated; nothing is downloaded to decode it. | **A test file, in a real browser.** Unsupported codecs, OpenDML and audio are refused by name. |
| MP4, MOV (planetary) | One H.264 or HEVC video track, decoded by the browser's own video decoder; HEVC only where the browser has one. Fragmented MP4, WebM, AV1, VP9 and 10-bit video are refused by name. | **A test file, in a real browser.** H.264 MP4 and MOV files and an HEVC MP4 are decoded in each browser that can. |

![The nine-row file format table, marking which formats a real file has been read through, which only a test file, and which never](https://startrailstacker.com/assets/guide-visuals/product-map/format-evidence-matrix.jpg)

**The table above as a picture.** Each row says whether a real file, a test file we build ourselves, or nothing has been through that path.

## Which cameras the aircraft search has actually been measured on

Reading a file and finding a trail in it are different claims. The trail search has been measured against
labels drawn by other people on frames from a **Nikon D300**, a **Canon EOS 5D Mark
II**, a **Samsung NX1000**, the Yebes all-sky camera, and the Sony and Nikon bodies behind
an independently published corpus of 4,649 frames.

That is five or six bodies, and it is not many. No trained model takes part in the search: the one once offered
as a second opinion has been removed from the app.

## Lenses

Distortion figures come from the Lensfun database, matched on the maker and model your files record. Rokinon,
Bower and Samyang are the same lenses under three names and are matched as one. If your lens is not in the
database the tool says so rather than guessing a correction — a wrong correction is worse than none, because
it moves every star by a measured-looking amount.

## What it writes, and the colour profile in each file

- **Star trails’ 16-bit TIFF** carries a colour profile: sRGB, Display P3, Adobe RGB (1998), or linear
  Rec.2020 made from the stacked data when your device has the memory for it.
- **Deep sky and Comet PNGs** carry their colour profile too.
- **Nightscape** writes sRGB; it has no colour-space choice.

With a RAW night, Star trails’ linear 16-bit TIFF and 32-bit FITS keep the colours of stars and lights that fall
outside sRGB, where an sRGB file has to clip them. The picture on screen and the PNG are exactly as before.

## What it refuses, and why a refusal is the good outcome

A tool that guesses when it does not know produces a picture that looks right and is wrong, and nothing
downstream can tell. These are refusals rather than failures, and each one names itself:

- **Frames of different sizes.** A stack combines pixel with pixel, so nothing is resampled
  behind your back. In Star trails a few photos of another size — at most a quarter of the night —
  are left out automatically, and the plan beside Start names them; a night split more evenly is stopped, with
  the odd files named.
- **A DNG compressed with JPEG XL.** The decoder cannot read that compression yet, and says so
  by name rather than guessing.
- **An aircraft search with no exposure and no scale.** On a star-trail frame a star *is*
  a streak, and only its predicted length separates the two. With neither number in the files, the search
  reports nothing and says why rather than deleting one of them at random.
- **A trail it cannot repair.** A mask is applied only where a neighbouring frame can supply the
  sky underneath. With no donor it leaves the trail alone, because a hole is worse than an aeroplane.
- **A colour-mosaic FITS that Deep sky cannot read:** a Bayer pattern other than RGGB, BGGR, GRBG or GBRG, an unreadable offset, or mosaic and decoded Lights in one stack. Named, with what to do instead.
- **Too few photos that line up for still stars.** A still sky needs enough frames that line up on
  the stars. With too few it says so, and the trail sky is still offered.
- **Another photo that does not fit the night.** A ground photo too different from the night, turned
  to another view for example, is refused by name rather than forced onto the skyline.

What comes out the other end, and which of the two files belongs in which program:
[taking the result into Lightroom, Photoshop or PixInsight](https://startrailstacker.com/into-lightroom-and-pixinsight/).

Every refusal it can put on your screen, and what each one means:
[what it refuses to do, and the words it uses](https://startrailstacker.com/what-it-refuses/).

## Try it on your own night

[Open the app](https://startrailstacker.com/app/)
Your photos are not uploaded and nothing is installed; the frames are read in your browser. Which browser matters less
than you might think, and the differences are listed: [which browsers it runs in](https://startrailstacker.com/browser-support/),
and [what that means on a Mac](https://startrailstacker.com/star-trails-on-mac/).

## Read on

- [What it refuses to do, and the words it uses](https://startrailstacker.com/what-it-refuses/)
- [Taking the result into Lightroom, Photoshop or PixInsight](https://startrailstacker.com/into-lightroom-and-pixinsight/)
- [Calibration masters, and the groups it will not mix](https://startrailstacker.com/calibration-masters/)
- [Your first star trail, from the night to the finished file](https://startrailstacker.com/your-first-star-trail/)
- [All guides — every article on this site](https://startrailstacker.com/guides/)

---

This article is a text copy of [What it can read, and what has actually been through it](https://startrailstacker.com/what-it-can-read/) on **[startrailstacker.com](https://startrailstacker.com/)**, the home of Star Trail Stacker: a browser-based stacker for star trails, nightscapes, deep sky, comets and planetary video. The page on the site is the current version. Open the [Studio](https://startrailstacker.com/app/) · all [guides](https://startrailstacker.com/guides/) · all [tools](https://startrailstacker.com/tools/).
