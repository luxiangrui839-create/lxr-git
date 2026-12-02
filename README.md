# lxr 的 MSPM0G3507 循迹小车项目集

基于嘉立创「天猛星 MSPM0G3507」开发板（配套 TB6612 扩展板）的循迹小车系列工程。

## 项目一览

| 项目 | 仓库 | 定位 |
|---|---|---|
| ① 基础循迹小车模板 | [mspm0g3507-line-car](https://github.com/luxiangrui839-create/mspm0g3507-line-car) | 12 路鱼眼灰度 + 循迹 PD / 速度 PI 串级闭环 + OLED 遥测的最小可跑模板，适合作为新工程起点 |
| ② 2026 电赛 H 题 | [2026-h-line-car](https://github.com/luxiangrui839-create/2026-h-line-car) | 含 ICM45686 姿态、任务调度与多套独立参数、陀螺仪转弯，用于比赛任务 |

## ① 基础循迹小车模板 · 模块作用

| 模块 | 文件 | 作用 |
|---|---|---|
| 主程序与调度 | `empty.c` | 5 ms 控制节拍、上电自检、丢线/超时停车保护 |
| 全局参数 | `app_config.h` | 灰度极性、电机/编码器方向、PD 与速度 PI 参数集中配置 |
| 电机驱动 | `motor.c/.h` | TB6612 方向控制 + 20 kHz 双路 PWM 输出 |
| 速度闭环 | `speed_control.c/.h` | 目标 RPM 与编码器实测 RPM 做 PI，输出 PWM，补偿左右轮差异 |
| 编码器测速 | `encoder.c/.h` | A 相双边沿二倍频计数、B 相判向，换算 RPM 与行驶距离 |
| 灰度传感 | `gray_sensor.c/.h` | 解析鱼眼 UART 帧 `#000001100000!`，输出 12 路黑白状态 |
| OLED 遥测 | `oled.c/.h`、`OLED_Font.h` | SSD1306 分页刷新，显示灰度、PWM、目标/实测转速 |
| 硬件配置 | `empty.syscfg`、`targetConfigs/` | SysConfig 引脚/外设/中断/时钟配置与 XDS110 目标配置 |
| 调试文档 | `调试与参数说明.md`、`速度闭环调试说明.md` | 分阶段上电检查、参数范围与串级 PID 调参方法 |

## ② 2026 电赛 H 题 · 新增模块作用

> 基础驱动（电机、编码器、灰度、OLED、SysConfig）与 ① 相同，这里只列新增部分。

| 模块 | 文件 | 作用 |
|---|---|---|
| 任务调度 | `active_task.c/.h`、`task_select.h` | 用 `ACTIVE_TASK_ID` 选择 Task1/2/3，向主程序提供统一接口 |
| 任务实现 | `task1.c/.h`、`task2.c/.h`、`task3.c/.h` | 三套独立任务流程：启动延时、循迹循环、计时与距离停车 |
| 任务参数 | `task1/2/3_config.h`、`task_profile.h` | 各任务独立的 PD / 速度 PI / 限速 / 停车参数与运行状态，互不干扰 |
| 循迹算法 | `line_task.c/.h` | 各任务共用的底层算法：位置误差 → 目标转速 → 距离停车 |
| 姿态传感 | `icm45686.c/.h`、`ICM45686/` | ICM45686 SPI 驱动、零偏校准、角速度积分出相对偏航角（已实现，预留给转弯任务） |
| 原地转弯 | `turn_control.c/.h` | 按目标角度非阻塞原地转向，带超时、取消和到位判断（已实现，预留接入主流程） |
| 步进电机资料 | `ZDT_X42S闭环步进电机使用与调试说明.md` | ZDT X42S 闭环步进电机接线、协议与调试整理（文档，未集成进工程） |
| 任务与赛题说明 | `Task1_Task2使用说明.md`、`tmp/pdfs/` | 任务切换方法、参数试验区说明与 H 题赛题截图 |

## 开发环境

CCS / MSPM0 SDK 2.11.0.07 / SysConfig 1.28.0 / TI Arm Clang 5.1.1 LTS / XDS110（SWD）。引脚与外设请在 `empty.syscfg` 中修改，不要手工编辑 `Debug/` 下由 SysConfig 生成的文件；首次上电请按 `调试与参数说明.md` 分阶段调试，先架空车轮。
