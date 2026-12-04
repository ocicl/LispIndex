# Graphics: Geometry

3 libraries

---

## glu-tessellate

**System Name:** `glu-tessellate`

**Purpose:** Triangulation library wrapping GLU tessellation routines for polygon triangulation.

**Why Use It:**
- **Triangulation**: Convert polygons to triangles
- **Concave Polygons**: Handles concave shapes
- **Holes**: Supports polygons with holes
- **Winding Rules**: Multiple winding rule options
- **Simple API**: Single function (tessellate)
- **Consistent Output**: Returns counter-clockwise triangles by default
- **GLU Wrapper**: Uses standard GLU library

**Best For:** Graphics applications, polygon rendering, computational geometry.

**Note:** Requires GLU to be installed on the system.

**ocicl recipes:** [glu-tessellate](https://github.com/ocicl/glu-tessellate/blob/master/README.org)

**ocicl registry names:** `glu-tessellate`

---


## manifolds

**System Name:** `manifolds`

**Purpose:** Various manifold mesh algorithms.

**Why Use It:**
- **Mesh Algorithms**: Manifold mesh manipulation and analysis
- **3D Math**: Integration with 3d-math and 3d-spaces
- **Miniball**: Minimum bounding sphere computation
- **Normalization**: Mesh normalization operations
- **3D Graphics**: Foundation for 3D graphics operations
- **Documentation**: Comprehensive documentation

**Best For:** 3D graphics applications, mesh processing, computational geometry, or game development requiring mesh algorithms.

**ocicl recipes:** [manifolds](https://github.com/ocicl/manifolds/blob/master/README.org)

**ocicl registry names:** `manifolds`

---


## quickhull

**System Name:** `quickhull`

**Purpose:** An implementation of the Quickhull convex hull construction algorithm.

**Why Use It:**
- **Convex Hull**: Efficient 3D convex hull computation
- **3D Math**: Integration with 3d-math library
- **Fast Algorithm**: O(n log n) average case performance
- **Documented**: Comprehensive documentation
- **Game Development**: Useful for collision detection and physics
- **Graphics**: Essential for computational geometry tasks
- **Zlib License**: Permissive licensing

**Best For:** Game development, computational geometry, physics simulations, or 3D graphics applications requiring convex hull operations.

**ocicl recipes:** [quickhull](https://github.com/ocicl/quickhull/blob/master/README.org)

**ocicl registry names:** `quickhull`

---
