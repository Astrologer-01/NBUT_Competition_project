# 三点式蓝牙遥控小车 · NBUT Competition Project

> 后轮双 TT 马达差速驱动、前万向轮被动转向的三点式底盘小车，通过蓝牙串口接收单字节指令完成前进 / 后退 / 转向 / 调速，配套自绘 PCB、3D 打印车体与完整 BOM。

| 项目 | 说明 |
|---|---|
| 主控 | STM32F103C8T6（立创开发板 `LCKFB-DKX-STM32F103C8T6`，72 MHz，64 KB Flash / 20 KB RAM） |
| 底盘形式 | 三点式：后轴两轮独立驱动 + 前万向轮被动支撑 |
| 驱动方式 | 双路 PWM 差速驱动（开环，无编码器） |
| 通信 | 蓝牙串口（USART1，9600 8N1，单字节指令） |
| 开发工具 | STM32CubeMX 6.x + Keil MDK 5.x |
| 硬件设计 | 立创 EDA 专业版（原理图 + PCB + Gerber + BOM） |
| 机械设计 | SolidWorks（.SLDPRT / .STEP / .SLDDRW） |

---

## 1. 项目背景

本项目为宁波工程学院（NBUT）竞赛参赛作品。整车采用**三点式布局**：后轴左右各一个 TT 减速马达独立驱动，前部一个万向轮仅作被动支撑与随动转向。由于前轮不参与驱动与转向，车辆的所有运动——直线、转向、原地旋转——**完全由后两轮的转速差实现**，属于典型的差速驱动（Differential Drive）。

选择三点式而非四轮结构的理由：

- 结构简单、零件少，两个电机即可实现全向运动（含原地转向）；
- 万向轮被动随动，不需要转向舵机，降低了控制复杂度和成本；
- 后轴承载驱动轮，抓地力集中在驱动轮上，爬坡与越障能力好于四轮从动结构。

控制链路为：**手机蓝牙串口 App → 蓝牙模块 → USART1 → STM32 → TIM2 PWM + GPIO 方向 → 电机驱动 → 左右 TT 马达**。

---

## 2. 系统架构

```
┌──────────────┐   蓝牙 SPP     ┌──────────────┐   USART1      ┌─────────────────┐
│ 手机 App     │ ─────────────► │ 蓝牙模块      │ ────────────► │                 │
│ (串口助手/   │   9600 8N1     │ (HC-05/06 类) │   PA9 / PA10  │  STM32F103C8T6  │
│  自制遥控器) │ ◄───────────── │              │ ◄──────────── │                 │
└──────────────┘                └──────────────┘               └───┬──────┬──────┘
                                                                   │      │
                                              PA0/PA1 (TIM2_CH1/2) │      │ PA2~PA5 (GPIO)
                                              1 kHz PWM 占空比      │      │ 方向电平
                                                                   ▼      ▼
                                                        ┌───────────────────────┐
                                                        │ 双 H 桥电机驱动模块    │
                                                        │ (TB6612FNG 方案)      │
                                                        └────┬─────────────┬────┘
                                                             │             │
                                                        ┌────▼────┐   ┌────▼────┐
                                                        │ 左 TT 马达│   │ 右 TT 马达│
                                                        └─────────┘   └─────────┘
                                                        前万向轮：被动随动，无驱动
电源：2×18650（7.4 V）→ 板载降压 5 V / 3.3 V → 逻辑供电；7.4 V 直供电机驱动 VM
```

---

## 3. 硬件清单

| # | 名称 | 型号 / 规格 | 数量 | 说明 |
|---|---|---|---|---|
| 1 | 主控板 | 立创 `LCKFB-DKX-STM32F103C8T6` | 1 | 双排针卡座式安装，LQFP48 |
| 2 | 电机驱动 | TB6612FNG 双 H 桥模块 | 1 | 原理图元件库已含该芯片；实际为模块插接 ⚠️ 型号待最终确认 |
| 3 | 减速电机 | TT 马达（黄色双轴减速电机） | 2 | 后轴左右各一，自带编码器盘但**未接线使用** |
| 4 | 蓝牙模块 | HC-05 / HC-06（6 针 2.54 插座） | 1 | U3 为 6P 母座，TXD/RXD 与 MCU 交叉连接 |
| 5 | 万向轮 | 1 寸 / 2 寸 尼龙万向轮 | 1 | 前部被动支撑 |
| 6 | 电池 | 18650 锂电池 ×2 + 电池盒 | 1 组 | 串联 7.4 V，主电源输入 |
| 7 | 降压电路 | LM2596S-ADJ / MP1584EN / MP2307 方案 | 1 | 板载 DC-DC，7.4 V → 5 V / 3.3 V ⚠️ 以实际贴装为准 |
| 8 | 电源开关 | `SS-12D06L5` 拨动开关 | 1 | 总电源通断 |
| 9 | 车体 | 3D 打印件（SolidWorks 建模） | 1 套 | 见 `sructure/` 目录 |
| 10 | PCB | 双层板，2×8P / 6P / 2P 排针接口 | 1 | 见 `hardware/` 目录 |

