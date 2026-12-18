# Reference Build: 1961–2026 Full Archive

Current reference files, built with SGE (`sge/build.sh`, one array task per file). Every task finished with `exit code 0`.

| File | stone version | Built | Log |
| --- | --- | --- | --- |
| `metno_ngcd_daily_0606_v1.nc` | 0.2.1 | 18 Dec 2026 (~32 min) | `build_0606_20261218T0943.log` |
| `metno_ngcd_daily_1818_v1.nc` | 0.2.0 | 16 Dec 2026 | `build_1818_20261216T1624.log` |

* **Output folder:** `/lustre/storeB/project/metkl/klinogrid/wg_daily_observations/` (logs in `logs/`)
* **Time axis:** `1961-01-01T00:00:00` → `2026-07-31T00:00:00` (23,953 steps of 24 h; 0 missing input files)
* **Input:** NGCD station files `case_20260812/ngcd_v2609`, only `dqc = 0`, every provider (`prid`)
* **WeatherGenerator dates** (with the NORA3 0606/1818 Zarr stores, 1961-01-02 → 2026-10-31): `start_date` ≥ `1961-01-02T00:00`, `end_date` ≤ `2026-07-29T00:00`

## Build Summary

| Metric | `0606` (`t2m`, `tp`) | `1818` (`mx2t`, `mn2t`) |
| --- | --- | --- |
| **Station IDs → Locations** | 8,666 → 5,471 (2,485 merged) | 5,706 → 2,492 (1,924 merged) |
| **Outside Grid / Sea → Land** | 59 / 121 | 40 / 109 |
| **Shifts > 1 km** | 29 | 11 |
| **Values Written** | `t2m`: 22,383,133 (2,877 stn)<br>`tp`: 47,351,290 (4,730 stn) | `mx2t`: 21,114,996 (2,476 stn)<br>`mn2t`: 21,112,968 (2,482 stn) |
| **Mean ± SD** | `t2m`: 277.779 ± 8.964 K<br>`tp`: 2.186 ± 5.011 kg m⁻² | `mx2t`: 281.521 ± 9.521 K<br>`mn2t`: 274.163 ± 9.184 K |
| **QC Rejected (`dqc ≠ 0`)** | `t2m`: 52,658 (0.2 %)<br>`tp`: 1,649,856 (3.4 %) | `mx2t`: 27,666 (0.1 %)<br>`mn2t`: 33,193 (0.2 %) |
| **Provider Rejected (`prid`)** | 0 | 0 |
| **Replaced by Higher Priority** | `t2m`: 1,483; `tp`: see log ¹ | `mx2t`: 0; `mn2t`: 0 |
| **Dropped (Far Position > 5 km)** | `t2m`: 1,575; `tp`: see log ¹ | `mx2t`: 804; `mn2t`: 805 |

¹ `tp` wrote the same 47,351,290 values as in the 16 Dec build (628 replaced, 1,529 dropped then); the 18 Dec counts are in `build_0606_20261218T0943.log` (`grep "tp:"`).

**Reading the table**
* **Locations < station IDs**: the same site often appears under several IDs (Frost `METSN` for Swedish/Finnish stations, `FMI`/`SMHI`, ECA&D; ECA&D also gives `TX` and `TN` of one station different IDs). IDs within 1 km and 50 m are merged, priority METSN > FMI > SMHI > ECA (see [[Definitions and Rules]]).
* **Replaced by higher priority**: days on which two merged IDs both had a value; the higher-priority value is kept. For `t2m` these are mostly a Frost/FMI value next to an ECA&D or calendar-mean value of the same site (0.007 % of the values).
* **Outside grid**: ECA&D stations in Kaliningrad, Lithuania, Latvia, north-east Poland and western Russia, beyond the NORA3 domain: NaN geoinfo, dropped by WeatherGenerator.

## `t2m`: What the Values Are

NGCD's `TG` file of day D holds, per station, one daily mean temperature:

| Share of `t2m` values | NGCD `prid` | Sources | Period |
| --- | --- | --- | --- |
| ~30 % | 1, 2, 11, 21 | Frost `TAMRR`, `TAMRR_06to06` (Frost, FMI, SMHI hourly data) | D−1 06 UTC → D 06 UTC (exact `0606` day) |
| ~70 % | 4, 5, 12, 13, 22, 31–34 | Frost/FMI `TAM`, `TAM_00to00`, ECA&D `TG` | calendar day **D−1** (D−1 00 UTC → D 00 UTC) |

The calendar means are NGCD's own approximation of the 06→06 day: they cover 18 of its 24 hours and are 6 h early. `stone` uses them all, as NGCD does (the `t2m` `comment` attribute says so). Some ECA&D `TG` are not strictly 00→00 means either (e.g. Sweden `TG6`, a weighted mean of fixed hours; Finland `TG15`, a mean of 8 observations).

## History: the 16 Dec `0606` Build (stone 0.2.0)

The first full `0606` build kept only `t2m` from `prid` 1, 2, 11, 21 (the exact 06→06 means). That rejected **15,820,791 of 22,438,883 `TG` lines (70.5 %)** as `provider rejected`, all of them with `dqc = 0`: good values, excluded only because their day is the calendar day D−1. The result was 6,565,344 `t2m` values at 1,339 stations (mean 277.554 ± 8.222 K).

Decision (18 Dec 2026): use every `TG` provider, as for `RR`, `TX` and `TN`. stone 0.2.1 (patch `0003`) removed the filter; the rebuilt `t2m` has 3.4 times the values and 2.1 times the stations, and its mean moved by only +0.2 K. The larger spread (8.96 vs 8.22 K) comes from the added inland Swedish and Finnish stations.

## Next Steps / Backlog

* WeatherGenerator stream configs for `0606` and `1818` next to the NORA3 streams (a chosen subset of the 63 geoinfo fields, `drop_empty_rows: true`).
* First short WG training run on `0606` (NORA3 input → station target).
* Later: `0000` (calendar day) file, more variables from CASE hourly files (wind, humidity, pressure), a training-period `stats_file` for normalisation.
