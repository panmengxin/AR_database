# PanLu Global Atmospheric River Catalogue from ERA5 (1940–2025, 0.25°, 6-hourly)

**[Download the dataset, code and static inputs on Zenodo](https://doi.org/10.5281/zenodo.24423981)**

Dataset release v1.0 provides six-hourly atmospheric river (AR) presence and tracked event footprints detected with PanLu from ERA5 integrated water vapour transport (IVT). The files share a regular 0.25° latitude–longitude grid and cover 1940-01-01 00:00 through 2025-12-31 18:00 UTC, with 125,648 time steps. Latitude runs from 90° to −90°, and longitude from −180° to 179.75°.

## Files and variables

| File | Size (bytes) | Contents |
|---|---:|---|
| [`PanLu_ERA5_0p25deg_6hourly_AR_mask_1940-2025.nc`](https://zenodo.org/records/24423981/files/PanLu_ERA5_0p25deg_6hourly_AR_mask_1940-2025.nc?download=1) | 1,287,338,874 | `AR_01field` is a binary grid with `1` for a retained AR footprint and `0` elsewhere. |
| [`PanLu_ERA5_0p25deg_6hourly_AR_event_ID_1940-2025.nc`](https://zenodo.org/records/24423981/files/PanLu_ERA5_0p25deg_6hourly_AR_event_ID_1940-2025.nc?download=1) | 6,327,901,045 | `AR_event_id` labels footprint cells with their retained event's ID. Cells outside retained footprints are stored as empty strings and decode as missing values in xarray. |
| [`PanLu_code_v1.0.zip`](https://zenodo.org/records/24423981/files/PanLu_code_v1.0.zip?download=1) | 25,181 | Portable Python workflow, requirements, algorithm documentation, and validation record. |
| [`PanLu_static_inputs_v1.0.zip`](https://zenodo.org/records/24423981/files/PanLu_static_inputs_v1.0.zip?download=1) | 48,089,723 | The supplied monthly IVT threshold and grid-cell area fields. |
| [`SHA256SUMS.txt`](https://zenodo.org/records/24423981/files/SHA256SUMS.txt?download=1) | 489 | SHA-256 checksums for the release files. On macOS or Linux, run `shasum -a 256 -c SHA256SUMS.txt` in the download folder. |

Both variables use `time`, `latitude`, and `longitude`. The event-ID file stores labels as fixed-width NetCDF character arrays with an extra `ars_key_strlen` dimension. xarray normally decodes them to a three-dimensional string field. Every label is the original PanLu `ARS_key` with an `NH_` or `SH_` prefix. A single retained event keeps the same ID across time steps and across calendar years.

The latitude band strictly between 5°S and 5°N lies outside the detection domain. Its cells are encoded as `0` in `AR_01field` and missing in `AR_event_id`. Exclude this band when using the files to estimate AR occurrence over the evaluated domain.

## Algorithm settings implemented in this release

The following settings match the active Python code in this release. The method is described by Pan and Lu (2019, 2020) and Pan et al. (2025).

### Detection and spatial axes

- Input IVT components and magnitude are sampled every six hours on a global 0.25° grid. Northern detection uses 5°N–90°N and southern detection uses 90°S–5°S. Candidate seeds are searched between 15° and 80° latitude in each hemisphere.
- Each calendar month uses its supplied IVT threshold field. Its construction selects the monthly 85th-percentile IVT field on the 1° grid, applies a Gaussian kernel with standard deviation 12 grid cells in each direction, interpolates the extended field to 0.25°, and sets a minimum threshold of 150 kg m−1 s−1. The longitude field is extended across the dateline before interpolation.
- Candidate footprints grow through four-connected cells with `IVT_total - monthly_threshold > 0`, with longitude wraparound. The initial connected candidate and each subsequently labelled component must contain at least `25 / (resolution_long * resolution_lat)` cells, equal to 400 cells on the 0.25° grid.
- The shape-processing code replicates the mask onto a grid with twice as many rows and columns, applies one erosion and one dilation with a 3 × 3 kernel, labels using four-connectivity, and averages each 2 × 2 label block back onto the original grid.
- Each object's axis is traced forward and backward from its maximum-IVT cell with `NNratio = 0.3` and `NNratio = 0.1`. The routine advances in approximately 100 km steps, estimates direction from nearby IVT components, and recentres on the weighted cross-section. Its termination checks include the hemisphere's 15°–80° bounds, forward/backward neighbour proportions, a signed accumulated turning angle exceeding 540° in absolute value, and a maximum of 500 iterations in each direction.
- Axis length is the sum of geodesic segment lengths. Width is `Area_total / Length`, and `LWratio` is `Length / Width`. These ratios are saved as diagnostics.

### Object filters

All of these active conditions must hold for a detection to enter event tracking.

| Code field or expression | Active criterion |
|---|---|
| `percentage_tropics` | `< 0.95` |
| `abs(Turning_Angle0.1)` | `< 360°` |
| `abs(Turning_Angle0.3)` | `< 360°` |
| `abs(Length0.3)` | `> 1000 km` |
| `abs(IVT_mean)` | `> 250 kg m−1 s−1` |
| `abs(Area_total)` | `> 40000 km²` |
| Tropical-fraction/direction expression | `abs(percentage_tropics) < 0.5 OR abs(percentage_ivtdirection15) < 0.5` |

The comparisons are strict. For example, a detection with length exactly 1,000 km fails the length filter. Turning-angle fields sum signed turns along the axis, and the filters apply the absolute value of that sum.

`percentage_tropics` is the count of non-missing footprint cells in the configured tropical latitude slice divided by `pathway_numgrid`. The configured bands are 5°N–20°N and 20°S–5°S. The array slice includes its smaller row index and excludes its larger row index. `percentage_ivtdirection15` counts IVT directions whose absolute angle from east is `< 15°` or `> 165°`, then divides by the number of component vectors evaluated.

The field definitions follow the current implementation's indexing. `Area_total` sums grid areas at the original threshold-connected candidate's `ar_pathway_index`, and the direction fraction uses IVT component vectors at that same index. `IVT_mean` uses a NaN-aware mean of the current labelled component sampled at that candidate index. These details matter when shape processing divides a candidate into multiple components.

### Event linking and outputs

- Starting with each unassigned detection, event linking tests candidates 6, 12, then 18 hours later.
- For a given time gap, it selects the available candidate with the largest number of overlapping footprint cells. It then computes both overlap fractions, intersection divided by the current footprint and intersection divided by the candidate footprint. The larger fraction must be `> 0.3` to continue the event.
- An event is retained when it contains more than three detections, equivalent to at least four linked detections. The original first-detection key becomes `ARS_key`.
- Annual tracking can extend into the following year. Cross-year deduplication preserves the earlier event assignment when annual tracks share detections. Final global event IDs prefix the retained key with `NH_` or `SH_`.
- Footprints and axes retain six-hourly resolution and are stored in monthly NetCDF files. `AR_traj` represents each detection's spatial axis. The event table joins detections across time through `ARS_key`.

### Method references

- Pan, M. & Lu, M. (2019). A novel atmospheric river identification algorithm. *Water Resources Research*, 55, 6069–6087. [DOI](https://doi.org/10.1029/2018WR024407)
- Pan, M. & Lu, M. (2020). East Asia atmospheric river catalog: annual cycle, transition mechanism, and precipitation. *Geophysical Research Letters*, 47, e2020GL089477. [DOI](https://doi.org/10.1029/2020GL089477)
- Pan, M., Hu, S., Zaitchik, B. F. & Pan, W. K. (2025). Contrasting historical trends of atmospheric rivers in the Northern Hemisphere. *npj Climate and Atmospheric Science*, 8, 307. [DOI](https://doi.org/10.1038/s41612-025-01191-w)

## Run detection and event tracking on your own IVT fields

`PanLu_code_v1.0.zip` contains the portable Python runner, scientific detection and event-linking code, dependency list, and run instructions. `PanLu_static_inputs_v1.0.zip` contains the monthly 0.25° IVT threshold field and 0.25° grid-cell areas required by that code. Extract the two archives into the same working directory and follow the code archive's README. Users supply their own ERA5 IVT fields. The code README includes an optional CDS download recipe, a worked example using CDS variable names, expected outputs, an event-table dictionary and guidance on reruns and interval-boundary effects. Both archives accompany the two catalogue NetCDF files.

ERA5 on the supplied global 0.25° grid is the tested configuration. Other IVT sources or grids require matching threshold and area fields plus user adaptation and validation; see 'Using other IVT data' in the code README.

A four-day validation run using CDS total-column IVT gave mask Jaccard overlap 0.992 against the same-window run using the catalogue's original IVT. Event-ID sets agreed, with some different member detections. This result applies to that test window; exact reproduction also requires the original input and tracking history.

The IVT fields used to construct this catalogue were derived from ERA5.

## Read a single time step with Python

Install `xarray` and `netCDF4`, and run this example in the directory containing the NetCDF files. It reads a single time step into memory.

```python
import numpy as np
import xarray as xr

mask_file = 'PanLu_ERA5_0p25deg_6hourly_AR_mask_1940-2025.nc'
event_file = 'PanLu_ERA5_0p25deg_6hourly_AR_event_ID_1940-2025.nc'
time = '2019-02-14T12:00:00'

with xr.open_dataset(mask_file, engine='netcdf4') as masks:
    presence = masks['AR_01field'].sel(time=time).load()

with xr.open_dataset(event_file, engine='netcdf4') as events:
    event_id = events['AR_event_id'].sel(time=time).load()

evaluated = abs(presence['latitude']) >= 5
presence_evaluated = presence.where(evaluated)
print(presence_evaluated)
print(event_id.where(presence == 1))
print('AR cells:', int((presence == 1).sum()))
print('Distinct event IDs:', np.unique(event_id.values[presence.values == 1]).size)
```

Expected output for this time step: `AR cells: 96308` and `Distinct event IDs: 12`.

## Attribution and citation

The catalogue uses ERA5-based IVT. [ERA5 hourly data on single levels](https://doi.org/10.24381/cds.adbb2d47) from the Copernicus Climate Change Service Climate Data Store supplies the standard total-column IVT components for the worked example. Contains modified Copernicus Climate Change Service information. Neither the European Commission nor ECMWF is responsible for any use made of the Copernicus information or data contained in this catalogue.

The PanLu dataset is released under [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/).

Use the dataset citation and version-specific DOI on the Zenodo record when citing these files. Cite the PanLu methods papers above when describing detection or tracking.