> ⚠️ 标注项：BOM 导出文件（`BOM_Board1_Schematic1.xlsx`）中仅含接插件与开发板卡座，未包含驱动芯片与 DC-DC 的实际贴装料号，因此器件型号以原理图元件库与实际焊接为准，投稿前建议补齐 BOM。

---

## 4. 接线表

### 4.1 主控引脚定义

| STM32 引脚 | 复用功能 | 方向 | 连接对象 | 说明 |
|---|---|---|---|---|
| PA0 | TIM2_CH1 | 输出 | 左轮驱动 `PWMA` | 1 kHz PWM，占空比 0–100% |
| PA1 | TIM2_CH2 | 输出 | 右轮驱动 `PWMB` | 1 kHz PWM，占空比 0–100% |
| PA2 | GPIO 推挽 | 输出 | 左轮 `AIN1` | 方向控制位 1 |
| PA3 | GPIO 推挽 | 输出 | 左轮 `AIN2` | 方向控制位 2 |
| PA4 | GPIO 推挽 | 输出 | 右轮 `BIN1` | 方向控制位，**软件已对调**，见 4.3 |
| PA5 | GPIO 推挽 | 输出 | 右轮 `BIN2` | 方向控制位，**软件已对调**，见 4.3 |
| PA9 | USART1_TX | 输出 | 蓝牙模块 `RXD` | 9600 8N1，开机发送 `Car Ready!` |
| PA10 | USART1_RX | 输入 | 蓝牙模块 `TXD` | 接收单字节指令，中断方式 |
| 5V / 3.3V | 电源 | — | 蓝牙模块 `VCC`、驱动模块 `VCC` | 逻辑供电 |
| GND | 电源 | — | 全线共地 | **必须共地**，否则串口通信异常 |

### 4.2 电机与电源

| 驱动模块端子 | 连接 | 说明 |
|---|---|---|
| `VM` | 电池 7.4 V（经开关） | 电机功率电源 |
| `VCC` | 5 V 或 3.3 V | 逻辑电源 |
| `GND` | 公共地 | 与 MCU 共地 |
| `STBY` | 3.3 V（或 5 V） | **必须拉高**，否则芯片处于待机、电机不转；当前固件未控制该引脚 |
| `AO1 / AO2` | 左 TT 马达 | 对应 `MOTOR1` |
| `BO1 / BO2` | 右 TT 马达 | 对应 `MOTOR2` |
| `PWMA / PWMB` | PA0 / PA1 | 调速 |
| `AIN1 / AIN2` | PA2 / PA3 | 左轮方向 |
| `BIN1 / BIN2` | PA4 / PA5 | 右轮方向 |

> 原理图网表中可见 `A1/A2/B1/B2`（驱动输入）、`A+/A-/B+/B-`（电机输出）、`MOTOR1/MOTOR2`、`TXD/RXD`、`+7.4V`、`+5V`、`+3.3V`、`VCC` 等网络，与上表一致。

### 4.3 右轮方向“反接补偿”

实车装配后发现右轮正转对应 `PA4=0, PA5=1` 才与左轮同向（属硬件接线极性相反）。为不改动已焊好的线束，在 `Motor_SetRight()` 中对两个方向电平做了对调：

```c
/* main.c: Motor_SetRight() */
if (dir == 1) {                                  // 代码语义：前进
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_4, GPIO_PIN_RESET);
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);
}
```

这是**软件补丁**，后续要么修正接线，要么用宏 `MOTOR_RIGHT_INVERT` 统一表达，避免阅读代码时困惑。

---

## 5. 差速转向原理

