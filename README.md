<!-- visual-profile-v3 -->
<p align="right"><a href="README_zh.md">中文</a> · <strong>English</strong></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=190&amp;section=header&amp;text=Kaede%20Rei&amp;fontSize=48&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;desc=Robotics%20Developer&amp;descSize=18&amp;descAlignY=59&amp;animation=fadeIn" alt="Kaede Rei — Robotics Developer" width="100%" /></p>
<p align="center">
  <img src="https://img.shields.io/badge/Robotic%20Arms-7C3AED?style=for-the-badge" alt="Robotic Arms" />
  <img src="https://img.shields.io/badge/Embedded%20Software-0D9488?style=for-the-badge" alt="Embedded Software" />
  <img src="https://img.shields.io/badge/System%20Integration-2563EB?style=for-the-badge" alt="System Integration" />
</p>
<p align="center"><strong>🤖 Robotics Developer</strong><br />🎓 SCAU Undergraduate &nbsp; · &nbsp; 🌱 AgroTech-SCAU Lead</p>
<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="https://img.shields.io/badge/Website-6366F1?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="https://img.shields.io/badge/AgroTech%20SCAU-0D9488?style=flat-square&amp;logo=github&amp;logoColor=white" alt="AgroTech SCAU" /></a>
</p>

## 👋 About Me

I build agricultural robots at South China Agricultural University. I work on manipulator control, embedded firmware, and system integration. When I move a controller to a new robot, I want to reuse the algorithms and know exactly what to recalibrate.

## 🚀 Featured Work

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Kaede-Rei/SerialArm-Core">🦾 SerialArm-Core</a></h3>
<p><img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square" alt="C++17" /> <img src="https://img.shields.io/badge/Dynamics-7C3AED?style=flat-square" alt="Dynamics" /></p>
<p>I built this C++17 library for rigid-body dynamics, gravity compensation, and impedance and admittance control. In SerialArm Studio, I can check joint mappings, identify dynamic parameters, and tune gains for a new arm.</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core/blob/main/README_en.md#quick-start">Getting started</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux packages</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/AT-System-Integration">🧩 AT-System-Integration</a></h3>
<p><img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square" alt="ROS 2" /> <img src="https://img.shields.io/badge/Behavior%20Trees-2563EB?style=flat-square" alt="Behavior Trees" /></p>
<p>I built ATIL Robot Studio to connect ROS 2 subsystems and reuse tasks across robots. Behavior trees sequence actions, and hierarchical state machines track progress. After a run, I can review feedback, photos, and diagnostics for each step.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">Studio guide</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux packages</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas">🤖 Atlas</a></h3>
<p><img src="https://img.shields.io/badge/STM32-03234B?style=flat-square" alt="STM32" /> <img src="https://img.shields.io/badge/Swerve%20Drive-0D9488?style=flat-square" alt="Swerve Drive" /></p>
<p>Atlas is my most complete MCU project. My STM32 firmware coordinates the swerve drive, five-axis arm, and suction gripper across RC, teleoperation, and autonomous modes. I wrote the YASMIN mission logic on the Pi and plan to keep using Atlas in competition.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_control.c">Control logic</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_fsm.c">State machine</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal">🎯 Three-Axis Gimbal</a></h3>
<p><img src="https://img.shields.io/badge/STM32H723-03234B?style=flat-square" alt="STM32H723" /> <img src="https://img.shields.io/badge/IMU-0D9488?style=flat-square" alt="IMU" /></p>
<p>I’m refining a three-axis stabilizer that combines attitude estimates from a BMI088 IMU with motor encoder feedback. After I reposition the gimbal by hand, the controller checks feedback and mechanical limits, clears the old target, and resumes stabilization at the new orientation.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">Attitude estimation</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">Control loop</a></sub></p>
</td>
</tr>
</table>

## 🖥️ Tools in Action

<table width="100%">
<tr><th width="50%"><a href="https://github.com/Kaede-Rei/SerialArm-Core">🦾 SerialArm Studio</a></th><th width="50%"><a href="https://github.com/AgroTech-SCAU/AT-System-Integration">🧩 ATIL Robot Studio</a></th></tr>
<tr><td><a href="assets/serialarm-studio-dynamics.png"><img src="assets/serialarm-studio-dynamics.png" alt="Dynamics calibration and validation" width="100%" /></a></td><td><a href="assets/atil-robot-studio-orchestration.png"><img src="assets/atil-robot-studio-orchestration.png" alt="Visual task orchestration" width="100%" /></a></td></tr>
<tr><td align="center"><sub>Dynamics calibration and validation</sub></td><td align="center"><sub>Visual task orchestration</sub></td></tr>
</table>

<details>
<summary>📐 Hand–Eye Calibration Workbench</summary>

<p align="center"><a href="https://raw.githubusercontent.com/AgroTech-SCAU/Handeye-Calibration-App/main/docs/images/launcher-connect.png"><img src="https://raw.githubusercontent.com/AgroTech-SCAU/Handeye-Calibration-App/main/docs/images/launcher-connect.png" alt="Handeye Calibration — camera and robot data inputs" width="100%" /></a></p>

</details>

## 🔬 Recent Experiments & Shared Software

