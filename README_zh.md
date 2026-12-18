<!-- visual-profile-v3 -->
<p align="right"><strong>中文</strong> · <a href="README.md">English</a></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0%3A0F172A%2C55%3A6D28D9%2C100%3A0D9488&amp;height=190&amp;section=header&amp;text=Kaede%20Rei&amp;fontSize=48&amp;fontColor=FFFFFF&amp;fontAlignY=37&amp;desc=Robotics%20Developer&amp;descSize=18&amp;descAlignY=59&amp;animation=fadeIn" alt="Kaede Rei — Robotics Developer" width="100%" /></p>
<p align="center">
  <img src="https://img.shields.io/badge/Robotic%20Arms-7C3AED?style=for-the-badge" alt="Robotic Arms" />
  <img src="https://img.shields.io/badge/Embedded%20Software-0D9488?style=for-the-badge" alt="Embedded Software" />
  <img src="https://img.shields.io/badge/System%20Integration-2563EB?style=for-the-badge" alt="System Integration" />
</p>
<p align="center"><strong>🤖 机器人开发者</strong><br />🎓 华南农业大学本科生 &nbsp; · &nbsp; 🌱 AgroTech-SCAU 主要负责人之一</p>
<p align="center">
  <a href="https://kaede-rei.github.io/"><img src="https://img.shields.io/badge/Website-6366F1?style=flat-square&amp;logo=githubpages&amp;logoColor=white" alt="Website" /></a>
  <a href="mailto:kaerei86@gmail.com"><img src="https://img.shields.io/badge/Gmail-EA4335?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Gmail" /></a>
  <a href="https://github.com/AgroTech-SCAU"><img src="https://img.shields.io/badge/AgroTech%20SCAU-0D9488?style=flat-square&amp;logo=github&amp;logoColor=white" alt="AgroTech SCAU" /></a>
</p>

## 👋 关于我

我在华南农业大学做农业机器人，主要开发机械臂控制软件、嵌入式固件和整机集成工具。把控制器移植到下一台机器人时，我希望能沿用已有算法，也能清楚地知道哪些参数需要重新标定

## 🚀 代表项目

<table width="100%">
<tr>
<td width="50%" valign="top">
<h3><a href="https://github.com/Kaede-Rei/SerialArm-Core">🦾 SerialArm-Core</a></h3>
<p><img src="https://img.shields.io/badge/C%2B%2B17-00599C?style=flat-square" alt="C++17" /> <img src="https://img.shields.io/badge/Dynamics-7C3AED?style=flat-square" alt="Dynamics" /></p>
<p>我为串联机械臂开发的 C++17 控制内核，提供刚体动力学、重力补偿、阻抗与导纳控制。在 SerialArm Studio 中可以核对关节映射、辨识动力学参数并整定增益</p>
<p><sub><a href="https://github.com/Kaede-Rei/SerialArm-Core#快速开始">接入指南</a> &nbsp;·&nbsp; <a href="https://github.com/Kaede-Rei/SerialArm-Core/releases/latest">Linux 下载</a></sub></p>
</td>
<td width="50%" valign="top">
<h3><a href="https://github.com/AgroTech-SCAU/AT-System-Integration">🧩 AT-System-Integration</a></h3>
<p><img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square" alt="ROS 2" /> <img src="https://img.shields.io/badge/Behavior%20Trees-2563EB?style=flat-square" alt="Behavior Trees" /></p>
<p>我开发 ATIL Robot Studio 来协调 ROS 2 子系统。行为树编排动作，层级状态机管理运行状态，每次运行后都能回看各步骤的反馈、照片和诊断记录</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/AT-System-Integration/blob/main/docs/interactive-guide.md">使用指南</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/AT-System-Integration/releases/latest">Linux 下载</a></sub></p>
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
<p>我正在完善三轴增稳控制，用 Mahony 算法从 BMI088 数据估计姿态，结合编码器反馈计算各轴修正量。手动重瞄后，控制器检查电机反馈与机械限位，按当前朝向恢复增稳</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/service/attitude.c">姿态估计</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Three-Axis-Stabilized-Gimbal/blob/main/src/domain/gimbal_control.c">三轴控制</a></sub></p>
</td>
</tr>
</table>

## 🔬 近期探索与公共模块

