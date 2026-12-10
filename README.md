# Three-dimensional extreme rainfall and snowfall events in China, 1951–2024

This project identifies extreme rainfall (ER) and extreme snowfall (ES) events on the 0.1° China Meteorological Forcing Dataset (CMFD V0200) grid. Each event connects neighboring grid cells across latitude, longitude, and consecutive 3-hour time steps. The notebooks describe how these events develop and move, then estimate how many people lie within their footprints and for how long.

The [event catalog](data/all_extreme_events.csv) contains **268,718 events** (187,608 rainfall events and 81,110 snowfall events). The [population exposure table](data/all_extreme_events_population_exposure_1951_2024.csv) provides event-level estimates. Both can be analyzed directly with pandas. The [notebooks](code/) cover event detection, diagnostics, clustering, and population exposure.

## Explore the catalog

Run this example from the project root to compare event duration and population exposure across the full catalog.

```python
import pandas as pd

events = pd.read_csv(
    "data/all_extreme_events_population_exposure_1951_2024.csv",
    usecols=["phase", "event_id", "duration_hours", "pop_exposure_person_hours"],
)
print(events.groupby("phase").agg(
    events=("event_id", "size"),
    median_duration_hours=("duration_hours", "median"),
    median_exposure_person_hours=("pop_exposure_person_hours", "median"),
))
```

The median event duration is 15 hours for both phases. Median exposure per event is about 6.86 million person-hours for ER and 102,000 person-hours for ES.

An event ID is unique within its precipitation type. Join rain and snow tables using both `type` and `event_id`, or `phase` and `event_id` when both tables have a phase column. The type values `rain` and `snow` correspond to `ER` and `ES`. A trajectory has one row per event per time step, ordered by `datetime`.

## Data files

In the filenames below, `{rain,snow}` stands for two separate files.

| Files in `data/` | Contents |
| --- | --- |
| `threshold_{rain,snow}_p95.nc` and `.npy`, `region_label_map.npy` | Grid-cell P95 thresholds by precipitation type and a grid of climate-region labels. Notebook 002 reads the NumPy threshold arrays. |
| `all_extreme_events.csv`, `extreme_{rain,snow}_events.csv` | One row per event, with timing, area, intensity, centroid coordinates, propagation, and region. The `_extra.csv` files contain derived diagnostics. The `_full.csv` files combine the base and derived fields. |
| `centroid_traj_{rain,snow}.csv` and their `_extra.csv` versions | Centroid position and active grid-cell count at each time step. The extended files add area, step distance, speed, direction, and cumulative distance. |
| `event_3h_diag_{rain,snow}.csv`, `event_hyetograph_{rain,snow}.csv` | Three-hourly event development. The diagnostics pair movement with intensity and area. The hyetographs include normalized event time, intensity, and cumulative precipitation fraction. |
| `K_selection_*`, `Cluster_summary_*`, `Clustered_events_*`, `extreme_*_events_classified_*` | Scheme A cluster diagnostics, cluster summaries, events used in the clustering analysis, and full catalogs with assigned classes. The archived solution has three ER clusters and two ES clusters. [View the clustering figure](data/Fig_Combined_Ksel_3D_SchemeA_Track_DirCon_Area.png). |
| `all_extreme_events_population_exposure_1951_2024.csv` | One row per event. `pop_exposure_unique_persons` counts the population within its footprint once per grid cell. `pop_exposure_peak_persons` is the largest exposed population at any one step. `pop_exposure_person_hours` accumulates exposed population × hours across steps. |

## Notebook guide

### Event detection, diagnostics, and clustering

| Notebook | Inputs and purpose |
| --- | --- |
| [001 · Calculate P95 and identify events](code/001P95_Rain_Snow_3h_CC3d.ipynb) | Reads phase-specific monthly CMFD files, calculates grid-cell thresholds, and generates event catalogs and centroid tracks using 6-neighbor connectivity. |
| [002 · Identify events from saved thresholds](code/002_cc3d_extreme_events.ipynb) | Reads monthly CMFD files and the saved P95 arrays. Uses 26-neighbor connectivity by default. Estimates propagation from the precipitation-weighted centroids of the first and second halves of each event. |
| [003 · Compute event diagnostics](code/003_compute_event_diagnostics.ipynb) | Combines the event catalogs, matching trajectories, and monthly CMFD files to derive shape, intensity, area, and movement metrics. Writes the extended event and trajectory tables. |
| [004 · Map large events](code/004_CC3d_fig2_Plot.ipynb) | Uses the combined catalog and boundary layers to map the largest 5% of events in each phase, ranked by a proxy for accumulated area. |
| [005 · Compare rainfall and snowfall structure](code/005_Fig3_Plot.ipynb) | Compares event properties across ER and ES using the two `_full.csv` files and the seven climate regions. Produces distribution plots and summary statistics. |
| [006 · Cluster event morphology](code/006_1Fig6_ER_ES_Event_Morphology_Clustering_Plot.ipynb) | Fits K-means separately by phase. Scheme A uses track length, directional consistency, and maximum area. Writes cluster assignments, diagnostics for candidate values of K, and a combined figure. |
| [006 · Map migration by cluster](code/006_fig7_cluster_migration_pathways.ipynb) | Reads the clustered events and cluster summary. Plots sampled migration paths and uses all events with valid direction and distance for the directional rose diagrams. |

