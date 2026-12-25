# Map tiles for the hiking app

Rocks, contour lines and trails of the Alps and of all of Italy as vector tiles for zoom 12 and 13, under `{z}/{x}/{y}.pbf`. The hiking map of the app loads them from
the website of this repository, wherever no public map service has the same. They are made with `scripts/map` of the app.

| Layer | From | License |
| --- | --- | --- |
| Contour lines in Italy, and the shape of rocks there | [TINITALY 1.1](https://doi.org/10.13127/tinitaly/1.1), Tarquini S. et al., INGV | CC BY 4.0 |
| Contour lines and the shape of rocks in France | RGE ALTI, IGN | Licence Ouverte 2.0 |
| The shape of rocks elsewhere | [Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) | [see its sources](https://github.com/tilezen/joerd/blob/master/docs/attribution.md) |
| Where rocks are, trails and field tracks | [Overture Maps](https://overturemaps.org), © OpenStreetMap contributors | ODbL 1.0 |

Because of the last one, the tiles as a whole are available under the [Open Database License](https://opendatacommons.org/licenses/odbl/1-0/).

A new version replaces the old one. A new start of the history (`git checkout --orphan`) and a forced push keep the repository small.