<table width="100%">
<tr>
<th width="50%">巡检仿真 · 持续开发中</th>
<th width="50%">公共基础设施 · MCU</th>
</tr>
<tr>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Inspection-Robot">🌿 Inspection-Robot</a></strong></p>
<p>我负责协会的花草巡检项目，在 ROS 2 和 MuJoCo 中联调整机。我们用 ATIL 完成两站六视角拍摄，并验证缺拍检测。另一组仿真中，我用 SerialArm-Core 让腕部触柱后退让，越过柱边再回正拍照</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Inspection-Robot/blob/main/docs/report.md">仿真记录</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Inspection-Robot/pull/3">柔顺控制</a></sub></p>
</td>
<td width="50%" valign="top">
<p><strong><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard">⚙️ Embedded Control SDK</a></strong></p>
<p>我把电机、遥控器和 IMU 驱动整理成协会共用的模块，各项目负责板级适配、机械安装参数和控制逻辑。在 Longinus 中，我尝试让 Atlas 的部分底盘代码接入公共 SDK，这项改进尚未完成</p>
<p><sub><a href="https://github.com/AgroTech-SCAU/Embedded-Electronic-Control-Standard/blob/main/docs/architecture.md">架构说明</a> &nbsp;·&nbsp; <a href="https://github.com/AgroTech-SCAU/Competition-Robot-2026-Longinus/blob/main/docs/plan.md">Longinus 接入计划</a></sub></p>
</td>
</tr>
</table>

## 🗺️ 项目地图

