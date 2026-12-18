# stone Wiki

**stone** (*STation Observations to NetCDF Export*) converts daily station observations from text archives (currently NGCD v2609) into `time × location` NetCDF targets for training WeatherGenerator (WG), enriched with NORA3 SURFEX geoinfo descriptors.

* **GitHub Repo:** `https://github.com/cristianlussana/stone` (`git@github.com:cristianlussana/stone.git`)
* **Local Repo on PPI:** `~/projects/stone` (`/home/klinogrid/projects/stone`, user: `klinogrid`) — holds `config/ngcd_v2609_daily.toml`, `sge/build.sh`, and `tests/`
* **Current Version:** `0.2.1` (patches `0001`, `0002`, and `0003`)
* **Python Environment:** `source ~/etc/profile_anemoi.sh` (`~/venvs/anemoi`, run as `python3 -m stone`)

> **Golden Rule:** Never write anything to `/tmp`. Always use `TMPDIR=/lustre/storeB/project/metkl/klinogrid/tmp` and run long builds on the SGE queue (`sge/build.sh`).

## Quick Links

* **Orientation:** [[Where Are the Files?|Where-Are-the-Files]] · [[Definitions & Rules|Definitions-and-Rules]]
* **Recipes:** [[Recipes (Build, Check & Push)|Recipes]]
* **Validation:** [[Reference Build 1961–2026|Reference-Build-1961-2026]]