设左、右轮线速度分别为 $v_l$、$v_r$，后轮轮距为 $L$。三点式底盘前轮为万向轮，不提供侧向约束，瞬时转向中心必然落在**两后轮轴线的延长线**上，因此：

$$R = \frac{L}{2} \cdot \frac{v_l + v_r}{v_r - v_l}$$

| 工况 | 左右轮 | 结果 |
|---|---|---|
| $v_l = v_r$ | 同速同向 | 直线行驶，$R \to \infty$ |
| $v_l = -v_r$ | 等速反向 | 原地旋转，$R = 0$ |
| $v_l < v_r$ | 右侧更快 | 向左画弧（半径 $R$） |
| $v_l = 0$ | 左轮抱死 | 以左轮触地点为圆心的定点转向 |

本车实现的转弯是“**一轮停、一轮转**”的近似原地转向（`B`/`F` 指令），而非圆弧转弯：左转时左轮占空比 0、右轮 50%，车辆绕左后轮画小半径弧线。这种走法转向快、便于过弯，但轮胎侧滑明显、轨迹不精确。

**注意非线性**：占空比与转速不是线性关系，且 TT 马达存在起动死区（实测约 15% 以下不转），所以 `500` 并不等于“半速”。如需精细控制，应加入死区补偿与左右轮速度标定系数。

---

## 6. 蓝牙指令协议

**物理层参数**：9600 bps，8 数据位，无校验，1 停止位（9600 8N1），无流控。

**应用层**：单字节 ASCII 指令，大小写均可，无帧头、无校验、无应答。

| 指令字节 | ASCII | 动作 | 左轮 | 右轮 | 占空比 | 备注 |
|---|---|---|---|---|---|---|
| `0x31` | `1` | 全速前进 | 正转 999 | 正转 999 | 100% | 冲刺用 |
| `0x52` / `0x72` | `R` / `r` | 前进 | 正转 600 | 正转 600 | 60% | 常规速度 |
| `0x4C` / `0x6C` | `L` / `l` | 后退 | 反转 600 | 反转 600 | 60% | — |
| `0x42` / `0x62` | `B` / `b` | 左转 | 停止 | 正转 500 | 右轮 50% | 绕左后轮转向 |
| `0x46` / `0x66` | `F` / `f` | 右转 | 正转 500 | 停止 | 左轮 50% | 绕右后轮转向 |
| `0x53` / `0x73` | `S` / `s` | 停止 | 停止 | 停止 | 0 | 刹车 |
| 其他 | — | 忽略 | — | — | — | 包括回车换行等 |

> **命名提醒**：`R` 表示前进、`L` 表示后退、`B` 表示左转、`F` 表示右转，与英文单词首字母的常规含义（Right/Left/Back/Forward）相反或错位，调试时极易误操作。这是与配套手机 App 的按键定义对齐的结果；如重新设计遥控端，建议统一为 `W/A/S/D` 或 `F/B/L/R` 并同步修改两端。

**时序**：每条指令为单字节，`HAL_UART_RxCpltCallback()` 在中断中解析并立即执行，随后重新 arm 接收。指令之间无最小间隔要求，但连续发送时受 9600 波特率限制（约 1 ms/字节）。

---

## 7. 软件设计

### 7.1 CubeMX 关键配置

| 项目 | 配置值 | 说明 |
|---|---|---|
| 系统时钟 | HSE 8 MHz × PLL9 = **72 MHz** | AHB 72 MHz，APB1 36 MHz，APB2 72 MHz |
| TIM2 | 预分频 71，周期 999，PWM1 模式 | 72 MHz / 72 / 1000 = **1 kHz** PWM |
| TIM2 通道 | CH1 → PA0，CH2 → PA1 | 左 / 右轮调速 |
| USART1 | 9600 8N1，开启 RX 中断，NVIC 优先级 0 | 蓝牙通信 |
| GPIO | PA2–PA5 推挽输出，初始低电平 | 方向控制 |
| 调试口 | SWD（PA13/PA14） | ST-Link 下载 |

配置文件：`car.ioc`（可用 CubeMX 打开），生成代码位于 `Core/`。

### 7.2 关键代码

**电机控制**（`main.c`）：

