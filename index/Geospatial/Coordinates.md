# Geospatial: Coordinates

12 libraries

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


## cl-geocode

**System Name:** `cl-geocode`

**Purpose:** Common Lisp geocoding library.

**Upstream:** [Project source](https://github.com/e40/cl-geocode)

**ocicl recipes:** [cl-geocode](https://github.com/ocicl/cl-geocode/blob/master/README.org)

---


## cl-geoip

**System Name:** `cl-geoip`

**Purpose:** Wrapper around libGeoIP.

**Upstream:** [Project source](https://github.com/dasuxullebt/cl-geoip)

**ocicl recipes:** [cl-geoip](https://github.com/ocicl/cl-geoip/blob/master/README.org)

---


## cl-geos

**System Name:** `cl-geos`

**Purpose:** Common Lisp bindings to GEOS.

**Upstream:** [Project source](https://github.com/daewok/cl-geos)

**ocicl recipes:** [cl-geos](https://github.com/ocicl/cl-geos/blob/master/README.org)

---


## cl-quakeinfo

**System Name:** `cl-quakeinfo`

**Purpose:** Common Lisp API for USGS Earthquake info retrieval.

**Upstream:** [Project source](https://github.com/e40/cl-quakeinfo)

**ocicl recipes:** [cl-quakeinfo](https://github.com/ocicl/cl-quakeinfo/blob/master/README.org)

---


## osmpbf

**System Name:** `osmpbf`

**Purpose:** Reads OpenStreetMap data in Protocolbuffer Binary Format.

**Upstream:** [Project source](https://git.theta.eu.org/eta/osmpbf)

**ocicl recipes:** [osmpbf](https://github.com/ocicl/osmpbf/blob/master/README.org)

---


## utm

**System Name:** `utm`

**Purpose:** Lisp library for converting between latitude/longitude and UTM.

**Upstream:** [Project source](https://github.com/jl2/utm)

**ocicl recipes:** [utm](https://github.com/ocicl/utm/blob/master/README.org)

**ocicl registry names:** `utm`

---


## what3words

**System Name:** `what3words`

**Purpose:** What3words is a common lisp wrapper for the what3words.com api.

**Upstream:** [Project source](https://github.com/MartinEnders/what3words)

**ocicl recipes:** [what3words](https://github.com/ocicl/what3words/blob/master/README.org)

**ocicl registry names:** `what3words`

---
