# WS63 南向感知节点关键固件代码

本目录存放从 WS63 SDK（D:\ws63）中提取的与本作品相关的关键固件源码，仅作为开源展示用途，不可直接编译。

## 目录结构

```
ws63-firmware/
├── application_entry/         # 应用主入口（main.c、时钟初始化、复位向量）
├── sensors/                   # 传感器 BSP 驱动
│   ├── sht20/                 # 温湿度传感器驱动（I2C）
│   └── rgb_aw2013/            # RGB 指示灯驱动（AW2013）
├── peripheral/                # 外设驱动示例
│   ├── led_gpio/              # GPIO 控制 LED
│   ├── i2c/                   # I2C 主从模式示例
│   ├── pwm/                   # PWM 输出示例
│   └── uart/                  # UART 串口通信示例
├── communication/             # 无线通信示例
│   ├── wifi_sta/              # Wi-Fi STA 模式连接
│   ├── wifi_tcp/              # Wi-Fi TCP 数据通信
│   ├── sle_server/            # 星闪 SLE 服务端
│   └── sle_client/            # 星闪 SLE 客户端
├── kernel/                    # 内核任务调度
│   └── task_scheduling/       # 多任务分时调度示例
├── include/                   # 公共头文件
│   ├── driver/                # 硬件驱动头文件（GPIO/I2C/SPI/PWM/UART...）
│   └── osal/                  # OSAL 操作系统抽象层头文件
└── reference_smarthome/       # 参考综合示例（智能家居多传感器联动）
```

## 与本作品的对应关系

| 本作品功能 | 对应代码目录 |
|-----------|------------|
| 温湿度采集 | `sensors/sht20/` |
| RGB 状态指示 | `sensors/rgb_aw2013/` |
| 蜂鸣器/LED 驱动 | `peripheral/pwm/`、`peripheral/led_gpio/` |
| 调试串口日志 | `peripheral/uart/` |
| Wi-Fi 数据上报 | `communication/wifi_sta/`、`communication/wifi_tcp/` |
| 星闪 SLE 通信（预留） | `communication/sle_server/`、`communication/sle_client/` |
| 多任务调度 | `kernel/task_scheduling/` |
| 芯片启动入口 | `application_entry/` |

## 说明

- 完整 SDK 基于 CMake 构建系统，本目录仅提取关键源文件用于开源展示
- 完整 WS63 SDK 请参考海思官方文档
- 固件基于 OpenHarmony 轻量系统内核（LiteOS）开发
