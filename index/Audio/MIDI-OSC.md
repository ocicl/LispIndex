# Audio: MIDI-OSC

4 libraries

---

## fosc

**System Name:** `fosc`

**Purpose:** Efficient Open Sound Control (OSC) protocol encoder/decoder.

**Why Use It:**
- **OSC Protocol**: Implementation of OSC 1.0 specification
- **Efficient**: Performance-focused implementation
- **Portable**: Tested on ABCL, ACL, CCL, CMUCL, ECL, CLISP, SBCL
- **Simple API**: Easy to use encoding/decoding functions
- **Music Software**: Standard protocol for music software communication

**Best For:** Music software, audio applications, live coding, OSC networking.

**Note:** Limited but efficient implementation focusing on core OSC features.

**ocicl recipes:** [fosc](https://github.com/ocicl/fosc/blob/master/README.org)

**ocicl registry names:** `fosc`

---


## cl-midictl

**System Name:** `cl-midictl`

**Purpose:** Abstraction layer for MIDI controller handling in real-time audio.

**Why Use It:**
- **MIDI Controller Management**: Handle MIDI controller state in real-time audio applications
- **Incudine Integration**: Designed for use with Incudine real-time audio system
- **GUI Foundation**: Basis for on-screen MIDI controller displays via incudine-gui
- **Real-Time Safe**: Suitable for real-time audio processing

**Best For:** Real-time audio applications, music software, MIDI controller integration, live performance tools.

**Note:** Licensed under GPL 2.0 or later. Depends on Incudine.

**ocicl recipes:** [cl-midictl](https://github.com/ocicl/cl-midictl/blob/master/README.org)

**ocicl registry names:** `cl-midictl`

---


## osc

**System Name:** `osc`

**Purpose:** Open Sound Control (OSC) protocol for real-time sound synthesis and music control.

**Why Use It:**
- **OSC Protocol**: Industry-standard music/audio control messaging
- **UDP Transport**: Network communication via usocket
- **Time Tags**: OSC time tag support for scheduled messages
- **Dispatch System**: Message routing and handler registration
- **Client/Server**: Both transmitter and receiver implementations
- **Device Abstraction**: Listening and dispatching device models

**Best For:** Music software, live coding, DAW integration, VJ software, interactive installations.

**Note:** GPL v3 by nik gaffney. Version 0.7. Depends on usocket.

**ocicl recipes:** [osc](https://github.com/ocicl/osc/blob/master/README.org)

**ocicl registry names:** `osc`

---


## osc-devices

**System Name:** `osc`

**Purpose:** The Open Sound Control protocol (OSC) implementation.

**Why Use It:**
- **OSC Protocol**: Implement Open Sound Control
- **Network Communication**: UDP-based musical/media control
- **Device Support**: OSC devices, clients, servers
- **Dispatcher**: Event dispatching for OSC messages
- **Time Tags**: OSC time tag support
- **Socket Functions**: usocket-based networking
- **Music Software**: Control music software and hardware
- **Real-Time**: Suitable for real-time audio applications

**Best For:** Music software, live coding, multimedia installations, and applications requiring OSC communication with audio/visual hardware and software.

**ocicl recipes:** [osc-devices](https://github.com/ocicl/osc-devices/blob/master/README.org)

---
