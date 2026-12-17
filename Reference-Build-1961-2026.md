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
| **Provider Rejected (`prid`)** | `t2m`: 15,820,791 *(expected — see section below)*; `tp`: 0 | 0 |
| **Replaced by Higher Priority** | `t2m`: 1; `tp`: 628 | `mx2t`: 0; `mn2t`: 0 |
| **Dropped (Far Position > 5 km)** | `t2m`: 58; `tp`: 1,529 | `mx2t`: 804; `mn2t`: 805 |

## Next Steps / Backlog

* Draft WeatherGenerator stream configs for `0606` and `1818` next to the NORA3 streams (using a chosen subset of the 63 geoinfo fields).
* Run first short WG training test on `0606` (NORA3 input → station target).
* Add `{start}`/`{end}` placeholders to output `filename` in `config/ngcd_v2609_daily.toml` and commit `sge/build.sh` (patch `0003`).
* Later: `0000` (calendar day) file, additional variables from CASE hourly files (wind, humidity, pressure), and a training-period `stats_file` for normalisation.

---

## Why `provider rejected` Is 15.8 M for `t2m` (Expected by Design)

At first glance, seeing **15,820,791** out of **22,438,883** total `TG` lines (~70.5%) logged as `provider rejected` looks alarming. **It is not a data quality error and nothing is broken.**

### 1. What `provider rejected` Actually Means
In `stone`, **`provider rejected`** is the counter for observations filtered out by the **`prid` (provider/series ID) allow-list** in the config (`config/ngcd_v2609_daily.toml`). It is completely separate from quality control:
* **`qc rejected (dqc ≠ 0)`**: Observations that failed TITAN/NGCD spatial or climatological quality control. For `t2m`, this is only **52,658 lines (~0.2%)**.
* **`provider rejected`**: Observations with a valid `dqc = 0` that were **intentionally excluded** because they represent a different daily aggregation window than the target NetCDF file.

### 2. The Two Day Definitions Mixed Inside NGCD `TG` Files
The raw NGCD daily mean temperature files (`ngcd_case_TG_%Y%m%d.txt`) combine stations from multiple providers and **mix two incompatible day definitions** in the same file:
* **`06 → 06 UTC` daily means** (`D−1 06 UTC` to `D 06 UTC`, labelled `D`): stored under `TAMRR` series with `prid` **1, 2, 11, 21**.
* **Calendar-day `00 → 00 UTC` daily means** (`D 00 UTC` to `D+1 00 UTC`, labelled `D`): stored under `TAM`, `TAM_00to00`, and `ecad_*_TG` series with other `prid` values (e.g., **4, 5, 12, ...**).

Because the `0606` target file must match the NORA3 `0606` Zarr archive (`D−1 06 UTC → D 06 UTC`), mixing calendar-day means into `0606` would introduce a 6-hour window mismatch against the NORA3 forcings. Therefore, `stone` keeps **only** `prid` 1, 2, 11, 21 for `t2m` in `0606` and drops the ~15.8 M calendar-day lines on purpose.

### 3. Why `tp`, `mx2t`, and `mn2t` Have `0` Provider Rejected
* **`tp` (`RR`)**: All `RR` series in NGCD already represent the `06 → 06 UTC` window, so `stone` keeps **all** `prid`s → `0` provider rejected.
* **`mx2t` (`TX`) and `mn2t` (`TN`)**: All `TX`/`TN` series in NGCD represent the `18 → 18 UTC` window, so `stone` keeps **all** `prid`s → `0` provider rejected.

### 4. Quick Accounting Check (`0606` `t2m`)
| Category | Line Count | Share |
| --- | ---: | ---: |
| Total `TG` lines read | 22,438,883 | 100.0% |
| Accepted (`dqc = 0`, `prid` ∈ `{1, 2, 11, 21}`) | 6,565,403 | 29.3% |
| Provider rejected (calendar-day `prid`s) | 15,820,791 | 70.5% |
| QC rejected (`dqc ≠ 0`) | 52,658 | 0.2% |
| Duplicates | 31 | < 0.01% |
| NA / bad | 0 | 0.0% |

*(If a `0000` calendar-day NetCDF file is added in the future, those currently rejected calendar-day `TG` lines would be the exact candidates to populate it.)*


