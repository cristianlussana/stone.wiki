# Reference Build: 1961–2026 Full Archive

Built on **16 Dec 2026** via SGE array job (`build_full.sh`). Both tasks finished with `exit code 0`.

* **Logs:** `build_0606_20261216T1624.log` and `build_1818_20261216T1624.log`
* **Time axis:** `1961-01-01T00:00:00` → `2026-07-31T00:00:00` (23,953 steps of 24 h; 0 missing input files)
* **Output files:** `/lustre/storeB/project/metkl/klinogrid/wg_daily_observations/metno_ngcd_daily_{0606,1818}_v1.nc`

## Build Summary

| Metric | `0606` (`t2m`, `tp`) | `1818` (`mx2t`, `mn2t`) |
| --- | --- | --- |
| **Station IDs → Locations** | 5,928 → 5,080 (640 merged) | 5,706 → 2,492 (1,924 merged) |
| **Outside Grid / Sea → Land** | 58 / 107 | 40 / 109 |
| **Shifts > 1 km** | 18 | 11 |
| **Values Written** | `t2m`: 6,565,344 (1,339 stn)<br>`tp`: 47,351,290 (4,734 stn) | `mx2t`: 21,114,996 (2,476 stn)<br>`mn2t`: 21,112,968 (2,482 stn) |
| **Mean ± SD** | `t2m`: 277.554 ± 8.222 K<br>`tp`: 2.186 ± 5.011 kg m⁻² | `mx2t`: 281.521 ± 9.521 K<br>`mn2t`: 274.163 ± 9.184 K |
| **QC Rejected (`dqc ≠ 0`)** | `t2m`: 52,658; `tp`: 1,649,856 | `mx2t`: 27,666; `mn2t`: 33,193 |
| **Provider Rejected (`prid`)** | `t2m`: 15,820,791; `tp`: 0 | 0 |
| **Replaced by Higher Priority** | `t2m`: 1; `tp`: 628 | `mx2t`: 0; `mn2t`: 0 |
| **Dropped (Far Position > 5 km)** | `t2m`: 58; `tp`: 1,529 | `mx2t`: 804; `mn2t`: 805 |

## Next Steps / Backlog

* Draft WeatherGenerator stream configs for `0606` and `1818` next to the NORA3 streams (using a chosen subset of the 63 geoinfo fields).
* Run first short WG training test on `0606` (NORA3 input → station target).
* Add `{start}`/`{end}` placeholders to output `filename` in `config/ngcd_v2609_daily.toml` and commit `sge/build.sh` (patch `0003`).
* Later: `0000` (calendar day) file, additional variables from CASE hourly files (wind, humidity, pressure), and a training-period `stats_file` for normalisation.
