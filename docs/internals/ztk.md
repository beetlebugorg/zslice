# Assessment: zslice as a ztk app

This page is an assessment for issue [#56](https://github.com/beetlebugorg/zslice/issues/56). It changes no code. It answers one question: can zslice move from four native shells to one UI in Tk on [ztk](https://github.com/beetlebugorg/ztk), with Zig only for the parts that must be fast?

The short answer: yes, in stages. The core already has the right split. It does no file I/O and no network I/O, and the shells only draw widgets, move events, and do I/O ([the app](../app/README.md)). That is the same split as a Tk app over a Zig package. The largest gap is in ztk: a widget that Zig code can draw into with the GPU ([ztk#810](https://github.com/beetlebugorg/ztk/issues/810)). The second gap is the form of a Zig package for ztcl ([ztcl#1281](https://github.com/beetlebugorg/ztcl/issues/1281)). Both are open design issues.

The counts on this page are lines of the files in git at commit `cd11f3a1`, with no images and no JSON. The counts of the Tcl code to come are estimates.

## 1. The split

### What stays in Zig

| Part | Where today | Lines | Why it stays in Zig |
|---|---|---|---|
| The slicer engine: layers, walls, Arachne, infill, supports, G-code, the print simulation | `src/` (all but the rows below) | about 142,000, with 19,000 lines of printer profiles | It is the hot path. A slice of a typical part ends in less than a second, and the preview follows each change. |
| The app core: the model, the settings, the plates, the undo list, the slice job | `src/app.zig`, `src/app/` | 20,800 | It is the logic that the four shells share. It moves into the package as it is. |
| The 3D view | `src/render/` | 14,100 | It draws each bead of the slice on the GPU (Vulkan, Direct3D 12, or a frame for WebGL2 and Metal). Tcl cannot draw 10 million beads. |
| The packets of the printers: MQTT, RTSP, the printer search, the Bambu Lab link | `src/bambu.zig`, `src/rtsp.zig`, `src/discovery.zig` | 3,000 | They parse binary protocols. The I/O around them can move to Tcl (see below). |
| The C API | `src/c_api/`, `include/` | 13,000 | It stays for the other embedders (C, the web worker). The ztk app calls the Zig API directly through the package, so it does not need the C API. |

### What becomes Tcl and Tk

| Part | Linux (GTK4, C) | macOS (SwiftUI) | Windows (WinUI 3, C++) | Web (JavaScript) | In Tk |
|---|---|---|---|---|---|
| All of the shell | 45,600 | 28,900 | 55,300 | 31,900 | about 10,000 to 15,000 (estimate) |
| The window, the cards, the tool strip, the layer slider | `ui/window.c` and the cards: 3,100 + about 8,000 | | | | Tk frames, `place` for the floating cards over the view |
| The settings panel, built from `zs_setting_*` data | `ui/settings-*.c`, `setting-*.c`: 3,600 | | | | `ttk::treeview` or a list of rows, one editor for each kind |
| The dialogs: open, save, export, alerts | about 40 calls of `GtkFileDialog` and `GtkAlertDialog` | | | | `tk_getOpenFile`, `tk_getSaveFile`, `tk_messageBox` |
| The printer picker, the farm page, the pair dialog | 2,500 | | | | Tk lists and forms |
| The flow of a slice: the draft, the exact slice 300 ms later, the history commit 400 ms later | `model/app-model.c`: 3,600 | | | | `after` timers and the events of the package |
| The network I/O: uploads to OctoPrint, Moonraker, and PrusaLink; the Bambu Lab link; model downloads | `net/`: 3,900 | | | | `http` and `ztcl::tls` of ztcl over the packets of the core; UDP is a gap |
| Preferences, search, shortcuts, licenses | 2,800 | | | | Tcl |

The Tk side is smaller than each shell for three reasons. Tk code is shorter than GTK C or C++/WinRT for the same widget. The settings panel is already built from data. And one Tk UI replaces four, so the code that each shell repeats exists once.

The rule of [the app](../app/README.md) stays the same: logic goes in the core. A decision that a Tcl script makes today in one shell goes into the core, as it does for the four shells.

## 2. The package

The package is the core and the view as ztcl commands, in the form of a Zig package of ztcl ([ztcl#1281](https://github.com/beetlebugorg/ztcl/issues/1281)). Its name is `zslice`. Each command calls the Zig function behind the C function of the same name, so the C API is the list of the commands. A first list:

| Command | Arguments | Result | C API today |
|---|---|---|---|
| `zslice::app new` | `-command SCRIPT` | an app handle; SCRIPT runs on the UI thread for each event, with the event as a dict | `zs_app_new` and its callback |
| `zslice::set new` / `$set app` / `$set changed` | | a plate set; the app of the active plate | `zs_set_new`, `zs_set_app`, `zs_set_changed` |
| `$app load` / `$app add` | the bytes of a model, its name | the part ids | `zs_app_load_stl`, `zs_app_add_stl`, `zs_set_add` |
| `$app setting get` / `set` / `source` | a setting key, a value | the value; an error for a bad value | `zs_app_setting_get`, `zs_app_setting_set`, `zs_app_setting_source` |
| `zslice::settings` | | a list of dicts: key, group, section, label, help, kind, choices | `zs_setting_count`, `zs_setting_get_info` |
| `$app slice` / `$app draft BOOL` | | | `zs_app_request_slice`, `zs_app_set_draft` |
| `$app state` | | a dict: the status, the time, the weight, the warnings | `zs_app_state` |
| `$app gcode` | | the G-code as bytes | `zs_app_gcode` |
| `$app history commit` / `undo` / `redo` / `list` | | | `zs_app_history_*` |
| `$app inspect` | a layer and a point, or a path | a dict: the values, the reasons, the setting keys | `zs_app_pick_layer`, `zs_app_inspect` |
| `zslice::printers` | a query | a list of printer dicts; the machine profile; the bed files | `zs_printers_*` |
| `zslice::packet mqtt` / `rtsp` / `discovery` | the fields | bytes to send; or a dict from received bytes | `zs_mqtt_*`, `zs_rtsp_*`, `zs_discovery_*` |
| `zslice::view new` | a ztk native view widget | a view handle | `zs_view_new` |
| `$view load` / `layer` / `orbit` / `zoom` / `time` / `mode` / `pick` | the arguments of the C function | | `zs_view_*` |
| `zslice::licenses` | | a list of dicts with the texts | `zs_license_*` |

The C API has about 565 functions. Most of them are in groups that map to one command with subcommands, as above. The package gets the event thread right in one place: the slice thread posts each event to the event loop of ztcl, and the script of `-command` runs there. Today each shell does this on its own (`g_idle_add`, `DispatchQueue.main.async`, `PostMessage`).

Large data stays in Zig. A model, a slice, and the beads of the view never become Tcl values. A script gets handles, dicts of a few values, and the bytes of a file to write.

## 3. The 3D view

The view of the core draws with its own GPU device today: Vulkan on Linux (a Wayland subsurface under the GTK window), Direct3D 12 on Windows (a composition swapchain), and the frame backend on macOS and the web (the shell draws the frame data with Metal or WebGL2). ztk has its own renderers: Vulkan, Metal, Direct3D 12, and a CPU renderer.

The view shows in a Tk window through the native view widget of [ztk#810](https://github.com/beetlebugorg/ztk/issues/810). The widget must give:

| Need | Why zslice needs it |
|---|---|
| The surface: in the first mode a texture of the app (zslice keeps its device), later the device of ztk (shared device) | zslice has its Vulkan and Direct3D 12 code. The app-texture mode keeps it. The shared-device mode lets ztk draw the cards over the view with transparency, as the shells do now. |
| Depth and MSAA in the target | The beads have a real cross section and need a depth test. |
| The input as Tk events: pointer, wheel, keys, touch, and the pinch and pan gestures | Orbit, zoom, pick, and the tools (Move, Turn, Paint, Measure) all start in the view. |
| A frame clock ([ztk#660](https://github.com/beetlebugorg/ztk/issues/660)) | The replay moves `t` on each frame at 1x to 100x. |
| A redraw request from another thread | A slice ends on the slice thread. |
| A resize with the scale factor | The view works in pixels. |
| No redraw with no request | A static view uses no CPU today. The app keeps that. |

The order: the CPU route of ztk#810 first (an offscreen frame into a photo), for the first proof. Then the app-texture mode on Vulkan and Direct3D 12, because zslice has both. Then the shared device, for the cards over the view. On macOS and the web, the frame backend of zslice already gives the frame data to the shell; there ztk draws it with its Metal and WebGL2 code.

## 4. The gaps of ztk and ztcl

| Gap | Used for | Issue |
|---|---|---|
| A native view widget that Zig code draws into with the GPU | The 3D view | [ztk#810](https://github.com/beetlebugorg/ztk/issues/810) |
| A frame callback | The replay, the animated camera moves | [ztk#660](https://github.com/beetlebugorg/ztk/issues/660) |
| A package of Zig code with Tcl commands, linked into a ztk program | The package `zslice` | [ztcl#1281](https://github.com/beetlebugorg/ztcl/issues/1281) |
| An overlay and popover primitive | The floating cards, the popovers of 9 `GtkPopover` uses | [ztk#632](https://github.com/beetlebugorg/ztk/issues/632) |
| A switch, a toast, a command palette, a virtual list | The Speed switch, the notes, the settings search (`/`), the long lists of printers and settings | [ztk#837](https://github.com/beetlebugorg/ztk/issues/837) |
| A photo larger than the atlas page that updates each frame | The CPU route of the view, the printer camera | part of ztk#810 (step 2) |
| A video decoder into a photo: H.264 from the OS (VideoToolbox, Media Foundation, GStreamer, WebCodecs) | The RTSP camera of Bambu Lab printers. Each shell uses the decoder of its OS today. | to file in ztk |
| UDP and multicast sockets | The printer search (mDNS) | to file in ztcl (task 45 of the ztcl plan covers UDP for QUIC, and no multicast) |
| A flow layout (wrapping rows) | The 7 uses of `GtkFlowBox` (filament and color chips) | to file in ztk, or Tcl over `grid` |
| A password entry, an open-URL call on each desktop | The access code of a printer, the links of the help | ztk has `entry -show` and `ztcl::open`; to check on each platform |

Each gap that says "to file" goes to the coordinator, who files the issues of ztk and ztcl. ztk already has the rest of what the shells use: menus, the file and color dialogs, `tk_messageBox`, drag and drop of files, the clipboard, JPEG and PNG pictures (the MJPEG camera), the tray, `ttk::notebook`, `ttk::treeview`, `ttk::progressbar`, and the HTTP client and TLS of ztcl.

## 5. The first proof

One program, `examples/ztk-view/` in this repository: a Zig program that links the core and ztk, shows a model in the 3D view inside a Tk window, and turns it with a drag.

| Step | Work | Estimate |
|---|---|---|
| 1 | A `build.zig` that builds one program from the zslice core and ztk (both use Zig 0.17). Until ztcl#1281 lands, the program registers its commands itself, as an embedder does (`docs/embedding.md` of ztk). | 1 h |
| 2 | Three commands: `zslice::model open FILE`, `zslice::view render W H YAW PITCH`, and `zslice::view drag DX DY`. | 1.5 h |
| 3 | An orbit camera in the CPU renderer `src/render/cpu.zig` (today a fixed iso view for the thumbnails of G-code). It draws the mesh into RGBA pixels. | 1.5 h |
| 4 | The pixels into a Tk photo of 960 x 600 on each drag (the CPU route of ztk#810). A frame of 960 x 600 fits in one atlas page of 1024 x 1024 with no new ztk code. | 1 h |
| 5 | A Tcl script of about 30 lines: a window, the photo in a label, `bind <B1-Motion>`, an Open button. A test that loads a model, sends a drag, and checks a snapshot. | 1 h |

About 6 hours in all, on one platform. The proof does not need the GPU view, so it does not wait for ztk#810's GPU modes. Its result: a person runs one program, opens an STL file, and turns the model with the mouse.

## 6. The stages after the proof

| Stage | Result that a person can run | The four shells |
|---|---|---|
| 1. The proof | The program of section 5 | No change |
| 2. The view on the GPU | The slice in the 3D view, on Vulkan (Linux) and Direct3D 12 (Windows), in a Tk window, with orbit, zoom, layers, and replay | No change |
| 3. The package | `package require zslice` in a ztk program; the commands of section 2; the flow of a slice with drafts | No change |
| 4. The first app | Open, slice, the settings panel, export G-code, on Linux and Windows | The shells get only fixes |
| 5. Parity on the desktops | The tools, the printers, the plates, the history, the preferences; the checklist of the shells | The Tk app replaces the GTK and WinUI shells when it passes the same checklist |
| 6. macOS and the web | The Tk app on macOS (the frame backend with ztk's Metal) and in a browser (the core in the ztk wasm build) | The SwiftUI and the web shells go away after parity |
| 7. iOS and Android | `ztk bundle` of the same app | Planned shells do not need to be written |

A shell goes away only when the Tk app passes its checklist on that platform. Until then, a fix of the core keeps the C API, so each shell keeps working.

## 7. The risks

- **The speed of the view.** The CPU route copies each frame through the CPU. At 960 x 600 that is 2.3 MB for each frame: fine for a drag, slow for a replay at 60 frames a second on a large window. The GPU modes of ztk#810 remove the copy. Measure the CPU route in the proof; plan stage 2 from the numbers.
- **The cards over the view.** The shells draw the cards over the 3D view. In the app-texture mode, ztk composites the texture of the app with its own widgets. Transparency over the view needs the shared-device mode, or ztk composition of the texture under its widgets. The design of ztk#810 decides this.
- **The size of the program.** The core links the printer library and the bed models (about 19,000 lines of profiles and the bed meshes). ztk adds its renderers and its fonts. Measure the size of the proof program against the GTK app.
- **The platforms.** ztk covers Linux (Wayland and X11), Windows, macOS, iOS, Android, and the web. The camera needs a video decoder on each (a gap above). The printer search needs multicast, which a browser cannot do; the web app already asks for an address there.
- **Two event loops.** The core posts events from the slice thread. ztcl has threads, and its event loop gets posts from another thread; the package must use it, and no Tcl value may cross threads.
- **The look.** Each shell now follows its platform. One Tk UI looks the same on each platform. The owner decides how much of each platform's look the Tk app needs; ztk themes cover light and dark.
- **The license.** zslice is AGPL-3.0-or-later. ztk and ztcl are BSD-2-Clause. A program that links them is AGPL as a whole, and the BSD license permits that. The package `zslice` is AGPL code and stays in this repository.
