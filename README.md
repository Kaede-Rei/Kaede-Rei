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
<p>My C++17 library handles arm dynamics, gravity compensation, and impedance and admittance control. SerialArm Studio helps me check joint mappings, identify model parameters, and tune gains.</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core/blob/main/README_en.md#quick-start">Getting started</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux packages</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/AT-System-Integration">🧩 AT-System-Integration</a></h3>
<p><img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square" alt="ROS 2" /> <img src="https://img.shields.io/badge/Behavior%20Trees-2563EB?style=flat-square" alt="Behavior Trees" /></p>
<p>I built ATIL Robot Studio to coordinate ROS 2 subsystems. Behavior trees sequence actions, hierarchical state machines track progress, and run logs capture feedback, photos, and diagnostics.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">Studio guide</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux packages</a></sub></p>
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
<p>I’m refining a three-axis stabilizer. A Mahony filter estimates orientation from BMI088 readings. After manual aiming, the controller checks encoder feedback and joint limits, then holds the new orientation.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">Attitude</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">Control loop</a></sub></p>
</td>
</tr>
</table>

## 🔬 Recent Experiments & Shared Software

<table width="100%">
<tr>
<th width="50%">Simulation · In progress</th>
<th width="50%">Shared MCU software</th>
</tr>
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot">🌿 Inspection-Robot</a></strong></p>
<p>I lead our plant inspection project in ROS 2 and MuJoCo. We captured six views at two stops in ATIL and tested missing photo detection. In a separate simulation, SerialArm-Core let the wrist yield against a column and realign for the shot.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">Test results</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">Compliance</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard">⚙️ Embedded Control SDK</a></strong></p>
<p>I maintain shared motor, RC receiver, and IMU drivers. Each robot keeps its own board support and control logic. In Longinus, I started adapting parts of the Atlas chassis code to this SDK. Integration is still incomplete.</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">Architecture</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus</a></sub></p>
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

## 🧰 Tech Stack

<p align="center"><strong>Languages &amp; Desktop</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/C-425675?style=for-the-badge&amp;logo=c&amp;logoColor=white" height="30" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B17-075BA4?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white" height="30" alt="C++17" />
  <img src="https://img.shields.io/badge/TypeScript-2563BE?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" height="30" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-326BA2?style=for-the-badge&amp;logo=python&amp;logoColor=white" height="30" alt="Python" />
  <img src="https://img.shields.io/badge/React-125E84?style=for-the-badge&amp;logo=react&amp;logoColor=white" height="30" alt="React" />
  <img src="https://img.shields.io/badge/Electron-204B68?style=for-the-badge&amp;logo=electron&amp;logoColor=white" height="30" alt="Electron" />
</p>

<p align="center"><strong>Robotics &amp; Simulation</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/ROS%202-312E81?style=for-the-badge&amp;logo=ros&amp;logoColor=white" height="30" alt="ROS 2" />
  <img src="https://img.shields.io/badge/MoveIt%202-5037AA?style=for-the-badge" height="30" alt="MoveIt 2" />
  <img src="https://img.shields.io/badge/Pinocchio-6835B4?style=for-the-badge" height="30" alt="Pinocchio" />
  <img src="https://img.shields.io/badge/ros2__control-6341C3?style=for-the-badge" height="30" alt="ros2_control" />
  <img src="https://img.shields.io/badge/Nav2-7242CA?style=for-the-badge" height="30" alt="Nav2" />
  <img src="https://img.shields.io/badge/MuJoCo-513195?style=for-the-badge" height="30" alt="MuJoCo" />
</p>

<p align="center"><strong>Embedded Systems</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/STM32-04385E?style=for-the-badge&amp;logo=stmicroelectronics&amp;logoColor=white" height="30" alt="STM32" />
  <img src="https://img.shields.io/badge/Arm-0E6378?style=for-the-badge&amp;logo=arm&amp;logoColor=white" height="30" alt="Arm" />
  <img src="https://img.shields.io/badge/CAN%20Bus-0B766E?style=for-the-badge" height="30" alt="CAN Bus" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi-076A73?style=for-the-badge&amp;logo=raspberrypi&amp;logoColor=white" height="30" alt="Raspberry Pi" />
  <img src="https://img.shields.io/badge/UART-0D6C63?style=for-the-badge" height="30" alt="UART" />
  <img src="https://img.shields.io/badge/SPI-115E59?style=for-the-badge" height="30" alt="SPI" />
</p>

<p align="center"><strong>Vision &amp; Robot Learning</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/OpenCV-5145AD?style=for-the-badge&amp;logo=opencv&amp;logoColor=white" height="30" alt="OpenCV" />
  <img src="https://img.shields.io/badge/RGB--D-5242A3?style=for-the-badge" height="30" alt="RGB-D" />
  <img src="https://img.shields.io/badge/Hand%E2%80%93Eye-463B96?style=for-the-badge" height="30" alt="Hand–Eye" />
  <img src="https://img.shields.io/badge/LeRobot-7841AA?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white" height="30" alt="LeRobot" />
  <img src="https://img.shields.io/badge/ACT-713295?style=for-the-badge" height="30" alt="ACT" />
  <img src="https://img.shields.io/badge/SmolVLA-603284?style=for-the-badge" height="30" alt="SmolVLA" />
</p>

<p align="center"><strong>Development Tools</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/Linux-253550?style=for-the-badge&amp;logo=linux&amp;logoColor=white" height="30" alt="Linux" />
  <img src="https://img.shields.io/badge/Ubuntu-334566?style=for-the-badge&amp;logo=ubuntu&amp;logoColor=white" height="30" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Bash-395272?style=for-the-badge&amp;logo=gnubash&amp;logoColor=white" height="30" alt="Bash" />
  <img src="https://img.shields.io/badge/CMake-27557D?style=for-the-badge&amp;logo=cmake&amp;logoColor=white" height="30" alt="CMake" />
  <img src="https://img.shields.io/badge/Git-2F4965?style=for-the-badge&amp;logo=git&amp;logoColor=white" height="30" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-1E293B?style=for-the-badge&amp;logo=github&amp;logoColor=white" height="30" alt="GitHub" />
</p>

## 🌱 AgroTech-SCAU

As one of [AgroTech’s leads](https://github.com/AgroTech-SCAU), I write code and test robots with the team. I also work with project leads to define module interfaces, test methods, and deliverables.

For the [handheld scanner](https://github.com/AgroTech-SCAU/Handheld-scanner/pull/8), I documented how to verify hardware synchronization and which mapping tests could run in parallel with the hardware build. I also maintain our [public project index](https://github.com/AgroTech-SCAU/.github/pull/2) and write engineering guides and learning materials.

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
