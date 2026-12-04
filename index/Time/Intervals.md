# Time: Intervals

2 libraries

---

## periods

**System Name:** `periods`

**Purpose:** Time ranges and time interval manipulation library.

**Why Use It:**
- **Time Ranges**: Contiguous and discontiguous time ranges
- **Durations**: Manipulate time distances
- **Series Integration**: Works with series library
- **local-time Based**: Built on local-time foundation
- **Rich Operations**: Intersection, union, difference of time ranges
- **Flexible**: Express almost any type of time expression

**Best For:** Complex time range calculations, scheduling systems.

**Note:** Extends local-time with interval and range operations.

**ocicl recipes:** [periods](https://github.com/ocicl/periods/blob/master/README.org)

**Additional ASDF systems:** `periods-series`

**ocicl registry names:** `periods`, `periods-series`

---


## time-interval

**System Name:** `time-interval`

**Purpose:** Representation of periods of time such as 3 years, 4 months and 5 days.

**Why Use It:**
- **Flexible Intervals**: Encodes time intervals such as "6 months from July 1, 2008"
- **Calendar Aware**: A length like 6 months cannot be uniquely expressed as days or hours
- **Exact Times**: Computes an exact time from a starting time and an interval
- **local-time Based**: Relies on local-time timestamps

**Best For:** Date arithmetic with calendar-dependent spans like months.

**Upstream:** [Project source](https://github.com/slyrus/time-interval)

**ocicl recipes:** [time-interval](https://github.com/ocicl/time-interval/blob/master/README.org)

**ocicl registry names:** `time-interval`

---
