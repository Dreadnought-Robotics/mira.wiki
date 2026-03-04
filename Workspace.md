# Installation & Setup
You'll need to have [ROS2 Jazzy](https://docs.ros.org/en/jazzy/Installation.html) and [uv](https://docs.astral.sh/uv/getting-started/installation/) installed

Then:
```
git clone https://github.com/davidnoronha1/mira
cd mira
make install-deps
make build
```

# Usage

There's many shortcuts in the Makefile, see `make help` to see all of them

# Custom Packages

# ROS2 Package Guide

---

## File Structure

### C++ Package

```
my_cpp_package/
├── CMakeLists.txt
├── package.xml
├── include/
│   └── my_cpp_package/
│       └── my_class.hpp
├── src/
│   └── my_node.cpp
├── launch/
│   └── my_launch.py
└── config/
    └── params.yaml
```

### Python Package

```
my_py_package/
├── setup.py
├── setup.cfg
├── package.xml
├── resource/
│   └── my_py_package
├── my_py_package/
│   ├── __init__.py
│   └── my_node.py
├── launch/
│   └── my_launch.py
└── config/
    └── params.yaml
```

> Put source files in `src/` (C++) or the package folder (Python).  
> Put launch files in `launch/`. Put parameter files in `config/`.

---

## Adding Targets

### C++ — `CMakeLists.txt`

```cmake
add_executable(my_node src/my_node.cpp)
ament_target_dependencies(my_node rclcpp std_msgs)
install(TARGETS my_node DESTINATION lib/${PROJECT_NAME})

# Install launch and config files
install(DIRECTORY launch config DESTINATION share/${PROJECT_NAME})
```

> Always call `ament_package()` at the end.

### Python — `setup.py`

```python
entry_points={
    'console_scripts': [
        'my_node = my_py_package.my_node:main',
    ],
},
data_files=[
    ('share/' + package_name, ['package.xml']),
    ('share/ament_index/resource_index/packages', ['resource/' + package_name]),
    ('share/' + package_name + '/launch', ['launch/my_launch.py']),
    ('share/' + package_name + '/config', ['config/params.yaml']),
],
```

---

## Adding Dependencies

### 1. `package.xml` (both C++ and Python)

```xml
<depend>rclcpp</depend>          <!-- C++ only -->
<depend>rclpy</depend>           <!-- Python only -->
<depend>std_msgs</depend>
<depend>sensor_msgs</depend>
```

Use `<depend>` for runtime + build deps. Use `<build_depend>` / `<exec_depend>` to separate them.

### 2. C++ — `CMakeLists.txt`

```cmake
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

add_executable(my_node src/my_node.cpp)
ament_target_dependencies(my_node rclcpp std_msgs)
```

### 3. Python — `setup.py`

```python
install_requires=['setuptools'],
```

> Python ROS2 deps go in `package.xml`, not `install_requires`. Only non-ROS pip packages go there.

---

## Launch Files

Launch files live in `launch/` and are written in Python.

### Basic Launch File

```python
from launch import LaunchDescription
from launch_ros.actions import Node

def generate_launch_description():
    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='my_node',
            output='screen',
        )
    ])
```

### Launch with Parameters

```python
from launch import LaunchDescription
from launch_ros.actions import Node
import os
from ament_index_python.packages import get_package_share_directory

def generate_launch_description():
    config = os.path.join(
        get_package_share_directory('my_package'),
        'config', 'params.yaml'
    )

    return LaunchDescription([
        Node(
            package='my_package',
            executable='my_node',
            name='my_node',
            output='screen',
            parameters=[config],
        )
    ])
```

### Launch Multiple Nodes

```python
return LaunchDescription([
    Node(package='my_package', executable='node_a', name='node_a'),
    Node(package='my_package', executable='node_b', name='node_b'),
])
```

---

## Parameters

### `config/params.yaml`

```yaml
my_node:
  ros__parameters:
    speed: 1.5
    name: "robot"
    debug: false
```

> The top-level key must match the node name.

### C++ — Read Parameters

```cpp
#include "rclcpp/rclcpp.hpp"

class MyNode : public rclcpp::Node {
public:
  MyNode() : Node("my_node") {
    this->declare_parameter("speed", 1.0);
    this->declare_parameter("name", "robot");

    double speed = this->get_parameter("speed").as_double();
    std::string name = this->get_parameter("name").as_string();
  }
};
```

### Python — Read Parameters

```python
import rclpy
from rclpy.node import Node

class MyNode(Node):
    def __init__(self):
        super().__init__('my_node')
        self.declare_parameter('speed', 1.0)
        self.declare_parameter('name', 'robot')

        speed = self.get_parameter('speed').value
        name = self.get_parameter('name').value
```

### Override a Parameter at Runtime

```bash
ros2 run my_package my_node --ros-args -p speed:=2.5
```

---

## Quick Reference

| Task              | C++                           | Python                           |
|-------------------|-------------------------------|----------------------------------|
| Source files      | `src/`                        | `my_package/`                    |
| Headers           | `include/my_package/`         | n/a                              |
| Launch files      | `launch/` → install via cmake | `launch/` → install via setup.py |
| Config/params     | `config/` → install via cmake | `config/` → install via setup.py |
| Add dep           | `find_package` + `package.xml`| `package.xml` only               |
| Declare parameter | `declare_parameter()`         | `declare_parameter()`            |
| Get parameter     | `get_parameter().as_double()` | `get_parameter().value`          |