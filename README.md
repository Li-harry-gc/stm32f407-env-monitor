# STM32F407 多传感器环境监测显示系统

基于 STM32F407ZGT6 的环境监测终端：DHT11 采集温湿度、BH1750 采集光照，OLED 实时显示，按键切换 4 种界面。嵌入式设计大赛参赛作品，获**省级三等奖**。

## 演示

![硬件连接](连接效果.jpg)

![显示效果](显示效果.jpg)

- [竞赛设计与测试报告](嵌入式大赛报告.docx)

## 功能

- 温湿度采集：DHT11（单总线），带读取结果校验
- 光照采集：BH1750（I2C），输出 lux
- OLED 显示：I2C 接口，支持 4 种界面
- 按键切换（KEY0 / PE4）：综合信息 → 大字号温度 → 大字号湿度 → 光照 lux
- DHT11 读取失败时显示 `DHT11 Error!` / `Check Sensor`，不阻塞主循环
- 按键 100 ms 消抖，模式切换后立即重绘

## 硬件

| 模块 | 说明 |
| --- | --- |
| MCU | STM32F407ZGT6，168 MHz |
| 温湿度 | DHT11 |
| 光照 | BH1750（I2C1） |
| 显示 | OLED（I2C1） |
| 按键 | KEY0（PE4） |
| 计时 | TIM6（微秒级延时，供传感器时序使用） |

## 软件结构

```
Core/Inc/    dht11.h  bh1750.h  oled.h  oled_font.h  gpio.h  i2c.h  tim.h  main.h
Core/Src/    dht11.c  bh1750.c  oled.c  gpio.c  i2c.c  tim.c  main.c
MDK-ARM/     Keil 工程
jingsai2.ioc STM32CubeMX 工程
嵌入式大赛报告.docx  设计与测试报告
*.jpg        硬件连接与显示效果
```

## 实现要点

- 主循环每轮读取一次传感器并刷新 OLED，随后轮询按键约 2 s
- I2C1 总线上同时挂载 OLED 与 BH1750
- 数值显示使用自定义 `FloatToStr` 格式化为 `xx.y`，避开 `sprintf("%f")` 在部分嵌入式环境下卡死的问题
- 4 种界面分别展示综合信息、大字号温度、大字号湿度、光照 lux
- DHT11 通信失败时给出明确错误提示，界面不会卡死

## 运行

1. 用 Keil 打开 `MDK-ARM` 工程，编译并下载；或用 CubeMX 打开 `jingsai2.ioc`
2. 按 `Core/Inc` 中的引脚与 I2C 配置连接 DHT11、BH1750、OLED 和按键
3. 上电后 OLED 显示初始化信息，随后进入综合信息界面；按 KEY0 循环切换界面

## 结果

- 温湿度与光照数据实时显示，4 种界面切换正常
- 获嵌入式设计大赛省级三等奖

## 说明

- 引脚与 I2C 参数以 `jingsai2.ioc` 和 `Core/Inc/*.h` 为准。
- 本仓库为竞赛工程，保留完整工程与报告。

作者：李浩仡
