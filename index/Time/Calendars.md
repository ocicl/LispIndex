# Time: Calendars

5 libraries

---

## calendar-times

**System Name:** `calendar-times`

**Purpose:** Calendar time library with zoned calendar times built on LOCAL-TIME.

**Why Use It:**
- **Zoned Times**: Calendar times with timezone support
- **Calendar Calculations**: Calendar-based time calculations
- **LOCAL-TIME Extension**: Built on top of LOCAL-TIME library
- **Time Comparisons**: Compare calendar times
- **Time Adjustments**: Adjust calendar times

**Best For:** Applications requiring calendar-based time calculations with timezone awareness.

**ocicl recipes:** [calendar-times](https://github.com/ocicl/calendar-times/blob/master/README.org)

**ocicl registry names:** `calendar-times`

---


## cl-ganzhi

**System Name:** `cl-ganzhi`

**Purpose:** Convert Gregorian dates to Chinese GanZhi (Sexagenary Cycle) calendar.

**Why Use It:**
- **Calendar Conversion**: Convert between Gregorian and Chinese calendar systems
- **Astronomical**: Accurate GanZhi calendar calculations
- **Local Time**: Integrates with local-time library

**Best For:** Chinese calendar applications, astrological software, cultural date conversions.

**Note:** 3-Clause BSD by Jin ChunHe.

**ocicl recipes:** [cl-ganzhi](https://github.com/ocicl/cl-ganzhi/blob/master/README.org)

**ocicl registry names:** `cl-ganzhi`

---


## iclendar

**System Name:** `iclendar`

**Purpose:** iCalendar format library for reading and writing RFC 5545 calendar data.

**Why Use It:**
- **iCalendar Format**: Read and write .ics files
- **RFC 5545**: Standard calendar data interchange
- **Calendar Events**: Parse and generate events
- **MOP-based**: Extensible component system
- **Serialization**: Calendar to/from iCalendar format
- **Standards Compliant**: Full iCalendar support

**Best For:** Calendar applications, event scheduling, calendar import/export.

**Note:** Licensed under zlib. Author: Yukari Hafner (Shinmera). Note: "lirbary" typo in description.

**ocicl recipes:** [iclendar](https://github.com/ocicl/iclendar/blob/master/README.org)

**ocicl registry names:** `iclendar`

---


## iso

**System Name:** `eclecticse.iso-8601-date`

**Purpose:** Miscellaneous date routines based around ISO-8601 representation.

**Why Use It:**
- **ISO-8601**: Parse and format ISO-8601 dates
- **Date Utilities**: Common date operations
- **Local-Time**: Integration with local-time library
- **Standard Format**: Web-standard date representation
- **Interoperability**: Standard date interchange

**Best For:** Date parsing, web APIs, date serialization, timestamp handling.

**Note:** Licensed under LLGPL. Author: David K. Trudgett. Note: Actual system name is eclecticse.iso-8601-date.

**ocicl recipes:** [iso-8601-date](https://github.com/ocicl/iso-8601-date/blob/master/README.org)

**ocicl registry names:** `eclecticse.iso-8601-date`

---


## omer-count

**System Name:** `eclecticse.omer`

**Purpose:** Script to assist in counting the time period between Pesach and Shavuot (Counting of the Omer).

**Why Use It:**
- **Jewish Calendar**: Count the Omer period
- **Pesach to Shavuot**: Track 49-day period
- **Date Calculation**: Uses local-time for date handling
- **Religious Observance**: Aid in Jewish ritual observance
- **Simple Interface**: Easy-to-use counting script

**Best For:** Jewish religious observance of counting the Omer, or applications requiring Hebrew calendar functionality.

**ocicl recipes:** [omer-count](https://github.com/ocicl/omer-count/blob/master/README.org)

**ocicl registry names:** `eclecticse.omer`

---
