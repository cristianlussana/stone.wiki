# Where Are the Files?

All builds run as user **`klinogrid`** on `ppi-r8login-b2` (SGE queue `research-r8.q`, project `NVE-Flom`).

| Resource | Path |
|---|---|
| **Repo & Code** | `~/projects/stone` |
| **Main Config** | `~/projects/stone/config/ngcd_v2609_daily.toml` |
| **SGE Build Script** | `~/projects/stone/sge/build.sh` (`qsub -t 1-2 sge/build.sh FIRST LAST`) |
| **Python Environment** | `source ~/etc/profile_anemoi.sh` (`~/venvs/anemoi`, Python 3.13.18; run as `python3 -m stone`) |
| **Raw Input (NGCD v2609)** | `/lustre/storeB/project/metkl/senorge2/case/case_real_v2/case_20260812/ngcd_v2609/%Y/%m/%d/ngcd_case_{RR,TG,TN,TX}_%Y%m%d.txt` |
| **Geoinfo Reference** | `/lustre/storeB/project/nwp/weathergen/geoinfos/NORA3_forcings_with_topo_descriptors.nc` (889 × 1489 Lambert conformal, 63 fields) |
| **Output NetCDFs & CSVs** | `/lustre/storeB/project/metkl/klinogrid/wg_daily_observations/metno_ngcd_daily_{0606,1818}_v1.{nc,_stations.csv}` |
| **Build Logs** | `/lustre/storeB/project/metkl/klinogrid/wg_daily_observations/logs/build_{0606,1818}_<YYYYMMDDTHHMM>.log` |
| **Temp Directory** | `/lustre/storeB/project/metkl/klinogrid/tmp` (never `/tmp`) |
| **Previous Builds** | `/lustre/storeB/project/metkl/klinogrid/wg_daily_observations/old_2016_2022/` |
| **Wiki Repo** | `~/projects/wikis/stone.wiki` |
