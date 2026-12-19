<!-- visual-profile-v3 -->
<p align="right"><strong>中文</strong> · <a href="README.md">English</a></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=190&amp;section=header&amp;text=Kaede%20Rei&amp;fontSize=48&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;desc=Robotics%20Developer&amp;descSize=18&amp;descAlignY=59&amp;animation=fadeIn" alt="Kaede Rei — Robotics Developer" width="100%" /></p>
<p align="center"><sub>华南农业大学本科生 · AgroTech-SCAU 会长层成员</sub></p>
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

## <img src="assets/profile/profile.svg" alt="" width="23" height="23" align="absmiddle" /> 关于我

我在华南农业大学做农业机器人，主要开发**机械臂控制软件和 MCU 固件**。我为机械臂建立动力学模型、标定参数、调试关节控制，也为移动机器人编写电机驱动和整车控制逻辑

## <img src="assets/profile/featured.svg" alt="" width="23" height="23" align="absmiddle" /> 代表项目

<table width="100%">
<tr>
<td colspan="2" valign="top">
<h3><a href="https://github.com/Kaede-Rei/SerialArm-Core"><img src="assets/profile/arm.svg" alt="" width="19" height="19" align="absmiddle" /> SerialArm-Core</a></h3>
<p><img src="assets/stack/cpp17.svg" alt="C++17" /> <img src="assets/stack/dynamics.svg" alt="Dynamics" /></p>
<p>我用 C++17 和 Pinocchio 开发串联机械臂控制内核，实现重力补偿、阻抗与导纳控制。在 SerialArm Studio 中，我先核对关节映射、辨识动力学参数，再整定控制增益。这套内核也用在茶叶采摘双臂上，为 HX-10HM 主臂提供重力补偿，配合 RM65-B 从臂做遥操作</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core#快速开始">接入指南</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux 下载</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas"><img src="assets/profile/rover.svg" alt="" width="19" height="19" align="absmiddle" /> Atlas</a></h3>
<p><img src="assets/stack/stm32.svg" alt="STM32" /> <img src="assets/stack/swerve-drive.svg" alt="Swerve Drive" /></p>
<p>这是我目前最完整的 MCU 工程。我用 STM32 协调舵轮底盘、五轴机械臂与吸盘，实现遥控、主从遥操作与自主控制之间的切换。比赛任务用 YASMIN 编排，后续比赛我计划继续使用 Atlas</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_control.c">控制逻辑</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Atlas/blob/main/Atlas/chassis_control_code/src/app/app_fsm.c">模式切换</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal"><img src="assets/profile/gimbal.svg" alt="" width="19" height="19" align="absmiddle" /> 三轴增稳云台</a></h3>
<p><img src="assets/stack/stm32h723.svg" alt="STM32H723" /> <img src="assets/stack/imu.svg" alt="IMU" /></p>
<p>我在云台团队中开发 STM32 固件，处理电机上电握手、手动重瞄和三轴增益整定。重新接管时，控制器先检查反馈与机械限位，再按当前朝向恢复增稳</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">姿态估计</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">三轴控制</a></sub></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL"><img src="assets/profile/arm.svg" alt="" width="19" height="19" align="absmiddle" /> Dual-DM-Arm-LeRobot</a></h3>
<p><img src="assets/stack/python.svg" alt="Python" /> <img src="assets/stack/lerobot.svg" alt="LeRobot" /></p>
<p>我把 Dynamixel 主臂和达妙从臂接入 LeRobot，采集单臂和双臂示教数据。录制后，我用脚本平滑轨迹、插值处理数据，再训练和运行 ACT 与 SmolVLA 策略</p>
<p><sub><a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/lerobot_robot_multi_robots">硬件适配</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot/tree/IL-RL/scripts">实验脚本</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard"><img src="assets/profile/chip.svg" alt="" width="19" height="19" align="absmiddle" /> Shared MCU SDK</a></h3>
<p><img src="assets/stack/c.svg" alt="C" /> <picture><source media="(max-width: 480px)" srcset="assets/stack/firmware-architecture-compact.svg" /><img src="assets/stack/firmware-architecture.svg" alt="Firmware Architecture" /></picture></p>
<p>从整车项目里提取公共驱动时，我把板级 I/O、设备协议和应用状态机分开。达妙和大疆电机使用同一套控制接口，驱动层处理各自的报文格式。Longinus 正在尝试接入这套接口，整车验证尚未完成</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">架构说明</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus 接入计划</a></sub></p>
</td>
</tr>
</table>

