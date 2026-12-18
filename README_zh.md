<!-- visual-profile-v3 -->
<p align="right"><strong>中文</strong> · <a href="README.md">English</a></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=190&amp;section=header&amp;text=Kaede%20Rei&amp;fontSize=48&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;desc=Robotics%20Developer&amp;descSize=18&amp;descAlignY=59&amp;animation=fadeIn" alt="Kaede Rei — Robotics Developer" width="100%" /></p>
<p align="center">
  <img src="https://img.shields.io/badge/Robotic%20Arms-7C3AED?style=for-the-badge" alt="Robotic Arms" />
  <img src="https://img.shields.io/badge/Embedded%20Software-0D9488?style=for-the-badge" alt="Embedded Software" />
  <img src="https://img.shields.io/badge/System%20Integration-2563EB?style=for-the-badge" alt="System Integration" />
</p>
<p align="center"><strong>🤖 机器人开发者</strong><br />🎓 华南农业大学本科生 &nbsp; · &nbsp; 🌱 AgroTech-SCAU 会长层成员</p>
<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="https://img.shields.io/badge/Website-6366F1?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="https://img.shields.io/badge/AgroTech%20SCAU-0D9488?style=flat-square&amp;logo=github&amp;logoColor=white" alt="AgroTech SCAU" /></a>
</p>

## 👋 关于我

我在华南农业大学做农业机器人，主要开发**机械臂控制软件和 MCU 固件**。我为机械臂建立动力学模型、标定参数、调试关节控制，也为移动机器人编写电机驱动和整车控制逻辑

## 🚀 代表项目

<table width="100%">
<tr>
<td colspan="2" valign="top">
<h3><a href="https://github.com/Kaede-Rei/SerialArm-Core">🦾 SerialArm-Core</a></h3>
<p><img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square" alt="C++17" /> <img src="https://img.shields.io/badge/Dynamics-7C3AED?style=flat-square" alt="Dynamics" /></p>
<p>我用 C++17 和 Pinocchio 开发串联机械臂控制内核，实现重力补偿、阻抗与导纳控制。在 SerialArm Studio 中，我先核对关节映射、辨识动力学参数，再整定控制增益。这套内核也用在茶叶采摘双臂上，为 HX-10HM 主臂提供重力补偿，配合 RM65-B 从臂做遥操作</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core#快速开始">接入指南</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux 下载</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas">🤖 Atlas</a></h3>
<p><img src="https://img.shields.io/badge/STM32-03234B?style=flat-square" alt="STM32" /> <img src="https://img.shields.io/badge/Swerve%20Drive-0D9488?style=flat-square" alt="Swerve Drive" /></p>
<p>这是我目前最完整的 MCU 工程。我用 STM32 协调舵轮底盘、五轴机械臂与吸盘，实现遥控、主从遥操作与自主控制之间的切换。比赛任务用 YASMIN 编排，后续比赛我计划继续使用 Atlas</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_control.c">控制逻辑</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_fsm.c">模式切换</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal">🎯 三轴增稳云台</a></h3>
<p><img src="https://img.shields.io/badge/STM32H723-03234B?style=flat-square" alt="STM32H723" /> <img src="https://img.shields.io/badge/IMU-0D9488?style=flat-square" alt="IMU" /></p>
<p>我在云台团队中开发 STM32 固件，处理电机上电握手、手动重瞄和三轴增益整定。重新接管时，控制器先检查反馈与机械限位，再按当前朝向恢复增稳</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">姿态估计</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">三轴控制</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL">🦾 Dual-DM-Arm-LeRobot</a></h3>
<p><img src="https://img.shields.io/badge/Python-3776AB?style=flat-square" alt="Python" /> <img src="https://img.shields.io/badge/LeRobot-7C3AED?style=flat-square" alt="LeRobot" /></p>
<p>我把 Dynamixel 主臂和达妙从臂接入 LeRobot，采集单臂和双臂示教数据。录制后，我用脚本平滑轨迹、插值处理数据，再训练和运行 ACT 与 SmolVLA 策略</p>
<p><sub><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/lerobot_robot_multi_robots">硬件适配</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/scripts">实验脚本</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard">⚙️ Shared MCU SDK</a></h3>
<p><img src="https://img.shields.io/badge/C-00599C?style=flat-square" alt="C" /> <img src="https://img.shields.io/badge/Firmware%20Architecture-0D9488?style=flat-square" alt="Firmware Architecture" /></p>
<p>从整车项目里提取公共驱动时，我把板级 I/O、设备协议和应用状态机分开。达妙和大疆电机使用同一套控制接口，驱动层处理各自的报文格式。Longinus 正在尝试接入这套接口，整车验证尚未完成</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">架构说明</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus 接入计划</a></sub></p>
</td>
</tr>
</table>

