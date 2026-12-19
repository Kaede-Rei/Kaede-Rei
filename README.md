<!-- visual-profile-v3 -->
<p align="right"><a href="README_zh.md">中文</a> · <strong>English</strong></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=190&amp;section=header&amp;text=Kaede%20Rei&amp;fontSize=48&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;desc=Robotics%20Developer&amp;descSize=18&amp;descAlignY=59&amp;animation=fadeIn" alt="Kaede Rei — Robotics Developer" width="100%" /></p>
<p align="center"><sub>SCAU Undergraduate · AgroTech-SCAU Leadership Team</sub></p>
<p align="center">
  <img src="assets/stack/robotic-arms.svg" alt="Robotic Arms" />
  <img src="assets/stack/embedded-software.svg" alt="Embedded Software" />
  <img src="assets/stack/system-integration.svg" alt="System Integration" />
</p>
<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="assets/stack/website.svg" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="assets/stack/gmail.svg" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="assets/stack/agrotech-scau.svg" alt="AgroTech SCAU" /></a>
</p>

## <img src="assets/profile/profile.svg" alt="" width="23" height="23" align="absmiddle" /> About Me

I work on agricultural robots at South China Agricultural University. My main focus is **robot arm control and MCU firmware**. I model and calibrate arms, write motor and sensor drivers, and build control software for mobile robots. I also use ROS 2 for system integration.

## <img src="assets/profile/featured.svg" alt="" width="23" height="23" align="absmiddle" /> Featured Work

<table width="100%">
<tr>
<td colspan="2" valign="top">
<h3><a href="https://github.com/Kaede-Rei/SerialArm-Core"><img src="assets/profile/arm.svg" alt="" width="19" height="19" align="absmiddle" /> SerialArm-Core</a></h3>
<p><img src="assets/stack/cpp17.svg" alt="C++17" /> <img src="assets/stack/dynamics.svg" alt="Dynamics" /></p>
<p>I built a C++17 control library for serial arms with Pinocchio. It supports gravity compensation, impedance control, and admittance control. In SerialArm Studio, I check joint mappings, identify dynamics parameters, and tune gains. On our tea-picking robot, I used the library to compensate for gravity on the HX-10HM leader arms while teleoperating RM65-B followers.</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core/blob/main/README_en.md#quick-start">Getting started</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux packages</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas"><img src="assets/profile/rover.svg" alt="" width="19" height="19" align="absmiddle" /> Atlas</a></h3>
<p><img src="assets/stack/stm32.svg" alt="STM32" /> <img src="assets/stack/swerve-drive.svg" alt="Swerve Drive" /></p>
<p>Atlas is my most complete MCU project. My STM32 firmware coordinates a swerve drive, five-axis arm, and suction gripper across RC, teleoperation, and autonomous modes. I also wrote the YASMIN mission logic. I plan to use Atlas again in competition.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_control.c">Control logic</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_fsm.c">State machine</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal"><img src="assets/profile/gimbal.svg" alt="" width="19" height="19" align="absmiddle" /> Three-Axis Gimbal</a></h3>
<p><img src="assets/stack/stm32h723.svg" alt="STM32H723" /> <img src="assets/stack/imu.svg" alt="IMU" /></p>
<p>I work on the gimbal team’s STM32 firmware. I implemented manual aiming, fixed motor handshakes at startup, and tuned the three axes. On takeover, the controller checks feedback and joint limits before stabilizing at the new orientation.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">Attitude</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">Control loop</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL"><img src="assets/profile/arm.svg" alt="" width="19" height="19" align="absmiddle" /> Dual-DM-Arm-LeRobot</a></h3>
<p><img src="assets/stack/python.svg" alt="Python" /> <img src="assets/stack/lerobot.svg" alt="LeRobot" /></p>
<p>I connected Dynamixel leaders and DaMiao followers to LeRobot for single-arm and bimanual teleoperation. I recorded demonstrations, wrote trajectory smoothing and interpolation tools, and ran training and inference with ACT and SmolVLA.</p>
<p><sub><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/lerobot_robot_multi_robots">Hardware integration</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/scripts">Scripts</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard"><img src="assets/profile/chip.svg" alt="" width="19" height="19" align="absmiddle" /> Shared MCU SDK</a></h3>
<p><img src="assets/stack/c.svg" alt="C" /> <picture><source media="(max-width: 480px)" srcset="assets/stack/firmware-architecture-compact.svg" /><img src="assets/stack/firmware-architecture.svg" alt="Firmware Architecture" /></picture></p>
<p>I separated board I/O, device protocols, and application state machines when extracting drivers from robot firmware. DaMiao and DJI motors share a control interface. Each driver handles its own message format. Integration with Longinus is still in progress.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">Architecture</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus</a></sub></p>
</td>
</tr>
</table>

