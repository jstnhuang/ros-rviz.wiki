This guide is for developers who want to contribute to the development of `<ros-rviz>` itself.
If you want to integrate `<ros-rviz>` into an application, see the [[User guide]].

Here is a work in progress on a best practices guide for `<ros-rviz>` displays:
- All user-facing properties should have `notify: true`. Otherwise, when the user changes these properties, they don't get updated in the `config` object.
- All initialization should take place in a method called `_optionsChanged(ros, tfClient, viewer, globalOptions.videoServer, topic, frameId)`. All dependencies should be listed. When any dependency changes, we should completely remove and recreate the display.
  
  This is necessary because Polymer reuses displays when possible. So if you have a single grid display, and then you load a config whose first display is also a grid, the `ready` method will not be called. Instead, the existing grid element is used with a different set of properties. This means we must clean up the previous display within the `_optionsChanged` observer.