# 🤖 SLAM — ROS 2 Package Template

**SLAM** (Simultaneous Localization and Mapping) is a starter template repository for building a **ROS 2 (Robot Operating System)** package. It provides the standard directory structure and configuration files needed to create a new robot simulation or physical robot package.

---

## 🗂️ Project Structure

```
SLAM/
│
├── CMakeLists.txt         # Build instructions for the ROS 2 package
├── package.xml            # Package metadata and dependencies
│
├── config/                # YAML configuration files
│   └── empty.yaml         # Placeholder config file
│
├── description/           # URDF/Xacro files (Robot model descriptions)
│   └── robot.urdf.xacro   # Base robot description template
│
├── launch/                # Python launch files to start ROS nodes
│   └── rsp.launch.py      # Starts the robot_state_publisher with the URDF
│
└── worlds/                # Simulation environments (e.g., for Gazebo)
    └── empty.world        # An empty simulation world
```

---

## 🧩 Key Components Explained

### 1. Build & Dependencies
- **`package.xml`**: Defines the package name (`SLAM`), version, maintainer, and its dependencies (like `ament_cmake`). This tells ROS 2 how this package fits into the ecosystem.
- **`CMakeLists.txt`**: The script that compiles the package. It defines what folders (launch, config, description, worlds) to install so they are accessible when the package runs.

### 2. Robot Description (`description/`)
- Contains the physical model of the robot using **URDF** (Unified Robot Description Format) and **Xacro** (XML Macros). 
- Currently it has a simple skeleton `robot.urdf.xacro` with a single `base_link`. You build your robot by defining links (chassis, wheels) and joints here.

### 3. Launch Files (`launch/`)
- Launch files are Python scripts used to start multiple ROS 2 nodes simultaneously.
- **`rsp.launch.py`**: Reads the `robot.urdf.xacro` file and launches the `robot_state_publisher` node. This node publishes the state of the robot's joints to the TF (Transform) tree, which is essential for visualizing the robot in RViz or running simulations.

### 4. Worlds & Configs
- **`worlds/empty.world`**: Used to spawn the robot in a physics simulator like Gazebo.
- **`config/empty.yaml`**: Can be used to store ROS 2 parameters (like controller gains or sensor configurations).

---

## 🚀 How to Build and Run

### Prerequisites
- **ROS 2** installed (e.g., Humble or Iron)
- A ROS 2 workspace (e.g., `~/ros2_ws`)

### Steps

```bash
# 1. Clone the repository into the 'src' folder of your ROS 2 workspace
cd ~/ros2_ws/src
git clone https://github.com/AKGUPTAA/SLAM.git

# 2. Build the package using colcon
cd ~/ros2_ws
colcon build --packages-select SLAM

# 3. Source the setup file so ROS 2 can find your package
source install/setup.bash

# 4. Launch the Robot State Publisher
ros2 launch SLAM rsp.launch.py use_sim_time:=false
```

---

## 🛠️ Tech Stack

| Layer            | Technology                                     |
|------------------|-------------------------------------------------|
| Framework        | ROS 2 (Robot Operating System)                  |
| Build System     | ament_cmake, colcon                             |
| Robot Modeling   | URDF, Xacro                                     |
| Execution        | Python (Launch files)                           |

---

## 👨‍💻 Author

Template hosted and maintained by [AKGUPTAA](https://github.com/AKGUPTAA)