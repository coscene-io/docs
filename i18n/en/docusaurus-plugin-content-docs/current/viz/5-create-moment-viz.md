---
sidebar_position: 5
---

# Moments

**Moments** are key time segments in a record used to mark faults, edge cases, or interesting scenes in the visualization interface.

## Creating a Moment {#create-moment}

1. Click **Play Record** in a record to open the visualization interface.

   ![viz-9-1-Eng](./img/viz-9-1-Eng.png)

2. Click **Create Moment** in the timeline toolbar, or press `Option + 1` (macOS) / `Alt + 1` (Windows / Linux) to set the start point.

   ![viz-9-2-Eng](./img/viz-9-2-Eng.png)

   Click or press the shortcut again at the desired end time. The highlighted range shows the Moment's start and end time.

   ![viz-9-3-Eng](./img/viz-9-3-Eng.png)

3. Drag the bar or edges on the timeline to adjust the range.
4. Fill in the name, description, and custom fields, optionally mark **Doubtful** or create a linked task, and submit.

   <img src={require('./img/viz-9-4-Eng.png').default} alt="viz-9-4" width="400" />

### Doubtful Flag and Task Creation {#doubtful-and-tasks}

- **Doubtful**: Check **Doubtful** (placed above **Create a new task**) in the create or edit dialog to flag a Moment for review. Doubtful Moments appear in red (`#FF4D4F`) on base tracks, keep their field-value color with a red inset border on custom-field tracks, and can be filtered directly in the sidebar.
- **Create a new task**: When creating a Moment with task-creation permission, check **Create a new task** to specify task name, description, assignee, and task custom fields. If Jira / Ones / Teambition integration is configured for the project, you can also check **Sync task to ticket system**.
- **Remembering custom fields**: When creating consecutive Moments in the same project session, the dialog remembers the previous Moment's custom field values to reduce repetitive entry. Review them before saving, or click **Field configuration** to open the project's Moment custom-field settings.

## Managing Moments {#manage-moments}

Open the **Moment** tab in the left sidebar to filter, edit, copy links to, or delete Moments.

### Filtering Moments {#filtering}

Click the filter icon at the top of the **Moment** sidebar. A badge indicates the number of active filter conditions:

- **Doubtful**: Show only Moments marked as doubtful.
- **Filter by custom fields**: Available when the project defines Moment custom fields. Conditions across different fields use **AND** semantics (a Moment must match every filled condition):
  - **Text**: Case-insensitive substring match.
  - **Number**: Supports **Between** (inclusive min/max) and `=`, `!=`, `>=`, `>`, `<=`, `&lt;` comparisons.
  - **Enums**: Multiple selected options within a field use **OR** matching.
  - **Time**: Minute-precision start/end range (either bound can be left blank; the end includes the selected minute).
  - **User**: Multiple selected users within a field use **OR** matching.

Active filters appear as removable chips below the search bar. **Filtering applies consistently across the Moment sidebar, timeline tracks, keyboard navigation, and the Moments panel (`MomentsBar`).**

<!-- TODO(screenshot: SC-11): i18n/en/docusaurus-plugin-content-docs/current/viz/img/5-moment-filter-menu.png — English UI of the Moment sidebar filter button with badge, open filter menu ("Doubtful" and "Filter by custom fields"), active filter chips, and the "Delete All" button -->

<!-- TODO(screenshot: SC-12): i18n/en/docusaurus-plugin-content-docs/current/viz/img/5-moment-custom-field-filter-dialog.png — English UI of the "Filter by custom fields" dialog showing multiple conditions (e.g., enum multi-select, number range/operator, time range, or text) -->

### Editing a Moment

Click the edit button shown below to update the Moment's fields.

<img src={require('./img/viz-9-5-Eng.png').default} alt="viz-9-5" width="500" />

### Copying a Moment Link

Click the copy button shown below to copy the Moment link to the clipboard.

<img src={require('./img/viz-9-6-Eng.png').default} alt="viz-9-6" width="800" />

### Deleting and Batch Deleting Moments {#delete-moments}

- **Delete a single Moment**: Click the delete button on the Moment card.

<img src={require('./img/viz-9-7-Eng.png').default} alt="viz-9-7" width="800" />

