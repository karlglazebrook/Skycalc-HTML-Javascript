# SkyCalc HTML — Browser Astronomical Calculator

A single-file HTML/JavaScript port of **John Thorstensen's** (Dartmouth College) classic `skycalc.c` astronomical calculator. Open `skycalc.html` in any modern browser — no server, no build step, no dependencies.

**▶ Live demo: <https://karlglazebrook.github.io/Skycalc-HTML-Javascript/>**

![Dark observatory theme with five tabs: Circumstances, Almanac, Planets, Hourly Airmass, Observability](https://raw.githubusercontent.com/karlglazebrook/Skycalc-HTML-Javascript/main/screenshot.png)

---

## Features

- **Circumstances** — Live display of pointing data: RA/Dec (input & precessed), hour angle, altitude, azimuth, airmass, parallactic angle, sun/moon status, barycentric corrections, galactic & ecliptic coordinates
- **Almanac** — Tonight's sunset, 6°/12°/18° twilight, midnight and night centre on a sky-coloured timeline; moonrise/set, phase with a Moon photo shaded to match; dark hours; a live countdown to the next event
- **Planets** — All 9 planets + Sun + Moon: RA, Dec, HA, altitude, azimuth, airmass
- **Hourly Airmass** — Hourly table through the observing night
- **Observability** — Seasonal new/full-moon table over a user-specified date range
- **Credits** — Attribution for the original `skycalc.c` and this port
- **▶ NOW mode** — Live 1-second update from system clock
- **Date & time pickers** — calendar pop-up, a clock pop-up with one-click jumps to tonight's twilights / night centre / moonrise-set and an hour grid, and ◀ ▶ buttons that step by a day or 30 min (hold to repeat)
- **DST box** — shows when daylight saving is in effect; tick/untick to override the site's rule
- **14 preset sites** — AAT (default), Kitt Peak, ESO, VLT, Palomar, Mauna Kea, Lick, and more
- **📍 My Location** — one click sets a custom site from your browser's geolocation
- **Custom site** — a live coordinate readout beside the site selector; click it to view/edit any site's latitude, longitude, elevation, timezone, and DST rule
- **Airmass colour-coding** — Green (excellent) → blue (good) → amber (marginal) → red (poor/below horizon)

---

## Usage

Download `skycalc.html` and open it in a browser. That's it.

**Object input** accepts any of these formats:
```
12 00 00       (h m s  or  d m s)
12:00:00
12.0           (decimal)
```

**Epoch** — input coordinates are interpreted as **J2000.0** by default. Note that `skycalc.c` defaults to **1950**, so to compare against the C program either enter 1950 here or set the C program's epoch (`e`) to 2000.

**Sites** — select from the dropdown or choose *Custom Site* to enter coordinates manually.

**Time** — click **▶ NOW** for live updating, or enter a date/time manually (type, use the arrow keys, or use the calendar / clock pop-ups and ◀ ▶ step buttons). The UT checkbox controls whether the entered time is Universal Time or local site time; the DST checkbox shows whether daylight saving is in effect and can be ticked or unticked to override the site's rule (click *auto* to go back).

---

## Architecture

The code is strictly separated into three layers inside a single HTML file:

| Layer | Lines | Contents |
|-------|-------|----------|
| **Math engine** | ~1460 | Direct JS port of `skycalc.c` — all ~50 astronomical functions. No DOM access. Embedded verbatim from `skycalc-math.js`. |
| **Compute API** | ~570 | Five pure functions (`computeCircumstances`, `computeAlmanac`, `computePlanets`, `computeHourly`, `computeObservability`) that translate app state into display-ready data objects. No DOM access. Embedded verbatim from `skycalc-compute.js`. |
| **UI layer** | ~600 | AppState, event handlers, render functions. Only this layer touches the DOM. |

This separation means the math **and** the compute layer can be validated independently, and the UI can be reskinned or ported to a different framework without touching the astronomy code.

The math engine and compute API live in the standalone files `skycalc-math.js` and `skycalc-compute.js`; **`./build.sh`** embeds them verbatim into `skycalc.html` (between `//<<<BEGIN…>>>` / `//<<<END…>>>` markers) so the app stays a single self-contained file. Edit the `.js` sources, then run `./build.sh`. A drift-guard test fails if `skycalc.html` is ever out of sync with the sources, so the embedded copies can't silently diverge.

---

## Validation

The JS math is validated against the compiled C binary. Run the test suite with:

```bash
./run-tests.sh
```

This runs 191 tests covering all function groups — Julian date, sidereal time, precession, alt/az/airmass, parallactic angle, sun, moon (position, rise/set, illumination), DST handling, galactic/ecliptic coordinates, barycentric corrections, planets, rise/set iterators, and almanac event-time rounding — using the reference output from the C program as the ground truth. This includes **end-to-end tests** that call the actual compute API (`computeCircumstances`, `computeAlmanac`, …) and compare whole results to the C binary, plus a **drift guard** that verifies the copies embedded in `skycalc.html` match the `skycalc-math.js` / `skycalc-compute.js` sources.

All tests pass with tight tolerances (≤ 0.001 hr for RA, ≤ 0.01° for angles, ≤ 1 s for time corrections).

---

## Observatory Sites

| Code | Observatory | Location |
|------|-------------|----------|
| **a** | **Anglo-Australian Tel., Siding Spring** *(default)* | NSW, Australia |
| k | Kitt Peak / MDM | Arizona, USA |
| s | Apache Point Observatory | New Mexico, USA |
| e | ESO La Silla | Chile |
| v | VLT Cerro Paranal | Chile |
| p | Palomar Observatory | California, USA |
| t | Cerro Tololo | Chile |
| h | Mt. Hopkins / MMT | Arizona, USA |
| o | McDonald Observatory | Texas, USA |
| b | Baltimore, MD | Maryland, USA |
| d | DAO Victoria | BC, Canada |
| m | Mauna Kea | Hawaii, USA |
| l | Lick Observatory | California, USA |
| r | Roque de los Muchachos | La Palma, Canary Islands |

---

## Original C Program

`skycalc.c` was written by **John Thorstensen**, Department of Physics and Astronomy, Dartmouth College. It has been widely used at observatories for decades. The JS port aims for numerical agreement with the C binary to within the display precision of the original program.

---

## Files

| File | Description |
|------|-------------|
| `skycalc.html` | The complete single-file web app |
| `index.html` | Tiny redirect to `skycalc.html`, so the GitHub Pages root URL opens the app |
| `skycalc-math.js` | Math engine — source for the embedded block in the HTML |
| `skycalc-compute.js` | Compute API — source for the embedded block in the HTML |
| `build.sh` | Re-embeds the two `.js` sources into `skycalc.html` |
| `skycalc.c` | Original C source by John Thorstensen |
| `run-tests.sh` | Test runner (requires macOS JavaScriptCore) |
| `CHANGES.md` | Version history |
| `PLAN.md` | Implementation plan and architecture notes |
| **`tests/`** | **Test suite and reference data** |
| `tests/skycalc-tests.js` | 191-test validation suite |
| `tests/TESTS.md` | Test structure and accuracy tolerances |
| `tests/c_input_s1.txt` … `c_input_s4.txt` | Scripted inputs used to drive the C binary for each scenario |
| `tests/c_output_s1.txt` … `c_output_s4.txt` | Captured C binary output — ground truth for all hardcoded values |
| `tests/test_input.txt` | Legacy scripted input (scenario 1) |

---

## License

MIT — see [LICENSE](LICENSE).

The `skycalc.c` included in this repository is Karl Glazebrook's personal modified version of Thorstensen's original, accumulated over many years of observatory use — including, for example, the addition of the Anglo-Australian Telescope site as the default. It was distributed freely by Thorstensen for academic and educational use.

---

## Development

This port was written collaboratively by **Karl Glazebrook** and **Claude Sonnet** (Anthropic's AI assistant). Claude performed the C→JS translation, wrote the test suite, designed the three-layer architecture, and built the HTML/CSS/JS UI. Karl provided domain guidance, validated the results, and directed the overall design.
