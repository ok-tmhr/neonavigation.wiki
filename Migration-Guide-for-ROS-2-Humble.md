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

`*_msgs::` -> `*_msgs::msg::`
`*_srvs::` -> `*_srvs::srv::`
`ros::` -> `rclcpp::`

```diff
-std_msgs::Bool
-std_srvs::Empty
+std_msgs::msg::Bool
+std_srvs::srv::Empty
```

## Objects

`ros::NodeHandle` has been replaced with `rclcpp::Node`

## Smart Pointer

Publishers, subscription, and nodes have given with shared pointers.

