---
sidebar_position: 5
---

# Image Panel

Display raw and compressed images, as well as compressed videos, with 2D annotations like text labels, circles, and points. Superimpose 3D markers for additional context.

![img-panel](../img/img-panel.png)

## Settings

### General Settings

- Topic: "Topic" refers to the category or channel of data streams. Each topic represents a specific type of data source or sensor data, such as camera images, LiDAR data, annotation information, etc.
- Calibration: Calibration topic to use for distortion and 3D markers
- Synchronize annotations: Display images and 2D annotations only when their messages' timestamps match. Newly received 2D annotation messages will be buffered until a matching set can be displayed. Not yet supported for CompressedVideo topics.
- Horizontal flip: Flip the image along the vertical axis
- Vertical flip: Flip the image along the horizontal axis
- Rotation: The angle of rotation of the image (0°, 90°, 180°, or 270°)
- Brightness: Adjust image display brightness (`0–100`, default `50`)
- Contrast: Adjust image display contrast (`0–100`, default `50`)
- Color mode (raw images only):
  - Color mapping - A predefined color palette
  - Gradient - A smooth transition between two custom colors
- Color mapping: Displayed only when "Color mode" is set to "Color mapping". Used to map mono16 and 16UC1 image values to colors:
  - Turbo (Google)
  - Rainbow (RViz)
- Gradient: Displayed only when "Color mode" is set to "Gradient". Specifies the gradient color values for monochrome 16-bit and 16-bit unsigned single-channel images.
- Minimum value: The minimum scaling value for monochrome 16-bit and 16-bit unsigned single-channel depth images (default: 0).
- Maximum value: The maximum scaling value for monochrome 16-bit and 16-bit unsigned single-channel depth images (default: 10000).

### Scene

- Render stats: Display rendering performance statistics in the panel corner
- Background: The background color behind the image
- Label scale: The size of text labels
- Ignore COLLADA's \<up_axis\>：Ignore the \<up_axis\> tag in COLLADA files
- Mesh up axis: The "up" direction when loading a mesh model without orientation information (STL, OBJ format) ("Y up" or "Z up").

### Image Annotation

2D image annotation markers displayed on the image.

### Playback Diagnostics {#playback-diagnostics}

Expand the **Playback diagnostics** collapsible section at the bottom of the Image panel settings tree (below **Custom layers**) to inspect decode status, frame age, seek latency, B-frame and keyframe-gap checks, and historical findings for this panel—without enabling the global sidebar toggle. See [Playback Performance & Image Stream Diagnostics](../7-playback-diagnostics.md).

<!-- TODO(screenshot: SC-06): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-5-image-playback-diagnostics.png — English UI of the expanded "Playback diagnostics" section below "Custom layers" in Image panel settings -->

> See more settings in [3D Panel](./2-3d-panel.md).

## User Interaction

- **Live topic frequency**: The top-left corner of the Image panel displays the selected image topic's publish rate (`FPS xx Hz`).

<!-- TODO(screenshot: SC-07): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-5-image-fps-and-sliders.png — English UI showing the top-left FPS topic frequency readout on the Image panel and Brightness / Contrast sliders in General settings -->

- **Download image**: Right-click the image and choose **Download image** to save the current frame as PNG (with rotation and flip applied).

![download-image](../img/download-image.png)

- **Inspect annotations and 3D overlays**: Hover the panel to reveal the top-right inspect button, then click any 2D annotation or projected 3D object to view its details.

![image-detail](../img/image-detail.png)

- **Zoom, pan, and reset view**: Scroll to zoom around the cursor (`0.5x–50x`) and left-drag to pan. A **Reset view** button appears in the bottom-right corner whenever the view is modified. Annotations re-render sharply as you zoom.
- **Drag-and-drop topics**: Drag an image or annotation topic directly from the **Topics** sidebar onto the Image panel to bind or enable it.

## Screen tearing and stuttering

When the screen appears to tear and stutter, it may be due to video decoding delays. When the browser cannot use hardware acceleration to decode, it uses the system CPU to decode. The CPU decoding performance is significantly lower than hardware decoding, and the system CPU load and power consumption also affect decoding efficiency. Hardware acceleration decoding is usually faster and has less performance overhead. Please confirm that this feature is enabled.

## Check hardware acceleration:

