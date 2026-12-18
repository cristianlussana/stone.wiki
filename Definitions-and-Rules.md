# Definitions & Rules

## 1. Day Definitions & Output Files

Time windows align with the NORA3 daily Zarr archive. Each day `D` is stamped at `D 00:00 UTC` with a 24-hour regular step.

| File Tag | Time Window | Label | NetCDF Variables | Units | NGCD Source |
| --- | --- | --- | --- | --- | --- |
| `0606` | D−1 06 UTC → D 06 UTC | D | `t2m`, `tp` | `K`, `kg m-2` | `TG`, `RR` (all `prid`s) |
| `1818` | D−1 18 UTC → D 18 UTC | D | `mx2t`, `mn2t` | `K` | `TX`, `TN` (all `prid`s) |
| `0000` | Calendar day | D | — | — | *Deferred* |

*Temperatures are converted from °C to K (+ 273.15); missing values are `NaN`.*

*`t2m` in `0606` mixes two NGCD daily means: the exact 06→06 mean (`prid` 1, 2, 11, 21, ~30 % of the values) and, where a station has none, the calendar-day mean of D−1 (`prid` 4, 5, 12, 13, 22, 31–34, ~70 %), NGCD's own approximation of the 06→06 day (6 h shift). See [[Reference Build 1961–2026|Reference-Build-1961-2026]].*

## 2. Station Resolution & Geoinfo Rules (v0.2.1)

* **Quality Control:** Only observations with `dqc = 0` are accepted; `NA` values are skipped. No provider (`prid`) filter: every NGCD provider is used.
* **Main vs. Minority Position:** A station's fixed position is the `(lat, lon, elev)` reported on the most days.
  * Shift **1–5 km** from main position: warning logged (`position_shift`), values kept.
  * Shift **> 5 km** from main position: values from those days are dropped.
* **Duplicate Merging:** Station IDs within **1 km** and **50 m elevation** are merged into a single location via single-linkage clustering. This joins multi-provider records of the same site (e.g., Frost `METSN` + `SMHI`/`FMI` + `ECA`) and separate `ECA&D` source IDs (`SOUID`) for `TX` and `TN`.
  * **Priority Order:** `METSN > FMI > SMHI > ECA`. The highest-priority ID defines the location's ID and position, and supplies daily values first; lower-priority IDs only fill missing days.
* **Coastal Sea → Land Search:** If the nearest NORA3 grid cell is all sea (`FRAC_SEA = 1`), `stone` searches within **3 cells (~9 km)** for the nearest cell with `FRAC_SEA < 1`. If none exists (e.g., outer lighthouses like Svenska Högarna, Bogskär, Ulkokalla, Svinøy, Halten, Sklinna, Nordøyan, Myken), the station keeps its own sea cell (`sea_cell_no_land_near`).
* **Outside the Grid:** Stations outside the NORA3 domain (e.g., ECA&D sites in Kaliningrad, Lithuania, Latvia, NE Poland, W Russia) receive `NaN` for all 63 geoinfo fields and are automatically dropped by WeatherGenerator.

## 3. WeatherGenerator Integration Rules

* `type: station` uses `DataReaderSynop` (`src/weathergen/datasets/data_reader_synop.py`).
* **Every data variable is a channel** (computed as `float64` mean/stdev over the whole file unless `stats_file` is provided). String IDs are stored as the `station_id` coordinate, never as a data variable.
* **Padding Days:** WeatherGenerator never uses the first day or the last two days of the file. Always set WG's `start_date` to at least **1 day after** the file's first day and `end_date` to at least **2 days before** its last day (both at `00:00`).
* Use `drop_empty_rows: true` in the WG stream config.
