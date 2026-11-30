---
sidebar_position: 10
---

# 用户脚本

用户脚本支持在可视化界面中直接编写 TypeScript 代码，对输入话题（Topic）的消息进行自定义转换，并将结果发布到新的虚拟话题中。转换同时支持回放数据与范围加载数据，适用于快速验证数据处理逻辑与调试。

- **回放数据**：逐帧流式传入的消息，例如用于[原始消息面板](./9-raw-messages.md)或[三维面板](./2-3d-panel.md)的数据。
- **范围加载数据**：一次性按范围加载的完整历史消息，例如用于[图表面板](./4-plot-panel.md)或状态转换面板的数据。处理范围加载数据时，系统会为同一脚本维护两个实例，分别按日志时间顺序处理范围数据与当前回放帧数据。

:::tip 提示
用户脚本保存在当前布局中，仅作用于该布局。若需要在多个布局间统一转换消息或复用第三方 npm 包，请使用[消息转换器扩展](../8-extensions/1-introduction.md#message-converters)。
:::

## 打开用户脚本编辑器 {#open-editor}

用户脚本编辑器位于可视化界面的**右侧边栏**中：

1. 点击顶部工具栏右上角的右侧边栏开关（或按快捷键 `]`）展开右侧边栏。
2. 切换到【用户脚本】标签页。需先打开一个布局后才能编辑脚本。

<!-- TODO(screenshot: SC-08): docs/viz/img/4-10-user-scripts-sidebar.png — 右侧边栏「用户脚本」完整界面（顶部脚本选择器与重命名/删除/自动格式化按钮、代码编辑区、底部「警报 / 日志 / 耗时」标签栏） -->

:::info 兼容旧版「用户脚本面板」
如果已有布局中包含早期版本添加的「用户脚本」面板，该面板会显示【在右侧栏打开用户脚本】引导按钮，点击即可直接跳转到右侧边栏并定位到对应脚本，不会修改原布局内容。新布局中不再通过「添加面板」菜单添加用户脚本面板。
:::

## 快速开始 {#getting-started}

用户脚本使用 TypeScript（编译目标 `ES2022`，开启 `strict` 严格类型检查）编写。

### 编写第一个脚本 {#write-first-script}

每个脚本必须声明以下 3 个导出项：

- `inputs`：待转换的输入话题名称数组。
- `output`：转换后的输出话题名称（必须非空、在当前布局内唯一，且不能与数据源已有话题重名；脚本输出话题不能作为另一个脚本的输入）。
- `script`：处理输入消息并返回输出消息的函数，必须作为[默认导出](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/export#description)。

点击顶部脚本选择器并选择【新建脚本】时，系统会生成如下默认模板（输出话题约定使用 `/studio_script/` 前缀）：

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

以下示例将 `/rosout` 日志原样回显到 `/studio_script/echo`：

```typescript
import { Input, Message } from "./types";

export const inputs = ["/rosout"];
export const output = "/studio_script/echo";

export default function script(event: Input<"/rosout">): Message<"rosgraph_msgs/Log"> {
  return event.message;
}
```

当数据源包含 `/rosout` 时，即可在[原始消息面板](./9-raw-messages.md)中订阅并查看 `/studio_script/echo`。

使用要点：

- `./types` 提供 `Input<T>` 和 `Message<T>` 等辅助类型，会根据当前加载的数据源自动生成对应话题与 schema 的类型定义。
- `event` 包含 `topic`、`receiveTime`、`message` 等字段，为只读对象，请勿直接修改。
- 输出类型既可自定义对象类型，也可直接返回 `Message<"visualization_msgs/MarkerArray">` 或 `@foxglove/schemas` 中的标准类型，以保留标准 schema 名称供 3D、地图、图像等面板识别。
- 返回类型须为对象或接口（允许与 `undefined` 联合，如 `Output | undefined`）；不支持普通联合类型、交叉类型、元组、`Array<T>`（请改用 `T[]`）、类、函数、字面量类型和 `Record<K, V>` 映射类型。
- 编写草稿时若需临时忽略单行 TypeScript 检查，可在该行上方添加 `// @ts-expect-error`。

### 使用多个输入话题 {#multiple-inputs}

通过联合类型接收多个输入话题的消息，并根据 `event.topic` 区分来源：

```typescript
import { Input } from "./types";

export const inputs = ["/rosout", "/tf"];
export const output = "/studio_script/echo";

export default function script(event: Input<"/rosout"> | Input<"/tf">): { data: number[] } {
  if (event.topic === "/rosout") {
    // 处理 /rosout 消息（读取 event.message）
  } else {
    // 处理 /tf 消息（读取 event.message）
  }

  return { data: [] };
}
```

若需要合并多个话题的消息，可在脚本模块作用域中缓存最新消息并对比 `event.receiveTime`，避免发布不同步的数据：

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

### 使用全局变量 {#global-variables}

在脚本中声明 `type GlobalVariables = { ... }`（或同名 `interface`）并将其作为 `script` 的第二个参数，即可在每次执行时读取当前布局中的全局变量。当全局变量变化或新消息到达时，脚本会使用最新变量值重新执行。

:::note 注意
`globalVars` 参数为只读对象，请勿在脚本中修改其属性。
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

### 跳过输出 {#skipping-output}

如果不希望针对某些消息发布输出，可在返回类型中声明 `| undefined` 并提前返回 `undefined`：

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

### 使用 `@foxglove/schemas` {#foxglove-schemas}

脚本可直接从 [`@foxglove/schemas`](https://github.com/foxglove/foxglove-sdk) 导入标准可视化架构类型：

```typescript
import { Color } from "@foxglove/schemas";
import { Input } from "./types";

export const inputs = ["/imu"];
export const output = "/studio_script/color_status";

export default function script(event: Input<"/imu">): Color {
  return { r: 1, g: 1, b: 1, a: 1 };
}
```

## 模板与共享工具 {#utilities-and-templates}

点击编辑器顶部的下拉选择器，可按分组快速切换与浏览以下内容：

- **Scripts**：当前布局中的全部用户脚本。
- **Utilities**：可供所有脚本通过相对路径导入的只读工具模块（支持省略或保留 `.ts` 后缀，例如 `import { compare } from "./time"` 或 `import { compare } from "./time.ts"`）。点击模块或在编辑器中使用「转到定义」即可只读查看源码。
- **Selected script**：选中脚本时，可切换 `vectors.ts` 中 `rotate()` 的旋转约定（右手坐标系标准旋转 / 旧版旋转）。
- **New script / Templates**：新建空白脚本，或从内置模板（`Skeleton`、`Markers`、`Multiple Inputs`、`GPS Location`）快速起步。

<!-- TODO(screenshot: SC-09): docs/viz/img/4-10-user-scripts-utilities.png — 顶部脚本选择器下拉展开，展示 Scripts / Utilities（内置与扩展共享工具）/ Selected script（旋转约定切换）/ Templates 分组 -->

### 内置工具模块 {#builtin-utilities}

编辑器内置以下工具文件，可直接通过相对路径导入：

| 模块 | 主要能力 |
| :--- | :--- |
| `types.ts` | 提供 `Input<T>`、`Message<T>` 及常用几何/时间类型（`Time`、`Pose`、`Quaternion`、`Transform`、`RGBA` 等）。 |
| `generatedTypes.ts` | 根据当前数据源动态生成的 schema 与话题类型映射。 |
| `time.ts` | 时间戳比较与运算：`areSame`、`compare`、`subtractTimes`。 |
| `quaternions.ts` | 四元数与欧拉角（角度制）互转：`quaternionToEuler`、`eulerToQuaternion`。 |
| `vectors.ts` | 向量点积/叉积/数乘/加法及四元数旋转：`dot`、`cross`、`rotate`（`rotateVector` / `rotateLegacy`）、`scalarMultiply`、`vectorAddition`。 |
| `readers.ts` | 二进制字段读取器：`Int8` 至 `Float64` 全部 8 种数据类型，支持小端/大端字节序（`getReader(datatype, offset, byteOrder)`）。 |
| `pointClouds.ts` | `sensor_msgs/PointCloud2` 解析与距离视图转换：`readPoints`（自动遵循 `is_bigendian`）、`norm`、`setRayDistance`、`convertToRangeView`。 |
| `markers.ts` | ROS 3D/2D 标记构造辅助函数：`buildRosMarker`、`buildImageMarker`、`MarkerTypes`。 |

### 通过扩展共享自定义工具 {#extension-shared-utilities}

团队可通过可视化扩展将通用 TypeScript 工具模块分发给所有成员，实现跨布局复用。扩展在 `activate` 中调用 [`ExtensionContext.registerUserScriptUtility()`](../8-extensions/5-api/2-entry-point/1-extension-context.md#registeruserscriptutility) 即可注册共享工具：

```typescript
import { ExtensionContext } from "@coscene/extension";

export function activate(extensionContext: ExtensionContext): void {
  extensionContext.registerUserScriptUtility({
    name: "team_math.ts",
    source: `export function kmh(mps: number): number { return mps * 3.6; }`,
  });
}
```

安装扩展后，模块会自动出现在 **Utilities** 分组中，用户脚本可直接导入使用：

```typescript
import { kmh } from "./team_math.ts";
```

命名规范：工具文件名需匹配 `^[a-zA-Z0-9_-]+\.ts$`，大小写不敏感去重，且不能与内置工具名、`generatedTypes.ts`、`index.ts` 或 `user-script-*` 前缀冲突。

## 调试、日志与耗时分析 {#debugging-and-timing}

用户脚本仅在当前布局中存在订阅其输出话题的面板时才会执行。编辑器底部提供可折叠、可调高度的三栏调试面板：

1. **警报（Alerts）**：展示编译期 TypeScript 错误、运行时异常与警告（附行列定位与来源）。
2. **日志（Logs）**：展示脚本中调用 `log(...)` 输出的值，支持对象折叠查看、一键复制全部日志与清空日志。
3. **耗时（Timing）**：实时统计当前数据源中所有已编译脚本的运行性能，帮助定位慢脚本：
   - **调用次数（calls）**：脚本累计被触发执行的次数。
   - **平均耗时（mean）**：单次调用的平均执行时间（毫秒）。
   - **最长耗时（max）**：单次调用的峰值执行时间（毫秒）。
   - **编译耗时（compile）**：脚本 TypeScript 编译耗时（毫秒）。

<!-- TODO(screenshot: SC-10): docs/viz/img/4-10-user-scripts-timing.png — 用户脚本底部栏切换到「耗时（Timing）」标签页，展示已编译脚本的调用次数、平均耗时、最长耗时与编译耗时 -->

### 使用 `log()` 调试 {#using-log}

可在脚本中一次打印多个值，例如 `log(50, "ABC", { count: 2 })`；注意不可传入函数或包含函数属性的对象，否则会报错：

```typescript
const add = (a: number, b: number): number => a + b;
log(50, "ABC", null, undefined, { abc: 2, def: false }); // 正常
log(1 + 2, add(1, 2)); // 正常

log(() => {}); // 报错：不能打印函数
log({ fn: add }); // 报错：对象包含函数
```

在 `script` 函数外调用 `log()` 会在脚本注册时执行一次；在 `script` 内部调用则每次处理消息时输出。

:::tip 性能提示
高频话题中大量调用 `log()` 会影响执行效率；此外，通过图表面板范围加载执行脚本时不会显示 `log()` 输出，建议使用[原始消息面板](./9-raw-messages.md)订阅输出话题进行调试，并结合【耗时】标签页观察性能开销。
:::

## 操作与快捷键 {#controls-and-shortcuts}

编辑器顶部工具栏提供 **重命名**、**删除** 与 **保存时自动格式化**（默认开启）三个快捷操作。

- **保存并格式化**：按 `Cmd + S`（macOS）或 `Ctrl + S`（Windows / Linux），若已开启自动格式化会先使用 Prettier 格式化代码再保存；也可点击底部栏的【保存】按钮（同时清空当前脚本的日志）。
- **自动保存与草稿保护**：切换其他脚本或关闭右侧边栏时会自动保存当前修改；切换布局时会暂存未保存草稿，切回该布局后自动恢复。

## 用户脚本 vs 消息转换器扩展 {#comparison}

用户脚本和[消息转换器扩展](../8-extensions/1-introduction.md#message-converters)都能转换数据，适用场景差异如下：

| 功能 | 用户脚本 | 消息转换器扩展 |
| :--- | :---: | :---: |
| 数据转换与生成新话题 | ✅ | ✅ |
| 在可视化界面内直接编辑与查看耗时 | ✅ | ❌ |
| 仅作用于当前布局 | ✅ | ❌ |
| 跨布局复用与团队分发 | ❌（工具函数可通过扩展共享） | ✅ |
| 在本地 IDE 开发与纳入代码库 | ❌ | ✅ |
| 引入第三方 npm 包 | ❌ | ✅ |
