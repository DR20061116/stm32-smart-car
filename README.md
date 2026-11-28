# 🔥 STM32F103 蓝牙循迹避障智能小车

**STM32F103 Bluetooth Line-Tracking & Obstacle-Avoidance Smart Car**

![MCU](https://img.shields.io/badge/MCU-STM32F103C8T6-blue)
![IDE](https://img.shields.io/badge/IDE-Keil%20MDK%205-orange)
![Driver](https://img.shields.io/badge/Motor-TB6612-green)
![License](https://img.shields.io/badge/License-MIT-yellow)

基于 STM32F103C8T6 的蓝牙遥控智能小车：8 路灰度循迹 + 位置式 PID、HC-SR04 超声波避障、SG90 云台扫描、TB6612 双电机驱动、0.96 寸 OLED 实时调试。仓库包含初版、最新版、PID 大弯版三套可直接打开的 Keil 工程。

![演示](media/demo.gif)

> 完整演示视频见 [Releases](https://github.com/DR20061116/stm32-smart-car/releases)（Bilibili 链接待补）。

## 功能

- **PID 循迹**：8 路灰度传感器加权求偏差，位置式 PID + 一阶滤波，适合大弯道
- **超声波避障**：HC-SR04 检测前方障碍，SG90 云台左右扫描后决策转向
- **蓝牙遥控**：JDY-31 / HC-05 兼容，单字节指令控制前进、后退、转向、模式切换
- **OLED 调试**：实时显示当前指令、前方距离、循迹偏差
- **三版固件**：从基础版到 PID 大弯版，方便对照学习
- **开箱即用**：每版都保留 `prebuilt/firmware.hex`，没有 Keil 也能先烧录验证

## 硬件清单

| 器件 | 型号/参数 | 数量 | 说明 |
|---|---|---|---|
| 主控 | STM32F103C8T6 最小系统板 | 1 | 72 MHz，标准库 |
| 电机驱动 | TB6612FNG | 1 | 双路直流电机，5 kHz PWM |
| 超声波 | HC-SR04 | 1 | 5 V 供电，ECHO 建议分压到 3.3 V |
| 云台舵机 | SG90 / MG90S | 1 | 带动超声波左右扫描 |
| 循迹模块 | 8 路灰度传感器 | 1 | 低电平检测到黑线 |
| 显示 | 0.96" OLED SSD1306 | 1 | I²C，地址 0x78 |
| 蓝牙 | JDY-31 或 HC-05 | 1 | 默认 9600 8N1 |
| 电源 | 7.4 V 锂电池 + 5 V 降压 | 1 | 电机与主控共地 |

## 接线表

| 模块 | 信号 | STM32 引脚 | 备注 |
|---|---|---|---|
| HC-SR04 | TRIG | PA4 | 推挽输出 |
| HC-SR04 | ECHO | PA5 | 下拉输入，5 V 需分压 |
| TB6612 | PWMA | PA6 | TIM3_CH1，5 kHz |
| TB6612 | PWMB | PA7 | TIM3_CH2，5 kHz |
| TB6612 | AIN1 / AIN2 | PB5 / PB6 | 左电机方向 |
| TB6612 | BIN1 / BIN2 | PB7 / PB8 | 右电机方向 |
| OLED | SCL | PA11 | 开漏输出 |
| OLED | SDA | PA12 | 开漏输出 |
| SG90 | PWM | PA0 | TIM2_CH1，50 Hz |
| 8 路循迹 | OUT1–OUT8 | PA1, PA2, PB0, PB1, PB10, PB11, PB14, PB15 | 低电平有效 |
| 蓝牙 | TX → PA10 | PA10 | USART1_RX |
| 蓝牙 | RX ← PA9 | PA9 | USART1_TX |
| 电源 | GND | GND | 所有模块共地 |

## 蓝牙指令

| 指令 | 功能 |
|---|---|
| `0x00` | 停止 |
| `0x01` | 前进 |
| `0x02` | 后退 |
| `0x03` | 左转 |
| `0x04` | 右转 |
| `0x05` | 超声波避障模式 |
| `0x06` | PID 循迹模式 |

> `02-latest` 还包含 `0x07`–`0x14` 的差速微调指令，具体见 `User/main.c`；`03-pid` 精简为上表指令。

## 三版固件

| 目录 | 说明 |
|---|---|
| `firmware/01-original` | 初版：基础循迹、避障、蓝牙遥控，OLED 显示简单 |
| `firmware/02-latest` | 最新版：优化 OLED 调试信息，增加多档差速指令 |
| `firmware/03-pid` | PID 大弯版：8 路加权误差 + 位置式 PID（KP=200、KI=5、KD=400，滤波系数 0.25），适合大弯道高速循迹 |

## 编译与烧录

1. 安装 Keil MDK 5，并安装 STM32F1xx Device Pack。
2. 打开 `firmware/03-pid/Project.uvprojx`（其他版本同理）。
3. 选择目标 `STM32F103C8`，编译（F7）。
4. 使用 ST-Link 下载；或直接烧录 `firmware/03-pid/prebuilt/firmware.hex`。
5. 蓝牙模块波特率设为 **9600**，手机蓝牙串口 App 发送单字节指令。

## 目录结构

```
stm32-smart-car/
├── firmware/
│   ├── 01-original/        # 初版工程
│   ├── 02-latest/          # 最新版工程
│   └── 03-pid/             # PID 大弯版工程
├── docs/                   # 作品设计书（DOCX + PDF）
├── media/                  # 演示 GIF、视频截图
└── README.md
```

## 常见问题

- **电机转向反了**：交换该电机两根线，或对调 `AIN1/AIN2`、`BIN1/BIN2`。
- **循迹左右抖**：降低 `KP`、增大 `FILTER_COEF` 的平滑程度，或把传感器抬高 2–3 mm。
- **蓝牙无响应**：确认波特率 9600、TX/RX 交叉连接、JDY-31 已配对。
- **OLED 不亮**：检查 PA11/PA12 上拉与 I²C 地址 0x78。
- **PID 调参**：先调 `KP` 让车能回线，再加 `KD` 抑制过冲，最后小幅加 `KI`。

## English Summary

A STM32F103C8T6-based Bluetooth smart car featuring 8-channel line tracking with positional PID, HC-SR04 obstacle avoidance with a pan servo, TB6612 motor driver, and an SSD1306 OLED for live debugging. Three Keil projects are included (basic, latest, PID high-speed curve version), each with a prebuilt HEX.

## 致谢

- 工程模板参考自 **江协科技** 的 STM32 教学代码，硬件与业务逻辑在此基础上修改。
- 蓝牙模块使用 JDY-31，兼容 HC-05 指令格式。

## License

MIT License，版权归 段睿（DR20061116）所有；第三方模板与库保留其原始许可。