```c
void Motor_SetLeft(int dir, uint16_t speed) {
    if (dir == 1) {                       // 正转
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_3, GPIO_PIN_SET);
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_2, GPIO_PIN_RESET);
    } else if (dir == -1) {               // 反转
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_3, GPIO_PIN_RESET);
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_2, GPIO_PIN_SET);
    } else {                              // 停止
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_3 | GPIO_PIN_2, GPIO_PIN_RESET);
    }
    __HAL_TIM_SET_COMPARE(&htim2, TIM_CHANNEL_1, speed);   // speed: 0–999
}
```

**指令解析**（串口接收中断回调）：

```c
void HAL_UART_RxCpltCallback(UART_HandleTypeDef *huart) {
    if (huart->Instance == USART1) {
        switch (rx_data) {
            case '1': Motor_SetLeft(1, 999);  Motor_SetRight(1, 999);  break;
            case 'R': case 'r': Motor_SetLeft(1, 600);  Motor_SetRight(1, 600);  break;
            /* ... 其余指令见第 6 节 ... */
            default: break;
        }
        HAL_UART_Receive_IT(&huart1, &rx_data, 1);   // 重新 arm 接收
    }
}
```

**开机自检**：初始化后两轮 PWM 启动、使能串口接收，并向手机回发 `Car Ready!\r\n`，可作为“链路已通”的判据。

---

## 8. 目录结构

```
NBUT_Competition_project/
├── README.md                          # 本文件
├── software/                          # 嵌入式软件（STM32CubeMX + Keil）
│   └── competition_car_code_data _uploading.zip
│       └── car/
│           ├── car.ioc                # CubeMX 工程配置
│           ├── Core/
│           │   ├── Inc/               # main.h / tim.h / usart.h / gpio.h
│           │   └── Src/               # main.c（业务逻辑）/ tim.c / usart.c / gpio.c
│           ├── Drivers/               # HAL 库 + CMSIS（ST 官方，勿改）
│           └── MDK-ARM/               # Keil 工程 car.uvprojx + 编译输出
├── hardware/                          # 硬件设计（立创 EDA 专业版）
│   └── pcb图及原理图（含boom）.zip
│       ├── ProPrj_蓝牙小车_*.epro2     # 工程源文件（原理图 + PCB）
│       ├── Gerber_PCB1_*.zip          # 可直接下单打板的 Gerber
│       └── BOM_Board1_Schematic1_*.xlsx
└── sructure/                          # 机械结构（SolidWorks）
    └── stucture结构.zip
        ├── *.SLDPRT                   # 零件模型
        ├── *.STEP                     # 通用格式，供非 SolidWorks 用户查看
        └── *工程图_uploading.SLDDRW    # 二维工程图
```

> 注：`sructure` 为历史拼写，上传时笔误，保持与仓库一致以免链接失效，后续可统一改为 `structure`。

---

## 9. 构建与烧录

### 9.1 环境准备

1. 安装 **Keil MDK-ARM 5.x**（需 LIC）；
2. 通过 Pack Installer 安装 `Keil::STM32F1xx_DFP` 器件支持包；
3. 安装 **STM32CubeMX 6.x**（仅在需要修改外设配置时使用）；
4. 安装 **ST-Link 驱动**（`ST-LINK/V2` 或板载 ST-Link）。

### 9.2 编译

```
打开 software/.../car/MDK-ARM/car.uvprojx
→ Project → Build Target (F7)
→ 输出 Bin/Hex 位于 MDK-ARM/car/ 下
```

工程目标：`car`，器件 `STM32F103C8`，Flash 64 KB，RAM 20 KB。

> **编码提示**：`main.c` 为 **GBK** 编码（含中文注释），在 Keil 中请将 `Edit → Configuration → Encoding` 设为 `Chinese GB2312`，否则中文注释显示乱码。

### 9.3 烧录

```
接线：ST-Link 的 SWDIO / SWCLK / GND / 3.3V 接开发板对应引脚
Keil → Options for Target → Debug → 选择 ST-Link Debugger
→ Settings → 确认 SWD 模式、能识别到芯片
→ Download (F8)，勾选 Reset and Run
```

### 9.4 修改外设后的重新生成

若用 CubeMX 修改了引脚或时钟，务必在 `Project Manager → Code Generator` 中勾选 **Keep User Code when re-generating**，否则 `/* USER CODE BEGIN */` 区块内的电机控制与指令解析代码会被清空。

