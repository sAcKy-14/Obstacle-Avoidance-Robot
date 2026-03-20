# Obstacle Avoidance Robot

A beginner-friendly autonomous robot project built using ROS 2 Jazzy that demonstrates real-time obstacle detection and avoidance using sensor data.

This project is designed as a first practical ROS 2 system covering core concepts like:

Nodes

Topics

Publishers & Subscribers

Sensor integration

Velocity control

Simulation testing

📌 Project Overview

This robot moves forward continuously and avoids obstacles using distance sensor feedback.

When an obstacle is detected within a threshold distance:

Robot stops

Rotates to find a free path

Moves forward again

This creates a simple autonomous navigation behaviour.

🧠 Concepts Covered

✅ ROS 2 Workspace Creation
✅ Python ROS Nodes (rclpy)
✅ Publisher & Subscriber communication
✅ LaserScan / Ultrasonic sensor processing
✅ /cmd_vel velocity control
✅ Simulation testing in Gazebo / Turtlebot
✅ Launch files
✅ Package structuring
✅ GitHub project structuring

🏗️ Project Architecture
obstacle_avoidance_ws/
│
├── src/
│   └── obstacle_avoidance/
│       ├── obstacle_avoidance/
│       │   └── obstacle_avoider.py
│       ├── launch/
│       │   └── obstacle_avoidance.launch.py
│       ├── package.xml
│       └── setup.py
│
└── README.md
⚙️ Requirements

Ubuntu / Pop!_OS (22.04 Recommended)

ROS 2 Jazzy Installed

Python 3.10+

Gazebo / Turtlebot Simulation (Optional but Recommended)

📦 Installation
1️⃣ Create Workspace
mkdir -p ~/obstacle_avoidance_ws/src
cd ~/obstacle_avoidance_ws
colcon build
2️⃣ Source Workspace
source install/setup.bash
3️⃣ Clone Repository
cd ~/obstacle_avoidance_ws/src
git clone https://github.com/<your-username>/ros2_obstacle_avoidance.git
4️⃣ Build Package
cd ~/obstacle_avoidance_ws
colcon build
source install/setup.bash
▶️ Running the Project
Step 1 — Launch Robot Simulation

Example (Turtlebot3):

ros2 launch turtlebot3_gazebo turtlebot3_world.launch.py
Step 2 — Run Obstacle Avoidance Node
ros2 run obstacle_avoidance obstacle_avoider
🤖 How It Works

Robot subscribes to:

/scan

Robot publishes velocity commands to:

/cmd_vel

Behaviour Logic:

If front distance > threshold → Move Forward

If front distance < threshold → Stop → Rotate → Move

📊 Future Improvements

Add PID smooth turning

Wall following behaviour

SLAM integration

Navigation2 stack integration

Real robot deployment

Isaac Sim simulation support

Camera-based obstacle detection

🎯 Learning Outcome

After completing this project you will understand:

How real robot autonomy begins

Sensor → Decision → Action pipeline

ROS graph communication flow

How to structure robotics GitHub projects

Foundation for Navigation Stack & SLAM

📸 Demo (To be Added)

Simulation GIF

ROS Graph Screenshot

RViz Visualization
