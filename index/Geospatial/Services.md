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

**Why Use It:**
- **Forward Geocoding**: `place-to-location` turns an address or place name into latitude and longitude
- **Reverse Geocoding**: `location-to-place` turns coordinates back into a place name
- **Distance Calculation**: `distance-between` computes the distance between two locations
- **Low-Level API**: `make-location` builds locations from explicit latitude and longitude

**Best For:** Programs that need to convert between addresses and coordinates.

**Note:** Set `cl-geocode:*default-key*` before use, as shown in the README examples.

**Upstream:** [Project source](https://github.com/e40/cl-geocode)

**ocicl recipes:** [cl-geocode](https://github.com/ocicl/cl-geocode/blob/master/README.org)

---


## cl-geoip

**System Name:** `cl-geoip`

**Purpose:** Wrapper around libGeoIP.

**Why Use It:**
- **Country Lookup**: `get-country-code` returns the country code for an IP string, or NIL if not found
- **IPv4 and IPv6**: Opens separate IPv4 and IPv6 databases with `open-databases`
- **libGeoIP Wrapper**: Simple CFFI wrapper around basic libGeoIP functionality

**Best For:** Looking up the country of an IP address using local GeoIP databases.

**Note:** Tested only under SBCL on Linux x64; implements only the functionality the author needed.

**Upstream:** [Project source](https://github.com/dasuxullebt/cl-geoip)

**ocicl recipes:** [cl-geoip](https://github.com/ocicl/cl-geoip/blob/master/README.org)

---


## cl-quakeinfo

**System Name:** `cl-quakeinfo`

**Purpose:** Common Lisp API for USGS Earthquake info retrieval.

**Why Use It:**
- **USGS Data**: Retrieves recent earthquake data from USGS CSV feeds
- **Location Filtering**: Filters earthquakes by coordinates near a given place
- **City Names**: Uses cl-geocode to convert coordinates into city names

**Best For:** Looking up recent earthquakes near a place.

**Upstream:** [Project source](https://github.com/e40/cl-quakeinfo)

**ocicl recipes:** [cl-quakeinfo](https://github.com/ocicl/cl-quakeinfo/blob/master/README.org)

---


## what3words

**System Name:** `what3words`

**Purpose:** What3words is a common lisp wrapper for the what3words.com api.

**Why Use It:**
- **what3words API**: Common Lisp implementation of the what3words v2 API
- **Position to Words**: `position-to-three-words` converts coordinates to a three-word address
- **Words to Position**: `three-words-to-position` converts back
- **Languages**: `get-languages` lists supported languages

**Best For:** Best for geocoding with what3words addresses from Lisp.

**Note:** Needs a what3words API key.

**Upstream:** [Project source](https://github.com/MartinEnders/what3words)

**ocicl recipes:** [what3words](https://github.com/ocicl/what3words/blob/master/README.org)

**ocicl registry names:** `what3words`

---
