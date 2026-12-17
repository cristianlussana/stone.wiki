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

A full 1961–2026 build takes ~18–35 minutes per file and uses ~1 GB RAM. Use an SGE array job to build `0606` and `1818` in parallel.

1. Move any existing build out of the way (filenames are fixed in the config):
   ```bash
   cd /lustre/storeB/project/metkl/klinogrid/wg_daily_observations
   mkdir -p old_YYYY_YYYY && mv metno_ngcd_daily_* old_YYYY_YYYY/
   ```

2. Create/update `~/projects/stone/build_full.sh`:
   ```bash
   #!/bin/bash
   #\$ -P NVE-Flom
   #\$ -q research-r8.q
   #\$ -pe shmem-1 1
   #\$ -S /bin/bash
   #\$ -l h_rss=4G,mem_free=4G,h_data=4G
   #\$ -l h_rt=03:00:00
   #\$ -t 1-2
   #\$ -o /dev/null
   #\$ -e /dev/null

   FIRST=1961-01-01      # set from Recipe 2
   LAST=2026-07-31       # set from Recipe 2
   OUT=/lustre/storeB/project/metkl/klinogrid/wg_daily_observations
   NAMES=(0606 1818)
   NAME=${NAMES[$((SGE_TASK_ID-1))]}
   LOG=\$OUT/logs/build_${NAME}_$(date +%Y%m%dT%H%M).log

   mkdir -p \$OUT/logs
   source ~/etc/profile_anemoi.sh
   export TMPDIR=/lustre/storeB/project/metkl/klinogrid/tmp
   cd ~/projects/stone
   python3 -m stone build --config config/ngcd_v2609_daily.toml \
       --from $FIRST --to$LAST --only $NAME >$LOG 2>&1
   echo "exit code $?" >> $LOG
   ```

3. Submit and monitor:
   ```bash
   cd ~/projects/stone && qsub build_full.sh
   qstat

   # Check logs
   cd /lustre/storeB/project/metkl/klinogrid/wg_daily_observations/logs
   ls -lt
   tail -f build_0606_*.log
   grep "exit code" build_*.log
   ```
   *(If no log file appears, change `-e /dev/null` to `-e $OUT/logs/sge_err_$JOB_ID.txt` to inspect SGE errors.)*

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
