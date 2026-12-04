# System: Hardware

15 libraries

---

## cl-gpio

**System Name:** `cl-gpio`

**Purpose:** GPIO (General Purpose Input/Output) control library.

**Why Use It:**
- **GPIO Control**: Control GPIO pins from Common Lisp
- **Embedded Systems**: Interface with hardware on embedded systems
- **Raspberry Pi**: Great for Raspberry Pi projects

**Best For:** Embedded systems and hardware interfacing projects.

**Note:** Repository moved to Codeberg.

**ocicl recipes:** [cl-gpio](https://github.com/ocicl/cl-gpio/blob/master/README.org)

**ocicl registry names:** `cl-gpio`

---


## cl-nxt

**System Name:** `nxt`

**Purpose:** Lego Mindstorm NXT interface over Bluetooth, USB or TCP proxy.

**Why Use It:**
- **NXT Control**: Program and control Lego Mindstorm NXT robots
- **Multiple Interfaces**: Connect via Bluetooth, USB, or network proxy
- **Motor Control**: Control NXT motors programmatically
- **Sensor Access**: Read data from NXT sensors
- **Command Infrastructure**: Full implementation of NXT command protocol

**Best For:** Robotics education, Lego NXT projects, robotic control systems.

**Note:** BSD License.

**ocicl recipes:** [cl-nxt](https://github.com/ocicl/cl-nxt/blob/master/README.org)

**Additional ASDF systems:** `nxt-proxy`

**ocicl registry names:** `nxt`, `nxt-proxy`

---


## cl-spidev

**System Name:** `cl-spidev`

**Purpose:** Library for the Linux SPIDEV kernel module for hobby kits like Raspberry Pi.

**Why Use It:**
- **SPI Protocol**: Interface with SPI devices on Linux systems
- **Raspberry Pi**: Control SPI devices on Raspberry Pi and similar boards
- **CFFI Bindings**: Foreign function interface to Linux kernel module
- **Low-level Control**: Direct access to SPI hardware features
- **IOCTL Support**: Complete ioctl command support for SPI configuration

**Best For:** Embedded systems, IoT projects, Raspberry Pi hardware control, sensor interfacing.

**Note:** zlib License. By Yukari Hafner.

**ocicl recipes:** [cl-spidev](https://github.com/ocicl/cl-spidev/blob/master/README.org)

**ocicl registry names:** `cl-spidev`

---


## cserial-port

**System Name:** `cserial-port`

**Purpose:** Library for serial communication inspired by LispWorks' serial-port.

**Why Use It:**
- **Serial Communication**: Access serial ports from Common Lisp
- **Cross-Platform**: Unix/Linux/MacOS and Windows support
- **Gray Streams**: Serial ports as Gray streams for standard I/O
- **LispWorks Compatible**: API inspired by LispWorks serial-port
- **CFFI-Based**: Portable FFI implementation

**Best For:** Hardware interfacing, embedded systems communication, IoT devices, serial device control.

**Note:** MIT licensed. Depends on CFFI, trivial-gray-streams, osicat (Unix/Linux/MacOS).

**ocicl recipes:** [cserial-port](https://github.com/ocicl/cserial-port/blob/master/README.org)

**ocicl registry names:** `cserial-port`

---


## mtif

**System Name:** `mtif`

**Purpose:** An interface to the MacOS MultiTouch framework.

**Why Use It:**
- **MultiTouch Support**: Access MacOS multitouch events
- **FFI Bindings**: CFFI bindings to MultiTouch framework
- **MacOS Specific**: Native MacOS trackpad support
- **Touch Events**: Handle complex touch gestures

**Best For:** MacOS applications needing access to trackpad multitouch gestures and events.

**ocicl recipes:** [mtif](https://github.com/ocicl/mtif/blob/master/README.org)

**ocicl registry names:** `mtif`

---


## bgapi

**System Names:** `bgapi`, `bgapi/cli`, `bgapi/core`, `bgapi/def`, `bgapi/nus`, `bgapi/sim`, `bgapi/xapi`

**Purpose:** A Common Lisp library for the Silicon Labs BGAPI protocol for driving Bluetooth NCP radios.

**Upstream:** [Project source](https://github.com/lispnik/bgapi)

**ocicl recipes:** [bgapi](https://github.com/ocicl/bgapi/blob/main/README.org)

**ocicl registry names:** `bgapi`, `bgapi/cli`, `bgapi/core`, `bgapi/def`, `bgapi/nus`, `bgapi/sim`, `bgapi/xapi`

---


## ble

**System Names:** `ble`, `ble/core`

**Purpose:** A Bluetooth Low Energy library for SBCL on Linux.

**Upstream:** [Project source](https://github.com/lispnik/ble/archive/refs/tags/v0.3.0.tar.gz)

**ocicl recipes:** [ble](https://github.com/ocicl/ble/blob/main/README.org)

**ocicl registry names:** `ble`, `ble/core`

---


## cl-k8055

**System Name:** `cl-k8055`

**Purpose:** Interface to Velleman's K8055D USB kit.

**Upstream:** [Project source](https://codeberg.org/shinmera/cl-k8055)

**ocicl recipes:** [cl-k8055](https://github.com/ocicl/cl-k8055/blob/master/README.org)

---


## cl-libiio

**System Name:** `cl-libiio`

**Purpose:** Common Lisp bindings for libiio.

**Upstream:** [Project source](https://github.com/mihaiolteanu/cl-libiio)

**ocicl recipes:** [cl-libiio](https://github.com/ocicl/cl-libiio/blob/master/README.org)

---


## cl-libinput

**System Name:** `cl-libinput`

**Purpose:** Common Lisp wrapper for libinput.

**Upstream:** [Project source](https://github.com/malcolmstill/cl-libinput)

**ocicl recipes:** [cl-libinput](https://github.com/ocicl/cl-libinput/blob/master/README.org)

---


## cl-libusb

**System Name:** `cl-libusb`

**Purpose:** Common Lisp bindings to libusb-0.1.

**Upstream:** [Project source](https://github.com/soemraws/cl-libusb)

**ocicl recipes:** [cl-libusb](https://github.com/ocicl/cl-libusb/blob/master/README.org)

---


## cl-opendaq

**System Name:** `opendaq`

**Purpose:** Cl-opendaq wraps the openDAQ API allowing you to interact with data acquisition devices from lisp.

**Upstream:** [Project source](https://github.com/adolenc/cl-opendaq)

**ocicl recipes:** [cl-opendaq](https://github.com/ocicl/cl-opendaq/blob/main/README.org)

**ocicl registry names:** `opendaq`

---


## hu.dwim.bluez

**System Name:** `hu.dwim.bluez`

**Purpose:** BlueZ Bluetooth bindings for Common Lisp.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.bluez)

**ocicl recipes:** [hu.dwim.bluez](https://github.com/ocicl/hu.dwim.bluez/blob/master/README.org)

---


## keynub-licdongle

**System Name:** `keynub-licdongle`

**Purpose:** CFFI bindings for querying and managing KeyNub USB license dongles.

**Upstream:** [Project source](https://github.com/AB-KeyNub/KeyNub-SDK)

**ocicl recipes:** [keynub-licdongle](https://github.com/ocicl/keynub-licdongle/blob/main/README.org)

**ocicl registry names:** `keynub-licdongle`

---


## ud18

**System Names:** `ud18`, `ud18/core`, `ud18/ble`, `ud18/cli`

**Purpose:** ATORCH UD18 USB/DC power meter over BLE.

**Upstream:** [Project source](https://github.com/lispnik/ud18/archive/refs/tags/v0.1.0.tar.gz)

**ocicl recipes:** [ud18](https://github.com/ocicl/ud18/blob/main/README.org)

**ocicl registry names:** `ud18`, `ud18/ble`, `ud18/cli`, `ud18/core`

---
