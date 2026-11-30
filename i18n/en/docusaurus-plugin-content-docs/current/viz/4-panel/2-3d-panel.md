---
sidebar_position: 2
id: 3d-panel
---

# 3D Panel

The "3D Panel" is a panel that displays markers, entities, camera images, meshes, URDF models, etc., in a 3D scene. This panel provides a rich visual and interactive experience, allowing for intuitive display and manipulation of 3D objects.

![viz-5-1-Eng](../img/viz-5-1-Eng.png)

## Properties in the 3D Panel

Click the "3D Panel" and then click the **Panel** button in the left sidebar. The "3D Panel" interface includes: Reference Frames, Scene, View, Transform, Topics, Custom Layers, and Publish Properties.

### Frames

"Frames" are coordinate systems used to define the position and orientation of data and objects in 3D visualization. They provide a common baseline for all elements in the scene, ensuring that various data can be correctly displayed and interacted with in the same space.

![viz-5-2-Eng](../img/viz-5-2-Eng.png)

#### Display Frames

1. **map**: Commonly used as the global coordinate system, based on the map, suitable for displaying global positioning data.
2. **base_link**: Reference frame based on the robot or vehicle's center point, usually located at the vehicle's geometric center, suitable for displaying data relative to the vehicle's position and movement.
3. **CAM**: Camera data from different positions on the vehicle.
4. **LIDAR**: LIDAR data from different positions on the vehicle.

#### Follow Mode

"Follow Mode" defines how the view follows the selected reference frame, including three modes: Attitude, Position, and Fixed.

1. **Pose**: The view follows changes in the reference frame's position and orientation. If the reference frame rotates or moves, the view also rotates and moves accordingly.

   ![viz-5-3-Eng](../img/viz-5-3-Eng.png)

2. **Position**: The view only follows changes in the reference frame's position, not its orientation.

   ![viz-5-4-Eng](../img/viz-5-4-Eng.png)

3. **Fixed**: The view does not follow any changes in the reference frame, keeping the perspective fixed.

   ![viz-5-5-Eng](../img/viz-5-5-Eng.png)

### Scene

The "Scene" is the overall environment in the 3D visualization interface used to configure and display data. It customizes and optimizes the display effect of data by adjusting render statistics, background, label scale, ignore COLLADA, and grid up axis attributes.

- **Render Stats**: Show or hide rendering statistics, enabling this option can display current rendering frame rates and other performance metrics.

  ![viz-5-6-Eng](../img/viz-5-6-Eng.png)

- **Background**: Set the background color of the scene to enhance contrast and visualization effect.

  ![viz-5-7-Eng](../img/viz-5-7-Eng.png)

- **Label Scale**: Adjust the scale size of labels displayed in the scene.

  ![viz-5-8-Eng](../img/viz-5-8-Eng.png)

- **Selected Object Label**: Enabled by default. When you click an object or point cloud point in the 3D scene, a screen-space callout renders above the selection showing its topic, `(x, y, z)` coordinates, and intensity (if available).

<!-- TODO(screenshot: SC-05): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-2-3d-selected-object-label.png — English UI of a selected 3D object or point cloud point displaying the Selected Object Label callout (topic, coordinates, optional intensity) -->

- **Ignore COLLADA `<up_axis>`**: Choose whether to ignore the `<up_axis>` tag in COLLADA models to match RViz orientation behavior.

- **Mesh Up Axis**: Set the up axis direction for mesh models without orientation metadata (STL, OBJ). Options: `Z-up` or `Y-up` (default: `Z-up`).

  ![viz-5-9-Eng](../img/viz-5-9-Eng.png)

### View

"View" is a functional module in 3D visualization for setting and adjusting camera angles and display parameters. By adjusting different properties in the view, users can achieve better data display effects.

![viz-5-10-Eng](../img/viz-5-10-Eng.png)

