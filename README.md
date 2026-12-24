# Terrain data

A compact, offline basemap derived from [Natural Earth](https://www.naturalearthdata.com/). The file contains shaded relief, roads, coastlines, lakes, rivers, urban areas and regional boundaries. It contains no weather observations or user locations.

The BM02 file stores a 24 by 16 grid of four-degree cells and one overview. Coordinates use delta encoding. Terrain samples and vectors are compressed independently in each cell. The file name includes the SHA-256 digest of the complete file.

The compiled dataset is distributed under the [MIT license](LICENSE). The underlying [Natural Earth data is in the public domain](https://www.naturalearthdata.com/about/terms-of-use/). The geometry is simplified for orientation only.
