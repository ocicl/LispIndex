# Foreign-Interface: GLib-GObject

4 libraries

---

## cl-cffi-glib

**System Name:** `cl-cffi-glib`

**Purpose:** Lisp binding to GLib, GObject, and GIO libraries forming the foundation for GTK and Pango.

**Why Use It:**
- **GTK Foundation**: Provides essential GLib/GObject/GIO bindings needed by GTK and Pango
- **Three Package System**: Separate glib, gobject, and gio packages with unified glib-user (nickname g)
- **Well Tested**: Comprehensive test suite using FiveAM framework
- **Version Information**: Runtime access to build info and library versions
- **Modern CFFI**: Requires CFFI 0.22.0+ for compatibility
- **Signal System**: Full GObject signal system access via g:signal-connect

**Best For:** GTK application development, GObject-based applications, using GIO for application framework, accessing GLib utilities, and projects requiring the foundation libraries for GTK ecosystem.

**Note:** MIT licensed. Requires cffi, iterate, bordeaux-threads, closer-mop, trivial-garbage, trivial-features. Documentation in GTK 4 API docs. Based on cl-gtk2 by Kalyanov Dmitry. Test with asdf:test-system.

**ocicl recipes:** [cl-cffi-glib](https://github.com/ocicl/cl-cffi-glib/blob/master/README.org)

**Additional ASDF systems:** `cl-cffi-glib-init`

**ocicl registry names:** `cl-cffi-glib`, `cl-cffi-glib-init`

---


## cl-glib

**System Name:** `cl-glib`

**Purpose:** GLib bindings for Common Lisp providing multi-threading and application support.

**Why Use It:**
- **GTK4 Dependency**: Required for cl-gtk4 applications
- **GLib Integration**: Access to GLib main loop and utilities
- **Multi-Threading**: GLib thread support for Common Lisp
- **Object Introspection**: Uses GObject Introspection

**Best For:** GTK4 applications, GLib-based programs, event-driven apps.

**Note:** Requires GLib and GObject Introspection installed on system.

**ocicl recipes:** [cl-glib](https://github.com/ocicl/cl-glib/blob/master/README.org)

**ocicl registry names:** `cl-glib`

---


## cl-gobject-introspection

**System Name:** `cl-gobject-introspection`

**Purpose:** Common Lisp bindings to GObject Introspection for GTK and GNOME libraries.

**Why Use It:**
- **Dynamic Bindings**: Access GTK/GNOME libraries without static wrappers
- **Multiple Versions**: Supports GTK 3 and GTK 4
- **Signal Support**: Connect to GObject signals
- **Property Access**: Get/set object properties and fields

**Best For:** GTK applications, GNOME library integration, GUI development.

**Note:** Provides low-level GIR interface. See cl-gobject-introspection-wrapper for higher-level API.

**ocicl recipes:** [cl-gobject-introspection](https://github.com/ocicl/cl-gobject-introspection/blob/master/README.org)

**ocicl registry names:** `cl-gobject-introspection`

---


## cl-gobject-introspection-wrapper

**System Name:** `cl-gobject-introspection-wrapper`

**Purpose:** High-level Lisp-style wrapper generator for GObject Introspection bindings.

**Why Use It:**
- **Lisp-Style API**: Converts GObject to Lisp naming conventions
- **Auto-Generation**: Automatically creates all definitions from GIR
- **Symbol Export**: Automatically exports generated symbols
- **Customizable**: Override naming with quoted-name-alist

**Best For:** Creating Lisp-friendly GTK bindings, GNOME library wrappers.

**Note:** Built on cl-gobject-introspection. Converts snake_case to kebab-case.

**ocicl recipes:** [cl-gobject-introspection-wrapper](https://github.com/ocicl/cl-gobject-introspection-wrapper/blob/master/README.org)

**ocicl registry names:** `cl-gobject-introspection-wrapper`

---