Both detection notebooks use wet time steps above 0.1 mm per 3 hours and identify grid cells exceeding their phase-specific P95. An event must last at least 4 steps (12 hours), reach at least 9 simultaneous grid cells, and contain at least 30 grid-cell time steps. **001 and 002 write the same output filenames.** Choose separate output directories when comparing the two connectivity settings, then use the matching catalog and tracks in 003.

### Population exposure

| Notebook | Inputs and purpose |
| --- | --- |
| [007 · Event-level exposure and annual trends](code/007.figs9_10_11ER_ES_Population_Exposure_Figures_1951_2024.ipynb) | Uses the seven-region exposure table with cluster labels. Compares exposure by precipitation type and propagation class, and plots annual changes from 1951 to 2024. |
| [008 · Regional comparisons and spatial exposure](code/008ER_ES_Population_Exposure_Spatial_and_Regional_Figures_1951_2024.ipynb) | Uses the merged event table and a regional trend table. Reconstructs event footprints from the monthly precipitation grids and overlays gridded population to calculate annual mean person-events, person-hours, and event-touch frequency per cell. Writes the spatial NetCDF used below. |
| [009 · Four-panel spatial exposure map](code/009.fig11_Plot_Spatial_ER_ES_Population_Exposure_Main_Maps_Pub_v5.ipynb) | Reads the spatial NetCDF, population grid, and boundaries. Maps event-based exposed population and exposure burden for each phase with a shared color palette and latitude profiles. |
| [0010 · Alternative four-panel map](code/0010.Plot_Spatial_ER_ES_Population_Exposure_Main_Maps_Pub_v2.ipynb) | Uses the same exposure and population grids for a map with separate palettes for the four panels. This notebook and 009 can each run directly from the output of 008. |
| [0011 · Exposure distributions by climate region](code/0011.fig12_Regional_ER_ES_Population_Exposure_Violin_and_CSV_1951_2024.ipynb) | Reads the spatial NetCDF and seven regional boundaries. Plots positive grid-cell exposure values and exports regional statistics for both positive cells and all cells with finite values. |

## Running the notebooks

The notebook metadata records Python 3.9.23. Package versions are listed in [requirements.txt](code/requirements.txt). From an environment with the required packages installed, run `jupyter lab` in the project root. Update the path settings near the top of each notebook before running it. The saved settings refer to absolute paths on the original Windows workstation.

| Task | Paths and inputs to configure |
| --- | --- |
| Use the archived event and cluster tables | Point `ALL_EVENTS_CSV` in 004 to `data/all_extreme_events.csv`. Set `IN_DIR` in 005 and the clustering notebook to `data/`. For the 006 migration maps, set `CLU_DIR` to `data/`, where the supplied Scheme A tables reside. Configure the boundary shapefiles for maps. |
| Recompute events | Set `DATA_DIR` in 001–003 to the external monthly rain and snow files, named like `rain_CMFD_V0200_B-01_03hr_010deg_195101.nc`. Set `THR_DIR` in 002 to `data/` to reuse the supplied thresholds. For 001 and 002, place the matching `region_label_map.npy` in `OUT_DIR` or supply the seven region shapefiles. |
| Reproduce event-level exposure figures | Set `ANALYSIS_EVENT_CSV` in 007 and `MERGED_EVENT_CSV` in 008 to the prepared `001_all_events_population_exposure_with_clusters.csv`. To build this table from the archive, filter the exposure CSV to the region codes `NWD`, `IMG`, `QTP`, `NE`, `NCP`, `SCS`, and `SCT`. Left-join `cluster` and `cluster_name` from `extreme_all_events_classified_SchemeA_Track_DirCon_Area.csv` on `phase` and `event_id`, keeping one row per event and retaining the `-1` labels. Notebook 007 checks for 93,999 ER and 45,863 ES events across the seven regions. Its propagation-class comparison uses 93,897 ER and 45,852 ES events with valid labels. |
| Reproduce gridded exposure results | For 008, provide the external regional trend table `007_annual_regional_exposure_trends_1951_2024.csv`. To generate the spatial cache, supply the monthly CMFD files, the P95 arrays, and `HYDE_population_1951_2024_CMFD_01deg.nc` on the matching 0.1° grid. Set `SPATIAL_NC` in 009, 0010, or 0011 to the resulting `Spatial_ER_ES_Population_Exposure_1951_2024.nc`. Configure the boundary layers for each map and `POP_NC` for 009 and 0010. |
