# Pole of Inaccessibility

> **The farthest inland point from any ocean coastline for every country on Earth.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://middleofcountries.github.io/pole-of-inaccessibility/)
[![Countries](https://img.shields.io/badge/Countries-196-blue.svg)]()
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25569462.svg)](https://doi.org/10.5281/zenodo.25569462)

**[🌐 Live Map](https://middleofcountries.github.io/pole-of-inaccessibility/)** · **[GitHub](https://github.com/middleofcountries/pole-of-inaccessibility)** · **[Issues](https://github.com/middleofcountries/pole-of-inaccessibility/issues)**

---

## What is the Pole of Inaccessibility?

The **Pole of Inaccessibility** (POI) of a country is the point within its borders that is **farthest from any ocean coastline** — the most geographically remote inland location.

For landlocked countries, this is calculated relative to their national borders.

## Most Remote Points on Earth

| Country | POI Coordinates | Distance from Sea |
|---------|----------------|-------------------|
| China (Xinjiang) | 43.0°N, 86.7°E | ~2,600 km |
| Russia (Siberia) | 66.3°N, 90.0°E | ~1,500 km |
| United States | 43.4°N, 101.9°W | ~1,650 km |
| Canada | 58.5°N, 95.0°W | ~1,500 km |
| Kazakhstan | 50.4°N, 60.5°E | ~1,200 km |

## Methodology

The true Pole of Inaccessibility requires Chebyshev center algorithms or Voronoi analysis on coastal polygons. This dataset uses:
- Well-documented POI coordinates for large countries (from academic sources)
- Centroid-based approximations for smaller countries
- All coordinates on WGS84 ellipsoid

## Data

Download: [`data/poi.json`](data/poi.json)

## Related Projects

| Project | Description |
|---------|-------------|
| [Middle of Countries](https://middleofcountries.github.io) | Geographic centers of every country |
| [World Centroids API](https://middleofcountries.github.io/world-centroids-api/) | Dataset in JSON/GeoJSON/CSV/SQL |
| [Distance Calculator](https://middleofcountries.github.io/distance-between-countries/) | Distance between country centers |


## Academic Citation

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25569462.svg)](https://doi.org/10.5281/zenodo.25569462)

> **Middle of Countries.** (2026). Middle of Countries: Geographic Centers (Centroids) of All Countries [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25569462

```
Middle of Countries. (2026). Middle of Countries: Geographic Centers
(Centroids) of All Countries [Data set]. Zenodo.
https://doi.org/10.5281/zenodo.25569462
```

## License

MIT License · Contact via [GitHub Issues](https://github.com/middleofcountries/pole-of-inaccessibility/issues)
