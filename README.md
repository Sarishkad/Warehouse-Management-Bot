# Warehouse-Management-Bot

## Overview
A robotics workspace for warehouse management, including robot bringup, controllers, mapping, localization, hardware, and simulation.

## Packages

### bumperbot_bringup
- Launch and configuration files for robot bringup.
- Folders: `config/`, `launch/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_controller
- Robot controller implementations (Python and C++).
- Folders: `bumperbot_controller/`, `config/`, `include/`, `launch/`, `src/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_cpp_examples
- C++ example nodes for ROS2.
- Folders: `include/`, `src/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_description
- Robot description, meshes, models, and simulation worlds.
- Folders: `launch/`, `meshes/`, `models/`, `photos/`, `rviz/`, `urdf/`, `worlds/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_hardware
- Hardware design files.
- Folders: `3D Print/`, `CAD/`

### bumperbot_localization
- Localization nodes and configuration.
- Folders: `bumperbot_localization/`, `config/`, `include/`, `launch/`, `rviz/`, `src/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_mapping
- Mapping nodes and configuration.
- Folders: `bumperbot_mapping/`, `config/`, `include/`, `launch/`, `maps/`, `rviz/`, `src/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_msgs
- Custom ROS2 messages and actions.
- Folders: `action/`, `srv/`
- Main files: `CMakeLists.txt`, `package.xml`

### bumperbot_py_examples
- Python example nodes for ROS2.
- Folders: `bumperbot_py_examples/`, `resource/`, `test/`
- Main files: `package.xml`, `setup.cfg`, `setup.py`

### bumperbot_utils
- Utility nodes and scripts.
- Folders: `bumperbot_utils/`, `include/`, `src/`
- Main files: `CMakeLists.txt`, `package.xml`

## License
See `LICENSE` for details.