<!-- visual-profile-v3 -->
<p align="right"><a href="README_zh.md">中文</a> · <strong>English</strong></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=190&amp;section=header&amp;text=Kaede%20Rei&amp;fontSize=48&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;desc=Robotics%20Developer&amp;descSize=18&amp;descAlignY=59&amp;animation=fadeIn" alt="Kaede Rei — Robotics Developer" width="100%" /></p>
<p align="center">
  <img src="https://img.shields.io/badge/Robotic%20Arms-7C3AED?style=for-the-badge" alt="Robotic Arms" />
  <img src="https://img.shields.io/badge/Embedded%20Software-0D9488?style=for-the-badge" alt="Embedded Software" />
  <img src="https://img.shields.io/badge/System%20Integration-2563EB?style=for-the-badge" alt="System Integration" />
</p>
<p align="center"><strong>🤖 Robotics Developer</strong><br />🎓 SCAU Undergraduate &nbsp; · &nbsp; 🌱 AgroTech-SCAU Leadership Team</p>
<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="https://img.shields.io/badge/Website-6366F1?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="https://img.shields.io/badge/AgroTech%20SCAU-0D9488?style=flat-square&amp;logo=github&amp;logoColor=white" alt="AgroTech SCAU" /></a>
</p>

## 👋 About Me

I work on agricultural robots at South China Agricultural University. My main focus is **robot arm control and MCU firmware**. I model and calibrate arms, write motor and sensor drivers, and build control software for mobile robots. I also use ROS 2 for system integration.

## 🚀 Featured Work

<table width="100%">
<tr>
<td colspan="2" valign="top">
<h3><a href="https://github.com/Kaede-Rei/SerialArm-Core">🦾 SerialArm-Core</a></h3>
<p><img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square" alt="C++17" /> <img src="https://img.shields.io/badge/Dynamics-7C3AED?style=flat-square" alt="Dynamics" /></p>
<p>I built a C++17 control library for serial arms with Pinocchio. It supports gravity compensation, impedance control, and admittance control. In SerialArm Studio, I check joint mappings, identify dynamics parameters, and tune gains. On our tea-picking robot, I used the library to compensate for gravity on the HX-10HM leader arms while teleoperating RM65-B followers.</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core/blob/main/README_en.md#quick-start">Getting started</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux packages</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas">🤖 Atlas</a></h3>
<p><img src="https://img.shields.io/badge/STM32-03234B?style=flat-square" alt="STM32" /> <img src="https://img.shields.io/badge/Swerve%20Drive-0D9488?style=flat-square" alt="Swerve Drive" /></p>
<p>Atlas is my most complete MCU project. My STM32 firmware coordinates a swerve drive, five-axis arm, and suction gripper across RC, teleoperation, and autonomous modes. I also wrote the YASMIN mission logic. I plan to use Atlas again in competition.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_control.c">Control logic</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_fsm.c">State machine</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal">🎯 Three-Axis Gimbal</a></h3>
<p><img src="https://img.shields.io/badge/STM32H723-03234B?style=flat-square" alt="STM32H723" /> <img src="https://img.shields.io/badge/IMU-0D9488?style=flat-square" alt="IMU" /></p>
<p>I work on the gimbal team’s STM32 firmware. I implemented manual aiming, fixed motor handshakes at startup, and tuned the three axes. On takeover, the controller checks feedback and joint limits before stabilizing at the new orientation.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">Attitude</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">Control loop</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL">🦾 Dual-DM-Arm-LeRobot</a></h3>
<p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square" alt="Python" /> <img src="https://img.shields.io/badge/LeRobot-7C3AED?style=flat-square" alt="LeRobot" /></p>
<p>I connected Dynamixel leaders and DaMiao followers to LeRobot for single-arm and bimanual teleoperation. I recorded demonstrations, wrote trajectory smoothing and interpolation tools, and ran training and inference with ACT and SmolVLA.</p>
<p><sub><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/lerobot_robot_multi_robots">Hardware integration</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/scripts">Scripts</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard">⚙️ Shared MCU SDK</a></h3>
<p><img src="https://img.shields.io/badge/C-00599C?style=flat-square" alt="C" /> <img src="https://img.shields.io/badge/Firmware%20Architecture-0D9488?style=flat-square" alt="Firmware Architecture" /></p>
<p>I separated board I/O, device protocols, and application state machines when extracting drivers from robot firmware. DaMiao and DJI motors share a control interface. Each driver handles its own message format. Integration with Longinus is still in progress.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">Architecture</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus</a></sub></p>
</td>
</tr>
</table>