## <img src="assets/profile/simulation.svg" alt="" width="23" height="23" align="absmiddle" /> System Integration & Simulation

<table width="100%">
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/AT-System-Integration"><img src="assets/profile/integration.svg" alt="" width="16" height="16" align="absmiddle" /> AT-System-Integration</a></strong></p>
<p>I develop the task runtime in ATIL Robot Studio. It dispatches ROS 2 tasks, sequences actions with behavior trees, and tracks execution with hierarchical state machines. When a task is canceled, the runtime checks for stop acknowledgments.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">Studio guide</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux packages</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot"><img src="assets/profile/leaf.svg" alt="" width="16" height="16" align="absmiddle" /> Inspection-Robot</a></strong></p>
<p>I lead our plant inspection project. Our team integrated AgroTech’s existing navigation system with the arm and wrist camera in ROS 2 and MuJoCo. We captured six views at two stops in ATIL and tested for missing photos. Separately, I used SerialArm-Core to simulate the wrist yielding on contact and realigning.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">Test results</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">Compliance</a></sub></p>
</td>
</tr>
</table>

## <img src="assets/profile/map.svg" alt="" width="23" height="23" align="absmiddle" /> Project Map

| Project | My role and contributions |
| --- | --- |
| <img src="assets/profile/calibration.svg" alt="" width="16" height="16" align="absmiddle" /> [Handeye-Calibration-App](https://github.com/AgroTech-SCAU/Handeye-Calibration-App) | **Tool development** · Connected ROS 2 camera and arm pose inputs and implemented solver diagnostics and independent geometric validation. |
| <img src="assets/profile/tomato.svg" alt="" width="16" height="16" align="absmiddle" /> [Tomato-Manipulation](https://github.com/AgroTech-SCAU/Tomato-Manipulation) | **Picking control lead** · Tested picking trajectories and gripper contact, and contributed to the [simulated target interface](https://github.com/AgroTech-SCAU/Tomato-Perception/commit/704e880). |
| <img src="assets/profile/tea.svg" alt="" width="16" height="16" align="absmiddle" /> [Tea-Picking-Dual-Arm](https://github.com/AgroTech-SCAU/Tea-Picking-Dual-Arm) | **Teleoperation contributor** · Implemented HX-10HM and RM65-B teleoperation, including joint mapping, startup checks, and leader arm feedback. |
| <img src="assets/profile/rover.svg" alt="" width="16" height="16" align="absmiddle" /> [Wheel-Rail-Integrated-Chassis](https://github.com/AgroTech-SCAU/Wheel-Rail-Integrated-Chassis) | **Chassis contributor** · Implemented steering motor homing at startup and corrected angle selection near steering limits. |

<details>
<summary><img src="assets/profile/tools.svg" alt="" width="16" height="16" align="absmiddle" /> Supporting tools and device interfaces</summary>

- [URDF to DH Studio](https://github.com/Kaede-Rei/URDF-to-DH) · Check kinematic models and export C99 forward kinematics
- [Three-Fingers Soft Gripper SDK](https://github.com/Kaede-Rei/Three-Fingers-Soft-Gripper-SDK) · Linux and MCU control interfaces, homing, and working position tuning

</details>

## <img src="assets/profile/stack.svg" alt="" width="23" height="23" align="absmiddle" /> Tech Stack

<table width="100%">
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/robot-arm-development"><img src="assets/profile/arm.svg" alt="" width="19" height="19" align="absmiddle" /> Robot Arm Development</a></h3><p>When bringing up an arm, I check the joint-to-motor mapping, calibrate the gravity model from measurements, then replay trajectories to check tracking error.</p></td></tr>
<tr>
<td width="23%"><strong>Modeling</strong></td>
<td width="77%"><img src="assets/stack/urdf-xacro.svg" alt="URDF &amp; Xacro" /> <img src="assets/stack/kinematics.svg" alt="Kinematics" /> <img src="assets/stack/rigid-body-dynamics.svg" alt="Rigid Body Dynamics" /></td>
</tr>
<tr>
<td width="23%"><strong>Actuation</strong></td>
<td width="77%"><img src="assets/stack/joint-mapping.svg" alt="Joint Mapping" /> <img src="assets/stack/motor-interfaces.svg" alt="Motor Interfaces" /> <img src="assets/stack/feedback-checks.svg" alt="Feedback Checks" /></td>
</tr>
<tr>
<td width="23%"><strong>Calibration</strong></td>
<td width="77%"><img src="assets/stack/parameter-identification.svg" alt="Parameter Identification" /> <img src="assets/stack/gravity-calibration.svg" alt="Gravity Calibration" /> <img src="assets/stack/gain-tuning.svg" alt="Gain Tuning" /></td>
</tr>
<tr>
<td width="23%"><strong>Control</strong></td>
<td width="77%"><img src="assets/stack/gravity-compensation.svg" alt="Gravity Compensation" /> <img src="assets/stack/impedance-control.svg" alt="Impedance Control" /> <img src="assets/stack/admittance-control.svg" alt="Admittance Control" /></td>
</tr>
<tr>
<td width="23%"><strong>Motion</strong></td>
<td width="77%"><img src="assets/stack/motion-planning.svg" alt="Motion Planning" /> <img src="assets/stack/trajectory-generation.svg" alt="Trajectory Generation" /> <img src="assets/stack/collision-checking.svg" alt="Collision Checking" /></td>
</tr>
<tr>
<td width="23%"><strong>Operation</strong></td>
<td width="77%"><img src="assets/stack/teleoperation.svg" alt="Teleoperation" /> <img src="assets/stack/teaching-playback.svg" alt="Teaching &amp; Playback" /> <img src="assets/stack/gripper-control.svg" alt="Gripper Control" /></td>
</tr>
<tr>
<td width="23%"><strong>Libraries</strong></td>
<td width="77%"><img src="assets/stack/pinocchio.svg" alt="Pinocchio" /> <img src="assets/stack/moveit-2.svg" alt="MoveIt 2" /> <img src="assets/stack/ros2-control.svg" alt="ros2_control" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/electrical-control"><img src="assets/profile/chip.svg" alt="" width="19" height="19" align="absmiddle" /> MCU Firmware &amp; Embedded Control</a></h3><p>I separate device drivers, board support, and robot tasks. To debug a motion, I trace the command to the bus frame and check sensor feedback against the expected response.</p></td></tr>
<tr>
<td width="23%"><strong>Architecture</strong></td>
<td width="77%"><img src="assets/stack/layered-design.svg" alt="Layered Design" /> <img src="assets/stack/device-abstraction.svg" alt="Device Abstraction" /> <img src="assets/stack/dependency-injection.svg" alt="Dependency Injection" /></td>
</tr>
<tr>
<td width="23%"><strong>Platform</strong></td>
<td width="77%"><img src="assets/stack/arm.svg" alt="Arm" /> <img src="assets/stack/stm32.svg" alt="STM32" /> <img src="assets/stack/hal.svg" alt="HAL" /></td>
</tr>
<tr>
<td width="23%"><strong>Drivers</strong></td>
<td width="77%"><img src="assets/stack/motor-drivers.svg" alt="Motor Drivers" /> <img src="assets/stack/imu.svg" alt="IMU" /> <img src="assets/stack/rc-receivers.svg" alt="RC Receivers" /></td>
</tr>
<tr>
<td width="23%"><strong>Interfaces</strong></td>
<td width="77%"><img src="assets/stack/can-bus.svg" alt="CAN Bus" /> <img src="assets/stack/uart.svg" alt="UART" /> <img src="assets/stack/spi.svg" alt="SPI" /></td>
</tr>
<tr>
<td width="23%"><strong>Timing</strong></td>
<td width="77%"><img src="assets/stack/task-scheduling.svg" alt="Task Scheduling" /> <img src="assets/stack/interrupt-handling.svg" alt="Interrupt Handling" /> <img src="assets/stack/timeouts.svg" alt="Timeouts" /></td>
</tr>
<tr>
<td width="23%"><strong>Feedback</strong></td>
<td width="77%"><img src="assets/stack/sensor-calibration.svg" alt="Sensor Calibration" /> <img src="assets/stack/attitude-estimation.svg" alt="Attitude Estimation" /> <img src="assets/stack/odometry.svg" alt="Odometry" /></td>
</tr>
<tr>
<td width="23%"><strong>Motion</strong></td>
<td width="77%"><img src="assets/stack/closed-loop-control.svg" alt="Closed-Loop Control" /> <img src="assets/stack/swerve-drive.svg" alt="Swerve Drive" /> <img src="assets/stack/gimbal-stabilization.svg" alt="Gimbal Stabilization" /></td>
</tr>
<tr>
<td width="23%"><strong>Coordination</strong></td>
<td width="77%"><img src="assets/stack/hfsm.svg" alt="HFSM" /> <img src="assets/stack/control-handover.svg" alt="Control Handover" /> <img src="assets/stack/fault-recovery.svg" alt="Fault Recovery" /></td>
</tr>
<tr>
<td width="23%"><strong>Testing</strong></td>
<td width="77%"><img src="assets/stack/hardware-bring-up.svg" alt="Hardware Bring-up" /> <img src="assets/stack/protocol-debugging.svg" alt="Protocol Debugging" /> <img src="assets/stack/host-tests.svg" alt="Host Tests" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><img src="assets/profile/integration.svg" alt="" width="19" height="19" align="absmiddle" /> Integration, Vision &amp; Robot Learning</h3></td></tr>
<tr>
<td width="23%"><strong>Integration</strong></td>
<td width="77%"><img src="assets/stack/ros-2.svg" alt="ROS 2" /> <img src="assets/stack/behavior-trees.svg" alt="Behavior Trees" /> <img src="assets/stack/raspberry-pi.svg" alt="Raspberry Pi" /></td>
</tr>
<tr>
<td width="23%"><strong>Simulation</strong></td>
<td width="77%"><img src="assets/stack/mujoco.svg" alt="MuJoCo" /> <img src="assets/stack/ros-2-actions.svg" alt="ROS 2 Actions" /> <img src="assets/stack/frame-transforms.svg" alt="Frame Transforms" /></td>
</tr>
<tr>
<td width="23%"><strong>Vision</strong></td>
<td width="77%"><img src="assets/stack/opencv.svg" alt="OpenCV" /> <img src="assets/stack/rgb-d.svg" alt="RGB-D" /> <img src="assets/stack/hand-eye-calibration.svg" alt="Hand–Eye Calibration" /></td>
</tr>
<tr>
<td width="23%"><strong>Learning</strong></td>
<td width="77%"><img src="assets/stack/lerobot.svg" alt="LeRobot" /> <img src="assets/stack/act.svg" alt="ACT" /> <img src="assets/stack/smolvla.svg" alt="SmolVLA" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><img src="assets/profile/tools.svg" alt="" width="19" height="19" align="absmiddle" /> Languages &amp; Tools</h3></td></tr>
<tr>
<td width="23%"><strong>Languages</strong></td>
<td width="77%"><img src="assets/stack/c.svg" alt="C" /> <img src="assets/stack/cpp17.svg" alt="C++17" /> <img src="assets/stack/python.svg" alt="Python" /></td>
</tr>
<tr>
<td width="23%"><strong>Environment</strong></td>
<td width="77%"><img src="assets/stack/linux.svg" alt="Linux" /> <img src="assets/stack/ubuntu.svg" alt="Ubuntu" /> <img src="assets/stack/bash.svg" alt="Bash" /></td>
</tr>
<tr>
<td width="23%"><strong>Tooling</strong></td>
<td width="77%"><img src="assets/stack/cmake.svg" alt="CMake" /> <img src="assets/stack/git.svg" alt="Git" /> <img src="assets/stack/github.svg" alt="GitHub" /></td>
</tr>
</table>

<details>
<summary>UI development and AI-assisted work</summary>

<p><strong>Previously used for UI development</strong></p>
<p><img src="assets/stack/qt.svg" alt="Qt" /></p>
<p><strong>Technologies used in AI-generated UI code</strong></p>
<p><img src="assets/stack/typescript.svg" alt="TypeScript" /> <img src="assets/stack/react.svg" alt="React" /> <img src="assets/stack/electron.svg" alt="Electron" /></p>

</details>

## <img src="assets/profile/sprout.svg" alt="" width="23" height="23" align="absmiddle" /> AgroTech-SCAU

**Project coordination** · As a member of the [AgroTech-SCAU](https://github.com/AgroTech-SCAU) leadership team, I work with project leads to review progress, coordinate resources, and resolve issues that span multiple teams. I also maintain our [project index](https://github.com/AgroTech-SCAU/.github/pull/2) and [repository template](https://github.com/AgroTech-SCAU/AgroTech-Repository-Template).

**Engineering** · I led work on our serial arm control and dynamics platform and on the control subsystem of our tomato harvester. My MCU work centers on Atlas vehicle control and three-axis gimbal firmware. I also maintain [motor and sensor drivers](https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard) shared across projects.

<details>
<summary><img src="assets/profile/archive.svg" alt="" width="16" height="16" align="absmiddle" /> Earlier Work & Learning</summary>

- [Renesas-DM-Arm](https://github.com/Kaede-Rei/Renesas-DM-Arm): earlier MCU arm kinematics, CAN motor control, and state-machine work
- [DM-Arm-MoveIt2](https://github.com/Kaede-Rei/DM-Arm-MoveIt2): MoveIt 2 integration and arm motion-planning experiments
- [Hand-Eye-GUI-Tools](https://github.com/Kaede-Rei/Hand-Eye-GUI-Tools): ROS Noetic hand–eye and multi-camera extrinsic calibration tools
- [Modern-Robotics-Curriculum](https://github.com/Kaede-Rei/Modern-Robotics-Curriculum): AI-assisted personal robotics study materials and teaching experiments

</details>

## <img src="assets/profile/activity.svg" alt="" width="23" height="23" align="absmiddle" /> Development Activity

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

## <img src="assets/profile/mail.svg" alt="" width="23" height="23" align="absmiddle" /> Get in Touch

<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="assets/stack/website.svg" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="assets/stack/gmail.svg" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="assets/stack/agrotech-scau.svg" alt="AgroTech SCAU" /></a>
</p>

<p align="center"><a href="mailto:kaerei@foxmail.com">Alternative: kaerei@foxmail.com</a></p>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=75&amp;section=footer" alt="Profile footer" width="100%" />