- **Sync Camera**: Synchronize the view with other views, facilitating linked observation of data across multiple views.
- **Distance**: Adjust the distance between the camera and the target object to zoom in or out.
- **Perspective**: Enabling perspective applies a near-large, far-small perspective effect, making the 3D scene more realistic.
- **Target X, Y, Z**: Adjust the target position coordinates of the camera to change its focus position.
- **Theta**: The angle of rotation around the target point to adjust the camera's vertical rotation.
- **Phi**: The horizontal rotation angle around the target point to adjust the camera's left-right rotation.
- **Y-Axis FOV**: Adjust the vertical field of view angle of the camera.
- **Near**: Adjust the nearest visible distance in the camera view.
- **Far**: Adjust the farthest visible distance in the camera view.

### Transforms

"Transforms" is used to adjust the position, rotation, and scaling of objects in 3D space, ensuring they are correctly displayed and operated within the 3D panel.

![viz-5-11-Eng](../img/viz-5-11-Eng.png)

#### Settings

- **Editable**: Control whether to allow editing of transform settings.
- **Labels**: Control whether to display coordinate-frame labels in the 3D scene. When enabled, the following options appear:
  - **Scale invariant**: Keep labels at a constant screen pixel size regardless of camera distance; when off, labels scale in world meters.
  - **Label size**: Label size in meters (world mode) or pixels (scale-invariant mode).
  - **Max label distance**: Hide frame labels farther than this distance (meters); `0` disables the limit.
  - **Label min spacing (px)**: Minimum screen-space pixel spacing between visible frame labels to reduce clutter; `0` disables decluttering.
  - **Highlight filter**: Case-insensitive substring filter that highlights matching frame labels and keeps them visible.

<!-- TODO(screenshot: SC-04): i18n/en/docusaurus-plugin-content-docs/current/viz/img/4-2-3d-label-settings.png — English UI of 3D Panel "Transforms -> Settings" expanded showing Scale invariant, Label size, Max label distance, Label min spacing, Highlight filter, and Scene "Selected object label" -->

- **Axis Scale**: Adjust the scale of axes.
- **Line Width**: Set the width of parent-child transform lines.
- **Line Color**: Choose the color of transform lines.
- **Enable Preloading**: Control whether to enable transform preloading to improve playback performance.

  ![viz-5-12-Eng](../img/viz-5-12-Eng.png)

#### Transforms

Displays coordinate transformation information from ROSbag files and external transform data [manually imported](../../3-collaboration/record/5-manage-file.md) by users.

- **base_link**

  - **Parent Transform**: Set the parent reference frame of the current transform.
  - **Age**: Time interval between the last frame data and current time.
  - **History size**: Number of tf messages in the cache.
  - **Translation (X, Y, Z)**: Adjust the position on the X, Y, Z axes.
  - **Rotation (R, P, Y)**: Adjust the rotation on the roll, pitch, and yaw angles.

    ![viz-5-13-Eng](../img/viz-5-13-Eng.png)

### Topics

"Topics" refer to the categories or channels of data streams. Each topic represents a specific type of data source or sensor data, such as camera images, LIDAR data, annotation information, etc.

![viz-5-14-Eng](../img/viz-5-14-Eng.png)

#### Filter List

"Filter List" is used to control and manage the topics displayed on the user interface. Users can list all topics, visible topics, and invisible topics.

#### Topic Classifications and Meanings

- **Camera Data**: Represents calibration information and compressed image data from cameras at different positions. Users can click on camera data topics to adjust their visualization parameters.

  - **Distance**: Set the distance from the camera to the target object.
  - **Plane Projection Factor**: Adjust the projection ratio of the image in the 3D scene, affecting how the image fits onto the plane in the scene.
  - **Line Width**: Adjust the thickness of the image or data boundary lines.
  - **Color**: Adjust the color of the image or data points.

    ![viz-5-15-Eng](../img/viz-5-15-Eng.png)

