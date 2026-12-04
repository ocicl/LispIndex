# Data-Formats: Loaders

1 libraries

---

## dataloader

**System Name:** `dataloader`

**Purpose:** Universal loader for various data formats (images, audio, data files).

**Why Use It:**
- **Auto-Detection**: Automatically detects file types via libmagic
- **Multiple Formats**: PNG, JPG, TIFF, CSV, TSV, WAV, NPY
- **NUMCL Arrays**: Returns numcl-compatible arrays
- **Consistent Interface**: Uniform interface across formats
- **Image Loading**: Images as width×height×channels arrays
- **Audio Loading**: Sound files as 1D (mono) or 2D (stereo) arrays
- **NumPy**: Load numpy files

**Best For:** Loading image/audio/data files into arrays for machine learning.

**ocicl recipes:** [dataloader](https://github.com/ocicl/dataloader/blob/master/README.org)

**ocicl registry names:** `dataloader`

---