| 项目 | 方向与主要工作 |
| --- | --- |
| 📐 [Handeye-Calibration-App](https://github.com/AgroTech-SCAU/Handeye-Calibration-App) | 同步采集相机与机械臂数据，诊断求解结果并独立验证手眼外参 |
| 🍅 [Tomato-Manipulation](https://github.com/AgroTech-SCAU/Tomato-Manipulation) | 在 MoveIt 2 和 MuJoCo 中调试连续采摘轨迹与夹爪接触，接入 RGB-D 数据和规划场景 |
| 🧠 [Dual-DM-Arm-LeRobot](https://github.com/Kaede-Rei/Dual-DM-Arm-LeRobot) | 双臂遥操作、示范采集、LeRobot 硬件适配与模仿学习策略部署实验 |
| 🍃 [Tea-Picking-Dual-Arm](https://github.com/AgroTech-SCAU/Tea-Picking-Dual-Arm) | HX-10HM 与 RM65-B 主从遥操作，包含关节映射、归零和重力补偿 |
| ⚙️ [Wheel-Rail-Integrated-Chassis](https://github.com/AgroTech-SCAU/Wheel-Rail-Integrated-Chassis) | STM32H723 四舵轮底盘控制，改进舵角选择逻辑，减少边界附近的错误反向 |

<details>
<summary>🛠️ 辅助工具与设备接口</summary>

- [URDF to DH Studio](https://github.com/Kaede-Rei/URDF-to-DH) · 检查机械臂运动学模型，导出 C99 正运动学代码
- [三指柔性夹爪 SDK](https://github.com/Kaede-Rei/Three-Fingers-Soft-Gripper-SDK) · Linux 与 MCU 控制接口、回零和工作位整定

</details>

## 🧰 技术栈

<p align="center"><strong>编程语言与桌面开发</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/C-425675?style=for-the-badge&amp;logo=c&amp;logoColor=white" height="30" alt="C" />
  <img src="https://img.shields.io/badge/C%2B%2B17-075BA4?style=for-the-badge&amp;logo=cplusplus&amp;logoColor=white" height="30" alt="C++17" />
  <img src="https://img.shields.io/badge/TypeScript-2563BE?style=for-the-badge&amp;logo=typescript&amp;logoColor=white" height="30" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Python-326BA2?style=for-the-badge&amp;logo=python&amp;logoColor=white" height="30" alt="Python" />
  <img src="https://img.shields.io/badge/React-125E84?style=for-the-badge&amp;logo=react&amp;logoColor=white" height="30" alt="React" />
  <img src="https://img.shields.io/badge/Electron-204B68?style=for-the-badge&amp;logo=electron&amp;logoColor=white" height="30" alt="Electron" />
</p>

<p align="center"><strong>机器人与仿真</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/ROS%202-312E81?style=for-the-badge&amp;logo=ros&amp;logoColor=white" height="30" alt="ROS 2" />
  <img src="https://img.shields.io/badge/MoveIt%202-5037AA?style=for-the-badge" height="30" alt="MoveIt 2" />
  <img src="https://img.shields.io/badge/Pinocchio-6835B4?style=for-the-badge" height="30" alt="Pinocchio" />
  <img src="https://img.shields.io/badge/ros2__control-6341C3?style=for-the-badge" height="30" alt="ros2_control" />
  <img src="https://img.shields.io/badge/Nav2-7242CA?style=for-the-badge" height="30" alt="Nav2" />
  <img src="https://img.shields.io/badge/MuJoCo-513195?style=for-the-badge" height="30" alt="MuJoCo" />
</p>

<p align="center"><strong>嵌入式系统</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/STM32-04385E?style=for-the-badge&amp;logo=stmicroelectronics&amp;logoColor=white" height="30" alt="STM32" />
  <img src="https://img.shields.io/badge/Arm-0E6378?style=for-the-badge&amp;logo=arm&amp;logoColor=white" height="30" alt="Arm" />
  <img src="https://img.shields.io/badge/CAN%20Bus-0B766E?style=for-the-badge" height="30" alt="CAN Bus" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi-076A73?style=for-the-badge&amp;logo=raspberrypi&amp;logoColor=white" height="30" alt="Raspberry Pi" />
  <img src="https://img.shields.io/badge/UART-0D6C63?style=for-the-badge" height="30" alt="UART" />
  <img src="https://img.shields.io/badge/SPI-115E59?style=for-the-badge" height="30" alt="SPI" />
</p>

<p align="center"><strong>视觉与机器人学习</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/OpenCV-5145AD?style=for-the-badge&amp;logo=opencv&amp;logoColor=white" height="30" alt="OpenCV" />
  <img src="https://img.shields.io/badge/RGB--D-5242A3?style=for-the-badge" height="30" alt="RGB-D" />
  <img src="https://img.shields.io/badge/Hand%E2%80%93Eye-463B96?style=for-the-badge" height="30" alt="Hand–Eye" />
  <img src="https://img.shields.io/badge/LeRobot-7841AA?style=for-the-badge&amp;logo=huggingface&amp;logoColor=white" height="30" alt="LeRobot" />
  <img src="https://img.shields.io/badge/ACT-713295?style=for-the-badge" height="30" alt="ACT" />
  <img src="https://img.shields.io/badge/SmolVLA-603284?style=for-the-badge" height="30" alt="SmolVLA" />
</p>

<p align="center"><strong>开发环境与工具</strong></p>
<p align="center">
  <img src="https://img.shields.io/badge/Linux-253550?style=for-the-badge&amp;logo=linux&amp;logoColor=white" height="30" alt="Linux" />
  <img src="https://img.shields.io/badge/Ubuntu-334566?style=for-the-badge&amp;logo=ubuntu&amp;logoColor=white" height="30" alt="Ubuntu" />
  <img src="https://img.shields.io/badge/Bash-395272?style=for-the-badge&amp;logo=gnubash&amp;logoColor=white" height="30" alt="Bash" />
  <img src="https://img.shields.io/badge/CMake-27557D?style=for-the-badge&amp;logo=cmake&amp;logoColor=white" height="30" alt="CMake" />
  <img src="https://img.shields.io/badge/Git-2F4965?style=for-the-badge&amp;logo=git&amp;logoColor=white" height="30" alt="Git" />
  <img src="https://img.shields.io/badge/GitHub-1E293B?style=for-the-badge&amp;logo=github&amp;logoColor=white" height="30" alt="GitHub" />
</p>

## 🌱 AgroTech-SCAU

作为[协会](https://github.com/AgroTech-SCAU)主要负责人之一，我参与项目开发和整机联调，也和各项目负责人一起确定模块接口、测试方法与交付内容

在[手持扫描仪项目](https://github.com/AgroTech-SCAU/Handheld-scanner/pull/8)中，我把硬件同步和基础平台搭建列为当前目标，单独列出可以并行验证的建图工作。我也维护协会的[公开项目导航](https://github.com/AgroTech-SCAU/.github/pull/2)，整理工程文档与学习资料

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
