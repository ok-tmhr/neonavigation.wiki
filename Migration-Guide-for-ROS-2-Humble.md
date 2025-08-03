## Header

```diff
-#include <ros/ros.h>
-#include <std_msgs/Bool.h>
-#include <std_srvs/Empty.h>

+#include <rclcpp/rclcpp.hpp>
+#include <std_msgs/msg/bool.hpp>
+#include <std_srvs/srv/empty.hpp>
```

## Namespace

* `*_msgs::` -> `*_msgs::msg::`, `*_msgs::srv::`, or `*_msgs::action::`
* `*_srvs::` -> `*_srvs::srv::`
* `ros::` -> `rclcpp::`

```diff
-std_msgs::Bool
-std_srvs::Empty
+std_msgs::msg::Bool
+std_srvs::srv::Empty
```

## API

### `tf2::toMsg(const tf2::Quaternion&)`

include `tf2_geometry_msgs/tf2_geometry_msgs.hpp`

## Objects

`ros::NodeHandle` has been replaced with `rclcpp::Node`

## Smart Pointer

Publishers, subscription, and nodes have given with shared pointers.

## Metadata

|ROS 1|ROS 2|
|---|---|
|catkin|ament_cmake|
|roscpp|rclcpp|
|roslint|ament_lint_auto, ament_lint_common|
|rostest|ament_cmake_gtest|

### package.xml

- upgrade version
- update maintainer
- upgrade package format to 3 in case of interface package, required by `<member_of_group>`
- export build type `ament_cmake` for other packages (not mandatory)

```xml
+  <export>
+    <build_type>ament_cmake</build_type>
+  </export>
```