- **LIDAR Data**: Represents LIDAR data from different positions, usually displayed as point clouds. Users can click on LIDAR data topics to adjust their visualization parameters.

  - **Point Size**: By increasing or decreasing the size of points, the density and structure of point cloud data can be displayed more clearly. For example, larger points can better display sparse data, while smaller points can better show details.
  - **Point Shape**: Choosing the appropriate point shape can affect the visual effect of the point cloud. For example, circular points may better simulate the actual shape of objects, while square points can better display boundaries.
  - **Decay Time**: Set the duration before point cloud data disappears on the display, helping users observe dynamic changes in the data.
  - **Color Mode**: Choose the coloring mode of point cloud data, allowing the point cloud to be colored based on different data attributes.
  - **Color by**: Select the data dimension or attribute for color mapping, for example, choosing the X-axis will color the point cloud based on its position on the X-axis.
  - **Color Map**: Choose the color palette for point cloud coloring, such as Turbo, Viridis, etc.
  - **Opacity**: Adjust the transparency of point cloud data.
  - **Min and Max Values**: Set the minimum and maximum value range for color mapping.
  - **Stixel View**: A pixel-based stereo vision technology used to display and analyze the stereo structure and depth information of point cloud data.

    ![viz-5-16-Eng](../img/viz-5-16-Eng.png)

- **Geographic and Location Data**: Represents geographic location, path, and environment information data, usually including drivable areas, global maps, semantic maps, etc.

  - **"drivable_area" and "map" Frame Lock**: Lock the display frame to reduce jitter or instability, ensuring consistent display.
  - **"semantic_map"**:

    - **Show Outlines**: Control whether to display the outlines of data to see data boundaries more clearly.
    - **Selection Variable**: Decide how to display data based on the selected variable.

    ![viz-5-17-Eng](../img/viz-5-17-Eng.png)

  - **External Map Import**

    When [importing map data](../../3-collaboration/record/5-manage-file.md) from records, set the color mode of the corresponding map to RGBA to ensure correct display of the map data.

    ![3D-map_1](../img/3D-map_1.png)

- **Markers and Annotations**: Used to add additional information or markers in the visualization scene.

  - **Color**: Set the display color of markers.
  - **Show Outlines**: Choose whether to show surrounding outlines to enhance visual effects.
  - **Selection Variable**: Display data variables.

    ![viz-5-18-Eng](../img/viz-5-18-Eng.png)

### URDF

Another common task in the 3D panel is visualizing URDF models. If your data contains a `/robot_description` topic or parameter, it is automatically discovered and loaded during playback.

To specify an external URDF source, add a URDF under **Custom layers**. Five source types are supported:

- **URL**: Public `http(s)://` or `package://` URL.
- **File path (Desktop only)**: Load a local URDF file path in coStudio.
- **Parameter**: Read URDF XML from a string parameter.
- **Topic**: Subscribe to a `std_msgs/String` / `std_msgs/msg/String` topic.
- **Project General Resource**: Select a URDF file uploaded to the project's common resource storage.

Custom URDF layers also support display mode (`Auto` / `Visual` / `Collision`), frame prefix, and joint inspection.

![URDF-options](../img/4-2-URDF-options.png)

#### Specify URL

In **Custom Layers → URDF → Source**, select **URL** and enter a publicly accessible link.

#### Load Project Resources

You can also select a URDF file uploaded in the project common resource storage as the URDF source.

![URDF-project-common-resource-option](../img/4-2-URDF-project-common-resource-option.png)
![URDF-select-files-from-project-common-resource](../img/4-2-URDF-select-files-from-project-common-resource.png)
![URDF-project-common-resource-selected](../img/4-2-URDF-project-common-resource-selected.png)

## Tools in the 3D Panel

The right side of the 3D Panel provides a floating toolbar: **Inspect Object**, **Toggle 2D/3D Camera** (shortcut `3`), **Measure Distance**, **Publish** (shown when the data source supports publishing and a display frame is set; long-press to switch between Pose estimate, Pose, and Point), **Recenter**, and **Zoom** (with live `0%–200%` readout).

![viz-5-19-Eng](../img/viz-5-19-Eng.png)

### Inspect Objects

Used to display information about objects in the 3D scene.

