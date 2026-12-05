# CTrees Global Above-Ground Biomass at 100 m

Annual maps of above-ground biomass (AGB) and its uncertainty for the whole globe at about
100 m, for every year from 2000 to 2025. The data is openly available on AWS in a public
S3 bucket, both as an [Icechunk](https://icechunk.io) repository and as Cloud-Optimized
GeoTIFFs (COGs). You don't need an AWS account to read it.

**The question this notebook answers:** *Has above-ground biomass declined across a
deforestation frontier in Pará, Brazil, between 2000 and 2025, and by how much?* The
notebook then poses an open question to the community: where and when did the largest
single-year biomass losses happen, and can they be tied to fire or clearing?

> **TODO before publishing:** link the Registry of Open Data landing page for this
> dataset once the entry is live.

## Contents

| File | Description |
|---|---|
| `get-to-know-a-dataset.ipynb` | The tutorial notebook |
| `environment.yml` | Conda environment (`aws-agb-env`) |
| `GADM41_USA.5.19_1.geojson` | Los Angeles County boundary from GADM 4.1, used to show clipping to a polygon |

## Where the data lives

| | |
|---|---|
| Bucket | `s3://ctrees-agb-100m-global` |
| ARN | `arn:aws:s3:::ctrees-agb-100m-global` |
| Region | `us-west-2` |
| Browse | <https://ctrees-agb-100m-global.s3.us-west-2.amazonaws.com/index.html> |
| Access | Public and read-only. Use `--no-sign-request` (AWS CLI) or `anonymous=True` (Python). |

```
s3://ctrees-agb-100m-global/
├── index.html                    bucket browser
├── agb_100m_global/              Icechunk repository (Zarr v3)
│   └── aboveground_biomass/      Zarr group: pass group="aboveground_biomass"
│       ├── agb          (time, y, x)  int16
│       ├── uncertainty  (time, y, x)  int16
│       ├── time, y, x                 coordinates
│       └── spatial_ref                CRS metadata (EPSG:4326)
└── cogs/                         one COG per variable per year (52 files, ~1.9 TB)
    ├── global_agb_100m_landsat0024_all_{YEAR}_densenet_l1_agb_mosaic_100m_base_cd_ts.tif
    └── global_agb_100m_landsat0024_all_{YEAR}_densenet_l1_agb_mosaic_100m_base_cd_ts_uncertainty_sem.tif
```

The objects under `agb_100m_global/` (`chunks/`, `manifests/`, `snapshots/` and so on) are
Icechunk's internal storage. Open them with the `icechunk` library, not by path.

## Dataset at a glance

- **Coverage:** global, −180° to 180° and −90° to 90°.
- **Time:** 26 annual layers, 2000–2025. Each `time` value is 1 January of its year.
- **Grid:** EPSG:4326 with a step of 1/1125° (0.000889°): about 99 m at the equator, and
  narrower east–west toward the poles. 405,000 × 202,500 pixels.
- **Variables:**

  | variable | stored as | fill | units | scale | long name |
  |---|---|---|---|---|---|
  | `agb` | int16 | −9999 | Mg ha⁻¹ | × 0.1 | Above Ground Biomass (raw 0–6000, so 0–600 Mg ha⁻¹) |
  | `uncertainty` | int16 | −9999 | Mg ha⁻¹ | × 0.1 | Above Ground Biomass Uncertainty (Residual Standard Error) |

- **Icechunk chunks:** `(1, 2000, 2000)`: one year per chunk, Zstd-compressed, no sharding.
- **COGs:** Int16, 512 × 512 tiles, LZW compression, internal overviews down to 395 × 197.
  They hold the raw stored integers, so divide by 10. The uncertainty COGs declare −9999 as
  NoData, but **the AGB COGs do not**, so mask −9999 yourself.
- **Size:** one global layer is about 164 GB uncompressed per variable and year. Subset
  before you load.

## Versions and scaling

Icechunk keeps every version of the dataset. Open a branch to get its latest state, or a
tag to pin an exact release.

Use the **`main`** branch. Its values are raw integers × 10, so divide by the variable's
scale factor attribute to get Mg ha⁻¹: `agb.attrs["agb_scale_factor"]` for `agb` and
`uncertainty.attrs["uncertainty_scale_factor"]` for `uncertainty` (both 10). xarray already
turns the −9999 fill into `NaN`.

| ref | what it holds | what xarray returns |
|---|---|---|
| branch `main`, tag `v1.2.0` | the current release | raw × 10, so divide by the scale factor |
| tag `v1.1.0` | earlier release | raw × 10 |
| tag `v1.0.0` | first release, with `agb` only and no `uncertainty` | raw × 10 |
| branch `ard` | `v1.2.0` plus one commit that adds a CF `scale_factor` of 0.1 | Mg ha⁻¹ already. **Do not divide by the scale factor.** |
| branch `ard-overviews` | `ard` plus mean-resampled overview groups `5x`, `25x`, `125x` and `625x` (about 500 m, 2.5 km, 12 km and 62 km) | same as `ard` |

If you open a branch other than `main`, check `ds.agb.encoding.get("scale_factor")`. If
it's 0.1, the values are already in Mg ha⁻¹.

The overview groups use their own dimension names (`x_5x`, `y_5x` and so on), so open
each one on its own, for example `group="aboveground_biomass/125x"`.

## Accessing the data

### In a web browser

The [bucket browser](https://ctrees-agb-100m-global.s3.us-west-2.amazonaws.com/index.html)
lists every object and lets you download individual COGs.

### AWS CLI

```sh
aws s3 ls --no-sign-request s3://ctrees-agb-100m-global/cogs/

# One year of AGB (about 38 GB)
aws s3 cp --no-sign-request \
  s3://ctrees-agb-100m-global/cogs/global_agb_100m_landsat0024_all_2020_densenet_l1_agb_mosaic_100m_base_cd_ts.tif .
```

### Python: Icechunk and xarray (recommended)

```python
import icechunk
import xarray as xr

storage = icechunk.s3_storage(
    bucket="ctrees-agb-100m-global",
    prefix="agb_100m_global",
    region="us-west-2",
    anonymous=True,
)
repo = icechunk.Repository.open(storage)

# A read-only session pins every read to one snapshot.
# Use tag="v1.2.0" instead to pin this exact release.
session = repo.readonly_session(branch="main")
ds = xr.open_zarr(session.store, group="aboveground_biomass", zarr_format=3)

# y runs north to south, so slice it from max to min.
# Values are stored as integers x 10: divide by the scale factor to get Mg ha⁻¹.
agb_2020 = ds.agb.sel(
    x=slice(-53.0, -52.9), y=slice(-6.0, -6.1), time="2020-01-01"
) / ds.agb.attrs["agb_scale_factor"]
print(float(agb_2020.mean()))  # Mg ha⁻¹
```

### Python: a single COG with rioxarray

```python
import rioxarray

url = (
    "https://ctrees-agb-100m-global.s3.us-west-2.amazonaws.com/cogs/"
    "global_agb_100m_landsat0024_all_2020_densenet_l1_agb_mosaic_100m_base_cd_ts.tif"
)
da = rioxarray.open_rasterio(url)  # lazy: reads only the header
window = da.rio.clip_box(minx=-53.0, miny=-6.1, maxx=-52.9, maxy=-6.0)
agb = window.where(window != -9999) / 10  # mask fill, convert to Mg ha⁻¹
```

Any GDAL-based tool, such as QGIS, R's `terra` or `gdalinfo`, can open the same HTTPS URL.
For GDAL command-line tools, prefix it with `/vsicurl/`.

## Getting started

```sh
conda env create -f environment.yml
conda activate aws-agb-env
```

No sign-in is needed. Open `get-to-know-a-dataset.ipynb` in Jupyter or VS Code with the
`aws-agb-env` kernel and run it top to bottom.

## What you do in this tutorial

1. **Connect to the data**
   - Open the public Icechunk repository on S3 anonymously, then a read-only session.
   - Open the `aboveground_biomass` group with xarray.

2. **Understand the data**
   - Inspect `agb`: the `time` axis (2000–2025), the global `x` and `y` grid, the CRS in
     `spatial_ref`, the units, and the scale factor.

3. **Clip to a bounding box**
   - Pick WGS84 coordinates (for example with [bboxfinder](https://bboxfinder.com/)),
     subset `agb`, and map two years.

4. **Export a GeoTIFF**
   - Write one year of the clipped data to a tiled, LZW-compressed GeoTIFF with
     `rio.to_raster()`.

5. **Clip to a polygon**
   - Load the GADM boundary with GeoPandas, crop to its bounds, then clip to its shape with
     `rio.clip()`.

6. **Build a time series**
   - Mask fill and negative values, compute mean AGB density over the polygon for every
     year, then plot it and save it as CSV.

7. **Answer a question**
   - Track mean AGB over a deforestation frontier in Pará, Brazil, from 2000 to 2025, and
     report the overall change.

8. **Take on the community challenge**
   - Find pixels that lost more than 30 Mg ha⁻¹ in a single year. This is a starting point
     for linking losses to fire (NASA FIRMS) or clearing (INPE PRODES).

Overall: **open the repository → subset by box or polygon → map → export → build
time-series statistics** for above-ground biomass.

## Tips

- **Subset before you compute.** Keep windows small while you explore. Icechunk reads only
  the chunks your selection touches. Select with `.sel()` before any arithmetic: without
  dask, even `ds.agb / 10` on the whole array tries to load the entire global cube.
- **Run near the data.** Reads are fastest from compute in `us-west-2`.
- **Weight by area over large regions.** On a lat/lon grid, pixels shrink toward the poles,
  so a plain `.mean()` over `x` and `y` over-weights high latitudes. Weight by
  `cos(latitude)` for large or high-latitude regions, and multiply density by true pixel
  area to get totals in Mg.
- **Use overviews for big maps.** The `ard-overviews` branch has pre-averaged levels down
  to about 62 km. Its values are already in Mg ha⁻¹, so don't divide them by the scale
  factor.

## Citing the data

> **TODO before publishing:** add the license, the dataset citation (and DOI, if any), and
> the methods paper.

In a manuscript's Data Availability section, cite the dataset's Registry of Open Data page,
for example: *"Data are available at registry.opendata.aws/&lt;dataset&gt;."*

## Related

- CONUS canopy height and cover at [5 m](../tree-height-naip-5m-conus) and
  [30 m](../tree-height-naip-30m-conus).
- The [Earthmover Marketplace listing](https://app.earthmover.io/marketplace/69e00e1c21faca8bf36879d2)
  for this dataset.
