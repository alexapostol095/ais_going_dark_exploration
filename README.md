# Where Fishing Vessels Go Dark

A descriptive OSINT study of AIS disabling on the high seas, where, how, and by which
fleets large fishing vessels switch off their transponders and vanish from tracking.

Large vessels broadcast their position over AIS (Automatic Identification System) so they
don't collide. But AIS can be switched off, and when a fishing vessel goes dark for hours or
days in the open ocean it can conceal illegal fishing, unauthorised entry into another
country's waters, or at-sea transshipment. This notebook characterises that phenomenon from
open data. It is descriptive, mapping and summarizing the behaviour.

Everything lives in a single notebook: [`ais_going_dark_exploration.ipynb`](ais_going_dark_exploration.ipynb).

## Data

- **AIS-disabling events** — Welch et al. (2022), *"Hot spots of unseen fishing vessels,"*
  Science Advances, published openly by Global Fishing Watch.
  Source: <https://github.com/GlobalFishingWatch/AIS-disabling-high-seas> (`data/disabling_events.zip`).
  **55,368 events across 5,269 vessels, 2017–2019.** Each row is one gap: a vessel of a known
  class and flag that stopped transmitting at a start position/time and resumed at an end
  position/time, `gap_hours` later.
- **Coastlines** — Natural Earth 110m land, from the
  [`nvkelso/natural-earth-vector`](https://github.com/nvkelso/natural-earth-vector) mirror,
  used only as a basemap for the hotspot map.

Both are loaded directly from their raw URLs.

## What the notebook does

1. **What's in the data** — the fleets, flags, and gap durations involved; events normalised
   by the number of vessels behind them; vessel-level concentration (a Lorenz curve) and a
   flag × gear composition heatmap.
2. **Where vessels go dark** — unsupervised spatial clustering of event start positions
   (DBSCAN with a haversine/great-circle metric) to surface disabling hotspots, characterised
   by their flag and gear *mix*, and plotted on a world map.
3. **How they go dark** — duration, distance from shore, and distance travelled while dark
   (loitering vs. transiting), broken down by fleet, plus the monthly time series.
4. **Which disappearances stand out** — an unsupervised anomaly score (IsolationForest) over
   duration, remoteness, and distance travelled, to triage the extreme tail.
5. **Limitations** — stated plainly (see below).

## Selected findings

- Disabling is dominated by a few distant-water fleets: squid jiggers and drifting longliners
  lead by event count, and Chinese- and Taiwanese-flagged vessels are about **half** of all events.
- Most gaps last ~a day (**median ≈ 23 h**) with a long tail running to months.
- It's a **minority-of-vessels** story: the top 5% of vessels account for **38%** of events and
  the top 10% for **54%**. In aggregate, vessels spent roughly **635 vessel-years** off the grid.
- Clustering (eps ≈ 150 km) finds **27 hotspots** but leaves **49%** of events scattered — real
  concentration, but only partial. The largest hotspot (Argentine shelf) is a genuinely *mixed*
  ground (trawlers ≈ 53%, squid ≈ 42%), while the NW Pacific and Peru grounds are near-single-gear.
- Fleets behave differently: squid jiggers and trawlers loiter roughly in place, whereas tuna
  purse seiners have the longest gaps *and* travel ~hundreds of km while dark. About **44%** of
  events are near-stationary loitering (<1 kn implied speed).

(Numbers are what the notebook prints on the current data; re-running reproduces them.)

## Limitations

- **Model-derived, not observed.** Events are inferred gaps the authors judged unlikely to be
  reception artefacts — not confirmed switch-offs. Intent is not in this data.
- **Reception confounding.** Regions with sparse satellite/receiver coverage produce more
  apparent gaps regardless of behaviour; hotspots partly track reception and effort density.
- **Construction floors.** Gaps shorter than 12 h and closer than ~90 km to shore are excluded,
  so this is a study of *long, high-seas* disabling, not of all AIS dropouts.