> 当前 `main.c` 中 `/* USER CODE BEGIN 4 */` 与 `/* USER CODE END 4 */` **各重复出现一次**（第 156–157 行、第 247–248 行），建议合并为一对，避免 CubeMX 重新生成时两块区域错位。

### 9.5 上位机（手机端）

使用任意蓝牙串口 App（如“蓝牙串口助手”），配对模块后以 **9600 8N1** 连接，发送上表字符即可控制。若自制遥控界面，建议大按钮 + 松手自动发送 `S`。

---

## 10. 调试与常见问题

| 现象 | 可能原因 | 排查方法 |
|---|---|---|
| 蓝牙连上但车不动 | 波特率不匹配 / TX-RX 未交叉 / 未共地 / `STBY` 未拉高 | 先看是否收到 `Car Ready!`；用万用表量 `STBY` 电平 |
| 只有一个轮转 | 该通道 `AIN/BIN` 接线松脱，或 PWM 通道未启动 | 交换两轮接线，判断是电机侧还是驱动侧问题 |
| 两轮转向相反 | 右轮方向极性（本工程已用软件对调补偿） | 确认 `Motor_SetRight` 的对调是否被改动 |
| 车走不直 | 左右马达个体差异、轮径误差、装配偏斜 | 无编码器，只能靠软件左右速度系数标定（当前未实现） |
| 跑一会儿突然失控 | 串口 `ORE/FE` 错误后 HAL 停止接收且未恢复 | 当前固件**未实现** `HAL_UART_ErrorCallback`，需补上并重新 arm |
| 低速段电机不转 | PWM 低于起动死区（约 15%） | 加死区补偿：`speed = deadzone + k * speed` |
| Keil 里中文注释乱码 | 文件为 GBK，编辑器按 UTF-8 解析 | 切换编辑器编码为 GB2312 |
| 重新生成代码后逻辑丢失 | 未勾选 Keep User Code | 从 Git 历史恢复，或改用 `.c` 独立文件存放业务逻辑 |

**安全隐患（重要）**：蓝牙链路断开后，车辆会**保持最后一条指令的动作继续前进**。正式比赛/展示前建议加“看门狗超时停车”：在定时器中记录最后收包时间，超过 500 ms 未收到指令即自动 `S`。当前固件未实现该保护。

---

## 11. 分工

| 成员 | 职责 | 对应目录 / 交付物 |
|---|---|---|
| 石尚清 | 软件算法设计：核心控制逻辑、蓝牙通信与指令解析 | `software/`（`main.c`、`usart.c`、`tim.c`） |
| 王国力 | 硬件电路设计：主控板原理图、元器件选型与采购 | `hardware/`（原理图、BOM） |
| 焦奥运 | 机械结构设计：整车三维建模、力学仿真、3D 打印 | `sructure/`（SLDPRT / STEP / SLDDRW） |
| 农景奇 | PCB 装配焊接与调试：模块与 PCB 焊接、整车装配调试 | 实物板卡、联调记录 |

---

## 12. 已知限制与后续计划

**当前限制**

- 开环控制，无编码器反馈，速度与位移不可测；
- 单字节协议无校验、无应答，误码即误动作；
- 无失联保护、无加减速曲线，启停冲击明显；
- 转向为定点转向，无法按指定半径走圆弧；
- 固件未处理串口错误中断，出错后需复位。

**后续计划**

- [ ] 接入编码器，实现速度闭环与里程计
- [ ] PWM 死区补偿 + 左右轮标定系数，改善直线度
- [ ] 协议升级为带帧头/校验/应答的帧格式（如 `0xAA CMD LEN DATA CRC`）
- [ ] 失联超时自动停车
- [ ] 加入超声波/红外循迹，实现半自主避障
- [ ] 补齐完整 BOM、整理装配工艺与调试记录
- [ ] 清理仓库中的编译产物（`MDK-ARM/car/` 约 25 MB），补充 `.gitignore`
- [ ] 中文文件名改为英文/拼音，修复 GitHub 上的乱码显示

---

## 13. 参考资料

- STM32F103C8T6 数据手册与参考手册（RM0008）
- TB6612FNG 数据手册（Toshiba）
- STM32CubeMX 用户手册（UM1718）
- 差速驱动运动学：*Introduction to Autonomous Mobile Robots*, Siegwart & Nourbakhsh

## 14. 许可

本项目为校内竞赛作品，代码与设计文件仅供学习交流使用，转载请注明出处。