You can check if your platform supports hardware acceleration video decoding by opening Google Chrome and entering <code>chrome://gpu</code> in the address bar. If you do not see <code>Video Decode: Hardware accelerated</code> or <code>Video Acceleration</code> section on this page, it means that hardware acceleration decoding is currently not enabled.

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

## Enable hardware acceleration:

Visit <code>chrome://settings</code>, search <code>acceleration</code>, ensure that <code>Use graphics acceleration when available</code> is enabled.

![chrome-settings-acceleration](../img/chrome-settings-acceleration.png)

Visit <code>chrome://flags</code>, search <code>video</code>, ensure that <code>Hardware-accelerated video decode</code> is enabled.

![chrome-flags-video](../img/chrome-flags-video.png)

MacOS:

For MacOS, when the graphics backend (graphics backend) is changed to use <code>Metal</code> in a Chromium-based browser, a significant performance improvement is observed. You can make the change in <code>about://flags</code>.

![chrome-flags-graphics-backend](../img/chrome-flags-graphics-backend.png)

Linux:

- Note that Chrome/Chromium does not support video acceleration on Linux by default, and may require using custom Chrome/Chromium flags to enable GPU.
- Ensure that your graphics driver is updated and correctly installed.

## Supported Messages

To use the Image panel, your data source must provide 3D marker message types or one of the following supported schemas.

### `RawImage`

| Framework | Message Type                                                                                         |
| --------- | ---------------------------------------------------------------------------------------------------- |
| ROS 1     | [sensor_msgs/Image](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/Image.html)              |
| ROS 2     | [sensor_msgs/Image](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/Image.msg) |
| Custom    | [foxglove.RawImage](../message-schemas/raw-image)                                                    |

### `CompressedImage`

Supports browser-decodable compressed image formats (`jpeg`, `png`, `webp`, `avif`, etc.). ROS `compressedDepth` is not supported.

| Framework | Message Type                                                                                                             |
| --------- | ------------------------------------------------------------------------------------------------------------------------ |
| ROS 1     | [sensor_msgs/CompressedImage](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CompressedImage.html)              |
| ROS 2     | [sensor_msgs/CompressedImage](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/CompressedImage.msg) |
| Custom    | [foxglove.CompressedImage](../message-schemas/compressed-image)                                                          |

### `CompressedVideo`

For compressed video streams. The `format` field supports lowercase `"h264"` and `"h265"` Annex B bitstreams (`"hevc"`, `vp9`, and `av1` are not supported). The player includes GOP caching, keyframe-index seek lookback, and adaptive latest-wins load shedding for smoother playback; codec availability still depends on platform hardware and licensing.

| Framework | Message Type                                                                                                         |
| --------- | -------------------------------------------------------------------------------------------------------------------- |
| ROS 1     | [foxglove_msgs/CompressedVideo](https://github.com/foxglove/foxglove-sdk/blob/main/schemas/ros1/CompressedVideo.msg) |
| ROS 2     | [foxglove_msgs/CompressedVideo](https://github.com/foxglove/foxglove-sdk/blob/main/schemas/ros2/CompressedVideo.msg) |
| Custom    | [foxglove.CompressedVideo](../message-schemas/compressed-video)                                                      |

### `CameraCalibration`

Provide optional camera calibration data to render 3D entities in the Image panel, or render images in the 3D panel. Calibration data is not required since ImageAnnotations use pixel coordinates.

The visualization supports `plumb_bob` and `rational_polynomial` distortion models.

| Framework | Message Type                                                                                                   |
| --------- | -------------------------------------------------------------------------------------------------------------- |
| ROS 1     | [sensor_msgs/CameraInfo](https://docs.ros.org/en/noetic/api/sensor_msgs/html/msg/CameraInfo.html)              |
| ROS 2     | [sensor_msgs/CameraInfo](https://github.com/ros2/common_interfaces/blob/master/sensor_msgs/msg/CameraInfo.msg) |
| Custom    | [foxglove.CameraCalibration](../message-schemas/camera-calibration)                                            |

### `ImageAnnotations`

| Framework | Message Type                                                                                                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------ |
| ROS 1     | [visualization_msgs/ImageMarker](https://docs.ros.org/en/noetic/api/visualization_msgs/html/msg/ImageMarker.html)              |
| ROS 2     | [visualization_msgs/ImageMarker](https://github.com/ros2/common_interfaces/blob/master/visualization_msgs/msg/ImageMarker.msg) |
| Custom    | [foxglove.ImageAnnotations](../message-schemas/image-annotations)                                                              |
