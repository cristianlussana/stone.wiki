# stone Wiki

**stone** (*STation Observations to NetCDF Export*) converts daily station observations from text archives (currently NGCD v2609) into `time × location` NetCDF targets for training WeatherGenerator (WG), enriched with NORA3 SURFEX geoinfo descriptors.

* **Repository:** `https://github.com/cristianlussana/stone` (`git@github.com:cristianlussana/stone.git`)
* **PPI Location:** `~/projects/stone` (user: `klinogrid`)
* **Current Version:** `0.2.0` (patches `0001` and `0002`)

> **Golden Rule:** Never write anything to `/tmp`. Always use `TMPDIR=/lustre/storeB/project/metkl/klinogrid/tmp` and run long builds on the SGE queue.

## Quick Links
* **Orientation:** [[Where Are the Files?|Where-Are-the-Files]] · [[Definitions & Rules|Definitions-and-Rules]]
* **Recipes:** [[Recipes (Build, Check & Push)|Recipes]]
* **Validation:** [[Reference Build 1961–2026|Reference-Build-1961-2026]]