## 🔬 系统集成与巡检仿真

<table width="100%">
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/AT-System-Integration">🧩 AT-System-Integration</a></strong></p>
<p>我开发 ATIL Robot Studio 的任务运行模块，接入 ROS 2 子系统，用行为树编排动作、用层级状态机管理运行状态。任务取消后，运行模块还会核对设备的停止回执</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">使用指南</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux 下载</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot">🌿 Inspection-Robot</a></strong></p>
<p>我负责花草巡检项目，和团队在 ROS 2 与 MuJoCo 中联调协会已有的导航系统、机械臂和腕部相机。我们用 ATIL 完成两站六视角拍摄并验证缺拍检测。在另一组仿真中，我用 SerialArm-Core 测试腕部触柱后的柔顺退让与回正</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">仿真记录</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">柔顺控制</a></sub></p>
</td>
</tr>
</table>

## 🗺️ 项目地图

| 项目 | 我的分工与贡献 |
| --- | --- |
| 📐 [Handeye-Calibration-App](https://github.com/AgroTech-SCAU/Handeye-Calibration-App) | **工具开发** · 接入 ROS 2 相机与机械臂位姿数据，实现求解诊断和独立几何验证 |
| 🍅 [Tomato-Manipulation](https://github.com/AgroTech-SCAU/Tomato-Manipulation) | **采摘控制负责人** · 调试连续采摘轨迹与夹爪动作，协作开发[仿真目标接口](https://github.com/AgroTech-SCAU/Tomato-Perception/commit/704e880) |
| 🍃 [Tea-Picking-Dual-Arm](https://github.com/AgroTech-SCAU/Tea-Picking-Dual-Arm) | **遥操作模块开发** · 开发 HX-10HM 与 RM65-B 双臂遥操作，处理关节映射、启动条件和主臂反馈 |
| ⚙️ [Wheel-Rail-Integrated-Chassis](https://github.com/AgroTech-SCAU/Wheel-Rail-Integrated-Chassis) | **底盘电控协作** · 实现转向电机冷启动归零，修正舵角选择逻辑，减少边界附近的错误反向 |

<details>
<summary>🛠️ 辅助工具与设备接口</summary>

- [URDF to DH Studio](https://github.com/Kaede-Rei/URDF-to-DH) · 检查机械臂运动学模型，导出 C99 正运动学代码
- [三指柔性夹爪 SDK](https://github.com/Kaede-Rei/Three-Fingers-Soft-Gripper-SDK) · Linux 与 MCU 控制接口、回零和工作位整定

</details>

## 🧰 技术栈

<table width="100%">
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/robot-arm-development">🦾 机械臂系统开发</a></h3><p>接入一台新机械臂时，我先核对模型关节与电机的对应关系，再用实测数据校正重力模型，最后回放轨迹，检查整臂的跟踪误差</p></td></tr>
<tr>
<td width="23%"><strong>模型计算</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/URDF%20%26%20Xacro-6242AD?style=flat-square" height="27" alt="URDF & Xacro" /> <img src="https://img.shields.io/badge/Kinematics-6242AD?style=flat-square" height="27" alt="Kinematics" /> <img src="https://img.shields.io/badge/Rigid%20Body%20Dynamics-6242AD?style=flat-square" height="27" alt="Rigid Body Dynamics" /></td>
</tr>
<tr>
<td width="23%"><strong>关节接入</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Joint%20Mapping-6242AD?style=flat-square" height="27" alt="Joint Mapping" /> <img src="https://img.shields.io/badge/Motor%20Interfaces-6242AD?style=flat-square" height="27" alt="Motor Interfaces" /> <img src="https://img.shields.io/badge/Feedback%20Checks-6242AD?style=flat-square" height="27" alt="Feedback Checks" /></td>
</tr>
<tr>
<td width="23%"><strong>辨识与整定</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Parameter%20Identification-6242AD?style=flat-square" height="27" alt="Parameter Identification" /> <img src="https://img.shields.io/badge/Gravity%20Calibration-6242AD?style=flat-square" height="27" alt="Gravity Calibration" /> <img src="https://img.shields.io/badge/Gain%20Tuning-6242AD?style=flat-square" height="27" alt="Gain Tuning" /></td>
</tr>
<tr>
<td width="23%"><strong>动力学控制</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Gravity%20Compensation-6242AD?style=flat-square" height="27" alt="Gravity Compensation" /> <img src="https://img.shields.io/badge/Impedance%20Control-6242AD?style=flat-square" height="27" alt="Impedance Control" /> <img src="https://img.shields.io/badge/Admittance%20Control-6242AD?style=flat-square" height="27" alt="Admittance Control" /></td>
</tr>
<tr>
<td width="23%"><strong>规划与执行</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Motion%20Planning-6242AD?style=flat-square" height="27" alt="Motion Planning" /> <img src="https://img.shields.io/badge/Trajectory%20Generation-6242AD?style=flat-square" height="27" alt="Trajectory Generation" /> <img src="https://img.shields.io/badge/Collision%20Checking-6242AD?style=flat-square" height="27" alt="Collision Checking" /></td>
</tr>
<tr>
<td width="23%"><strong>示教与操作</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Teleoperation-6242AD?style=flat-square" height="27" alt="Teleoperation" /> <img src="https://img.shields.io/badge/Teaching%20%26%20Playback-6242AD?style=flat-square" height="27" alt="Teaching & Playback" /> <img src="https://img.shields.io/badge/Gripper%20Control-6242AD?style=flat-square" height="27" alt="Gripper Control" /></td>
</tr>
<tr>
<td width="23%"><strong>软件工具</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Pinocchio-6242AD?style=flat-square" height="27" alt="Pinocchio" /> <img src="https://img.shields.io/badge/MoveIt%202-6242AD?style=flat-square" height="27" alt="MoveIt 2" /> <img src="https://img.shields.io/badge/ros2__control-6242AD?style=flat-square" height="27" alt="ros2_control" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/electrical-control">⚙️ MCU 固件与嵌入式控制</a></h3><p>我把设备驱动、板级适配和整机任务分开。调试时，从控制指令追到总线报文，再对照传感器反馈，确认执行器实际做了什么</p></td></tr>
<tr>
<td width="23%"><strong>固件架构</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Layered%20Design-0B726B?style=flat-square" height="27" alt="Layered Design" /> <img src="https://img.shields.io/badge/Device%20Abstraction-0B726B?style=flat-square" height="27" alt="Device Abstraction" /> <img src="https://img.shields.io/badge/Dependency%20Injection-0B726B?style=flat-square" height="27" alt="Dependency Injection" /></td>
</tr>
<tr>
<td width="23%"><strong>板级接入</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Arm-0B726B?style=flat-square&amp;logo=arm&amp;logoColor=white" height="27" alt="Arm" /> <img src="https://img.shields.io/badge/STM32-0B726B?style=flat-square&amp;logo=stmicroelectronics&amp;logoColor=white" height="27" alt="STM32" /> <img src="https://img.shields.io/badge/HAL-0B726B?style=flat-square" height="27" alt="HAL" /></td>
</tr>
<tr>
<td width="23%"><strong>设备驱动</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Motor%20Drivers-0B726B?style=flat-square" height="27" alt="Motor Drivers" /> <img src="https://img.shields.io/badge/IMU-0B726B?style=flat-square" height="27" alt="IMU" /> <img src="https://img.shields.io/badge/RC%20Receivers-0B726B?style=flat-square" height="27" alt="RC Receivers" /></td>
</tr>
<tr>
<td width="23%"><strong>总线通信</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/CAN%20Bus-0B726B?style=flat-square" height="27" alt="CAN Bus" /> <img src="https://img.shields.io/badge/UART-0B726B?style=flat-square" height="27" alt="UART" /> <img src="https://img.shields.io/badge/SPI-0B726B?style=flat-square" height="27" alt="SPI" /></td>
</tr>
<tr>
<td width="23%"><strong>实时运行</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Task%20Scheduling-0B726B?style=flat-square" height="27" alt="Task Scheduling" /> <img src="https://img.shields.io/badge/Interrupt%20Handling-0B726B?style=flat-square" height="27" alt="Interrupt Handling" /> <img src="https://img.shields.io/badge/Timeouts-0B726B?style=flat-square" height="27" alt="Timeouts" /></td>
</tr>
<tr>
<td width="23%"><strong>反馈与估计</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Sensor%20Calibration-0B726B?style=flat-square" height="27" alt="Sensor Calibration" /> <img src="https://img.shields.io/badge/Attitude%20Estimation-0B726B?style=flat-square" height="27" alt="Attitude Estimation" /> <img src="https://img.shields.io/badge/Odometry-0B726B?style=flat-square" height="27" alt="Odometry" /></td>
</tr>
<tr>
<td width="23%"><strong>运动控制</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Closed--Loop%20Control-0B726B?style=flat-square" height="27" alt="Closed-Loop Control" /> <img src="https://img.shields.io/badge/Swerve%20Drive-0B726B?style=flat-square" height="27" alt="Swerve Drive" /> <img src="https://img.shields.io/badge/Gimbal%20Stabilization-0B726B?style=flat-square" height="27" alt="Gimbal Stabilization" /></td>
</tr>
<tr>
<td width="23%"><strong>整机协调</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/HFSM-0B726B?style=flat-square" height="27" alt="HFSM" /> <img src="https://img.shields.io/badge/Control%20Handover-0B726B?style=flat-square" height="27" alt="Control Handover" /> <img src="https://img.shields.io/badge/Fault%20Recovery-0B726B?style=flat-square" height="27" alt="Fault Recovery" /></td>
</tr>
<tr>
<td width="23%"><strong>调试与验证</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Hardware%20Bring--up-0B726B?style=flat-square" height="27" alt="Hardware Bring-up" /> <img src="https://img.shields.io/badge/Protocol%20Debugging-0B726B?style=flat-square" height="27" alt="Protocol Debugging" /> <img src="https://img.shields.io/badge/Host%20Tests-0B726B?style=flat-square" height="27" alt="Host Tests" /></td>
</tr>
<tr><td colspan="2" align="left"><h3>🧩 系统集成、视觉与机器人学习</h3></td></tr>
<tr>
<td width="23%"><strong>系统集成</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/ROS%202-345781?style=flat-square&amp;logo=ros&amp;logoColor=white" height="27" alt="ROS 2" /> <img src="https://img.shields.io/badge/Behavior%20Trees-345781?style=flat-square" height="27" alt="Behavior Trees" /> <img src="https://img.shields.io/badge/Raspberry%20Pi-345781?style=flat-square&amp;logo=raspberrypi&amp;logoColor=white" height="27" alt="Raspberry Pi" /></td>
</tr>
<tr>
<td width="23%"><strong>仿真联调</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/MuJoCo-345781?style=flat-square" height="27" alt="MuJoCo" /> <img src="https://img.shields.io/badge/ROS%202%20Actions-345781?style=flat-square" height="27" alt="ROS 2 Actions" /> <img src="https://img.shields.io/badge/Frame%20Transforms-345781?style=flat-square" height="27" alt="Frame Transforms" /></td>
</tr>
<tr>
<td width="23%"><strong>视觉标定</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/OpenCV-345781?style=flat-square&amp;logo=opencv&amp;logoColor=white" height="27" alt="OpenCV" /> <img src="https://img.shields.io/badge/RGB--D-345781?style=flat-square" height="27" alt="RGB-D" /> <img src="https://img.shields.io/badge/Hand%E2%80%93Eye%20Calibration-345781?style=flat-square" height="27" alt="Hand–Eye Calibration" /></td>
</tr>
<tr>
<td width="23%"><strong>模仿学习</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/LeRobot-345781?style=flat-square&amp;logo=huggingface&amp;logoColor=white" height="27" alt="LeRobot" /> <img src="https://img.shields.io/badge/ACT-345781?style=flat-square" height="27" alt="ACT" /> <img src="https://img.shields.io/badge/SmolVLA-345781?style=flat-square" height="27" alt="SmolVLA" /></td>
</tr>
<tr><td colspan="2" align="left"><h3>🛠️ 编程语言与开发工具</h3></td></tr>
<tr>
<td width="23%"><strong>编程语言</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/C-47596F?style=flat-square&amp;logo=c&amp;logoColor=white" height="27" alt="C" /> <img src="https://img.shields.io/badge/C%2B%2B17-47596F?style=flat-square&amp;logo=cplusplus&amp;logoColor=white" height="27" alt="C++17" /> <img src="https://img.shields.io/badge/Python-47596F?style=flat-square&amp;logo=python&amp;logoColor=white" height="27" alt="Python" /></td>
</tr>
<tr>
<td width="23%"><strong>开发环境</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/Linux-47596F?style=flat-square&amp;logo=linux&amp;logoColor=white" height="27" alt="Linux" /> <img src="https://img.shields.io/badge/Ubuntu-47596F?style=flat-square&amp;logo=ubuntu&amp;logoColor=white" height="27" alt="Ubuntu" /> <img src="https://img.shields.io/badge/Bash-47596F?style=flat-square&amp;logo=gnubash&amp;logoColor=white" height="27" alt="Bash" /></td>
</tr>
<tr>
<td width="23%"><strong>构建与协作</strong></td>
<td width="77%"><img src="https://img.shields.io/badge/CMake-47596F?style=flat-square&amp;logo=cmake&amp;logoColor=white" height="27" alt="CMake" /> <img src="https://img.shields.io/badge/Git-47596F?style=flat-square&amp;logo=git&amp;logoColor=white" height="27" alt="Git" /> <img src="https://img.shields.io/badge/GitHub-47596F?style=flat-square&amp;logo=github&amp;logoColor=white" height="27" alt="GitHub" /></td>
</tr>
</table>

<details>
<summary>界面开发经历与 AI 辅助工具</summary>

<p><strong>早期使用过的界面工具</strong></p>
<p><img src="https://img.shields.io/badge/Qt-47596F?style=flat-square&amp;logo=qt&amp;logoColor=white" height="27" alt="Qt" /></p>
<p><strong>AI 生成的界面代码所用技术</strong></p>
<p><img src="https://img.shields.io/badge/TypeScript-47596F?style=flat-square&amp;logo=typescript&amp;logoColor=white" height="27" alt="TypeScript" /> <img src="https://img.shields.io/badge/React-47596F?style=flat-square&amp;logo=react&amp;logoColor=white" height="27" alt="React" /> <img src="https://img.shields.io/badge/Electron-47596F?style=flat-square&amp;logo=electron&amp;logoColor=white" height="27" alt="Electron" /></p>

</details>

## 🌱 AgroTech-SCAU

**项目统筹** · 作为 [AgroTech 智能机械协会](https://github.com/AgroTech-SCAU) 会长层成员，我和各项目负责人一起梳理进度，协调跨组分工和资源，跟进需要各组共同解决的问题。我也维护协会的[项目导航](https://github.com/AgroTech-SCAU/.github/pull/2)与[仓库模板](https://github.com/AgroTech-SCAU/AgroTech-Repository-Template)

**个人开发** · 我曾负责自研串联机械臂控制与动力学平台、番茄采收机器人的控制部分。MCU 方面，我主要做 Atlas 整车控制和三轴云台固件，并维护协会共用的[电机与传感器驱动](https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard)

<details>
<summary>🗃️ 历史项目与学习探索</summary>

- [Renesas-DM-Arm](https://github.com/Kaede-Rei/Renesas-DM-Arm)：早期 MCU 机械臂运动学、CAN 电机控制与状态机实践
- [DM-Arm-MoveIt2](https://github.com/Kaede-Rei/DM-Arm-MoveIt2)：MoveIt 2 接入与机械臂运动规划实验
- [Hand-Eye-GUI-Tools](https://github.com/Kaede-Rei/Hand-Eye-GUI-Tools)：基于 ROS Noetic 的手眼与多相机外参标定工具
- [Modern-Robotics-Curriculum](https://github.com/Kaede-Rei/Modern-Robotics-Curriculum)：AI 辅助整理的个人机器人学学习资料与教学实验

</details>

## 📊 开发活动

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

## 📫 联系我

<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="https://img.shields.io/badge/Website-6366F1?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="https://img.shields.io/badge/AgroTech%20SCAU-0D9488?style=flat-square&amp;logo=github&amp;logoColor=white" alt="AgroTech SCAU" /></a>
</p>

<p align="center"><a href="mailto:kaerei@foxmail.com">备用邮箱：kaerei@foxmail.com</a></p>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=75&amp;section=footer" alt="Profile footer" width="100%" />
