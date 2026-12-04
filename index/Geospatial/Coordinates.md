# Geospatial: Coordinates

8 libraries

---

## geodesic

**System Name:** `geodesic`

**Purpose:** Solve direct and inverse geodesic problems using Charles Karney's method.

**Why Use It:**
- **Geodesic Calculations**: Earth surface distance/bearing calculations
- **Accurate**: Implements Karney's high-accuracy method
- **Direct Problem**: Given start point and bearing, find end point
- **Inverse Problem**: Given two points, find distance and bearings
- **Scientific**: Based on published research (doi: 10.1007/s00190-012-0578-z)
- **Radians**: Angle utilities included

**Best For:** GIS applications, navigation, geospatial calculations.

**Note:** More accurate than simpler great circle calculations.

**ocicl recipes:** [geodesic](https://github.com/ocicl/geodesic/blob/master/README.org)

**ocicl registry names:** `geodesic`

---


## maidenhead

**System Name:** `maidenhead`

**Purpose:** Convert between latitude/longitude coordinates and Maidenhead locator system.

**Why Use It:**
- **lat/lon->maidenhead**: Convert coordinates to Maidenhead locator
- **maidenhead->lat/lon**: Convert locator back to coordinates
- **Ham Radio**: Standard grid locator system for amateur radio
- **Precision Control**: Optional center vs corner of grid square
- **Simple API**: Two main functions

**Best For:** Amateur radio applications, geographic grid referencing, location encoding.

**Note:** Used in ham radio to specify locations compactly.

**ocicl recipes:** [maidenhead](https://github.com/ocicl/maidenhead/blob/master/README.org)

**ocicl registry names:** `maidenhead`

---


## cl-haversine

**System Name:** `cl-haversine`

**Purpose:** Calculate great-circle distances using the Haversine formula.

**Why Use It:**
- **Geographic Distance**: Calculate distances between coordinates
- **Great Circles**: Accurate Earth surface distance calculations
- **Simple API**: Easy distance computation from lat/long

**Best For:** Mapping applications, geographic calculations, location-based services.

**Note:** Implementation of Haversine formula for geodesic distances.

---


## mgrs

**System Name:** `mgrs`

**Purpose:** Convert coordinates between Latitude/Longitude and MGRS.

**Why Use It:**
- **MGRS Conversion**: Military Grid Reference System support
- **Coordinate Conversion**: Convert between lat/lon and MGRS
- **UTM-UPS**: Built on utm-ups library
- **Geospatial**: Geospatial coordinate handling
- **Military Standard**: Standard military coordinate system
- **Mapping**: Support for mapping applications

**Best For:** Military applications, mapping systems, geospatial analysis, or applications requiring MGRS coordinate support.

**ocicl recipes:** [mgrs](https://github.com/ocicl/mgrs/blob/master/README.org)

**ocicl registry names:** `mgrs`

---


## olc

**System Name:** `olc`

**Purpose:** Convert geographic coordinates between Latitude/Longitude and Open Location Code.

**Why Use It:**
- **Geographic Encoding**: Encode locations as short codes
- **Open Location Code**: Implementation of Google's OLC system
- **Bidirectional**: Convert to and from lat/long
- **Plus Codes**: Generate and parse Plus Codes
- **Simple API**: Straightforward coordinate conversion
- **Testing**: Includes fiveam test suite
- **Standalone**: No external dependencies beyond testing

**Best For:** Encoding geographic locations as short, shareable codes (Plus Codes) for mapping applications.

**ocicl recipes:** [olc](https://github.com/ocicl/olc/blob/master/README.org)

**ocicl registry names:** `olc`

---


## open-location-code

**System Name:** `open-location-code`

**Purpose:** Open Location Code library (Plus Codes).

**Why Use It:**
- **Plus Codes**: Encode/decode Google Plus Codes
- **Geographic Encoding**: Convert lat/long to short codes
- **Area Representation**: Encode geographic areas as codes
- **Code Validation**: Validate Open Location Codes
- **Reader Syntax**: Custom reader syntax for codes
- **Comprehensive Tests**: CSV-based test suite from reference implementation
- **Standards Compliant**: Follows Open Location Code specification

**Best For:** Building location-based applications using Plus Codes for addressing and geographic referencing.

**ocicl recipes:** [open-location-code](https://github.com/ocicl/open-location-code/blob/master/README.org)

**ocicl registry names:** `open-location-code`

---


## utm-ups

**System Name:** `utm-ups`

**Purpose:** Convert geographic coordinates between Latitude/Longitude and UTM or UPS.

**Why Use It:**
- **Coordinate Conversion**: Lat/Lon to UTM/UPS and back
- **Geographic Systems**: Universal Transverse Mercator support
- **Polar Coordinates**: Universal Polar Stereographic support
- **Mapping Applications**: Essential for GIS and mapping
- **No Dependencies**: Pure Common Lisp implementation
- **GPL-3 License**: Free software licensing

**Best For:** GIS applications, mapping systems, geographic coordinate transformations.

**ocicl recipes:** [utm-ups](https://github.com/ocicl/utm-ups/blob/master/README.org)

**ocicl registry names:** `utm-ups`

---


## utm

**System Name:** `utm`

**Purpose:** Lisp library for converting between latitude/longitude and UTM.

**Why Use It:**
- **Lat/Lon to UTM**: `lat-lon-to-utm` converts latitude and longitude to UTM coordinates
- **UTM to Lat/Lon**: `utm-to-lat-lon` converts back, with negative zones for the southern hemisphere
- **Ellipsoid Choice**: Accepts an `:ellipsoid` such as "WGS72"; `ellipsoid-names` lists the options

**Best For:** Best for converting between geographic coordinates and UTM.

**Upstream:** [Project source](https://github.com/jl2/utm)

**ocicl recipes:** [utm](https://github.com/ocicl/utm/blob/master/README.org)

**ocicl registry names:** `utm`

---
