# Input: Gamepads

2 libraries

---

## cl-gamepad

**System Name:** `org.shirakumo.fraf.gamepad`

**Purpose:** Cross-platform access to gamepads, joysticks, and HID devices.

**Why Use It:**
- **Standardized Labels**: Maps device features to portable button/axis labels
- **Haptic Feedback**: Rumble support where hardware/drivers allow
- **Event-Based**: Poll events with timeout for efficient threaded operation

**Best For:** Game input, controller support, interactive applications.

**Note:** Supports Linux evdev, macOS/iOS IOKit, Windows DirectInput.

**ocicl recipes:** [cl-gamepad](https://github.com/ocicl/cl-gamepad/blob/master/README.org)

**Additional ASDF systems:** `cl-gamepad`

**ocicl registry names:** `cl-gamepad`

---


## sdl2-game-controller-db

**System Name:** `sdl2-game-controller-db`

**Purpose:** Provides gamepad bindings for cl-sdl2.

**Upstream:** [Project source](https://github.com/cbaggers/sdl2-game-controller-db)

**ocicl recipes:** [sdl2-game-controller-db](https://github.com/ocicl/sdl2-game-controller-db/blob/master/README.org)

**ocicl registry names:** `sdl2-game-controller-db`

---