## <img src="assets/profile/simulation.svg" alt="" width="23" height="23" align="absmiddle" /> 系统集成与巡检仿真

<table width="100%">
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/AT-System-Integration"><img src="assets/profile/integration.svg" alt="" width="16" height="16" align="absmiddle" /> AT-System-Integration</a></strong></p>
<p>我开发 ATIL Robot Studio 的任务运行模块，接入 ROS 2 子系统，用行为树编排动作、用层级状态机管理运行状态。任务取消后，运行模块还会核对设备的停止回执</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">使用指南</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux 下载</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot"><img src="assets/profile/leaf.svg" alt="" width="16" height="16" align="absmiddle" /> Inspection-Robot</a></strong></p>
<p>我负责花草巡检项目，和团队在 ROS 2 与 MuJoCo 中联调协会已有的导航系统、机械臂和腕部相机。我们用 ATIL 完成两站六视角拍摄并验证缺拍检测。在另一组仿真中，我用 SerialArm-Core 测试腕部触柱后的柔顺退让与回正</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">仿真记录</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">柔顺控制</a></sub></p>
</td>
</tr>
</table>

## <img src="assets/profile/map.svg" alt="" width="23" height="23" align="absmiddle" /> 项目地图

| 项目 | 我的分工与贡献 |
| --- | --- |
| <img src="assets/profile/calibration.svg" alt="" width="16" height="16" align="absmiddle" /> [Handeye-Calibration-App](https://github.com/AgroTech-SCAU/Handeye-Calibration-App) | **工具开发** · 接入 ROS 2 相机与机械臂位姿数据，实现求解诊断和独立几何验证 |
| <img src="assets/profile/tomato.svg" alt="" width="16" height="16" align="absmiddle" /> [Tomato-Manipulation](https://github.com/AgroTech-SCAU/Tomato-Manipulation) | **采摘控制负责人** · 调试连续采摘轨迹与夹爪动作，协作开发[仿真目标接口](https://github.com/AgroTech-SCAU/Tomato-Perception/commit/704e880) |
| <img src="assets/profile/tea.svg" alt="" width="16" height="16" align="absmiddle" /> [Tea-Picking-Dual-Arm](https://github.com/AgroTech-SCAU/Tea-Picking-Dual-Arm) | **遥操作模块开发** · 开发 HX-10HM 与 RM65-B 双臂遥操作，处理关节映射、启动条件和主臂反馈 |
| <img src="assets/profile/rover.svg" alt="" width="16" height="16" align="absmiddle" /> [Wheel-Rail-Integrated-Chassis](https://github.com/AgroTech-SCAU/Wheel-Rail-Integrated-Chassis) | **底盘电控协作** · 实现转向电机冷启动归零，修正舵角选择逻辑，减少边界附近的错误反向 |

<details>
<summary><img src="assets/profile/tools.svg" alt="" width="16" height="16" align="absmiddle" /> 辅助工具与设备接口</summary>

- [URDF to DH Studio](https://github.com/Kaede-Rei/URDF-to-DH) · 检查机械臂运动学模型，导出 C99 正运动学代码
- [三指柔性夹爪 SDK](https://github.com/Kaede-Rei/Three-Fingers-Soft-Gripper-SDK) · Linux 与 MCU 控制接口、回零和工作位整定

</details>

## <img src="assets/profile/stack.svg" alt="" width="23" height="23" align="absmiddle" /> 技术栈

<table width="100%">
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/robot-arm-development"><img src="assets/profile/arm.svg" alt="" width="19" height="19" align="absmiddle" /> 机械臂系统开发</a></h3><p>接入一台新机械臂时，我先核对模型关节与电机的对应关系，再用实测数据校正重力模型，最后回放轨迹，检查整臂的跟踪误差</p></td></tr>
<tr>
<td width="23%"><strong>模型计算</strong></td>
<td width="77%"><img src="assets/stack/urdf-xacro.svg" alt="URDF &amp; Xacro" /> <img src="assets/stack/kinematics.svg" alt="Kinematics" /> <img src="assets/stack/rigid-body-dynamics.svg" alt="Rigid Body Dynamics" /></td>
</tr>
<tr>
<td width="23%"><strong>关节接入</strong></td>
<td width="77%"><img src="assets/stack/joint-mapping.svg" alt="Joint Mapping" /> <img src="assets/stack/motor-interfaces.svg" alt="Motor Interfaces" /> <img src="assets/stack/feedback-checks.svg" alt="Feedback Checks" /></td>
</tr>
<tr>
<td width="23%"><strong>辨识与整定</strong></td>
<td width="77%"><img src="assets/stack/parameter-identification.svg" alt="Parameter Identification" /> <img src="assets/stack/gravity-calibration.svg" alt="Gravity Calibration" /> <img src="assets/stack/gain-tuning.svg" alt="Gain Tuning" /></td>
</tr>
<tr>
<td width="23%"><strong>动力学控制</strong></td>
<td width="77%"><img src="assets/stack/gravity-compensation.svg" alt="Gravity Compensation" /> <img src="assets/stack/impedance-control.svg" alt="Impedance Control" /> <img src="assets/stack/admittance-control.svg" alt="Admittance Control" /></td>
</tr>
<tr>
<td width="23%"><strong>规划与执行</strong></td>
<td width="77%"><img src="assets/stack/motion-planning.svg" alt="Motion Planning" /> <img src="assets/stack/trajectory-generation.svg" alt="Trajectory Generation" /> <img src="assets/stack/collision-checking.svg" alt="Collision Checking" /></td>
</tr>
<tr>
<td width="23%"><strong>示教与操作</strong></td>
<td width="77%"><img src="assets/stack/teleoperation.svg" alt="Teleoperation" /> <img src="assets/stack/teaching-playback.svg" alt="Teaching &amp; Playback" /> <img src="assets/stack/gripper-control.svg" alt="Gripper Control" /></td>
</tr>
<tr>
<td width="23%"><strong>软件工具</strong></td>
<td width="77%"><img src="assets/stack/pinocchio.svg" alt="Pinocchio" /> <img src="assets/stack/moveit-2.svg" alt="MoveIt 2" /> <img src="assets/stack/ros2-control.svg" alt="ros2_control" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><a href="https://kaede-rei.github.io/learning-path/electrical-control"><img src="assets/profile/chip.svg" alt="" width="19" height="19" align="absmiddle" /> MCU 固件与嵌入式控制</a></h3><p>我把设备驱动、板级适配和整机任务分开。调试时，从控制指令追到总线报文，再对照传感器反馈，确认执行器实际做了什么</p></td></tr>
<tr>
<td width="23%"><strong>固件架构</strong></td>
<td width="77%"><img src="assets/stack/layered-design.svg" alt="Layered Design" /> <img src="assets/stack/device-abstraction.svg" alt="Device Abstraction" /> <img src="assets/stack/dependency-injection.svg" alt="Dependency Injection" /></td>
</tr>
<tr>
<td width="23%"><strong>板级接入</strong></td>
<td width="77%"><img src="assets/stack/arm.svg" alt="Arm" /> <img src="assets/stack/stm32.svg" alt="STM32" /> <img src="assets/stack/hal.svg" alt="HAL" /></td>
</tr>
<tr>
<td width="23%"><strong>设备驱动</strong></td>
<td width="77%"><img src="assets/stack/motor-drivers.svg" alt="Motor Drivers" /> <img src="assets/stack/imu.svg" alt="IMU" /> <img src="assets/stack/rc-receivers.svg" alt="RC Receivers" /></td>
</tr>
<tr>
<td width="23%"><strong>总线通信</strong></td>
<td width="77%"><img src="assets/stack/can-bus.svg" alt="CAN Bus" /> <img src="assets/stack/uart.svg" alt="UART" /> <img src="assets/stack/spi.svg" alt="SPI" /></td>
</tr>
<tr>
<td width="23%"><strong>实时运行</strong></td>
<td width="77%"><img src="assets/stack/task-scheduling.svg" alt="Task Scheduling" /> <img src="assets/stack/interrupt-handling.svg" alt="Interrupt Handling" /> <img src="assets/stack/timeouts.svg" alt="Timeouts" /></td>
</tr>
<tr>
<td width="23%"><strong>反馈与估计</strong></td>
<td width="77%"><img src="assets/stack/sensor-calibration.svg" alt="Sensor Calibration" /> <img src="assets/stack/attitude-estimation.svg" alt="Attitude Estimation" /> <img src="assets/stack/odometry.svg" alt="Odometry" /></td>
</tr>
<tr>
<td width="23%"><strong>运动控制</strong></td>
<td width="77%"><img src="assets/stack/closed-loop-control.svg" alt="Closed-Loop Control" /> <img src="assets/stack/swerve-drive.svg" alt="Swerve Drive" /> <img src="assets/stack/gimbal-stabilization.svg" alt="Gimbal Stabilization" /></td>
</tr>
<tr>
<td width="23%"><strong>整机协调</strong></td>
<td width="77%"><img src="assets/stack/hfsm.svg" alt="HFSM" /> <img src="assets/stack/control-handover.svg" alt="Control Handover" /> <img src="assets/stack/fault-recovery.svg" alt="Fault Recovery" /></td>
</tr>
<tr>
<td width="23%"><strong>调试与验证</strong></td>
<td width="77%"><img src="assets/stack/hardware-bring-up.svg" alt="Hardware Bring-up" /> <img src="assets/stack/protocol-debugging.svg" alt="Protocol Debugging" /> <img src="assets/stack/host-tests.svg" alt="Host Tests" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><img src="assets/profile/integration.svg" alt="" width="19" height="19" align="absmiddle" /> 系统集成、视觉与机器人学习</h3></td></tr>
<tr>
<td width="23%"><strong>系统集成</strong></td>
<td width="77%"><img src="assets/stack/ros-2.svg" alt="ROS 2" /> <img src="assets/stack/behavior-trees.svg" alt="Behavior Trees" /> <img src="assets/stack/raspberry-pi.svg" alt="Raspberry Pi" /></td>
</tr>
<tr>
<td width="23%"><strong>仿真联调</strong></td>
<td width="77%"><img src="assets/stack/mujoco.svg" alt="MuJoCo" /> <img src="assets/stack/ros-2-actions.svg" alt="ROS 2 Actions" /> <img src="assets/stack/frame-transforms.svg" alt="Frame Transforms" /></td>
</tr>
<tr>
<td width="23%"><strong>视觉标定</strong></td>
<td width="77%"><img src="assets/stack/opencv.svg" alt="OpenCV" /> <img src="assets/stack/rgb-d.svg" alt="RGB-D" /> <img src="assets/stack/hand-eye-calibration.svg" alt="Hand–Eye Calibration" /></td>
</tr>
<tr>
<td width="23%"><strong>模仿学习</strong></td>
<td width="77%"><img src="assets/stack/lerobot.svg" alt="LeRobot" /> <img src="assets/stack/act.svg" alt="ACT" /> <img src="assets/stack/smolvla.svg" alt="SmolVLA" /></td>
</tr>
<tr><td colspan="2" align="left"><h3><img src="assets/profile/tools.svg" alt="" width="19" height="19" align="absmiddle" /> 编程语言与开发工具</h3></td></tr>
<tr>
<td width="23%"><strong>编程语言</strong></td>
<td width="77%"><img src="assets/stack/c.svg" alt="C" /> <img src="assets/stack/cpp17.svg" alt="C++17" /> <img src="assets/stack/python.svg" alt="Python" /></td>
</tr>
<tr>
<td width="23%"><strong>开发环境</strong></td>
<td width="77%"><img src="assets/stack/linux.svg" alt="Linux" /> <img src="assets/stack/ubuntu.svg" alt="Ubuntu" /> <img src="assets/stack/bash.svg" alt="Bash" /></td>
</tr>
<tr>
<td width="23%"><strong>构建与协作</strong></td>
<td width="77%"><img src="assets/stack/cmake.svg" alt="CMake" /> <img src="assets/stack/git.svg" alt="Git" /> <img src="assets/stack/github.svg" alt="GitHub" /></td>
</tr>
</table>

<details>
<summary>界面开发经历与 AI 辅助工具</summary>

<p><strong>早期使用过的界面工具</strong></p>
<p><img src="assets/stack/qt.svg" alt="Qt" /></p>
<p><strong>AI 生成的界面代码所用技术</strong></p>
<p><img src="assets/stack/typescript.svg" alt="TypeScript" /> <img src="assets/stack/react.svg" alt="React" /> <img src="assets/stack/electron.svg" alt="Electron" /></p>

</details>

## <img src="assets/profile/sprout.svg" alt="" width="23" height="23" align="absmiddle" /> AgroTech-SCAU

**项目统筹** · 作为 [AgroTech 智能机械协会](https://github.com/AgroTech-SCAU) 会长层成员，我和各项目负责人一起梳理进度，协调跨组分工和资源，跟进需要各组共同解决的问题。我也维护协会的[项目导航](https://github.com/AgroTech-SCAU/.github/pull/2)与[仓库模板](https://github.com/AgroTech-SCAU/AgroTech-Repository-Template)

**个人开发** · 我曾负责自研串联机械臂控制与动力学平台、番茄采收机器人的控制部分。MCU 方面，我主要做 Atlas 整车控制和三轴云台固件，并维护协会共用的[电机与传感器驱动](https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard)

<details>
<summary><img src="assets/profile/archive.svg" alt="" width="16" height="16" align="absmiddle" /> 历史项目与学习探索</summary>

- [Renesas-DM-Arm](https://github.com/Kaede-Rei/Renesas-DM-Arm)：早期 MCU 机械臂运动学、CAN 电机控制与状态机实践
- [DM-Arm-MoveIt2](https://github.com/Kaede-Rei/DM-Arm-MoveIt2)：MoveIt 2 接入与机械臂运动规划实验
- [Hand-Eye-GUI-Tools](https://github.com/Kaede-Rei/Hand-Eye-GUI-Tools)：基于 ROS Noetic 的手眼与多相机外参标定工具
- [Modern-Robotics-Curriculum](https://github.com/Kaede-Rei/Modern-Robotics-Curriculum)：AI 辅助整理的个人机器人学学习资料与教学实验

</details>

## <img src="assets/profile/activity.svg" alt="" width="23" height="23" align="absmiddle" /> 开发活动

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

## <img src="assets/profile/mail.svg" alt="" width="23" height="23" align="absmiddle" /> 联系我

<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="assets/stack/website.svg" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="assets/stack/gmail.svg" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="assets/stack/agrotech-scau.svg" alt="AgroTech SCAU" /></a>
</p>

<p align="center"><a href="mailto:kaerei@foxmail.com">备用邮箱：kaerei@foxmail.com</a></p>

<img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=75&amp;section=footer" alt="Profile footer" width="100%" />
