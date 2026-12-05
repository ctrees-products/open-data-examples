# CTrees Open Data Examples

Tutorials for working with [CTrees](https://ctrees.org) forest datasets on the
[Registry of Open Data on AWS](https://registry.opendata.aws/). Each dataset has its own
folder with a **Get To Know A Dataset** notebook, a conda environment, and a README that
documents how the data is organized and how to read it.

## Datasets

| Dataset | Folder | Coverage | Pixel size | Years | Access |
|---|---|---|---|---|---|
| Global Above-Ground Biomass, 100 m | [`agb-100m-global`](agb-100m-global) | Global | 1/1125° (~99 m) | 2000–2025, annual | Public S3 bucket, no AWS account needed |
| CONUS Canopy Height & Cover, 5 m | [`tree-height-naip-5m-conus`](tree-height-naip-5m-conus) | 48 CONUS states | 0.00004° (~4.4 m) | NAIP years, per state | Arraylake, sign-in required |
| CONUS Canopy Height & Cover, 30 m | [`tree-height-naip-30m-conus`](tree-height-naip-30m-conus) | 48 CONUS states | 0.00025° (~27.6 m) | NAIP years, per state | Arraylake, sign-in required |

## Accessing the data on AWS

The above-ground biomass data is in a public, read-only Amazon S3 bucket. You don't need
an AWS account or credentials: pass `--no-sign-request` to the AWS CLI, or
`anonymous=True` in Python.

| | |
|---|---|
| Bucket | `s3://ctrees-agb-100m-global` |
| ARN | `arn:aws:s3:::ctrees-agb-100m-global` |
| Region | `us-west-2` |
| Browse | <https://ctrees-agb-100m-global.s3.us-west-2.amazonaws.com/index.html> |
| Registry of Open Data page | TODO: add once the entry is live |

The bucket holds the same data in two formats:

```
s3://ctrees-agb-100m-global/
├── agb_100m_global/   Icechunk repository (Zarr v3): every year in one versioned cube
├── cogs/              Cloud-Optimized GeoTIFFs: one file per variable per year
└── index.html         bucket browser
```

Use the **Icechunk repository** for analysis in Python: it reads only the chunks your
selection touches, and it keeps every version of the data. Use the **COGs** for desktop
GIS or any GDAL-based tool. Each COG is a full global layer of 35–38 GB, so read windows
from it rather than downloading whole files where you can.

```sh
aws s3 ls --no-sign-request s3://ctrees-agb-100m-global/cogs/
```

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
session = repo.readonly_session(branch="main")
ds = xr.open_zarr(session.store, group="aboveground_biomass", zarr_format=3)

# Select a small window first (y runs north to south), then divide by the
# scale factor: values are stored as integers x 10.
agb = ds.agb.sel(
    x=slice(-53.0, -52.9), y=slice(-6.0, -6.1), time="2020-01-01"
) / ds.agb.attrs["agb_scale_factor"]  # Mg ha⁻¹
```

The [above-ground biomass README](agb-100m-global/README.md) has the data dictionary,
versions, scaling rules and more access examples. Reads are fastest from compute in
`us-west-2`.

The two canopy height datasets are read through [Arraylake](https://docs.earthmover.io)
for now. Their READMEs cover sign-in.

## Running a notebook

```sh
cd agb-100m-global
conda env create -f environment.yml
conda activate aws-agb-env
```

Then open `get-to-know-a-dataset.ipynb` in Jupyter or VS Code with that environment's
kernel, and run it top to bottom. Each folder's `environment.yml` names its own
environment, and the canopy height notebooks also need a one-time `al auth login`.

## Repository layout

```
open-data-examples/
├── agb-100m-global/
│   ├── README.md
│   ├── get-to-know-a-dataset.ipynb
│   ├── environment.yml
│   └── GADM41_USA.5.19_1.geojson    example boundary (Los Angeles County)
├── tree-height-naip-5m-conus/
│   ├── README.md
│   ├── get-to-know-a-dataset.ipynb
│   ├── environment.yml
│   └── aoi/                         Caldor Fire and Dixie Fire areas of interest
└── tree-height-naip-30m-conus/
    ├── README.md
    ├── get-to-know-a-dataset.ipynb
    └── environment.yml
```

## Questions and feedback

Open an issue in this repository. For questions about using open data on AWS, you can also
ask on [AWS re:Post](https://repost.aws/tags/TApd0Wl5P8S9O6riTWmh-cGw/aws-open-data) under
the AWS Open Data tag.

## Citing the data

> **TODO before publishing:** add each dataset's license and citation.

In a manuscript's Data Availability section, cite the dataset's Registry of Open Data page,
for example: *"Data are available at registry.opendata.aws/&lt;dataset&gt;."*
