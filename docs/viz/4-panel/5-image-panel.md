---
sidebar_position: 5
---

# 图像面板

显示原始及压缩后的图像和视频，并附带二维注释，如文本标签、圆形和点。同时叠加三维标记，以提供额外的上下文信息。

![img-panel](../img/img-panel.png)

## 设置

### 一般设置

- 话题:「话题」指的是数据流的类别或频道。每个话题代表一种特定类型的数据源或传感器数据，例如摄像头图像、激光雷达数据、注释信息等。
- 校准：用于失真和 3D 主题的校准
- 同步注释：仅在图像和 2D 标注的时间戳匹配时才显示它们。新接收到的 2D 标注消息将被缓存，直到找到匹配的图像集可以显示。目前尚不支持压缩视频主题。
- 水平翻转：沿垂直轴翻转图像
- 垂直翻转：沿水平轴翻转图像
- 旋转： 图像旋转的角度（0°、90°、180° 或 270°）
- 亮度：调节图像显示亮度（`0–100`，默认 `50`）
- 对比度：调节图像显示对比度（`0–100`，默认 `50`）
- 颜色模式（仅原始图像）：
  - 色彩映射 - 预定义的颜色调色板
  - 渐变 - 两种自定义颜色之间的平滑过渡
- 颜色映射：仅在"颜色模式"设置为"颜色映射"时显示。用于将 mono16 和 16UC1 图像值映射到颜色：
  - Turbo（谷歌）
  - Rainbow（RViz）
- 梯度: 仅当"颜色模式"设置为"渐变"时显示。为单色 16 位和 16 位无符号单通道图像指定渐变色值。
- 最小值：单通道 16 位和 16 位无符号单通道深度图像的最小缩放值（默认值：0）。
- 最大值：单通道 16 位和 16 位无符号单通道深度图像的最大缩放值（默认值：10000）。

### 场景

- 渲染统计：在面板角落显示渲染性能统计信息
- 背景：图像背后的背景颜色
- 标签比例：文字标签的大小
- 忽略 COLLADA 的 \<up_axis\>：在 COLLADA 文件中忽略 \<up_axis\> 标签
- 网格上轴：加载没有方向信息的网格模型（STL、OBJ 格式）时"向上"的方向（"Y 向上"、"Z 向上"）

### 图像注释

2D 图像标注标记显示的主题。

### 播放诊断 {#playback-diagnostics}

在设置树最底部（【自定义图层】下方）可展开【播放诊断】折叠区，直接查看当前图像面板订阅话题的解码状态、帧滞后、Seek 延迟、B 帧与关键帧间隔检查以及历史问题明细，无需单独开启全局性能分析侧栏。详见[回放性能分析与图像流诊断](../7-playback-diagnostics.md)。

<!-- TODO(screenshot: SC-06): docs/viz/img/4-5-image-playback-diagnostics.png — 图像面板左侧设置树中「自定义图层」下方展开的「播放诊断」折叠区 -->

> 其他设置详见 [3D 面板](./2-3d-panel.md)。

## 用户交互

- **实时发布频率**：图像面板左上角自动显示当前话题的发布频率（`FPS xx Hz`）。

<!-- TODO(screenshot: SC-07): docs/viz/img/4-5-image-fps-and-sliders.png — 图像面板左上角实时发布频率 FPS 显示以及常规设置中的亮度/对比度滑块 -->

- **下载图片**：右键点击图片选择【下载图像】以将其导出为 PNG 文件（自动应用当前的旋转与翻转设置）。

![download-image](../img/download-image.png)

- **检查注释与 3D 叠加物**：悬停面板显示右上角检查按钮后，点击图像标注或投影到画面中的 3D 对象即可查看详细信息。

![image-detail](../img/image-detail.png)

- **缩放、平移与重置视图**：滚动鼠标滚轮围绕光标缩放（范围 `0.5x–50x`），按住左键拖拽平移；视图发生缩放或平移后，右下角会出现【重置视图】按钮一键复位。缩放时 2D 标注会重新渲染以保持清晰。
- **拖拽绑定话题**：支持直接从左侧【话题】栏将图像话题或标注话题拖拽到图像面板中快速切换或启用。

## 画面撕裂及卡顿

当画面呈现撕裂和卡顿时，可能的原因是视频解码导致的延迟, 当浏览器无法使用硬件加速解码时会使用系统 CPU 解码，CPU 解码性能会显著低于硬件解码并且此时系统 CPU 负载和功耗也会影响到解码效率。硬件加速解码通常更快且性能开销更少, 请确认已启用该功能。

## 检查硬件加速:

