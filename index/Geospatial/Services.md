# Geospatial: Services

6 libraries

---

## geonames

**System Name:** `geonames`

**Purpose:** GeoNames API client for accessing geographical database and services.

**Why Use It:**
- **GeoNames API**: Access to extensive geographical database
- **Postal Codes**: Find nearby postal codes by location
- **Elevation**: ASTER GDEM elevation data
- **Country Info**: Country codes, timezone data
- **Location**: Latitude/longitude queries
- **Beta Quality**: APIs may change
- **Ultralisp**: Available on Ultralisp

**Best For:** Location-based apps, GIS, address validation, timezone lookup.

**Note:** Requires GeoNames API username. Beta quality software.

**ocicl recipes:** [geonames](https://github.com/ocicl/geonames/blob/master/README.org)

**ocicl registry names:** `geonames`

---


## cl-maxminddb

**System Name:** `cl-maxminddb`

**Purpose:** MaxMind DB file reader for GeoIP and geolocation data.

**Why Use It:**
- **GeoIP Lookups**: Query IP addresses for geographic information
- **Fast Performance**: Memory-mapped file access for speed
- **GeoLite2 Support**: Works with free GeoLite2 databases
- **Comprehensive Data**: Country, city, location, timezone information
- **Flexible API**: One-time or persistent database connections
- **Memory Efficient**: Optional mmap cleanup for memory-constrained environments

**Best For:** Web analytics, fraud detection, content localization, IP geolocation.

**Note:** Licensed under LGPL v3.

**ocicl recipes:** [cl-maxminddb](https://github.com/ocicl/cl-maxminddb/blob/master/README.org)

**ocicl registry names:** `cl-maxminddb`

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


## cl-quakeinfo

**System Name:** `cl-quakeinfo`

**Purpose:** Common Lisp API for USGS Earthquake info retrieval.

**Upstream:** [Project source](https://github.com/e40/cl-quakeinfo)

**ocicl recipes:** [cl-quakeinfo](https://github.com/ocicl/cl-quakeinfo/blob/master/README.org)

---


## what3words

**System Name:** `what3words`

**Purpose:** What3words is a common lisp wrapper for the what3words.com api.

**Upstream:** [Project source](https://github.com/MartinEnders/what3words)

**ocicl recipes:** [what3words](https://github.com/ocicl/what3words/blob/master/README.org)

**ocicl registry names:** `what3words`

---
