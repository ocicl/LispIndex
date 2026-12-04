# Geospatial: Data-Formats

5 libraries

---

## geowkt

**System Name:** `geowkt`

**Purpose:** Offline GeoWKT (Well-Known Text) database for EPSG coordinate reference systems.

**Why Use It:**
- **Offline Database**: No network required for EPSG lookups
- **EPSG Codes**: Query by numeric EPSG code
- **Projection Names**: Also query by projection name string
- **A-list Output**: Returns data as nested a-lists
- **Spatial Reference**: Data from spatialreference.org
- **GIS**: Coordinate system definitions

**Best For:** GIS applications, coordinate transformations, mapping software.

**Note:** Eliminates network dependency for CRS lookups.

**ocicl recipes:** [geowkt](https://github.com/ocicl/geowkt/blob/master/README.org)

**ocicl registry names:** `geowkt`

---


## cl-ewkb

**System Name:** `cl-ewkb`

**Purpose:** OGC Well-Known Binary geometry data with PostGIS 3d/4d extensions.

**Why Use It:**
- **PostGIS Integration**: Full support for PostGIS extended WKB with SRID, 3D, 4D geometries
- **CLOS API**: Object-oriented interface for geographic geometry manipulation
- **Encoding/Decoding**: Bidirectional conversion between WKB and CL structures

**Best For:** GIS applications, spatial databases, geographic data processing.

**Note:** No explicit license mentioned.

**ocicl recipes:** [cl-ewkb](https://github.com/ocicl/cl-ewkb/blob/master/README.org)

**ocicl registry names:** `cl-ewkb`

---


## cl-las

**System Name:** `cl-las`

**Purpose:** LAS (LiDAR) file format reader and writer.

**Why Use It:**
- **LiDAR Data**: Read and write LAS point cloud format
- **Geospatial**: Process 3D geospatial data
- **Point Clouds**: Handle large point cloud datasets

**Best For:** GIS applications, 3D mapping, LiDAR data processing.

**Note:** LAS/LAZ file format support.

**ocicl recipes:** [cl-las](https://github.com/ocicl/cl-las/blob/master/README.org)

**ocicl registry names:** `cl-las`

---


## cl-geos

**System Name:** `cl-geos`

**Purpose:** Common Lisp bindings to GEOS.

**Why Use It:**
- **Geometric Objects**: Create points, lines, rings, polygons and similar objects
- **Spatial Queries**: Query for intersections, area, centroid and so on
- **GEOS Bindings**: Wraps most of the GEOS API for I/O, predicates and topology

**Best For:** Common Lisp programs doing geometric and spatial operations backed by GEOS.

**Note:** Requires the GEOS library and is in beta; it exports `INTERSECTION` and `UNION`, which conflict with CL symbols and need shadowing.

**Upstream:** [Project source](https://github.com/daewok/cl-geos)

**ocicl recipes:** [cl-geos](https://github.com/ocicl/cl-geos/blob/master/README.org)

---


## osmpbf

**System Name:** `osmpbf`

**Purpose:** Reads OpenStreetMap data in Protocolbuffer Binary Format.

**Upstream:** [Project source](https://git.theta.eu.org/eta/osmpbf)

**ocicl recipes:** [osmpbf](https://github.com/ocicl/osmpbf/blob/master/README.org)

---