您可以通过打开 Google Chrome 并在地址栏中输入 <code>chrome://gpu</code> 来检查您的平台是否支持硬件加速视频解码。如果在此页面上未看到 <code>Video Decode: Hardware accelerated</code> 或 <code>Video Acceleration</code> 部分为空，则代表当前未开启硬件加速解码。

<table>
  <tr>
    <td>
    ![video-decode](../img/chrome-gpu-setting1.png)
    </td>
    <td>
    ![video-acceleration](../img/chrome-gpu-setting2.png)
    </td>
  </tr>
</table>

## 启用硬件加速:

访问 <code>chrome://settings</code>，搜索 <code>acceleration</code>，确保 <code>Use graphics acceleration when available</code> 切换已启用。

![chrome-settings-acceleration](../img/chrome-settings-acceleration.png)

访问 <code>chrome://flags</code>，搜索 <code>video</code>，确保 <code>Hardware-accelerated video decode</code> 已启用。

![chrome-flags-video](../img/chrome-flags-video.png)

MacOS：

对于 MacOS，当在基于 Chromium 的浏览器中将图形后端(graphics backend) 更改为使用 <code>Metal</code> 时，观察到显著的性能提升。您可以在 <code>about://flags</code> 中进行更改。

![chrome-flags-graphics-backend](../img/chrome-flags-graphics-backend.png)

Linux：

- 请注意，Chrome/Chromium 默认不支持 Linux 上的视频加速，可能需要使用自定义 Chrome/Chromium 标记来启用 GPU。
- 确保您的图形驱动程序已更新并正确安装。

## 支持的消息类型

想要使用图像面板,你的数据源必须提供 3D 标记类型的消息或者以下支持的消息类型。

### `RawImage`

| 框架   | 消息类型                                                                                             |
| ------ | ---------------------------------------------------------------------------------------------------- |
| ROS 1  | [sensor_msgs/Image](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Image.html)              |
| ROS 2  | [sensor_msgs/Image](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/Image.msg) |
| 自定义 | [foxglove.RawImage](../message-schemas/raw-image)                                                    |

### `CompressedImage`

支持浏览器原生可解码的压缩图像格式（如 `jpeg`、`png`、`webp`、`avif` 等）；暂不支持 ROS `compressedDepth`。

| 框架   | 消息类型                                                                                                                 |
| ------ | ------------------------------------------------------------------------------------------------------------------------ |
| ROS 1  | [sensor_msgs/CompressedImage](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CompressedImage.html)              |
| ROS 2  | [sensor_msgs/CompressedImage](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/CompressedImage.msg) |
| 自定义 | [foxglove.CompressedImage](../message-schemas/compressed-image)                                                          |

### `CompressedVideo`

用于压缩视频流。`format` 字段支持小写 `"h264"` 与 `"h265"`（Annex B 字节流，暂不支持 `"hevc"` 字符串标识及 `vp9` / `av1`）。播放器内置 GOP 缓存、关键帧索引回查以及高负载自适应丢帧机制以优化跳转与连续回放体验；由于硬件与专利限制，不同平台的解码支持情况可能有所差异。

| 框架   | 消息类型                                                                                                             |
| ------ | -------------------------------------------------------------------------------------------------------------------- |
| ROS 1  | [foxglove_msgs/CompressedVideo](https://github.com/foxglove/foxglove-sdk/blob/main/schemas/ros1/CompressedVideo.msg) |
| ROS 2  | [foxglove_msgs/CompressedVideo](https://github.com/foxglove/foxglove-sdk/blob/main/schemas/ros2/CompressedVideo.msg) |
| 自定义 | [foxglove.CompressedVideo](../message-schemas/compressed-video)                                                      |

### `CameraCalibration`

提供可选的相机校准数据以在图像面板中渲染 3D 实体，或在 3D 面板中渲染图像。校准数据不是必需的，因为 ImageAnnotations 使用像素坐标。

可视化支持 plumb_bob 和 rational_polynomial 畸变模型。

| 框架   | 消息类型                                                                                                       |
| ------ | -------------------------------------------------------------------------------------------------------------- |
| ROS 1  | [sensor_msgs/CameraInfo](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CameraInfo.html)              |
| ROS 2  | [sensor_msgs/CameraInfo](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/CameraInfo.msg) |
| 自定义 | [foxglove.CameraCalibration](../message-schemas/camera-calibration)                                            |

### `ImageAnnotations`

| 框架   | 消息类型                                                                                                                       |
| ------ | ------------------------------------------------------------------------------------------------------------------------------ |
| ROS 1  | [visualization_msgs/ImageMarker](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/ImageMarker.html)              |
| ROS 2  | [visualization_msgs/ImageMarker](https://github.com/ros2/common_interfaces/blob/master/visualization_msgs/msg/ImageMarker.msg) |
| 自定义 | [foxglove.ImageAnnotations](../message-schemas/image-annotations)                                                              |