- **Delete All**: When you have delete permission and the project/record is not archived, a **Delete All** button appears in the Moment sidebar header to batch-delete Moments (including attached images) after confirmation.

:::warning Warning
**Delete All** permanently removes **all loaded Moments** in the current view—not just the ones matching active sidebar filters—and cannot be undone.
:::

## Grouping and Custom-Field Tracks {#grouping-and-tracks}

Open **More timeline tools** and select **Moment grouping and tracks** to open the current project's Moment custom-field settings in a new tab. Returning to the visualization tab automatically refreshes the rules without resetting playback position or zoom.

![Entry point for Moment grouping and tracks](./img/1-timeline-tools.jpg)

<!-- TODO(screenshot: SC-13): i18n/en/docusaurus-plugin-content-docs/current/viz/img/5-moment-tracks-and-doubtful.png — English UI of expanded Moment group tracks on the timeline (collapse arrows and visibility eye icons), color-coded custom-field track bars, and doubtful Moments (red bar on base track, red inset border on custom-field track) -->

- **Grouping**: Single-select enum fields form a hierarchy in the configured order, up to **5 levels**. Moments without a value appear in the **Not filled** group.
- **Custom-field tracks**: Configured fields (text, number, single/multi-select enum, time, user) project onto child tracks so you can compare values across the same Moments without creating duplicate records.
- **Colors**: Base tracks render default light-blue bars (red for doubtful Moments). Custom-field track bars receive deterministic colors per field value so identical values share the same color. Read colors together with track labels and field values.
- **Collapse and visibility**: Use chevrons to expand or collapse groups. Leaf group tracks and custom-field tracks provide eye icons to hide or show them. Hiding a track does not delete data, and hidden tracks are excluded from keyboard navigation.

Grouping and track rules belong to the project and apply to all project members. Timeline visibility and collapse controls adjust only your current view.

## Subtitles, Playback, and Shortcuts {#creation-and-playback}

### Moment Subtitles {#moment-subtitles}

Click **Enable moment subtitles** in the timeline toolbar to show a floating subtitle overlay at the bottom of the screen displaying the active Moment names at the current playback time:

- Drag the overlay to reposition it anywhere inside the viewport.
- Hover or focus the overlay to reveal controls for adjusting font size (`A-` / `A+`, `12px–56px`) and **Reset subtitle position**.

<!-- TODO(screenshot: SC-14): i18n/en/docusaurus-plugin-content-docs/current/viz/img/5-moment-subtitle-overlay.png — English UI of the floating Moment subtitle overlay at the bottom of the viewport with the hover control bar (A-, A+, Reset position) visible -->

### Linked Adjustment and Context Menu {#rolling-edit-and-context-menu}

- **Linked event adjustment (Rolling edit)**: Enabled by default in the timeline toolbar. Adjacent Moments on the same lane show a shared rolling-edit handle to move their touching boundary together and snap edges during dragging or creation. Disable it to edit a single range independently.
- **Loop playback and right-click menu**: Right-click any Moment bar on the timeline to **Edit / View Moment**, **Focus this moment**, **Align start to cursor**, **Align end to cursor**, **Delete**, or **Loop Play** (disabled for zero-duration Moments). Combine with the [playback speed slider](./1-about-viz.md#playback-speed) for detailed review.

### Moment Keyboard Shortcuts {#moment-shortcuts}

| Shortcut | Scope | Action |
| :--- | :--- | :--- |
| `Option + 1` (macOS) / `Alt + 1` | Global | Mark Moment start / end and open creation dialog |
| `↑` / `↓` | Timeline focused | Select previous / next Moment and seek to it |
| `Enter` | Timeline focused | Seek to the selected Moment |
| `I` / `O` | Timeline focused | Set selected Moment in / out point to the playhead |
| `Delete` / `Backspace` | Timeline focused | Delete the selected Moment (with confirmation) |

## Viewing Moments in Record Details {#view-moments}

1. Click the record name in the top toolbar to open the record details page.

   ![viz-9-8-Eng](./img/viz-9-8-Eng.png)

2. Click the **Moments** tab.

   ![viz-9-9-Eng](./img/viz-9-9-Eng.png)

3. View or delete Moments on the Moment details page.

   ![viz-9-10-Eng](./img/viz-9-10-Eng.png)

---