## 🔬 System Integration & Simulation

<table width="100%">
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/AT-System-Integration">🧩 AT-System-Integration</a></strong></p>
<p>I develop the task runtime in ATIL Robot Studio. It dispatches ROS 2 tasks, sequences actions with behavior trees, and tracks execution with hierarchical state machines. When a task is canceled, the runtime checks for stop acknowledgments.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">Studio guide</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux packages</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot">🌿 Inspection-Robot</a></strong></p>
<p>I lead our plant inspection project. Our team integrated AgroTech’s existing navigation system with the arm and wrist camera in ROS 2 and MuJoCo. We captured six views at two stops in ATIL and tested for missing photos. Separately, I used SerialArm-Core to simulate the wrist yielding on contact and realigning.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">Test results</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">Compliance</a></sub></p>
</td>
</tr>
</table>

## 🗺️ Project Map

| Project | My role and contributions |
| --- | --- |
| 📐 [Handeye-Calibration-App](https://github.com/AgroTech-SCAU/Handeye-Calibration-App) | **Tool development** · Connected ROS 2 camera and arm pose inputs and implemented solver diagnostics and independent geometric validation. |
| 🍅 [Tomato-Manipulation](https://github.com/AgroTech-SCAU/Tomato-Manipulation) | **Picking control lead** · Tested picking trajectories and gripper contact, and contributed to the [simulated target interface](https://github.com/AgroTech-SCAU/Tomato-Perception/commit/704e880). |
| 🍃 [Tea-Picking-Dual-Arm](https://github.com/AgroTech-SCAU/Tea-Picking-Dual-Arm) | **Teleoperation contributor** · Implemented HX-10HM and RM65-B teleoperation, including joint mapping, startup checks, and leader arm feedback. |
| ⚙️ [Wheel-Rail-Integrated-Chassis](https://github.com/AgroTech-SCAU/Wheel-Rail-Integrated-Chassis) | **Chassis contributor** · Implemented steering motor homing at startup and corrected angle selection near steering limits. |

<details>
<summary>🛠️ Supporting tools and device interfaces</summary>

- [URDF to DH Studio](https://github.com/Kaede-Rei/URDF-to-DH) · Check kinematic models and export C99 forward kinematics
- [Three-Fingers Soft Gripper SDK](https://github.com/Kaede-Rei/Three-Fingers-Soft-Gripper-SDK) · Linux and MCU control interfaces, homing, and working position tuning

</details>

## 🧰 Tech Stack

<table width="100%">
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/robot-arm-development">🦾 Robot Arm Development</a></h3><p>When bringing up an arm, I check the joint-to-motor mapping, calibrate the gravity model from measurements, then replay trajectories to check tracking error.</p></td></tr>
<tr>
<td width="23%"><strong>Modeling</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/URDF%20%26%20Xacro-6242AD?style=flat-square" height="27" alt="URDF & Xacro" /> <img src="https://img.shields.io/badge/Kinematics-6242AD?style=flat-square" height="27" alt="Kinematics" /> <img src="https://img.shields.io/badge/Rigid%20Body%20Dynamics-6242AD?style=flat-square" height="27" alt="Rigid Body Dynamics" /></td>
</tr>
<tr>
<td width="23%"><strong>Actuation</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Joint%20Mapping-6242AD?style=flat-square" height="27" alt="Joint Mapping" /> <img src="https://img.shields.io/badge/Motor%20Interfaces-6242AD?style=flat-square" height="27" alt="Motor Interfaces" /> <img src="https://img.shields.io/badge/Feedback%20Checks-6242AD?style=flat-square" height="27" alt="Feedback Checks" /></td>
</tr>
<tr>
<td width="23%"><strong>Calibration</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Parameter%20Identification-6242AD?style=flat-square" height="27" alt="Parameter Identification" /> <img src="https://img.shields.io/badge/Gravity%20Calibration-6242AD?style=flat-square" height="27" alt="Gravity Calibration" /> <img src="https://img.shields.io/badge/Gain%20Tuning-6242AD?style=flat-square" height="27" alt="Gain Tuning" /></td>
</tr>
<tr>
<td width="23%"><strong>Control</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Gravity%20Compensation-6242AD?style=flat-square" height="27" alt="Gravity Compensation" /> <img src="https://img.shields.io/badge/Impedance%20Control-6242AD?style=flat-square" height="27" alt="Impedance Control" /> <img src="https://img.shields.io/badge/Admittance%20Control-6242AD?style=flat-square" height="27" alt="Admittance Control" /></td>
</tr>
<tr>
<td width="23%"><strong>Motion</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Motion%20Planning-6242AD?style=flat-square" height="27" alt="Motion Planning" /> <img src="https://img.shields.io/badge/Trajectory%20Generation-6242AD?style=flat-square" height="27" alt="Trajectory Generation" /> <img src="https://img.shields.io/badge/Collision%20Checking-6242AD?style=flat-square" height="27" alt="Collision Checking" /></td>
</tr>
<tr>
<td width="23%"><strong>Operation</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Teleoperation-6242AD?style=flat-square" height="27" alt="Teleoperation" /> <img src="https://img.shields.io/badge/Teaching%20%26%20Playback-6242AD?style=flat-square" height="27" alt="Teaching & Playback" /> <img src="https://img.shields.io/badge/Gripper%20Control-6242AD?style=flat-square" height="27" alt="Gripper Control" /></td>
</tr>
<tr>
<td width="23%"><strong>Libraries</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Pinocchio-6242AD?style=flat-square" height="27" alt="Pinocchio" /> <img src="https://img.shields.io/badge/MoveIt%202-6242AD?style=flat-square" height="27" alt="MoveIt 2" /> <img src="https://img.shields.io/badge/ros2__control-6242AD?style=flat-square" height="27" alt="ros2_control" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/electrical-control">⚙️ MCU Firmware &amp; Embedded Control</a></h3><p>I separate device drivers, board support, and robot tasks. To debug a motion, I trace the command to the bus frame and check sensor feedback against the expected response.</p></td></tr>
<tr>
<td width="23%"><strong>Architecture</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Layered%20Design-0B726B?style=flat-square" height="27" alt="Layered Design" /> <img src="https://img.shields.io/badge/Device%20Abstraction-0B726B?style=flat-square" height="27" alt="Device Abstraction" /> <img src="https://img.shields.io/badge/Dependency%20Injection-0B726B?style=flat-square" height="27" alt="Dependency Injection" /></td>
</tr>
<tr>
<td width="23%"><strong>Platform</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Arm-0B726B?style=flat-square&amp;logo=arm&amp;logoColor=white" height="27" alt="Arm" /> <img src="https://img.shields.io/badge/STM32-0B726B?style=flat-square&amp;logo=stmicroelectronics&amp;logoColor=white" height="27" alt="STM32" /> <img src="https://img.shields.io/badge/HAL-0B726B?style=flat-square" height="27" alt="HAL" /></td>
</tr>
<tr>
<td width="23%"><strong>Drivers</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Motor%20Drivers-0B726B?style=flat-square" height="27" alt="Motor Drivers" /> <img src="https://img.shields.io/badge/IMU-0B726B?style=flat-square" height="27" alt="IMU" /> <img src="https://img.shields.io/badge/RC%20Receivers-0B726B?style=flat-square" height="27" alt="RC Receivers" /></td>
</tr>
<tr>
<td width="23%"><strong>Interfaces</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/CAN%20Bus-0B726B?style=flat-square" height="27" alt="CAN Bus" /> <img src="https://img.shields.io/badge/UART-0B726B?style=flat-square" height="27" alt="UART" /> <img src="https://img.shields.io/badge/SPI-0B726B?style=flat-square" height="27" alt="SPI" /></td>
</tr>
<tr>
<td width="23%"><strong>Timing</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Task%20Scheduling-0B726B?style=flat-square" height="27" alt="Task Scheduling" /> <img src="https://img.shields.io/badge/Interrupt%20Handling-0B726B?style=flat-square" height="27" alt="Interrupt Handling" /> <img src="https://img.shields.io/badge/Timeouts-0B726B?style=flat-square" height="27" alt="Timeouts" /></td>
</tr>
<tr>
<td width="23%"><strong>Feedback</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Sensor%20Calibration-0B726B?style=flat-square" height="27" alt="Sensor Calibration" /> <img src="https://img.shields.io/badge/Attitude%20Estimation-0B726B?style=flat-square" height="27" alt="Attitude Estimation" /> <img src="https://img.shields.io/badge/Odometry-0B726B?style=flat-square" height="27" alt="Odometry" /></td>
</tr>
<tr>
<td width="23%"><strong>Motion</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Closed--Loop%20Control-0B726B?style=flat-square" height="27" alt="Closed-Loop Control" /> <img src="https://img.shields.io/badge/Swerve%20Drive-0B726B?style=flat-square" height="27" alt="Swerve Drive" /> <img src="https://img.shields.io/badge/Gimbal%20Stabilization-0B726B?style=flat-square" height="27" alt="Gimbal Stabilization" /></td>
</tr>
<tr>
<td width="23%"><strong>Coordination</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/HFSM-0B726B?style=flat-square" height="27" alt="HFSM" /> <img src="https://img.shields.io/badge/Control%20Handover-0B726B?style=flat-square" height="27" alt="Control Handover" /> <img src="https://img.shields.io/badge/Fault%20Recovery-0B726B?style=flat-square" height="27" alt="Fault Recovery" /></td>
</tr>
<tr>
<td width="23%"><strong>Testing</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Hardware%20Bring--up-0B726B?style=flat-square" height="27" alt="Hardware Bring-up" /> <img src="https://img.shields.io/badge/Protocol%20Debugging-0B726B?style=flat-square" height="27" alt="Protocol Debugging" /> <img src="https://img.shields.io/badge/Host%20Tests-0B726B?style=flat-square" height="27" alt="Host Tests" /></td>
</tr>
<tr><td colspan="2" align="left"><h3>🧩 Integration, Vision &amp; Robot Learning</h3></td></tr>
<tr>
<td width="23%"><strong>Integration</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/ROS%202-345781?style=flat-square&amp;logo=ros&amp;logoColor=white" height="27" alt="ROS 2" /> <img src="https://img.shields.io/badge/Behavior%20Trees-345781?style=flat-square" height="27" alt="Behavior Trees" /> <img src="https://img.shields.io/badge/Raspberry%20Pi-345781?style=flat-square&amp;logo=raspberrypi&amp;logoColor=white" height="27" alt="Raspberry Pi" /></td>
</tr>
<tr>
<td width="23%"><strong>Simulation</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/MuJoCo-345781?style=flat-square" height="27" alt="MuJoCo" /> <img src="https://img.shields.io/badge/ROS%202%20Actions-345781?style=flat-square" height="27" alt="ROS 2 Actions" /> <img src="https://img.shields.io/badge/Frame%20Transforms-345781?style=flat-square" height="27" alt="Frame Transforms" /></td>
</tr>
<tr>
<td width="23%"><strong>Vision</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/OpenCV-345781?style=flat-square&amp;logo=opencv&amp;logoColor=white" height="27" alt="OpenCV" /> <img src="https://img.shields.io/badge/RGB--D-345781?style=flat-square" height="27" alt="RGB-D" /> <img src="https://img.shields.io/badge/Hand%E2%80%93Eye%20Calibration-345781?style=flat-square" height="27" alt="Hand–Eye Calibration" /></td>
</tr>
<tr>
<td width="23%"><strong>Learning</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/LeRobot-345781?style=flat-square&amp;logo=huggingface&amp;logoColor=white" height="27" alt="LeRobot" /> <img src="https://img.shields.io/badge/ACT-345781?style=flat-square" height="27" alt="ACT" /> <img src="https://img.shields.io/badge/SmolVLA-345781?style=flat-square" height="27" alt="SmolVLA" /></td>
</tr>
<tr><td colspan="2" align="left"><h3>🛠️ Languages &amp; Tools</h3></td></tr>
<tr>
<td width="23%"><strong>Languages</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/C-47596F?style=flat-square&amp;logo=c&amp;logoColor=white" height="27" alt="C" /> <img src="https://img.shields.io/badge/C%2B%2B17-47596F?style=flat-square&amp;logo=cplusplus&amp;logoColor=white" height="27" alt="C++17" /> <img src="https://img.shields.io/badge/Python-47596F?style=flat-square&amp;logo=python&amp;logoColor=white" height="27" alt="Python" /></td>
</tr>
<tr>
<td width="23%"><strong>Environment</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Linux-47596F?style=flat-square&amp;logo=linux&amp;logoColor=white" height="27" alt="Linux" /> <img src="https://img.shields.io/badge/Ubuntu-47596F?style=flat-square&amp;logo=ubuntu&amp;logoColor=white" height="27" alt="Ubuntu" /> <img src="https://img.shields.io/badge/Bash-47596F?style=flat-square&amp;logo=gnubash&amp;logoColor=white" height="27" alt="Bash" /></td>
</tr>
<tr>
<td width="23%"><strong>Tooling</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/CMake-47596F?style=flat-square&amp;logo=cmake&amp;logoColor=white" height="27" alt="CMake" /> <img src="https://img.shields.io/badge/Git-47596F?style=flat-square&amp;logo=git&amp;logoColor=white" height="27" alt="Git" /> <img src="https://img.shields.io/badge/GitHub-47596F?style=flat-square&amp;logo=github&amp;logoColor=white" height="27" alt="GitHub" /></td>
</tr>
</table>

<details>
<summary>UI development and AI-assisted work</summary>

<p><strong>Previously used for UI development</strong></p>
<p><img src="https://img.shields.io/badge/Qt-47596F?style=flat-square&amp;logo=qt&amp;logoColor=white" height="27" alt="Qt" /></p>
<p><strong>Technologies used in AI-generated UI code</strong></p>
<p><img src="https://img.shields.io/badge/TypeScript-47596F?style=flat-square&amp;logo=typescript&amp;logoColor=white" height="27" alt="TypeScript" /> <img src="https://img.shields.io/badge/React-47596F?style=flat-square&amp;logo=react&amp;logoColor=white" height="27" alt="React" /> <img src="https://img.shields.io/badge/Electron-47596F?style=flat-square&amp;logo=electron&amp;logoColor=white" height="27" alt="Electron" /></p>

</details>

## 🌱 AgroTech-SCAU

**Project coordination** · As a member of the [AgroTech-SCAU](https://github.com/AgroTech-SCAU) leadership team, I work with project leads to review progress, coordinate resources, and resolve issues that span multiple teams. I also maintain our [project index](https://github.com/AgroTech-SCAU/.github/pull/2) and [repository template](https://github.com/AgroTech-SCAU/AgroTech-Repository-Template).

**Engineering** · I led work on our serial arm control and dynamics platform and on the control subsystem of our tomato harvester. My MCU work centers on Atlas vehicle control and three-axis gimbal firmware. I also maintain [motor and sensor drivers](https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard) shared across projects.

<details>
<summary>🗃️ Earlier Work & Learning</summary>

- [Renesas-DM-Arm](https://github.com/Kaede-Rei/Renesas-DM-Arm): earlier MCU arm kinematics, CAN motor control, and state-machine work
- [DM-Arm-MoveIt2](https://github.com/Kaede-Rei/DM-Arm-MoveIt2): MoveIt 2 integration and arm motion-planning experiments
- [Hand-Eye-GUI-Tools](https://github.com/Kaede-Rei/Hand-Eye-GUI-Tools): ROS Noetic hand–eye and multi-camera extrinsic calibration tools
- [Modern-Robotics-Curriculum](https://github.com/Kaede-Rei/Modern-Robotics-Curriculum): AI-assisted personal robotics study materials and teaching experiments

</details>

## 📊 Development Activity

<table width="100%">
<tr>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=Kaede-Rei&amp;show_icons=true&amp;rank_icon=github&amp;role=OWNER%2CORGANIZATION_MEMBER%2CCOLLABORATOR&amp;include_all_commits=true&amp;hide=contribs&amp;show=contributions&amp;line_height=20&amp;card_width=450&amp;custom_title=Development%20Stats&amp;bg_color=0D1117&amp;title_color=C4B5FD&amp;text_color=C9D1D9&amp;icon_color=2DD4BF&amp;border_color=30363D" />
  <img src="https://github-stats-extended.vercel.app/api?username=Kaede-Rei&amp;show_icons=true&amp;rank_icon=github&amp;role=OWNER%2CORGANIZATION_MEMBER%2CCOLLABORATOR&amp;include_all_commits=true&amp;hide=contribs&amp;show=contributions&amp;line_height=20&amp;card_width=450&amp;custom_title=Development%20Stats&amp;bg_color=F8FAFC&amp;title_color=6D28D9&amp;text_color=334155&amp;icon_color=0D9488&amp;border_color=E2E8F0" alt="GitHub development statistics" width="100%" />
</picture>
</td>
<td width="50%" valign="top">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=Kaede-Rei&amp;layout=compact&amp;langs_count=6&amp;card_width=450&amp;custom_title=Public%20Repo%20Languages&amp;bg_color=0D1117&amp;title_color=C4B5FD&amp;text_color=C9D1D9&amp;icon_color=2DD4BF&amp;border_color=30363D" />
  <img src="https://github-stats-extended.vercel.app/api/top-langs/?username=Kaede-Rei&amp;layout=compact&amp;langs_count=6&amp;card_width=450&amp;custom_title=Public%20Repo%20Languages&amp;bg_color=F8FAFC&amp;title_color=6D28D9&amp;text_color=334155&amp;icon_color=0D9488&amp;border_color=E2E8F0" alt="Public repository language distribution" width="100%" />
</picture>
</td>
</tr>
</table>

<p align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Kaede-Rei&amp;theme=github_dark" />
  <img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Kaede-Rei&amp;theme=github" alt="GitHub profile and contribution summary" width="100%" />
</picture>
</p>

## 📫 Get in Touch

<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="https://img.shields.io/badge/Website-6366F1?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="https://img.shields.io/badge/AgroTech%20SCAU-0D9488?style=flat-square&amp;logo=github&amp;logoColor=white" alt="AgroTech SCAU" /></a>
</p>

<p align="center"><a href="mailto:kaerei@foxmail.com">Alternative: kaerei@foxmail.com</a></p>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=75&amp;section=footer" alt="Profile footer" width="100%" />
