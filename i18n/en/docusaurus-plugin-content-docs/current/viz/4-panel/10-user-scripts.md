---
sidebar_position: 10
---

# User Scripts

User Scripts let you write custom TypeScript directly in the visualization interface to transform messages from input topics and publish the results to a new virtual topic. Scripts run on both playback data and range-loaded data, making them ideal for quick data transformation and debugging.

- **Playback data**: Messages streaming frame-by-frame into panels such as [Raw Messages](./9-raw-messages.md) or the [3D panel](./2-3d-panel.md).
- **Range-loaded data**: Full-range messages loaded for panels such as [Plot](./4-plot-panel.md) or State Transitions. When transforming range-loaded data, the runtime maintains two separate instances of the script—one for the full range and one for the current playback frame—each receiving messages in log time order.

:::tip Tip
User scripts are stored in and scoped to the current layout. To transform messages consistently across layouts or use third-party npm packages, use a [message converter extension](../8-extensions/1-introduction.md#message-converters).
:::

## Opening the User Scripts Editor {#open-editor}

The User Scripts editor lives in the **Right Sidebar**:

1. Click the right sidebar toggle in the top toolbar (or press `]`) to open the right sidebar.
2. Select the **User Scripts** tab. Open a layout first to create or edit scripts.

<!-- TODO(screenshot: SC-08): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-10-user-scripts-sidebar.png — English UI of the Right Sidebar "User Scripts" tab showing the top ScriptPicker bar (rename/delete/auto-format buttons), Monaco editor, and bottom Alerts / Logs / Timing tabs -->

:::info Compatibility with legacy User Scripts panels
If an existing saved layout still contains a legacy User Scripts panel (`NodePlayground`), it displays an **Open User Scripts in the right sidebar** button that jumps directly to the right sidebar and selects that script without modifying your layout. New layouts no longer add User Scripts from the Add Panel menu.
:::

## Getting Started {#getting-started}

User Scripts are written in TypeScript (compiled with target `ES2022` and `strict: true`).

### Writing Your First Script {#write-first-script}

Every script must declare three exports:

- `inputs`: An array of input topic names to transform.
- `output`: Name of the transformed output topic (must be non-empty, unique across scripts in the layout, and not collide with an existing data-source topic; one script cannot consume another script's output).
- `script`: A function that processes incoming messages and returns the output message; must be the [default export](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export#description).

When you select **New script** in the top picker, the editor generates the following boilerplate (output topics conventionally use the `/studio_script/` prefix):

```typescript
import { Input, Message } from "./types";

type Output = {
  hello: string;
};

export const inputs = ["/input/topic"];
export const output = "/studio_script/output_topic";

export default function script(event: Input<"/input/topic">): Output {
  return {
    hello: "world!",
  };
}
```

The following example echoes `/rosout` logs to `/studio_script/echo`:

```typescript
import { Input, Message } from "./types";

export const inputs = ["/rosout"];
export const output = "/studio_script/echo";

export default function script(event: Input<"/rosout">): Message<"rosgraph_msgs/Log"> {
  return event.message;
}
```

When your recording includes `/rosout`, you can inspect `/studio_script/echo` in the [Raw Messages panel](./9-raw-messages.md).

Key rules:

- `./types` exports `Input<T>` and `Message<T>`, backed by type definitions dynamically generated from the loaded data source.
- The `event` argument (`{ topic, receiveTime, message }`) is read-only. Do not mutate it.
- You can define a custom object output type or return a well-known type such as `Message<"visualization_msgs/MarkerArray">` or a schema from `@foxglove/schemas` so built-in panels recognize the canonical schema name.
- The return type must be an object or interface (optionally unioned with `undefined`, e.g. `Output | undefined`). General unions, intersections, tuples, `Array<T>` (use `T[]`), classes, functions, literal types, and mapped types (`Record<K, V>`) are not supported as return types.
- To suppress a TypeScript check while drafting, place `// @ts-expect-error` on the line above the statement.

### Using Multiple Input Topics {#multiple-inputs}

Use a union type to accept messages from multiple input topics and branch on `event.topic`:

```typescript
import { Input } from "./types";

export const inputs = ["/rosout", "/tf"];
export const output = "/studio_script/echo";

export default function script(event: Input<"/rosout"> | Input<"/tf">): { data: number[] } {
  if (event.topic === "/rosout") {
    // Handle /rosout messages via event.message
  } else {
    // Handle /tf messages via event.message
  }

  return { data: [] };
}
```

To combine messages across topics, store state in module scope and check `event.receiveTime` so you do not publish out-of-sync values:

```typescript
import { Input, Message, Time } from "./types";

export const inputs = ["/rosout", "/tf"];
export const output = "/studio_script/combined";

let lastReceiveTime: Time = { sec: 0, nsec: 0 };
const latest: {
  tf?: Message<"tf2_msgs/TFMessage">;
  rosout?: Message<"rosgraph_msgs/Log">;
} = {};

export default function script(
  event: Input<"/rosout"> | Input<"/tf">,
): { data: number[] } | undefined {
  const { receiveTime } = event;
  let inSync = true;

  if (receiveTime.sec !== lastReceiveTime.sec || receiveTime.nsec !== lastReceiveTime.nsec) {
    lastReceiveTime = receiveTime;
    inSync = false;
  }

  if (event.topic === "/rosout") {
    latest.rosout = event.message;
  } else {
    latest.tf = event.message;
  }

  if (inSync) {
    return { data: [] };
  }
  return undefined;
}
```

### Using Global Variables {#global-variables}

Declare `type GlobalVariables = { ... }` (or an `interface` with the same name) and add it as the second parameter of `script` to read layout variables. Whenever a new message arrives or a variable changes, the script runs with the latest values.

:::note Note
`globalVars` is read-only. Do not modify it inside your script.
:::

```typescript
import { Input } from "./types";

type Output = { matched: boolean };
type GlobalVariables = { targetId: number };

export const inputs = ["/foo_marker"];
export const output = "/studio_script/filtered_marker";

export default function script(
  event: Input<"/foo_marker">,
  globalVars: GlobalVariables,
): Output {
  return {
    matched: event.message.id === globalVars.targetId,
  };
}
```

### Skipping Output {#skipping-output}

Include `| undefined` in the return type and return early without a value when you want to skip publishing a message:

```typescript
import { Input } from "./types";

export const inputs = ["/state"];
export const output = "/studio_script/manual_metrics";

export default function script(event: Input<"/state">): { metrics: number } | undefined {
  if (event.message.constant === 3) {
    return;
  }
  return {
    metrics: event.message.value,
  };
}
```

### Using `@foxglove/schemas` {#foxglove-schemas}

Import standard visualization schemas directly from [`@foxglove/schemas`](https://github.com/foxglove/foxglove-sdk):

```typescript
import { Color } from "@foxglove/schemas";
import { Input } from "./types";

export const inputs = ["/imu"];
export const output = "/studio_script/color_status";

export default function script(event: Input<"/imu">): Color {
  return { r: 1, g: 1, b: 1, a: 1 };
}
```

## Templates and Shared Utilities {#utilities-and-templates}

Use the top dropdown picker to browse grouped entries:

- **Scripts**: All user scripts in the current layout.
- **Utilities**: Read-only helper modules that any script can import via relative paths (with or without `.ts`, e.g. `import { compare } from "./time"` or `import { compare } from "./time.ts"`). Select a module or use Go to Definition in the editor to inspect its source.
- **Selected script**: Switch the `rotate()` convention in `vectors.ts` for the active script between right-hand rotation (`standard`) and legacy rotation (`legacy`).
- **New script / Templates**: Create a blank script or start from built-in templates (`Skeleton`, `Markers`, `Multiple Inputs`, `GPS Location`).

<!-- TODO(screenshot: SC-09): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-10-user-scripts-utilities.png — English UI of the top ScriptPicker dropdown showing Scripts, Utilities (built-in and extension-registered), Selected script (rotation convention toggle), and Templates groups -->

### Built-in Utility Modules {#builtin-utilities}

| Module | Highlights |
| :--- | :--- |
| `types.ts` | Provides `Input<T>`, `Message<T>`, and common geometry/time types (`Time`, `Pose`, `Quaternion`, `Transform`, `RGBA`, etc.). |
| `generatedTypes.ts` | Dynamically generated schema and topic type maps for the active data source. |
| `time.ts` | Timestamp helpers: `areSame`, `compare`, `subtractTimes`. |
| `quaternions.ts` | Quaternion ↔ Euler angle (degrees) conversion: `quaternionToEuler`, `eulerToQuaternion`. |
| `vectors.ts` | Vector math and quaternion rotation: `dot`, `cross`, `rotate` (`rotateVector` / `rotateLegacy`), `scalarMultiply`, `vectorAddition`. |
| `readers.ts` | Binary field readers for all 8 numeric types (`Int8` through `Float64`) with little- and big-endian support (`getReader(datatype, offset, byteOrder)`). |
| `pointClouds.ts` | `sensor_msgs/PointCloud2` parsing and range-view helpers: `readPoints` (honors `is_bigendian`), `norm`, `setRayDistance`, `convertToRangeView`. |
| `markers.ts` | Helpers for constructing ROS 3D/2D markers: `buildRosMarker`, `buildImageMarker`, `MarkerTypes`. |

### Sharing Custom Utilities via Extensions {#extension-shared-utilities}

Teams can distribute reusable TypeScript utilities across layouts using an extension. Call [`ExtensionContext.registerUserScriptUtility()`](../8-extensions/5-api/2-entry-point/1-extension-context.md#registeruserscriptutility) inside `activate`:

```typescript
import { ExtensionContext } from "@coscene/extension";

export function activate(extensionContext: ExtensionContext): void {
  extensionContext.registerUserScriptUtility({
    name: "team_math.ts",
    source: `export function kmh(mps: number): number { return mps * 3.6; }`,
  });
}
```

Once installed, the module appears under **Utilities** and can be imported from any user script:

```typescript
import { kmh } from "./team_math.ts";
```

Naming rules: `name` must match `^[a-zA-Z0-9_-]+\.ts$`, be unique case-insensitively across installed extensions, and avoid reserved names (the built-in utilities, `generatedTypes.ts`, `index.ts`, and any `user-script-*` prefix).

## Debugging, Logs, and Timing {#debugging-and-timing}

A user script only executes while a panel in the current layout subscribes to its output topic. The collapsible bottom bar provides three tabs:

1. **Alerts**: Displays TypeScript compilation diagnostics, runtime errors, and warnings with line/column locations.
2. **Logs**: Displays values printed via `log(...)` with expandable object trees, plus **Copy all logs** and **Clear logs** actions.
3. **Timing**: Shows live execution metrics for all compiled scripts in the current data source to help identify slow scripts:
   - **Calls**: Total number of script invocations.
   - **Mean**: Mean execution time per invocation (ms).
   - **Max**: Peak single-call execution time (ms).
   - **Compile**: TypeScript compilation duration (ms).

<!-- TODO(screenshot: SC-10): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-10-user-scripts-timing.png — English UI of the User Scripts bottom bar on the "Timing" tab showing calls, mean ms, max ms, and compile ms for compiled scripts -->

### Debugging with `log()` {#using-log}

Pass one or more serializable values to `log()`. Values that are functions (or objects containing functions) throw an error:

```typescript
const add = (a: number, b: number): number => a + b;
log(50, "ABC", null, undefined, { abc: 2, def: false }); // Valid
log(1 + 2, add(1, 2)); // Valid

log(() => {}); // Error: functions cannot be logged
log({ fn: add }); // Error: object contains a function
```

Calling `log()` at top level runs once when the script registers; calling it inside `script` logs on every invocation.

:::tip Performance tip
Excessive `log()` calls on high-frequency topics slow down script execution. In addition, `log()` output is not displayed when a Plot panel runs a script over a range; subscribe to the output topic in a [Raw Messages panel](./9-raw-messages.md) to inspect output and check the **Timing** tab for overhead.
:::

## Controls and Shortcuts {#controls-and-shortcuts}

The editor toolbar includes **Rename**, **Delete**, and **Auto-format on save** (enabled by default).

- **Save & format**: Press `Cmd + S` (macOS) or `Ctrl + S` (Windows / Linux) to format (when auto-format is enabled) and save. Clicking **Save** in the bottom bar saves the script and clears its logs.
- **Auto-save & draft recovery**: Pending edits auto-save when switching scripts or closing the right sidebar. Switching layouts preserves unsaved drafts and restores them when you switch back.

## User Scripts vs. Message Converter Extensions {#comparison}

| Capability | User Scripts | Message Converter Extensions |
| :--- | :---: | :---: |
| Transform data & create new topics | ✅ | ✅ |
| Edit in-app & inspect live timing | ✅ | ❌ |
| Scoped to a single layout | ✅ | ❌ |
| Reusable across layouts & shareable with team | ❌ (utilities can be shared via extensions) | ✅ |
| Authored in your IDE & version-controlled | ❌ | ✅ |
| Use third-party npm packages | ❌ | ✅ |
