---
sidebar_position: 1
---

# About Data Visualization

The data visualization interface presents device data in an intuitive visual manner through configurable **Panels** and **Layouts**, empowering users to efficiently analyze and diagnose various issues.

## How to Enter the Visualization Interface {#enter-viz}

In a Record, click **Play** to enter the visualization interface.

![viz-1-1-Eng](./img/viz-1-1-Eng.png)

## Basic Elements of the Visualization Interface {#basic-elements}

The basic elements of the visualization interface include the **Top Toolbar**, **Panel**, **Sidebar**, and **Timeline**.

![viz-1-2-Eng](./img/viz-1-2-Eng.png)

### Top Toolbar {#top-toolbar}

The **Top Toolbar** provides navigation, data-source status, and layout controls.

![viz-1-3-Eng](./img/viz-1-3-Eng.png)

<!-- TODO(screenshot: SC-01): i18n/en/docusaurus-plugin-content-docs/current/viz/img/1-top-toolbar.png — Replace outdated viz-1-3-Eng.png: English UI of the current top toolbar (left: Home/Project/Record; right: shard profile selector, Layout button with inline Save/Revert, Add panel, Open in coStudio, Left/Right sidebar toggles, Help, User menu) -->

Left side:

1. **Home / App Menu**: On Web, clicking the coScene logo opens the home page. On coStudio Desktop, it opens the app menu (**Open home page**, **Open local file…**).
2. **Project Selector (Desktop only)**: Switch the active project directly from the toolbar when signed in.
3. **Data Source & Status**: Displays project and record links (in data platform mode). In real-time coBridge connections, adds a **Network connection** status popover (coLink vs. LAN, delay, speed, dropped messages, packet loss; requires `coBridge >= v1.2.0`). Local files show a cloud upload button. Errors show a red indicator linking directly to the **Problems** sidebar.

Right side:

4. **Shard Profile Selector (Manifest mode only)**: Switch video resolution/FPS tiers or **Raw Data** when playing multi-profile manifests.
5. **Layout Menu & Quick Actions**: Shows the active layout and opens the layout drawer. Displays inline **Save** / **Revert** buttons when a personal or project layout has unsaved changes, or **Save a personal copy** for recommended layouts.
6. **Add Panel**: Opens the panel catalog to click or drag panels into the layout.
7. **Open in coStudio**: Launch the current data source in the desktop app.
8. **Left / Right Sidebar Toggles**: Toggle sidebars (shortcuts `[` and `]`). Share-manifest links also provide a **Reset layout** button.
9. **Help & User Menu**: The help icon opens documentation directly; the avatar menu provides **Settings**, **Documentation**, **Download coStudio**, **User Feedback**, and **Login / Sign out**.

### Panel {#panels}

A **Panel** is a modular visualization component that can be added, configured, split, and arranged into reusable **Layouts** shared across projects.

![viz-1-4-Eng](./img/viz-1-4-Eng.png)

### Sidebar {#sidebars}

The **Sidebar** manages data, settings, scripts, and diagnostics. It is divided into the **Left Sidebar** and **Right Sidebar**, both resizable by dragging their edge.

![viz-1-5-Eng](./img/viz-1-5-Eng.png)

#### Left Sidebar {#left-sidebar}

Depending on the data source and plan permissions, the Left Sidebar displays **Playlist**, **Panel**, **Topics**, **Moment**, **Tasks**, and **Problems**:

**Playlist**

Manages data files for playback (shown for data platform connections), supporting sequential or on-demand playback and adding files from other records in the organization.

![viz-1-6-Eng](./img/viz-1-6-Eng.png)

**Panel**

Displays and edits the settings tree of the currently selected panel.

![viz-1-7-Eng](./img/viz-1-7-Eng.png)

**Topics**

Lists all available data streams/channels with search filtering. Image and annotation topics can also be dragged directly onto an Image panel.

![viz-1-8-Eng](./img/viz-1-8-Eng.png)

**Moment**

