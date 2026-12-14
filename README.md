# Real-Time Public Transport Performance and Spatial Analysis in the Helsinki Region
 
An end-to-end analysis of HSL (Helsinki Region Transport) buses and trams using live
vehicle positions from the **High-Frequency Positioning (HFP)** feed, compared against the
published **GTFS** timetable.
 
The project answers five research questions:
 
1. Where do HSL vehicles operate?
2. How do vehicle speeds vary across routes?
3. Where do recurring delays occur?
4. How does public transport performance vary by time of day?
5. How does observed vehicle movement compare with scheduled services?
 
> **Status:** the full pipeline works end to end on a 5-minute capture (Sunday evening,
> 13 Dec 2026). Questions 1, 2 and 5 are answered for that window. Questions 3 and 4 need
> multi-day data and are implemented as working methods (see [Limitations](#limitations)).
 
---
 
## Key results (5-minute snapshot, 21:43-21:49 Helsinki time)
 
| | |
|---|---|
| Messages parsed / kept after cleaning | 198,129 / 129,596 |
| Vehicles / routes observed | 463 (387 buses, 76 trams) / 155 |
| Network covered | 2,200 occupied 250 m grid cells |
| Bus speed (median of route medians) | 23.2 km/h (routes range 13.6-43.0 km/h) |
| Tram speed (median of route medians) | 15.3 km/h (routes range 12.4-22.0 km/h) |
| Journeys matched to GTFS trips | 485 of 496 |
| Stop passages compared with timetable | 1,799 across 475 trips |
| On time (-60 s to +180 s) | 73% (18% late, 9% early), median +48 s |
| Observed / scheduled run time | 0.98 (median, 359 journeys) |
 
**Method validation:** lateness computed independently from GTFS agrees with HSL's own
delay field (`dl`) to a median difference of +1 s and a mean absolute difference of 10 s
(n = 1,762 stop passages).
 
### Figures
 
| Density | Route speeds |
|---|---|
| ![Density](docs/figures/q1_density_by_mode.png) | ![Speeds](docs/figures/q2_route_speeds.png) |
 
| Schedule adherence | Slowdown candidates |
|---|---|
| ![Adherence](docs/figures/q5_schedule_adherence.png) | ![Hotspots](docs/figures/q3_hotspots_static.png) |
 
### Interactive maps
 
Click a map to open it in your browser (hosted with GitHub Pages). Every map has a layer
switcher in the top right for the background (CARTO light/dark, Esri street/satellite), the
bus and tram layers, and an optional overlay of the GTFS route network.
 
| Map | Shows |
|---|---|
| [Observation density](https://asalezza.github.io/Real-Time-Public-Transport-Performance-and-Spatial-Analysis-in-the-Helsinki-Region/output/maps/q1_density_map.html) | Bus and tram observation density (switchable layers) |
| [Speed map](https://asalezza.github.io/Real-Time-Public-Transport-Performance-and-Spatial-Analysis-in-the-Helsinki-Region/output/maps/q2_speed_map.html) | Median moving speed per 250 m cell |
| [Slowdown candidates](https://asalezza.github.io/Real-Time-Public-Transport-Performance-and-Spatial-Analysis-in-the-Helsinki-Region/output/maps/q3_slowdown_hotspots.html) | Cells sized and coloured by share of slow observations; click a circle for details |
| [Stop adherence](https://asalezza.github.io/Real-Time-Public-Transport-Performance-and-Spatial-Analysis-in-the-Helsinki-Region/output/maps/q5_stop_adherence.html) | Median lateness at each stop (blue early, red late) |
 
The same files are in [`output/maps/`](output/maps/) if you prefer to download and open
them locally.
 
---
 
## Findings
 
All findings describe a single 5-minute Sunday-evening window and should be read as a
snapshot, not as typical service. Confidence is noted for each.
 
### Q1 - Where do vehicles operate?  *(confidence: high for this window)*
 
- Buses cover a far larger area (roughly 50 x 39 km) than trams (roughly 15 x 9 km), with
  the densest bus activity in the central Helsinki area and thinner radial and regional lines
  further out.
- Tram activity follows a compact, tightly connected network in the city centre with
  branches reaching outward, as expected for a tram system.
- The 463 observed vehicles on 155 routes produced observations in 2,200 distinct 250 m
  grid cells, so the snapshot covers most of the active network.
 
### Q2 - How do speeds vary across routes?  *(confidence: moderate)*
 
- Buses are faster than trams: the median of route medians is 23.2 km/h for buses and
  15.3 km/h for trams, and the median moving speed (above 5 km/h) is about 29.5 km/h for
  buses and 20.1 km/h for trams.
- Variation between routes is large. Bus routes range from 13.6 to 43.0 km/h, and tram
  routes from 12.4 to 22.0 km/h.
- The fastest routes (for example bus 641, 171 and 227) look like suburban or regional
  lines, while the slowest include trams 6, 9 and 10 and bus 80, which are consistent with
  dense central streets and frequent stops.
- *Caution:* a route's speed here reflects where its vehicles were during the 5 minutes
  (city centre versus motorway), so the ranking is indicative, not a full-route average.
 
### Q3 - Where do recurring delays occur?  *(confidence: low until multi-day data)*
 
- The median journey was about 55 s late. Routes running latest by the HFP delay field
  include bus 30 (about +5.5 min), 20, 37, 41 and 400 (each about +4 min or more).
- The strongest slowdown candidate cell had 75% slow observations from 3 vehicles, but on
  only one day, so no location can yet be called *recurring*.
- Removing dwell time (near stops, doors open, terminal layovers) matters: without it, the
  top "hotspots" were single parked vehicles, not congestion.
- *Caution:* some routes rest on only 3 or so journeys, so single late journeys can move a
  route's median.
 
### Q4 - How does performance vary by time of day?  *(not answerable yet)*
 
- All data falls within one local hour (about 21:45), so no time-of-day pattern can be
  claimed. In that hour, buses ran about 60 s late and trams about 30 s late at the median,
  and trams spent roughly twice as large a share of observed time not moving (about 43%
  versus about 22% for buses), consistent with frequent stops and signals.
- The code for hourly and period comparisons is complete and will produce results as soon
  as multi-day data is supplied.
 
### Q5 - Observed versus scheduled  *(confidence: good for this window)*
 
- 485 of 496 observed journeys (98%) were matched to a GTFS trip, giving 1,799 stop
  passages across 475 trips.
- 73% of passages were within the -60 s to +180 s on-time window, 18% were late and 9% early,
  with a median of +48 s. The distribution is right-skewed: late arrivals form a long tail,
  while early arrivals are rarer and closer to zero.
- The routes furthest behind schedule (bus 30, 37, 20, 63 and 400) are largely the same
  routes the HFP delay field flags in Q3. Two independent measures of lateness pointing to
  the same routes strengthens the result.
- Observed run time was 0.98 of scheduled (median), even though vehicles were typically
  about 48 s late. A reasonable *hypothesis*, not yet tested, is that much of the lateness is
  carried over from late starts or earlier in the trip rather than built up while running.
  Testing it needs delay measured at the first stop versus the last stop of each journey.
 
### Method findings
 
- **Delay sign matters.** HFP reports delay as positive when a vehicle is *ahead* of
  schedule. Flipping the sign and validating against GTFS (median difference +1 s, mean
  absolute difference 10 s) confirmed the convention. Getting it backwards would have
  reversed the conclusions.
- **Raw feeds contain many duplicates.** About a third of raw messages were duplicates,
  concentrated in the tram feed, so deduplicating on vehicle and timestamp is essential
  before computing speeds.
- **GPS jumps are real.** Implausible position jumps (some implying hundreds of km/h) have to
  be flagged before any speed statistic is trusted.
- **Congestion is not the same as being slow.** Vehicles at stops and terminals are slow by
  design, so slowdown analysis needs stop proximity, door status and layover filters.
 
### What would strengthen these findings
 
1. Several days of data including weekday morning and afternoon peaks (unlocks Q3 and Q4).
2. Delay measured separately at the start and end of journeys (tests the late-start
   hypothesis).
3. Speeds computed along route segments from GTFS shapes, so routes are compared on the
   same stretches of road.
 
---
 
## Data
 
| Source | Use |
|---|---|
| HSL HFP real-time feed (MQTT, `mqtt.hsl.fi`) | Vehicle positions, speed, delay, door status, journey identity |
| HSL GTFS static feed | Stops, routes, trips, stop times, shapes, calendars |
 
Both are HSL open data. Check HSL's open-data page for the current licence terms and
attribution requirements before reusing or redistributing them.
 
The raw HFP capture (about 109 MB) is **not** included in this repository because it exceeds
GitHub's file size limit. Place your own capture at
`hsl_vehicle_tracking/data/raw/hfp_vehicle_positions.jsonl`, one JSON message per line.
The GTFS feed is downloaded automatically on the first run and cached in
`hsl_vehicle_tracking/data/external/`.
 
---
 
## Method
 
1. **Load and clean.** Parse JSONL, keep buses and trams, remove duplicate messages (same
   vehicle and timestamp), drop invalid coordinates, convert to Europe/Helsinki local time.
2. **Trajectory reconstruction.** One trajectory = one vehicle on one journey with no gap
   longer than 10 s. Step distances come from projected coordinates (ETRS-TM35FIN, EPSG:3067);
   GPS jumps above 100 km/h are flagged and excluded.
3. **Speed (Q2).** Moving speed (above 5 km/h) and whole-journey speed (distance divided by
   elapsed time), aggregated per route with reliability thresholds.
4. **Delay and slowdowns (Q3).** Delay per journey, not per second. For spatial slowdowns,
   observations near stops (50 m), with doors open, or in terminal layovers (stationary for
   2 minutes or more) are excluded so that dwell time is not mistaken for congestion.
   Cells are ranked by share of slow observations, with vehicle, journey and day counts
   to show recurrence.
5. **Time of day (Q4).** Speed, share of time not moving, and lateness by local hour and
   by period (AM peak, midday, PM peak, evening, night), split weekday/weekend.
6. **Schedule comparison (Q5).** Each HFP journey is matched to a GTFS trip using route,
   direction, scheduled start time and service day, with no guessing from stop sequences.
   The first time a vehicle is within 40 m of a stop is compared with the scheduled time.
 
**Delay convention:** `late_s = -dl`, so a positive value always means *late*. (HFP reports
`dl` as positive when a vehicle is ahead of schedule.)
 
---
 
## How to run
 
```bash
pip install -r requirements.txt
```
 
**Notebook (recommended):** open `hsl_analysis.ipynb` in Jupyter and run all cells. In the
last cell, set the working folder to the directory that contains `hsl_vehicle_tracking/`:
 
```python
import os
os.chdir(r"C:\path\to\your\folder")
main()
```
 
**Script:**
 
```bash
python hsl_analysis.py
```
 
Outputs are written to `hsl_vehicle_tracking/outputs/`:
 
```
outputs/
├── figures/          PNG charts
├── maps/             interactive HTML maps
├── tables/           CSV result tables
└── key_findings.md   auto-generated summary of the headline numbers
```
 
Settings (grid size, speed thresholds, on-time window, map background) are at the top of
the notebook's configuration cell.
 
---
 
## Repository structure
 
```
.
├── hsl_analysis.ipynb      full analysis, run top to bottom
├── hsl_analysis.py         same code as a script
├── requirements.txt
├── docs/figures/           figures used in this README
└── output/                 generated results (maps, tables, figures)
```
 
---
 
## Limitations
 
- **Short capture window.** The data covers about 5 minutes on one Sunday evening. Speed
  and delay results describe that window, not typical service.
- **Q3 (recurring delays):** recurrence requires the same location to be slow on several
  days. With one day of data, hotspots are *candidates* only.
- **Q4 (time of day):** all data falls within one local hour, so no time-of-day trend can
  be shown yet.
- **Route rankings** depend on where each route's vehicles happened to be during the
  window (for example city centre versus motorway) and on small journey counts for some
  routes.
- **Arrival times** are approximated by the first observation within 40 m of a stop.
- **Scope:** buses and trams only; metro, trains and ferries are not analysed.
- The on-time window of -60 s to +180 s is an analyst's choice, configurable in the code.
 
## Roadmap
 
- [ ] Multi-day collection that includes weekday peaks, downsampled to one message every
      few seconds per vehicle
- [ ] Recurrence analysis across days (same cell slow on 2+ days, by multiple vehicles)
- [ ] Time-of-day and weekday/weekend comparison with enough data per hour
- [ ] Segment-level analysis along route shapes instead of a fixed grid
- [ ] Add metro and commuter trains
- [ ] Final report with indicators and conclusions
 
---
 
## Author
 
**Asal Ezzattalab** · [GitHub: asalezza](https://github.com/asalezza) · [asal.ezzattalab@aalto.fi](mailto:asal.ezzattalab@aalto.fi)
 
Data © HSL Helsinki Region Transport. Map tiles © CARTO, © OpenStreetMap contributors,
© Esri.
 
