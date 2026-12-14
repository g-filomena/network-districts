# network-districts

Urban regions identified from the street network by community detection, compared with the
neighbourhoods people draw, and their structure compared across cities. Built on
[cityImage](https://github.com/g-filomena/cityImage).

## Notebooks

Run in order; each reads what the previous one wrote to `data/`.

| | |
|---|---|
| `01. Data Acquisition.ipynb` | Drive network and barriers from OpenStreetMap for Boston, New York and Chicago; streets crossing a barrier (`sep_barr`). |
| `02. Community Detection.ipynb` | Regions from the dual and the primal graph, with and without the streets crossing a barrier: Clauset-Newman-Moore, label propagation, Walktrap, Louvain. |
| `03. Validation against Drawn Neighbourhoods.ipynb` | Regions against the neighbourhoods residents drew, street segment by street segment: adjusted Rand index, homogeneity, completeness, V-measure, adjusted mutual information. |
| `04. Regional Structure Across Cities.ipynb` | Regional measures (continuity, connectivity, depth, complexity) and route deviations for 380 cities, from OpenStreetMap only. |
| `05. POI Clusters.ipynb` | Regions as clusters of amenities (HDBSCAN, agglomerative clustering). |

## Environment

```bash
conda env create -f environment.yml
conda activate network-districts
```

## Data

`data/` receives the layers 01 and 02 write, one set per city. They are not versioned: run 01
and 02 to make them. `data/validation/` holds the drawn neighbourhoods, one layer per city
(GeoPackage, through Git LFS: run `git lfs pull` after cloning):

- **New York and Chicago**: DNAinfo, *Draw Your Neighborhood* (2015),
  <https://github.com/DNAinfoData/Draw-Your-Neighborhood>, distributed under GPL-3.0. The
  per-drawing GeoJSON files of that repository are merged into `NewYork_drawn_hoods.gpkg` and
  `Chicago_drawn_hoods.gpkg`; the originals are not kept here.
- **Boston**: Bostonography, crowdsourced neighbourhood boundaries (2012–2017) and their
  consensus grid,
  <https://bostonography.com/2012/crowdsourced-neighborhood-boundaries-part-one-consensus/>.
  These are **not distributed** here; ask their authors. Placed in `data/validation/` as
  `Boston_drawn_hoods.gpkg` and `Boston_grid.gpkg`, they are used by 03, which otherwise scores
  New York and Chicago only.

`data/validation/sources.txt` lists the same sources. Scores and other outputs go to `output/`,
which is not tracked.

## Licence

GPL-3.0-or-later (see `LICENSE`), as [cityImage](https://github.com/g-filomena/cityImage) and the
DNAinfo drawings distributed in `data/validation/`.