1. Click the **Inspect Object** button in the toolbar.

   ![viz-5-20-Eng](../img/viz-5-20-Eng.png)

2. Click the object you want to inspect to display the topic and other information about the object.
3. Click the exit button.

   ![viz-5-21-Eng](../img/viz-5-21-Eng.png)

### Toggle 2D/3D Camera

Used to switch the display mode of the 3D scene view. Click the **3D** button in the toolbar to switch between 2D and 3D perspectives.

![viz-5-22-Eng](../img/viz-5-22-Eng.png)

![viz-5-23-Eng](../img/viz-5-23-Eng.png)

### Measuring Distance

Used to measure the distance between two points in the 3D scene.

1. Click the **Measuring Distance** in the toolbar.
2. Click at the starting point to set the start of the measurement.
3. Click at the endpoint to set the end of the measurement.
4. Click the **Measuring Distance** again to clear the current measurement.

   ![viz-5-24-Eng](../img/viz-5-24-Eng.png)

### Recenter & Zoom

Used to control the centering and zooming effects of the 3D view.

1. The **Recenter** button adjusts the view size to 100%.
2. Click the **+** and **-** buttons to zoom in and out of the view.
3. You can also use the keyboard and mouse to zoom in and out of the view.

   ![viz-5-25-Eng](../img/viz-5-25-Eng.png)

## Supported Message Types {#supported-message-types}

To visualize a topic in the 3D Panel, its messages must conform to one of the supported schemas below:

| Category | ROS 1 / ROS 2 Schemas | Foxglove / Custom Schemas |
| :--- | :--- | :--- |
| Camera calibration | `sensor_msgs/CameraInfo`, `sensor_msgs/msg/CameraInfo` | [foxglove.CameraCalibration](../message-schemas/camera-calibration) |
| Grids | `nav_msgs/OccupancyGrid`, `nav_msgs/msg/OccupancyGrid` (supports **Modify height** `-1` to `1`) | [foxglove.Grid](../message-schemas/grid) (supports **Modify height** `-1` to `1`) |
| Images & video | `sensor_msgs/Image`, `sensor_msgs/CompressedImage` (ROS 1 / ROS 2) | [foxglove.RawImage](../message-schemas/raw-image), [foxglove.CompressedImage](../message-schemas/compressed-image), [foxglove.CompressedVideo](../message-schemas/compressed-video) |
| Laser scans | `sensor_msgs/LaserScan`, `sensor_msgs/msg/LaserScan` | [foxglove.LaserScan](../message-schemas/laser-scan) |
| Point clouds & Velodyne | `sensor_msgs/PointCloud2`, `velodyne_msgs/VelodyneScan` (ROS 1 / ROS 2) | [foxglove.PointCloud](../message-schemas/point-cloud) |
| Markers & polygons | `visualization_msgs/Marker`, `visualization_msgs/MarkerArray`, `geometry_msgs/PolygonStamped` (ROS 1 / ROS 2) | [foxglove.SceneEntity](../message-schemas/scene-entity), [foxglove.SceneUpdate](../message-schemas/scene-update) |
| Poses & paths | `geometry_msgs/PoseStamped`, `geometry_msgs/PoseWithCovarianceStamped`, `geometry_msgs/PoseArray`, `nav_msgs/Path` (ROS 1 / ROS 2) | [foxglove.PoseInFrame](../message-schemas/pose-in-frame), [foxglove.PosesInFrame](../message-schemas/poses-in-frame) |
| Transforms | `tf/tfMessage`, `tf2_msgs/TFMessage`, `geometry_msgs/TransformStamped` (ROS 1 / ROS 2) | [foxglove.FrameTransform](../message-schemas/frame-transform), [foxglove.FrameTransforms](../message-schemas/frame-transforms) |

Mesh markers (`mesh_resource`) support `http(s)://`, `package://` (desktop), and `file://` (desktop) in `.glb` (recommended), `.stl`, `.dae`, and `.obj` (external `.mtl` files are not loaded) formats.
