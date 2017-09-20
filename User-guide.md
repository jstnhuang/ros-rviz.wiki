This guide is for developers who want to use `<ros-rviz>` in their own applications.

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

# Displays
## Depth cloud

## Robot model / marker meshes
To visualize a robot model or a visualization_msgs/Marker mesh, you need to run a static file server that serves the meshes.
The server must be configured to allow for cross-origin requests.
A guide for doing this with the Caddy and Apache servers is here: https://github.com/hcrlab/wiki/blob/master/web_development/serving_urdf.md

## Interactive markers