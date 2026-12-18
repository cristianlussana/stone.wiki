# Recipes: Build, Check & Push

## 1. Session Setup & Git SSH Push

```bash
# Load Python environment and unlock SSH key once per login session
source ~/etc/profile_anemoi.sh
eval "\$(ssh-agent -s)" && ssh-add ~/.ssh/id_ed25519

# Check authentication
ssh -T git@github.com
# Expect: "Hi cristianlussana! You've successfully authenticated..."

# Apply a patch, test, and push
cd ~/projects/stone
git am <patch-file>.patch
python3 -m pytest -q
git push
```

## 2. Find Exact First & Last Available NGCD Days

Missing days only log a warning, so check the archive bounds before building to avoid trailing empty days.

```bash
cd /lustre/storeB/project/metkl/senorge2/case/case_real_v2/case_20260812/ngcd_v2609
ls -d 1960/*/* | head -1
ls -d 2026/*/* | tail -1
```

## 3. Build Full Datasets on the SGE Queue (Recommended)

A full 1961–2026 build takes ~25–35 minutes per file and up to ~1 GB RAM. `sge/build.sh` (in the repo since patch `0003`) runs one array task per file, so `0606` and `1818` build in parallel. It replaces existing output files (`--overwrite`); move a build away first if you want to keep it:

```bash
cd /lustre/storeB/project/metkl/klinogrid/wg_daily_observations
mkdir -p old_YYYY_YYYY && cp -p metno_ngcd_daily_* old_YYYY_YYYY/
```

Submit (arguments: first and last label day from Recipe 2; optionally config and file names):

```bash
cd ~/projects/stone
qsub -t 1-2 sge/build.sh 1961-01-01 2026-07-31      # 0606 and 1818
qsub -t 1   sge/build.sh 1961-01-01 2026-07-31      # 0606 only
qsub -t 2   sge/build.sh 1961-01-01 2026-07-31      # 1818 only
qstat
```

Monitor:

```bash
cd /lustre/storeB/project/metkl/klinogrid/wg_daily_observations/logs
ls -lt
tail -f build_0606_*.log
grep "exit code" build_*.log
```

*(If no log file appears, change `#$ -e /dev/null` in `sge/build.sh` to `#$ -e /lustre/storeB/project/metkl/klinogrid/wg_daily_observations/logs/sge_err_$JOB_ID.txt` to see SGE's error message.)*

## 4. Quick Short Build (Interactive / Testing)

```bash
cd ~/projects/stone && source ~/etc/profile_anemoi.sh
python3 -m stone build --config config/ngcd_v2609_daily.toml \
    --from 2015-12-31 --to 2023-01-02 --overwrite
```

## 5. Verify Outputs & Logs

```bash
# 1. Inspect build summary lines
cd /lustre/storeB/project/metkl/klinogrid/wg_daily_observations
grep -hE "\(T.\vert{}R.\):|station ids|values written|outside the grid|missing input" logs/build_*.log

# 2. Check NetCDF structure, dates, counts, and means
cd ~/projects/stone && source ~/etc/profile_anemoi.sh
python3 -m stone check /lustre/storeB/project/metkl/klinogrid/wg_daily_observations/metno_ngcd_daily_*_v1.nc

# 3. Quick date check without stone
ncdump -h /lustre/storeB/project/metkl/klinogrid/wg_daily_observations/metno_ngcd_daily_0606_v1.nc | grep -E ":period|time = "

# 4. Verify zero NaN geoinfo values for stations inside the NORA3 grid (expect: {})
python3 -c "
import xarray as xr, numpy as np
ds = xr.open_dataset('/lustre/storeB/project/metkl/klinogrid/wg_daily_observations/metno_ngcd_daily_0606_v1.nc')
ins = np.isfinite(ds['SFX.ZS'].values)
bad = {k: int(np.isnan(ds[k].values[ins]).sum()) for k in ds.keys() if ds[k].dims == ('location',)}
print({k: v for k, v in bad.items() if v})"
```

## 6. Audit Station Reports (`*_stations.csv`)

Alongside each `.nc` file, `stone` writes a `*_stations.csv` report detailing every final location: its coordinates, NORA3 grid mapping, which source IDs were merged into it (`members`), and any warnings triggered during the build.

Run these spot-checks after a build to verify that **duplicate merging** and **coastal sea → land mapping** behaved sensibly—specifically, that only genuine duplicate records of the same site were combined (not two distinct stations in the same town), and that no island station was snapped too far onto the mainland.

```bash
cd /lustre/storeB/project/metkl/klinogrid/wg_daily_observations

# 1. Cross-provider merges (col 2 = primary ID, col 17 = members with value counts)
#    Inspect FMI/SMHI/METSN sites that absorbed other IDs (excluding pure ECA&D TX/TN pairs).
#    Sanity check: one ID usually supplies most values, with others filling gaps or continuing a renumbered site.
cut -d, -f2,17 metno_ngcd_daily_1818_v1_stations.csv | grep " " | grep -v "^ECA" | head -20
cut -d, -f2,17 metno_ngcd_daily_1818_v1_stations.csv | grep "^METSN" | grep " " | head -20

# 2. Known duplicate spot-check (e.g., Svenska Högarna, ECA&D TX/TN pair)
#    Verify priority order (METSN > FMI > SMHI > ECA) and confirm merged IDs appear in col 17 (members)
#    and any warnings (e.g., sea_cell_no_land_near) in col 18.
grep -h "SMHI99280\|METSN249800\|METSN286300\|ECA100376" metno_ngcd_daily_*_stations.csv | cut -d, -f2,8,9,17,18

# 3. Sea -> land moves: count, median, max distance (km)
#    Verify that coastal snapping stays within the 3-cell (~9 km) limit so outer lighthouses keep their sea cell.
awk -F, 'NR>1 && \$15==1 {print \$14}' metno_ngcd_daily_0606_v1_stations.csv | sort -n | awk '{a[NR]=\$1} END {print "n",NR,"median",a[int(NR/2)],"max",a[NR]}'
```
