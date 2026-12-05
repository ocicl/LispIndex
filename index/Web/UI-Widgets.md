# Web: UI-Widgets

8 libraries

---

## cl-bootstrap

**System Name:** `cl-bootstrap`

**Purpose:** Twitter Bootstrap widget library for Common Lisp web development.

**Why Use It:**
- **Bootstrap Components**: Alerts, buttons, forms, grids, nav, panels, etc.
- **Macro-Based**: Eliminate web UI boilerplate
- **Automatic Generation**: Generate tables and grids from data
- **CL-WHO Integration**: Uses CL-WHO for HTML generation
- **Demo Included**: Includes demo application

**Best For:** Web applications using Twitter Bootstrap wanting Lisp-style component generation.

**ocicl recipes:** [cl-bootstrap](https://github.com/ocicl/cl-bootstrap/blob/master/README.org)

**ocicl registry names:** `cl-bootstrap`

---


## caveman2-widgets

**System Name:** `caveman2-widgets`

**Purpose:** Widget system for Caveman2 web framework enabling Weblocks-style stateful widgets with automatic JavaScript/non-JS fallback.

**Why Use It:**
- **Widget Architecture**: Build web apps like GUI applications with reusable widgets
- **Automatic REST API**: Routes auto-generated for all widgets
- **JS/Non-JS Support**: Automatically works with and without JavaScript
- **Session/Global Scopes**: Widgets can be per-session or shared globally
- **Navigation Objects**: Self-managing navigation with automatic page switching
- **Forms and Tables**: Pre-built widgets for common UI patterns
- **Protection**: Built-in authentication and authorization

**Best For:** Complex web applications requiring stateful UI components, admin panels, dashboards, or SPAs where you want server-side state management.

**Note:** LLGPL license. Requires understanding of Caveman2 framework. Automatic JavaScript/CSS dependencies. See caveman2-widgets-bootstrap for Bootstrap integration.

**ocicl recipes:** [caveman2-widgets](https://github.com/ocicl/caveman2-widgets/blob/master/README.org)

**ocicl registry names:** `caveman2-widgets`

---


## caveman2-widgets-bootstrap

**System Name:** `caveman2-widgets-bootstrap`

**Purpose:** Extension to caveman2-widgets supplying Bootstrap-styled widgets.

**Why Use It:**
- **Bootstrap Integration**: Widgets designed for Bootstrap framework
- **Navigation Widget**: Fully redesigned Bootstrap-compatible navigation
- **CDN Support**: Configurable CDN links for Bootstrap resources
- **Fixed Navbar**: Support for fixed navigation bars
- **Header Extension**: Easy customization through RENDER-WIDGET-HEADER method

**Best For:** Caveman2 web applications using Bootstrap, rapid web UI development, Bootstrap-based prototypes.

**Note:** LLGPL License. Requires caveman2-widgets base library. Bootstrap resources are <FILE> objects, not strings.

**ocicl recipes:** [caveman2-widgets-bootstrap](https://github.com/ocicl/caveman2-widgets-bootstrap/blob/master/README.org)

**ocicl registry names:** `caveman2-widgets-bootstrap`

---


## reblocks-navigation-widget

**System Name:** `reblocks-navigation-widget`

**Purpose:** A navigation widget for the Reblocks web framework.

**Why Use It:**
- **URL Switching**: Container widget that switches between child widgets when the user changes the URL
- **Path-Based Display**: Defines which widgets are shown depending on the URL path
- **Defroutes Macro**: The main entry point is the `defroutes` macro, which defines a subclass of the navigation widget

**Best For:** Reblocks apps that show different widgets for different URL paths.

**Upstream:** [Project source](https://github.com/40ants/reblocks-navigation-widget)

**ocicl recipes:** [reblocks-navigation-widget](https://github.com/ocicl/reblocks-navigation-widget/blob/master/README.org)

**ocicl registry names:** `reblocks-navigation-widget`

---


## reblocks-typeahead

**System Name:** `reblocks-typeahead`

**Purpose:** A typeahead/autocomplete widget for the Reblocks web framework.

**Why Use It:**
- **Typeahead Widget**: Reblocks widget implementing typeahead search
- **Inheritable Widget**: Inherit from `reblocks-typeahead:typeahead-widget` and provide at least two methods

**Best For:** Adding typeahead search inputs to Reblocks pages.

**Upstream:** [Project source](https://github.com/40ants/reblocks-typeahead)

**ocicl recipes:** [reblocks-typeahead](https://github.com/ocicl/reblocks-typeahead/blob/master/README.org)

**ocicl registry names:** `reblocks-typeahead`

---


## reblocks-ui

**System Name:** `reblocks-ui`

**Purpose:** A set of UI widgets and utilities for the Reblocks web framework.

**Why Use It:**
- **Foundation Styling**: Brings Zurb Foundation styling to a Weblocks application
- **Automatic Assets**: Inheriting from `reblocks-ui/core:ui-widget` makes Reblocks fetch Foundation styles and JS automatically
- **UI Widgets**: Provides a set of UI widgets for the Reblocks web framework

**Best For:** Reblocks apps that want Zurb Foundation styled widgets.

**Upstream:** [Project source](https://github.com/40ants/reblocks-ui)

**ocicl recipes:** [reblocks-ui](https://github.com/ocicl/reblocks-ui/blob/master/README.org)

**ocicl registry names:** `reblocks-ui`

---


## reblocks-ui2

**System Name:** `reblocks-ui2`

**Purpose:** A new version of UI widgets for the Reblocks web framework.

**Why Use It:**
- **Component Pack**: Pack of UI components for the Reblocks web framework
- **Theme-Aware**: Widgets know nothing about markup and are rendered by the current theme via `reblocks-ui2/widget:render`

**Best For:** Reblocks apps that want reusable widgets whose markup comes from swappable themes.

**Upstream:** [Project source](https://github.com/40ants/reblocks-ui2)

**ocicl recipes:** [reblocks-ui2](https://github.com/ocicl/reblocks-ui2/blob/master/README.org)

**ocicl registry names:** `reblocks-ui2`

---


## weblocks-tree-widget

**System Name:** `weblocks-tree-widget`

**Purpose:** A tree widget for Weblocks applications.

**Why Use It:**
- **Tree Widget**: Tree widget for Weblocks built on the gridedit widget
- **Data Method**: Override `tree-data` to supply the tree's data

**Best For:** Best for displaying hierarchical data in a Weblocks application.

**Upstream:** [Project source](https://github.com/weblocks-framework/weblocks-tree-widget)

**ocicl recipes:** [weblocks-tree-widget](https://github.com/ocicl/weblocks-tree-widget/blob/master/README.org)

---
