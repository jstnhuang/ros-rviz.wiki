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
Before you can run a depth cloud, you must run a [depthcloud_encoder](https://wiki.ros.org/depthcloud_encoder) node.
See the ros3djs [Point Cloud Streaming from a Kinect](https://wiki.ros.org/ros3djs/Tutorials/Point%20Cloud%20Streaming%20from%20a%20Kinect) tutorial.

We assume that [ros_web_video](https://wiki.ros.org/ros_web_video) is running on `http://WINDOW.LOCATION.HOSTNAME:9999`.
We also assume that the focal length of the camera is 525.

## Robot model / marker meshes
To visualize a robot model or a visualization_msgs/Marker mesh, you need to run a static file server that serves the meshes.
The server must be configured to allow for cross-origin requests.
A guide for doing this with the Caddy and Apache servers is here: https://github.com/hcrlab/wiki/blob/master/web_development/serving_urdf.md

Once you have a file server running, change the *Global options / Collada file server URL* to the base URL of your server.
By default, it is set to `http://WINDOW.LOCATION.HOSTNAME:8001`.

Also note that the Robot Web Tools effort runs a file server for several robots at http://resources.robotwebtools.org, as [described here](https://wiki.ros.org/ros3djs#Mesh_Resource_Hosting).

## Interactive markers

## PointCloud2
This display subscribes to a sensor_msgs/PointCloud2 topic.
However, you should not use this display to visualize point clouds that are published at a high frequency.
In its current implementation, ros3djs uses the main thread to process each point cloud, which can take a couple of seconds per point cloud.
As a result, if you subscribe to a topic that publishes point clouds even as slowly as 1 Hz, the browser will be frozen and impossible to use.
To reiterate: you should only use this display to show point clouds that are very small or published very occasionally.