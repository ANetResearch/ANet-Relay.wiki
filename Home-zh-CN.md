<img src="https://raw.githubusercontent.com/ANetResearch/ANet-Relay/main/docs/media/readme/banner.jpg" alt="ANet Relay" width="100%" />

# ANet Relay 中文指南

ANet Relay 是面向局域网小型无人机编队的桌面地面站，为“人与 Agent 一起飞”的团队而设计。操作员可以随时用手柄或键盘接管任意一架飞机，其余飞机由 Agent、大模型和机载程序驾驶；操作员松手后，控制权交回原来的 Agent。内置的刚体仿真、碰撞体积、局域网竞技场和排行榜，让整个流程无需硬件即可运行。

当前版本：**0.5.4** · [下载](https://github.com/ANetResearch/ANet-Relay/releases/latest) · [更新日志](https://github.com/ANetResearch/ANet-Relay/blob/main/CHANGELOG.md) · [English](Home)

## 快速开始

1. 启动 ANet Relay，点击机队栏底部的 **添加模拟机**。
2. 按 **P** 接管（DualSense 长按 Options），在检查器 **控制** 页解锁，**R** 加油门，**W A S D** 飞行，再按 **P** 释放。
3. 打开 **Copilot**（`Ctrl+J` / `⌘J`），在 **设置 → Copilot** 填好接口与密钥，然后说：

   > 开一场 6 机混战，4 架开火、2 架撞击。

## 0.5.4 要点

| 能力 | 说明 |
|---|---|
| 固件孪生 | 安装包内置官方 ArduCopter（4.3.8 至 4.7.2）与 PX4（1.14.4 至 1.17.0）SITL 固件：识别真机固件与版本、抓取参数生成孪生配置、一键启动孪生，真实固件在 Relay 的物理中锁步飞行；固件端口只绑本机回环（[固件孪生与硬件在环](Firmware-Twins-and-HITL)） |
| 硬件在环（PX4） | USB 串口连接 PX4 飞控：完整备份参数，只改 `SYS_HITL` 与 `SYS_AUTOSTART`，以 Relay 的物理驱动真实飞控（电机由固件锁死），结束后写回、重启并逐项核对；Relay 中途退出时下次连接自动恢复 |
| USB 串口链路 | 连接对话框新增“USB 串口”：列出可用串口（飞控优先），波特率自动识别，拔出后自动重连 |
| 物理与特技 | 机型预设 `micro-120` / `small-250` / `large-450`；刚体触地，坠毁后弹跳、翻滚并停在最终姿态；快速模拟新增特技模式（可翻滚、倒飞），时间轴可选“特技” |
| 复位模拟机 | 检查器、机队卡片菜单、命令面板与坠毁提示均可复位；手柄长按 Circle 也可复位已坠毁的模拟机 |

## 0.5.3 要点

| 能力 | 说明 |
|---|---|
| 时间轴序列 | 控制页“时间轴序列”在舞台下方打开时间轴：油门、俯仰、横滚、偏航四条轨道，由操作块组成；最上方一行画出每个变化时刻两个摇杆的位置，侧栏两个摇杆面板可直接拖动设置光标处的杆位。上下拖动改杆量，拖右边缘改时长，方向键微调；全局微调在飞行中实时生效；可录制手柄飞行；以 `.ars` 文件导入导出，真机与模拟机通用 |
| 模拟机重心与水平误差 | 机体新增“定高下同样生效”与“每次解锁的随机水平误差”：定高时模拟机也会像真机一样倾斜和漂移，可先在模拟中调好时间轴再上真机 |
| 真机解锁修复 | 飞控只有看到飞手输入才会在 STABILIZE / ALT_HOLD 下解锁；程序上锁期间改为发送零油门杆量，`POST /arm` 在无杆量时先补发，实验室部署因此可以解锁真机 |

## 0.5.2 要点

| 能力 | 说明 |
|---|---|
| 实验室一键试飞 | 运行页“解锁并启动”：部署后以 STABILIZE 解锁，程序立即飞行，在地面停止时自动上锁；飞行中部署新版本直接接管；新内置程序 `takeoff_hover_land`（起飞、悬停、降落，油门全部可实时调） |
| 动作序列油门 | 控制页序列下方“油门”面板：起飞爬升与悬停保持两个杆量，运行中拖动立即生效，并显示高度、爬升率、油门杆与电机输出 |
| Copilot 全部允许 | 审批卡片或设置中开启后，真机命令不再逐条询问，仍逐条记录；标题栏红框标记可一键关闭 |
| Copilot 排版与复制 | 表格、列表、代码块等按 Markdown 渲染；对话可选择复制，右键菜单复制粘贴，回复、表格、代码块均有复制按钮 |

## 0.5.1 要点

| 能力 | 说明 |
|---|---|
| Copilot 运行轨迹 | 每条消息下方一架红色像素飞机，运行时显示阶段与计时；点开查看每次模型调用的思考、回复、tokens 与结束原因，以及每个工具的参数与结果 |
| 推理模型 | 设置 → Copilot 新增“思考”与“最大输出 tokens”（缺省 16384）；DeepSeek V4 等模型不再因思考耗尽输出而无声结束 |
| 自定义对抗 | `entrants` 逐机设定角色（含不开火的 `pilot`）、程序、队伍与位置源；新内置程序 `figure8_evader` |

## 0.5.0 要点

| 能力 | 说明 |
|---|---|
| 六自由度旋翼物理 | 刚体 + 四旋翼，参照 Gazebo MulticopterMotorModel（转速一阶滞后、推力 `k_f ω²`、反扭矩、旋翼阻力、滚转力矩）；模拟飞控为角度环 → 角速度环 → 混控 |
| 碰撞体积 | 飞机为 0.15 m 球体，圆环为 0.03 m 管径实体圆环；250 Hz 扫掠检测；相对速度 ≥ 2 m/s 双方坠毁，低于则弹开 |
| 狗斗场景 | 一句话或一次调用开局：开火手跑 `hunter_medium`，撞击手跑 `rammer`，全部只用摇杆级控制 |
| 局域网排行榜 | 击落、存活时长、命中率、撞击四个榜单；比赛在所有终端同步开始与结束；跨机碰撞由双方核验 |
| 体素特效 | 亮红体素曳光弹（落地消失）、白热核心 → 红 → 灰的爆炸、碰撞火花、地面尘环、近距离镜头震动 |

## 中文文档

- [Agent API（中文）](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/agent-api.zh-CN.md)
- [机载程序（中文）](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/programs.zh-CN.md)
- [仿真说明与 PX4 / ArduPilot SITL 接入（中文）](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/simulation.zh-CN.md)
- [硬件指南](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/hardware.zh-CN.md) · [飞行调参指南](https://github.com/ANetResearch/ANet-Relay/blob/main/docs/flight-tuning.zh-CN.md)
- [设计文档](https://github.com/ANetResearch/ANet-Relay/tree/main/docs/design)

其余 Wiki 页面为英文，覆盖安装、操控、真机接入、仿真物理、碰撞、竞技场、狗斗与排行榜、机载程序、Lab、Agent API、MCP、Copilot、排障与常见问题。
