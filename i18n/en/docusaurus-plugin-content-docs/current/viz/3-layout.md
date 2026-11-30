---
sidebar_position: 3
---

# Layout

A **Layout** defines how panels and their configurations are arranged in the visualization interface. Layouts can be shared across project members to standardize multimodal data inspection.

## Creating a Layout {#create-layout}

Click the layout button in the top-right corner to open the layout drawer. You can create a layout via **Create blank layout**, **Copy from project**, or **Import from file**.

![viz-8-1-Eng](./img/viz-8-1-Eng.png)
![viz-8-2-Eng](./img/viz-8-2-Eng.png)

### Create Blank Layout

1. Enter a layout name, choose the type (**Personal layout** or **Project layout**), and optionally select a folder.

![viz-8-3-Eng](./img/viz-8-3-Eng.png)

2. Pick panels from the starter screen or click **Add panel** in the top-right toolbar.

![viz-8-4-Eng](./img/viz-8-4-Eng.png)

:::info Tip
To organize many panels cleanly, use the **Tab** panel. Hold `Shift`, select multiple panels, and choose **Group in tab**. You can also enable [Render all tabs](./6-options.md#render-all-tabs) in Visualization Options for faster tab switching.
:::

3. Managing changes:
   - Click **Save** in the top layout bar or row action menu to persist your changes.
   - Unsaved changes stay in your local working draft and are marked by a **blue dot** in the layout list. **Switching between regular personal/project layouts no longer blocks you with an unsaved-changes dialog.**
   - Click **Revert** to discard local changes and restore the last saved state.

![viz-8-5-Eng](./img/viz-8-5-Eng.png)

### Copy from Other Project

Browse layouts from any accessible project and choose **Copy to personal** or (with project write permission) **Copy to project**. Visualization switches to the newly copied layout automatically.

![viz-8-6-Eng](./img/viz-8-6-Eng.png)

### Import from File

Select a local `.json` layout file from your computer to import.

![viz-8-7-Eng](./img/viz-8-7-Eng.png)

## Layout Types {#layout-types}

### Personal Layout

Accessible only to you. Changes sync across your signed-in devices and can be copied into a project layout for sharing. In coStudio Desktop, remote personal layouts are automatically mirrored locally for offline access.

### Project Layout

Provides standardized layouts shared across the project team (and visible to visitors on public projects). Saving, renaming, moving, and deleting project layouts depend on project role permissions; read-only users can still apply, export, or copy them to personal layouts.

### Recommended Layouts {#recommended-layouts}

When enabled for a project and a record's `deviceType` matches a built-in template, coScene automatically supplies **Recommended layouts** tailored to the recording's transport (`Default` or `H.264`):

- A **Recommended layouts** category appears in the layout drawer (updater shown as **System recommended**).
- If no `layoutId` URL parameter or recent project layout history exists, the matching recommended layout is applied automatically.
- Recommended layouts open in read-only transient mode. Click **Save a personal copy** in the top bar to keep your edits; switching away from an edited recommended layout prompts to confirm discarding temporary changes.

<!-- TODO(screenshot: SC-03): i18n/en/docusaurus-plugin-content-docs/current/viz/img/3-recommended-layout.png — English UI of the Layout drawer showing the Recommended layouts category, blue unsaved-changes dot, and top-bar Save / Revert or Save a personal copy button -->

### Special Playback Modes {#special-modes}

- **Shared manifest links**: Load the shared layout in read-only mode; the top bar hides the layout drawer and displays a **Reset layout** button instead.
- **Remote MP4 playback**: Uses a fixed single Image panel layout.
- **Deep links**: Specify `?layoutId=...` in the URL to open a specific layout directly.

## Managing Layouts {#manage-layouts}

Browse layouts by **All layouts**, **Personal layout**, **Project layout**, and (when available) **Recommended layouts** in the drawer sidebar.

![viz-8-8-Eng](./img/viz-8-8-Eng.png)

### Use Layout

Click a layout in the list to switch to it.

![viz-8-9-Eng](./img/viz-8-9-Eng.png)

:::info Tip
The system remembers the layout you **last used in the current project** and applies it automatically next time.
:::

### Save and Revert

When a layout has unsaved edits (marked by a blue dot), click **Save** or **Revert** directly in the top bar or from the row menu. Updating a project layout prompts for confirmation.

### Rename

Change the layout name for clearer organization.

### Copy

Copy a layout to your personal layouts or to the current project.

### Move to Folder

Move a layout to another folder within its category (personal or project), with inline **Create new folder** support.

### Export

Export a layout as a `.json` file for sharing or backup.

### Delete

Remove layouts that are no longer needed.

:::info Tip
Deleting a project layout removes access for all users with access to that project (admins, members, read-only members, and visitors on public projects).
:::

---
