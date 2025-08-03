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

## ROS Parameter

Parameters should normally be declared first. They are captured by node namespace "~" and are not necessary to be specified it.

```diff
-  pnh_.param("frame_robot", frame_robot_, std::string("base_link"));
+  frame_robot_ = this->declare_parameter<std::string>("frame_robot", "base_link");
```

> [!Note]
> Namespace has changed its divisor from slash ("/") to dot (".")

## Communication

Latch option is available with QoS reliability of transient local.

A callback is registered with `std::bind` and placeholders.

## API

### `tf2::toMsg(const tf2::Quaternion&)`

include `tf2_geometry_msgs/tf2_geometry_msgs.hpp`

## Tf

include `tf2_ros/buffer.h` for `tf2_ros::Buffer`.

`tf2_ros::Buffer` cannot be initialized by default, so we should make it in node constructor instead of initializer list.

```diff
-tf2_ros::Buffer tfbuf_;
-tf2_ros::TransformListener tfl_;
-tf2_ros::TransformBroadcaster tfb_;

+std::unique_ptr<tf2_ros::Buffer> tfbuf_;
+std::shared_ptr<tf2_ros::TransformListener> tfl_;
+std::unique_ptr<tf2_ros::TransformBroadcaster> tfb_;

RecorderNode::RecorderNode()
  : rclcpp::Node("trajectory_recorder")
-  , tfl_(tfbuf_)
{

+  tfbuf_ = std::make_unique<tf2_ros::Buffer>(this->get_clock());
+  tfl_ = std::make_shared<tf2_ros::TransformListener>(*tfbuf_);

}
```

## Objects

`ros::NodeHandle` has been replaced with `rclcpp::Node`

```diff
-class RecorderNode
+class RecorderNode : public rclcpp::Node
{

-  ros::NodeHandle nh_;
-  ros::NodeHandle pnh_;

RecorderNode::RecorderNode()
-  : nh_()
-  , pnh_("~")
+  : rclcpp::Node("trajectory_recorder")
}
```

## Smart Pointer

Publishers, subscriptions, nodes, and etc are defined as shared pointers.

```cpp
-ros::ServiceServer srs_clear_path_;
-ros::Publisher pub_path_;

rclcpp::Publisher<nav_msgs::msg::Path>::SharedPtr pub_path_;


```

## Service

Service server callback changes.

```diff
-  bool clearPath(std_srvs::Empty::Request& req,
-                 std_srvs::Empty::Response& res);
+  void clearPath(std_srvs::srv::Empty::Request::SharedPtr req,
+                 std_srvs::srv::Empty::Response::SharedPtr res);

```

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




