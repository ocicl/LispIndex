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

**Why Use It:**
- **BGAPI Protocol**: Drives Silicon Labs Bluetooth and 802.15.4 NCP targets over a serial port or socket
- **XAPI Driven**: Reads the SDK's XML XAPI file to provide every class, command, event and enum
- **Run or Compile Time**: The command surface can be resolved at run time or generated into functions at compile time
- **pyBGAPI Port**: Byte-level faithful port of pyBGAPI, using its test vectors as the test suite
- **Device Simulator**: `bgapi/sim` acts as the device, so hosts can be tested with no hardware

**Best For:** Developing and testing Bluetooth NCP hosts from Common Lisp.

**Upstream:** [Project source](https://github.com/lispnik/bgapi)

**ocicl recipes:** [bgapi](https://github.com/ocicl/bgapi/blob/main/README.org)

**ocicl registry names:** `bgapi`, `bgapi/cli`, `bgapi/core`, `bgapi/def`, `bgapi/nus`, `bgapi/sim`, `bgapi/xapi`

---


## ble

**System Names:** `ble`, `ble/core`

**Purpose:** A Bluetooth Low Energy library for SBCL on Linux.

**Why Use It:**
- **BLE on Linux**: Bluetooth Low Energy library for SBCL using HCI sockets
- **Scanning and Advertising**: Adapter enumeration, LE scanning and extended advertising
- **GATT Client**: ATT/GATT client that runs over either of two transports
- **NUS Bridge**: Example bridging a Nordic UART peripheral to a pseudo-terminal

**Best For:** Talking to Bluetooth Low Energy peripherals from SBCL on Linux.

**Note:** SBCL on Linux only; it does not speak BR/EDR protocols such as SPP.

**Upstream:** [Project source](https://github.com/lispnik/ble/archive/refs/tags/v0.3.0.tar.gz)

**ocicl recipes:** [ble](https://github.com/ocicl/ble/blob/main/README.org)

**ocicl registry names:** `ble`, `ble/core`

---


## cl-k8055

**System Name:** `cl-k8055`

**Purpose:** Interface to Velleman's K8055D USB kit.

**Why Use It:**
- **Digital and Analog I/O**: Read inputs and set outputs with `digital`, `analog`, `analogf` and `analogv`
- **Counters**: `counter` and `reset-counter` access the board counters
- **Voltage Mapping**: Adjust the default voltage mapping with the `voltage` accessor
- **Bundled Driver**: Includes the K8055 driver library for x86-64 and ARM

**Best For:** Controlling a Velleman K8055 USB experiment board from Lisp.

**Note:** Uses the K8055 Linux driver and needs udev rules installed to run without administrator privileges.

**Upstream:** [Project source](https://codeberg.org/shinmera/cl-k8055)

**ocicl recipes:** [cl-k8055](https://github.com/ocicl/cl-k8055/blob/master/README.org)

---


## cl-libiio

**System Name:** `cl-libiio`

**Purpose:** Common Lisp bindings for libiio.

**Why Use It:**
- **Complete Bindings**: CFFI bindings for Analog Devices libiio v0.18
- **Consistent Errors**: All functions return NIL plus an error code and message on failure
- **Extra Helpers**: Exports extra functions not in libiio, such as `iio-channel-get-type`

**Best For:** Accessing Industrial I/O devices through libiio from Lisp.

**Note:** Needs `libiio.so.0.18` installed.

**Upstream:** [Project source](https://github.com/mihaiolteanu/cl-libiio)

**ocicl recipes:** [cl-libiio](https://github.com/ocicl/cl-libiio/blob/master/README.org)

---


## cl-libinput

**System Name:** `cl-libinput`

**Purpose:** Common Lisp wrapper for libinput.

**Why Use It:**
- **libinput Interface**: Common Lisp interface to libinput, the input device library for Wayland compositors
- **Event Handling**: Query event types and read keyboard and pointer events
- **Origin**: Developed mainly in support of the ulubis compositor

**Best For:** Reading keyboard and pointer input in a Lisp Wayland compositor.

**Note:** Feature incomplete; requires libinput.

**Upstream:** [Project source](https://github.com/malcolmstill/cl-libinput)

**ocicl recipes:** [cl-libinput](https://github.com/ocicl/cl-libinput/blob/master/README.org)

---


## cl-libusb

**System Name:** `cl-libusb`

**Purpose:** Common Lisp bindings to libusb-0.1.

**Why Use It:**
- **Two Systems**: `libusb-ffi` is a lispified FFI and `cl-libusb` is an easier interface
- **Static Vectors**: Buffers are unsigned-byte static vectors
- **Bulk and Interrupt**: Includes `usb-bulk-write`, `usb-interrupt-write` and matching read functions

**Best For:** Talking to USB devices through libusb-0.1 from Lisp.

**Note:** Not complete but should be usable; static vectors must be freed with `free-static-vector`.

**Upstream:** [Project source](https://github.com/soemraws/cl-libusb)

**ocicl recipes:** [cl-libusb](https://github.com/ocicl/cl-libusb/blob/master/README.org)

---


## cl-opendaq

**System Name:** `opendaq`

**Purpose:** Cl-opendaq wraps the openDAQ API allowing you to interact with data acquisition devices from lisp.

**Why Use It:**
- **openDAQ Bindings**: Interact with openDAQ data acquisition devices from Lisp
- **Native Binaries**: Prebuilt binaries for x64 Linux, x64 Windows and ARM macOS download automatically on first load
- **Device Access**: Discover devices, set properties and read samples with a stream reader
- **Simulator Device**: Quickstart reads from a `daqref://` reference device

**Best For:** Reading data from openDAQ devices in Lisp.

**Note:** Developed against SBCL.

**Upstream:** [Project source](https://github.com/adolenc/cl-opendaq)

**ocicl recipes:** [cl-opendaq](https://github.com/ocicl/cl-opendaq/blob/main/README.org)

**ocicl registry names:** `opendaq`

---


## hu.dwim.bluez

**System Name:** `hu.dwim.bluez`

**Purpose:** BlueZ Bluetooth bindings for Common Lisp.

**Why Use It:**
- **Bluez FFI**: Common Lisp FFI for Bluez (libbluetooth), a Bluetooth stack for Linux
- **Generated Definitions**: CFFI definitions generated from the C headers using CFFI/C2FFI
- **Full C API**: The entire C side of the Bluez API is available

**Best For:** Experimenting with Bluetooth on Linux from the Lisp REPL.

**Note:** Little-endian only for now.

**Upstream:** [Project source](https://github.com/hu-dwim/hu.dwim.bluez)

**ocicl recipes:** [hu.dwim.bluez](https://github.com/ocicl/hu.dwim.bluez/blob/master/README.org)

---


## keynub-licdongle

**System Name:** `keynub-licdongle`

**Purpose:** CFFI bindings for querying and managing KeyNub USB license dongles.

**Why Use It:**
- **Dongle SDK Binding**: CFFI binding over the flat C API of the KeyNub USB-C license dongle SDK
- **No Driver**: The dongle is a vendor-defined USB HID device, so no driver install is needed
- **Cross-Platform**: SDK targets Windows, Linux and macOS
- **Samples**: Common Lisp sample code is provided alongside the binding

**Best For:** Lisp applications that license software with a KeyNub USB dongle.

**Upstream:** [Project source](https://github.com/AB-KeyNub/KeyNub-SDK)

**ocicl recipes:** [keynub-licdongle](https://github.com/ocicl/keynub-licdongle/blob/main/README.org)

**ocicl registry names:** `keynub-licdongle`

---


## ud18

**System Names:** `ud18`, `ud18/core`, `ud18/ble`, `ud18/cli`

**Purpose:** ATORCH UD18 USB/DC power meter over BLE.

**Why Use It:**
- **BLE Scanning**: Scans for ATORCH UD18 USB/DC power meters over Bluetooth LE
- **Measurement Decoding**: Decodes the meter's measurement stream
- **Command-Line Tool**: `ud18 scan` and `ud18 monitor` print readings such as volts, amps, watts and Wh
- **Documented Protocol**: Separates confirmed from inferred findings about the reverse-engineered protocol

**Best For:** Best for reading live measurements from an ATORCH UD18 power meter from Lisp or the command line.

**Note:** The wire protocol is undocumented and was reverse-engineered from a single unit.

**Upstream:** [Project source](https://github.com/lispnik/ud18/archive/refs/tags/v0.1.0.tar.gz)

**ocicl recipes:** [ud18](https://github.com/ocicl/ud18/blob/main/README.org)

**ocicl registry names:** `ud18`, `ud18/ble`, `ud18/cli`, `ud18/core`

---
