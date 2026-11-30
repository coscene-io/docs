---
sidebar_position: 6
---

# Visualization Options

Click your avatar in the top-right corner of the visualization interface and select **Settings → General** to configure appearance, timestamps, performance diagnostics, playback buffering, real-time visualization, and desktop-specific options.

<!-- TODO(screenshot: SC-15): i18n/en/docusaurus-plugin-content-docs/current/viz/img/6-options-general.png — English UI of the Settings -> General dialog showing Show performance analysis sidebar, TF compatibility mode, playback buffer/disk cache, Render all tabs, and real-time visualization settings -->

## Appearance and Time Display {#appearance-and-time}

| Option | Default | Description |
| :--- | :--- | :--- |
| **Color scheme** | Follow system | Choose **Dark**, **Light**, or **Follow system**. |
| **Display timestamps in** | Detect from system | Choose the display timezone (system timezone, `UTC`, or any IANA timezone). |
| **Timestamp format** | Date and time (`TOD`) | Choose Unix seconds (`SEC`), Date and time (`TOD`), or Relative time from playback start (`REL`). |
| **Language** | Environment default | Switch UI language (`English`, `中文`, `日本語`). Syncs to your account profile when signed in. |

## Rendering and Diagnostics {#rendering-and-diagnostics}

### Show Performance Analysis Sidebar {#show-performance-sidebar}

Default: **Off**. Enables the **Performance analysis** tab in the right sidebar to monitor playback speed, throughput, seek latency, and H.264 / H.265 stream diagnostics. See [Playback Performance & Image Stream Diagnostics](./7-playback-diagnostics.md).

### Render All Tabs {#render-all-tabs}

Default: **Off**. When enabled, switching tabs inside a **Tab** panel keeps inactive tabs mounted instead of unmounting and recreating them—improving tab-switch responsiveness at the cost of higher memory and GPU usage.

### TF Compatibility Mode {#tf-compatibility-mode}

Default: **Off** (reloads the current data source when toggled).

TF2 enforces stricter naming conventions for `frame_id` values: they should not start with a leading slash (`/`), and `tf_prefix` was removed so all frame IDs are treated as string literals.

In practice, recordings migrated from TF1 or non-strict publishers may still emit frame IDs beginning with `/`, causing the same frame to appear as both `base_link` and `/base_link` and breaking the TF tree. Following RViz's approach, enabling **TF compatibility mode** normalizes TF frame IDs for consistent coordinate transforms.

Official reference: [TF Prefix Backwards Compatibility](https://wiki.ros.org/tf2/Migration#tf_prefix_backwards_compatibility).

## Playback Buffering and Caching {#playback-and-caching}

| Option | Default | Description |
| :--- | :--- | :--- |
| **Data platform request window (s)** | `10 s` | Duration of each data fetch window from the coScene Data Platform. Reload the data platform page after changing. |
| **Read-ahead buffer (s)** | `20 s` | How far ahead of the playhead the player preloads data (minimum `1 s`). Increase when playing over unstable networks. |
| **Manifest and MCAP request host** | Default storage host | Shown only on data platform connections; lets you switch between the default storage host and an alternate distribution host. |
| **Playback disk cache** | Off | Enables IndexedDB overflow spill caching (up to 10% of browser quota, capped at 8 GiB) to speed up repeated scrubbing on large recordings. Click **Apply now** to reload and activate. |

## Real-Time Visualization Options {#realtime-visualization}

| Option | Default | Description |
| :--- | :--- | :--- |
| **Real-time visualization cache duration** | `30 s` | Choose **No cache** or `10 s` to `5 m`. When enabled on a live coBridge session, you can click **Switch to playback mode** on the timeline to scrub recent cached history and switch back to real-time mode afterward. |
| **Real-time visualization inactivity timeout (minutes)** | `30 min` | Choose `10`, `20`, `30`, `60`, `120` minutes, or **Never disconnect**. Automatically closes idle WebSocket connections to save bandwidth (a countdown banner appears with less than 5 minutes remaining). |

## Desktop-Only (coStudio) Options {#desktop-only}

The following options appear only in the coStudio desktop application:

| Option | Default | Description |
| :--- | :--- | :--- |
| **Real-time visualization auto connect to LAN** | On | When connected remotely via coLink, automatically switches to a direct LAN connection if the robot is detected on the local network (or prompts to switch when Off). |
| **Updates (Automatically install updates)** | On | Automatically install desktop updates (macOS and Windows only). |
| **`ROS_PACKAGE_PATH`** | System env | Local ROS package search path used to resolve `package://` mesh and URDF assets. |
| **Domain** | Empty (default) | Custom `https://*.coscene.cn` or `https://*.coscene.io` server domain for desktop login and data access. |
