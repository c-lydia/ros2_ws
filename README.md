# ROS 2 workspace

This workspace contains seven packages for learning ROS 2 Humble on Ubuntu 22.04. Start with a publisher and subscriber, then try a service call and a configurable greeting.

## Build the workspace

Install ROS 2 Humble, Python 3 and colcon. Run these commands from the repository root in Bash.

```bash
source /opt/ros/humble/setup.bash
colcon list
colcon build --symlink-install
source install/setup.bash
```

In each additional terminal, return to the workspace root and source both setup files. Stop a running node with Ctrl+C.

## Send a message

Run `ros2 run test_pub_sub subscriber` in one terminal and `ros2 run test_pub_sub publisher` in another. The subscriber prints messages as they arrive. Use `ros2 topic list` to inspect the available topics.

## Call a service

Start `ros2 run test_srv_cli service` in one terminal. In another, run `ros2 run test_srv_cli client 2 3`. The client calls `/ServiceClient` with two integers and should print their sum, 5.

## Change a parameter

The [parameters node](src/parameters/parameters/parameters.py) prints a greeting once a second. Its `p1` parameter defaults to `world`. Override the name at launch with

```bash
ros2 run parameters parameters --ros-args -p p1:=Lydia
```

## Explore the packages

| Package | Contents |
| --- | --- |
| [test1](src/test1) | Introductory Python node |
| [test2](src/test2) | Python examples including a turtlesim publisher |
| [test_pub_sub](src/test_pub_sub) | Topic publisher and subscriber |
| [test_srv_cli](src/test_srv_cli) | Integer addition service and client |
| [parameters](src/parameters) | Configurable greeting |
| [test_custom_msg_srv](src/test_custom_msg_srv) | Message and service definitions |
| [action_interface](src/action_interface) | Fibonacci action definition |

## Inspect custom interfaces

```bash
ros2 interface show test_custom_msg_srv/msg/Num
ros2 interface show test_custom_msg_srv/msg/Sphere
ros2 interface show test_custom_msg_srv/srv/AddThreeInts
ros2 interface show action_interface/action/Fibonacci
```

* **Num.msg:**
``` text
int64 num
``` 
* **Sphere.msg:**
``` text
geometry_msgs/Point center
float64 radius
```
* **AddThreeInts.srv:**
``` text 
int64 a
int64 b
int64 c
---
int64 sum
```
* **Fibonacci.action:**
``` text
int32 order
---
int32[] sequence 
---
int32[] partial_sequence
```

## Future Improvements
* Add Action Server and Client implementation using action_interface
* Create launch files for all nodes
* Add TurtleSim simulation-based motion control
* Add logging via rclpy's get_logger()
* Integrate sensor and actuator simulation for testing 

## Author
Chheng Lydiya 

Student at Institute of Technology Cambodia

GitHub: https://github.com/c-lydia

## Contributing
This is a learning repository, but if you have suggestions or ideas, feel free to open an issue or PR. 