<table width="100%">
<tr>
<th width="50%">Inspection simulation · In progress</th>
<th width="50%">Shared infrastructure · MCU</th>
</tr>
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot">🌿 Inspection-Robot</a></strong></p>
<p>I lead our plant inspection project in ROS 2 and MuJoCo. We used ATIL to capture six views across two stops and tested how the system detects missing photos. In a separate simulation, I used SerialArm-Core to let the wrist yield on contact with a column and realign for the shot.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">Simulation results</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">Compliant control</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard">⚙️ Embedded Control SDK</a></strong></p>
<p>I maintain shared motor, RC receiver, and IMU drivers for AgroTech. Each robot project provides its own board support, mounting parameters, and control logic. In Longinus, I started adapting parts of the Atlas chassis code to use the SDK. That integration is still incomplete.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">Architecture</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus integration</a></sub></p>
</td>
</tr>
</table>

## 🗺️ Project Map

| Project | Focus & Main Contributions |
| --- | --- |
| 📐 [Handeye-Calibration-App](https://github.com/AgroTech-SCAU/Handeye-Calibration-App) | Synchronized camera and arm sampling, solver diagnostics, and independent validation of hand–eye calibration |
| 🍅 [Tomato-Manipulation](https://github.com/AgroTech-SCAU/Tomato-Manipulation) | MoveIt 2 planning, RGB-D scene integration, and simulated gripper contact along continuous picking trajectories |
| 🧠 [Dual-DM-Arm-LeRobot](https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot) | Bimanual teleoperation, demonstration collection, LeRobot integration, and policy deployment experiments |
| 🍃 [Tea-Picking-Dual-Arm](https://github.com/AgroTech-SCAU/Tea-Picking-Dual-Arm) | HX-10HM and RM65-B teleoperation with joint mapping, homing, and gravity compensation |
| ⚙️ [Wheel-Rail-Integrated-Chassis](https://github.com/AgroTech-SCAU/Wheel-Rail-Integrated-Chassis) | Four-wheel steering on STM32H723, including steering angle selection to reduce unwanted reversals near joint limits |

<details>
<summary>🛠️ Supporting tools and device interfaces</summary>

- [URDF to DH Studio](https://github.com/Kaede-Rei/URDF-to-DH) · Check kinematic models and export C99 forward kinematics
- [Three-Fingers Soft Gripper SDK](https://github.com/Kaede-Rei/Three-Fingers-Soft-Gripper-SDK) · Linux and MCU control interfaces, homing, and working position tuning

</details>

## 🧰 Technical Stacks

<p>
  <img src="https://img.shields.io/badge/C-555555?style=flat-square&amp;logo=c&amp;logoColor=white" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square&amp;logo=cplusplus&amp;logoColor=white" alt="C++17" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&amp;logo=python&amp;logoColor=white" alt="Python" />
</p>
<p>
  <img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&amp;logo=ros&amp;logoColor=white" alt="ROS 2" />
  <img src="https://img.shields.io/badge/MoveIt%202-7C3AED?style=flat-square" alt="MoveIt 2" />
  <img src="https://img.shields.io/badge/ros2__control-2563EB?style=flat-square" alt="ros2_control" />
  <img src="https://img.shields.io/badge/Pinocchio-059669?style=flat-square" alt="Pinocchio" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&amp;logo=opencv&amp;logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/LeRobot-B45309?style=flat-square&amp;logo=huggingface&amp;logoColor=white" alt="LeRobot" />
</p>
<p>
  <img src="https://img.shields.io/badge/STM32-03234B?style=flat-square&amp;logo=stmicroelectronics&amp;logoColor=white" alt="STM32" />
  <img src="https://img.shields.io/badge/CAN%20Bus-0D9488?style=flat-square" alt="CAN Bus" />
  <img src="https://img.shields.io/badge/Linux-334155?style=flat-square&amp;logo=linux&amp;logoColor=white" alt="Linux" />
  <img src="https://img.shields.io/badge/CMake-064F8C?style=flat-square&amp;logo=cmake&amp;logoColor=white" alt="CMake" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&amp;logo=git&amp;logoColor=white" alt="Git" />
</p>


- **🦾 Robotic arms:** kinematics and rigid-body dynamics (Pinocchio), model and dynamics calibration, joint control and gravity compensation, ROS 2 / MoveIt 2, hand–eye calibration, and RGB-D integration; exploring teleoperation, demonstrations, and imitation learning
- **⚙️ Embedded software:** STM32, CAN / UART / SPI, actuator and IMU interfaces, swerve-drive and five-axis arm control, RC inputs and teleoperation, IMU/odometry processing, local pose estimation, PID, hierarchical state machines, control authority, timeouts, and faults
- **🧩 System integration:** Linux and ROS 2, MCU–host communication, coordinate frames and interface contracts, task state machines and behavior trees, configuration, diagnostics, and deployment

## 🌱 AgroTech-SCAU

As one of the association's leads, I combine hands-on development with technical coordination: project architecture, shared infrastructure, module interfaces, integration and debugging, engineering standards, documentation, and technical guidance.

I also study mechanics, computer vision, and mobile navigation to support system-level decisions and collaboration across the team. My main development focus remains robotic arms, embedded software, and system integration.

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