Displays, filters (including **Doubtful** and custom-field filters), edits, copies links to, and deletes Moments. See [Moments](./5-create-moment-viz.md).

![viz-1-9-Eng](./img/viz-1-9-Eng.png)

**Tasks**

Available for paid organizations when a project is loaded to browse and manage project tasks.

**Problems**

Lists playback, decoding, and extension errors with a red badge count when errors occur.

![viz-1-10-Eng](./img/viz-1-10-Eng.png)

#### Right Sidebar {#right-sidebar}

The **Right Sidebar** provides a scrollable tab bar with multiple tools:

<!-- TODO(screenshot: SC-02): i18n/en/docusaurus-plugin-content-docs/current/viz/img/1-right-sidebar.png — English UI of the Right Sidebar tab bar showing Record Info, Variables, User Scripts, Extensions, and Performance analysis -->

- **Record Info**: Inspect and edit record custom fields and linked device details (data platform mode).
- **Variables**: Create and edit global layout variables used in message paths and user scripts.

![viz-1-11-Eng](./img/viz-1-11-Eng.png)

- **User Scripts**: Author TypeScript transformations directly in the right sidebar, browse shared utilities, and inspect execution timing. See [User Scripts](./4-panel/10-user-scripts.md).
- **Extensions**: Manage installed extensions and install `.coe` / `.foxe` files from local disk, remote URLs, or project resources. See [Extension Installation](./8-extensions/extensions-install.mdx).
- **Performance analysis**: Enabled via **Settings → General → Show performance analysis sidebar** to diagnose playback throughput, decode latency, and video stream issues. See [Playback Performance & Image Stream Diagnostics](./7-playback-diagnostics.md).

### Timeline {#timeline}

Use the timeline to play, pause, seek, zoom, and inspect Moments. Drag its upper edge to adjust its height, or the divider beside the track list to adjust the list width. A slim bar directly below the time ruler indicates cache loading progress and file coverage.

| Control | Purpose |
| :--- | :--- |
| Seek backward / forward | Seek by the configured step interval while paused (shortcuts `←` / `→`). Set the interval in **More timeline tools**. |
| Play / Pause | Start or pause playback (shortcut `Space`). |
| Loop playback | Repeat the current playback range; when replaying a Moment, use it to review that segment repeatedly. |
| Current playback time / Time display format | View or type a timestamp to seek, and switch between Date and time (`TOD`), Unix timestamp (`SEC`), and Relative time (`REL`). |
| Create Moment | Select start and end points on the timeline to create a segment (shortcut `Option + 1` / `Alt + 1`). |
| Moment subtitles / Linked event adjustment | Toggle floating Moment-name subtitles and linked rolling-edit boundary adjustment. |
| Zoom / Zoom to fit | Zoom via buttons, slider, or `Ctrl/Cmd + scroll` (`Shift + Z` to fit). When zoomed in, the viewport auto-follows the playhead as playback progresses. |
| More timeline tools | View keyboard shortcuts, change step size, and open project settings for Moment grouping and tracks. |

![More timeline tools: keyboard shortcuts, step size, and Moment grouping and tracks](./img/1-timeline-tools.jpg)

#### Playback speed {#playback-speed}

Click the speed button and drag the slider to select from **26 presets between 0.01× and 10×** (or press `-` / `+` globally to step down/up). The reset button restores **1×**; with the slider focused, arrow keys step between presets. Speed changes affect playback without altering original data timestamps.

![Playback speed slider and reset button](./img/1-playback-speed.jpg)

#### Moment tracks {#moment-tracks}

Moments appear in groups and custom-field tracks according to project settings. Base tracks display default light-blue bars (red for doubtful Moments), while custom-field tracks color-code bars deterministically by field value. Expand or collapse groups and use the eye icon on tracks that support visibility controls; hiding a track does not delete its Moments.

See [Moments](./5-create-moment-viz.md#grouping-and-tracks) for grouping, field tracks, filtering, and creation steps.

---
