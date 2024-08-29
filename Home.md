# Welcome to the CASTOR Robot Project

CASTOR (CompliAnt SofT RobOtics) is an open-source humanoid robot designed for multifunctionality and adaptability in human-robot interaction research. This wiki serves as a comprehensive guide for replicating and working with the CASTOR robot.

<img src="https://github.com/SahilRaut/CASTOR-UK-Build/assets/66782904/7963f25a-8769-47dd-a5b9-62c894b2d159" alt="CASTOR Humanoid Replication" width="300" height="500"/>

## About CASTOR

CASTOR is a cutting-edge robotics platform that combines advanced hardware components with a flexible software architecture. It's designed to be accessible, replicable, and adaptable for various research purposes in the field of human-robot interaction.

![Picture3](https://github.com/user-attachments/assets/c9627807-1f02-489c-bd03-e2c3446e0a2a)
## Key Features

- Expressive face with OLED screens and servo-controlled features
- Advanced vision system using OpenMV H7 Plus camera
- Modular design for easy customization and upgrades
- ROS-based software architecture for robust control and interaction

## Getting Started

To begin working with CASTOR, please refer to the following guides:

- [Booting the Robot](https://github.com/SahilRaut/CASTOR-UK-Build/wiki/Booting-the-robot)
- [Connecting the Robot Network Interface](https://github.com/SahilRaut/CASTOR-UK-Build/wiki/Connecting-the-robot-network-interface)
- [Components Used](https://github.com/SahilRaut/CASTOR-UK-Build/wiki/Components-used)
- [Errors and Fixes](https://github.com/SahilRaut/CASTOR-UK-Build/wiki/Errors-and-Fixes)
- [Software-Backups](https://github.com/SahilRaut/CASTOR-UK-Build/wiki/Software-Backups)

## System Architecture
### Software Architecture
CASTOR's software is built on the Robot Operating System (ROS) framework. The system consists of two main components:

1. CASTOR (Raspberry Pi):
   - ROS core
   - Main node (orchestrator)
   - System management node
   - Web interface
   - Eyes control node
   - Speakers control node
   - Motor management node
   - Facial motor control node

2. Desktop (PC):
   - OpenMV node for vision processing

![Software Architecture Diagram](https://github.com/user-attachments/assets/d1bbdbed-ec48-4b53-b17e-66d129a029e3)

### Hardware Architecture

CASTOR's hardware setup includes:

- OLED screens for expressive eyes
- Servo motors for facial expressions
- Dynamixel motors for neck and arm movements
- OpenMV H7 Plus camera for vision
- Custom power distribution board
- Elastic filament tensioning system for joint stability

![Hardware Components](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Components/imagen_mod_page-0001.jpg)

## Recent Improvements

### Face Motor Control
We've developed a new Python script to enhance the expressiveness and synchronization of CASTOR's facial movements. This script introduces functions for controlling eyebrows and mouth movements, resulting in more natural and engaging expressions.

### Vision System Upgrade
The integration of the OpenMV H7 Plus camera has significantly improved CASTOR's vision capabilities. The new system enables real-time face detection and tracking, enhancing the robot's ability to interact with humans.

![Face Tracking Demo](https://github.com/YourUsername/CASTOR-Robot/raw/main/images/face_tracking_demo.gif)

## Troubleshooting

For common issues and their solutions, please refer to our [Errors and Fixes](https://github.com/SahilRaut/CASTOR-UK-Build/wiki/Errors-and-Fixes) page. If you encounter any problems not covered there, please open an issue on this repository.

## Contributing

We welcome contributions to the CASTOR project! Whether you're improving documentation, adding new features, or fixing bugs, your input is valuable. Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting your changes.

## License

The CASTOR project is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License based on a work at https://doi.org/10.3390/act9030091

## Acknowledgments

CASTOR is a collaborative effort, building upon the work of many researchers and developers in the field of robotics. We extend our gratitude to all contributors and to the open-source community that makes projects like this possible.

For more detailed information on the original CASTOR project, please visit the [main CASTOR GitHub repository](https://github.com/CastorProject/CASTOR_Robot/wiki).