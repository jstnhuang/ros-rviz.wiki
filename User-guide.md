This guide is for developers who want to use `<ros-rviz>` in their own applications.

# Downloading
To use `<ros-rviz>`, you need to download it and its dependencies.
We recommend using [bower](https://bower.io/) to do so.

To install bower:
```
npm install -g bower
```

Initialize bower. This creates a bower.json file:
```
cd my_project
bower init
# Answer questions (answers are mostly unimportant)
```

Next, add `<ros-rviz>` to bower.json:
```
bower install --save jstnhuang/ros-rviz
```

This should download `<ros-rviz>` and other web components it depends on to the `bower_components/` folder.
In the future, running `bower update` will update elements in accordance with the bower.json, even if you delete the `bower_components/` folder.

`<ros-rviz>` has many dependencies, which can lead to a lot of HTTP requests when the page loads.
This results in slow loading performance.
To fix this, it's recommended that you use a build tool to concatenate all the files into a single file.
Alternatively, you can use HTTP/2 push if your server supports it.
How to do this is out of the scope of this user guide.

# Adding `<ros-rviz>` to the page
If you are using [Polymer](https://www.polymer-project.org/), refer to the [demo page](https://github.com/jstnhuang/ros-rviz/blob/master/demo/index.html).
If you are using Angular 2, Vue, or any framework that scores full points on [Custom Elements Everywhere](https://custom-elements-everywhere.com/), you can similarly use your framework's data binding syntax.

Otherwise, follow the [demo with no data binding example](https://github.com/jstnhuang/ros-rviz/blob/master/demo/index-no-data-binding.html).

# Running `<ros-rviz>`
To use `<ros-rviz>`, you must run, at a minimum, a [rosbridge websocket server](https://wiki.ros.org/rosbridge_server) and [tf2_web_republisher](https://wiki.ros.org/tf2_web_republisher).
Here is a sample launch file for these requirements:
```xml
<launch>
  <include file="$(find rosbridge_server)/launch/rosbridge_websocket.launch" />
  <node pkg="tf2_web_republisher" type="tf2_web_republisher" name="tf2_web_republisher" />
</launch>
```

**Warning:** if a user enters a non-existent frame ID into `<ros-rviz>`, `tf2_web_republisher` will publish an error message saying that frame does not exist at a high frequency, forever.
For that reason, it is a good idea to regularly check on `tf2_web_republisher` and restart it if necessary.

# The config
The `<ros-rviz>` is configured by its `config` property, which is a JavaScript object.
The best way to figure out the format of the `config` is to manually set up `<ros-rviz>` and click on the "Load config" button.

The overall structure is like so:
```
var config = {
  "globalOptions": { ... },
  "sidebarOpened": true,
  "displays": [ {...}, {...}, ...]
};
```

- **globalOptions** contains various global options. It appears at the top of the display list and cannot be removed by the user.
  - **background**: The background color of the viewer
  - **colladaLoader**: Either "collada" or "collada2", specifies what version of the Collada loader to use.
  - **colladaServer**: Server that serves mesh files, as described in the "Robot model" display documentation below.
  - **fixedFrame**: The fixed frame of the overall visualization
  - **url**: The websocket URL to connect to
  - **videoServer**: A [ros_web_video](https://wiki.ros.org/ros_web_video) server URL, used mainly for the depth cloud display
- **sidebarOpened**: True or false, whether the sidebar is opened or not
- **displays**: A list of display objects. Each display object has the following structure:
  - **isShown**: True or false, whether or not the display is hidden or shown
  - **name**: The name of the display shown in the sidebar
  - **options**: An object of display-specific options, documented in more detail in the displays section below
  - **type**: The type of the display. Currently supported types are: "depthCloud", "grid", "interactiveMarkers", "markers", "markerArray", "occupancyGrid", "pointCloud2", and "urdf".

## Updating the config
You can use the "Load config" button to view the current config and replace it with another.

There are two ways to update the config programmatically:
#### Updating the whole config at once
To update the entire config (e.g., on page load), set the `config` property to a new JavaScript object of the config:

```js
var updated_config = { ... };
var rviz = document.getElementById('rviz');
rviz.config = updated_config;
```

This may cause noticeable refreshes, such as meshes being reloaded, etc.

#### Update part of the config
To just update part of the config, use the `set` method on the element:
```js
var rviz = document.getElementById('rviz');
rviz.set('config.displays.0.name', 'Hello world');
rviz.set('config.sidebarOpened', false);
```

To manipulate arrays in the config (such as to add or remove a display), use the `push` or `splice` methods, which behave just like the native Array methods of the same name:
```js
var display = {
  "isShown": true,
  "name": "Grid",
  "options": {
    "cellSize": "1",
    "color": "#cccccc",
    "numCells": "10"
  },
  "type": "grid"
};
rviz.push('config.displays', display);
rviz.splice('config.displays', 0, 1); // Delete 1 display starting from index 0.
```

# Displays
## Depth cloud
Before you can run a depth cloud, you must run a [depthcloud_encoder](https://wiki.ros.org/depthcloud_encoder) node.
See the ros3djs [Point Cloud Streaming from a Kinect](https://wiki.ros.org/ros3djs/Tutorials/Point%20Cloud%20Streaming%20from%20a%20Kinect) tutorial.

We assume that [ros_web_video](https://wiki.ros.org/ros_web_video) is running on `http://WINDOW.LOCATION.HOSTNAME:9999`.
We also assume that the focal length of the camera is 525.

#### Do you need to run convert_metric?
The tutorial above assumes that you are using a Kinect, which requires you to run the `depth_image_proc/convert_metric` nodelet.
This is only needed for cameras whose drivers produce depth data with the `16UC1` encoding.
`16UC1` data is interpreted as a 16-bit millimeter distance.
Other cameras may produce data with the `32FC` encoding, which is interpreted as a 32-bit floating point distance in meters.
To check if your camera needs to run the `depth_image_proc/convert_metric` nodelet, run the appropriate command similar to this:
```
rostopic echo /camera/depth_registered/image_raw -n1 | less
```

Check the `encoding` field.
If it is `32FC1`, you do not need to run `convert_metric`.
If it is `16UC1`, you do.

Also, be careful: for some robots, this may differ in simulation versus on the real robot.

#### Sample launch file
This sample launch file starts `ros_web_video` on port 9999, and runs depthcloud_encoder with the given depth topic, color topic, and camera frame.
Set `convert_metric` to `true` or `false` as described above.
```xml
<launch>
  <arg name="convert_metric" doc="Set to true if the depth encoding is 16UC1, false if it is 32FC1" />
  <arg name="depth_topic" default="/head_camera/depth_registered/image_raw" />
  <arg name="color_topic" default="/head_camera/rgb/image_raw" />
  <arg name="camera_frame" default="/head_camera_rgb_optical_frame" />

  <node pkg="ros_web_video" type="ros_web_video" name="web_video_server">
    <param name="port" value="9999" />
    <param name="framerate" value="15" />
    <param name="bitrate" value="250000" />
    <param name="profile" value="best" />
  </node>
  <node pkg="nodelet" type="nodelet" name="convert_metric" args="standalone depth_image_proc/convert_metric" if="$(arg convert_metric)">
    <remap from="image_raw" to="$(arg depth_topic)" />
    <remap from="image" to="$(arg depth_topic)_float" />
  </node>
  <node pkg="depthcloud_encoder" type="depthcloud_encoder_node" name="depthcloud_encoder">
    <param name="rgb" value="$(arg color_topic)" />
    <param if="$(arg convert_metric)" name="depth" value="$(arg depth_topic)_float" />
    <param unless="$(arg convert_metric)" name="depth" value="$(arg depth_topic)" />
    <param name="camera_frame_id" value="$(arg camera_frame)" />
  </node>
</launch>
```

## Grid
This display is fairly straightforward.

## Interactive markers
To use interactive markers, you must run an instance of [interactive_marker_proxy](https://wiki.ros.org/interactive_marker_proxy) for each interactive marker server you want to run.
See the ros3djs [Visualizing Interactive Markers](https://wiki.ros.org/ros3djs/Tutorials/VisualizingInteractiveMarkers) tutorial.

#### Sample launch file
Here is a sample launch file for the `/basic_controls` interactive marker server:
```xml
<node pkg="interactive_marker_proxy" type="proxy" name="interactive_marker_proxy_basic_controls">
  <remap from="target_frame" to="/base_link" />
  <remap from="topic_ns" to="/basic_controls" />
</node>
```

## Markers
This display visualizes a visualization_msgs/Marker topic.
Note that unlike the desktop version of rviz, you cannot show or hide specific namespaces of markers.
If you want to display a mesh marker, you must serve the meshes as described in the "Robot model" section below.

## Marker array
This display visualizes a visualization_msgs/MarkerArray topic.
If you want to display mesh markers, you must serve the meshes as described in the "Robot model" section below.

## Occupancy grid
This display shows a map (nav_msgs/OccupancyGrid).
You must serve the map using:
```
rosrun map_server map_server /path/to/map.yaml
```

## PointCloud2
This display subscribes to a sensor_msgs/PointCloud2 topic.
However, you should not use this display to visualize point clouds that are published at a high frequency.
In its current implementation, ros3djs uses the main thread to process each point cloud, which can take a couple of seconds per point cloud.
As a result, if you subscribe to a topic that publishes point clouds even as slowly as 1 Hz, the browser will be frozen and impossible to use.
To reiterate: you should only use this display to show point clouds that are very small or published very occasionally.

## Robot model / marker meshes
To visualize a robot model or a visualization_msgs/Marker mesh, you need to run a static file server that serves the meshes.
The server must be configured to allow for cross-origin requests.
A guide for doing this with the Caddy and Apache servers is here: https://github.com/hcrlab/wiki/blob/master/web_development/serving_urdf.md

Once you have a file server running, change the *Global options / Collada file server URL* to the base URL of your server.
By default, it is set to `http://WINDOW.LOCATION.HOSTNAME:8001`.

Also note that the Robot Web Tools effort runs a file server for several robots at http://resources.robotwebtools.org, as [described here](https://wiki.ros.org/ros3djs#Mesh_Resource_Hosting).