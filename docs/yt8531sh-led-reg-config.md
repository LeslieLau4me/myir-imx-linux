# YT8531SH‑CA LED0/LED1/LED2 寄存器配置要点

> 芯片：裕太微电子 YT8531SH / YT8531SC；数据手册版本：Draft_04 2021‑12‑28

## 目录

1. [LED相关公共寄存器：EXT_0xA00B（LED_GENERAL_CFG）](https://www.doubao.com/chat/38460672445444866#1-led%E7%9B%B8%E5%85%B3%E5%85%AC%E5%85%B1%E5%AF%84%E5%AD%98%E5%99%A8ext_0xa00bled_general_cfg)
2. [LED0配置寄存器 EXT_0xA00C（LED0_CFG）](https://www.doubao.com/chat/38460672445444866#2-led0%E9%85%8D%E7%BD%AE%E5%AF%84%E5%AD%98%E5%99%A8-ext_0xa00cled0_cfg)
3. [LED1配置寄存器 EXT_0xA00D（LED1_CFG）](https://www.doubao.com/chat/38460672445444866#3-led1%E9%85%8D%E7%BD%AE%E5%AF%84%E5%AD%98%E5%99%A8-ext_0xa00dled1_cfg)
4. [LED2配置寄存器 EXT_0xA00E（LED2_CFG）](https://www.doubao.com/chat/38460672445444866#4-led2%E9%85%8D%E7%BD%AE%E5%AF%84%E5%AD%98%E5%99%A8-ext_0xa00eled2_cfg)
5. [LED闪烁时序配置 EXT_0xA00F（LED_BLINK_CFG）](https://www.doubao.com/chat/38460672445444866#5-led%E9%97%AA%E7%83%81%E6%97%B6%E5%BA%8F%E9%85%8D%E7%BD%AE-ext_0xa00fled_blink_cfg)
6. [硬件默认strap LED功能](https://www.doubao.com/chat/38460672445444866#6-%E7%A1%AC%E4%BB%B6strap%E5%BC%95%E8%84%9A%E9%BB%98%E8%AE%A4led%E5%AE%9A%E4%B9%89)
7. [关键使用注意事项](https://www.doubao.com/chat/38460672445444866#7-%E5%85%B3%E9%94%AE%E4%BD%BF%E7%94%A8%E6%B3%A8%E6%84%8F%E4%BA%8B%E9%A1%B9)

---

## 1. LED相关公共寄存器：EXT_0xA00B(LED_GENERAL_CFG)

> 全局LED控制寄存器，对LED0/LED1/LED2同时生效，支持强制点亮/熄灭/闪烁，冲突、jabber、回环闪烁屏蔽配置

Bit
符号
访问
默认
说明

15
Col_blk_sel
RW
0x1
碰撞时LED闪烁模式选择
1：碰撞发生，且对应LEDn_cfg寄存器bit3=1，使用Blink Mode2
0：碰撞发生，且对应LEDn_cfg寄存器bit3=0，使用Blink Mode1

14
Jabber_led_dis
RW
0x1
10M Jabber异常时LED闪烁禁止
1：发生jabber，LED不闪烁；0：允许闪烁

13
Lpbk_led_dis
RW
0x1
内部回环模式LED闪烁禁止
1：回环模式，LED不闪烁；0：允许闪烁

12
Dis_led_an_try
RW
0x0
自动协商LINK_GOOD_CHECK状态LED点亮控制
1：AN协商未完全link‑up，LED也点亮；0：link‑up才点亮

11‑9
Reserved
RO
0x0
保留位

8
Led_2_force_en
RW
0x0
LED2强制模式使能；1=启用强制模式

7‑6
Led_2_force_mode
RW
0x0
LED2强制输出模式（bit8=8才生效）
00：强制熄灭；01：强制常亮；10：Mode1闪烁；11：Mode2闪烁

5
Led_1_force_en
RW
0x0
LED1强制模式使能；1=启用强制模式

4‑3
Led_1_force_mode
RW
0x0
LED1强制输出模式，同上

2
Led_0_force_en
RW
0x0
LED0强制模式使能；1=启用强制模式

1‑0
Led_0_force_mode
RW
0x0
LED0强制输出模式，同上

> 强制模式优先级最高，开启后会覆盖LEDx_CFG内部逻辑。

---

## 2. LED0配置寄存器 EXT_0xA00C(LED0_CFG)

> LED0独立行为配置，源选择、速率/双工/流量点亮、闪烁条件配置

Bit
符号
访问
默认
说明

15‑14
Led_src_sel_0
RW
0x0
LED信号源选择
00：UTP；01：SerDes；10：UTP && SerDes；11：UTP || SerDes
默认值受硬件strap芯片模式影响

13
Led_act_blk_ind_0
RW
0x0
流量闪烁模式
1：只要有收发流量，不管当前LED状态，直接进入闪烁；
0：仅LED原本为ON状态时，有流量才闪烁

12
Led_fdx_on_en_0
RW
0x0
全双工link‑up时LED0常亮使能（非闪烁模式）

11
Led_hdx_on_en_0
RW
0x0
半双工link‑up时LED0常亮使能（非闪烁模式）

10
Led_txact_blk_en_0
RW
0x1
TX流量触发Mode2闪烁使能

9
Led_rxact_blk_en_0
RW
0x1
RX流量触发Mode2闪烁使能

8
Led_txact_on_en_0
RW
0x0
TX流量触发至少10ms常亮使能

7
Led_rxact_on_en_0
RW
0x0
RX流量触发至少10ms常亮使能

6
Led_gt_on_en_0
RW
0x0
1000M速率link‑up，LED0常亮使能

5
Led_ht_on_en_0
RW
0x0
100M速率link‑up，LED0常亮使能

4
Led_bt_on_en_0
RW
0x1
10M速率link‑up，LED0常亮使能（硬件默认：LED0代表10M）

3
Led_col_blk_en_0
RW
0x0
冲突发生时LED0闪烁使能

2
Led_gt_blk_en_0
RW
0x0
1000M速率link‑up，强制闪烁使能

1
Led_ht_blk_en_0
RW
0x0
100M速率link‑up，强制闪烁使能

0
Led_bt_blk_en_0
RW
0x0
10M速率link‑up，强制闪烁使能

---

## 3. LED1配置寄存器 EXT_0xA00D(LED1_CFG)

> LED1寄存器每一位定义与LED0完全相同，仅默认位有差异；硬件默认LED1代表100Mbps链路状态

Bit
符号
访问
默认
说明

15‑14
Led_src_sel_1
RW
0x0
信号源选择，同LED0

13
Led_act_blk_ind_1
RW
0x0
流量闪烁模式，同LED0

12
Led_fdx_on_en_1
RW
0x0
全双工常亮使能，同LED0

11
Led_hdx_on_en_1
RW
0x0
半双工常亮使能，同LED0

10
Led_txact_blk_en_1
RW
0x1
TX流量Mode2闪烁，同LED0

9
Led_rxact_blk_en_1
RW
0x1
RX流量Mode2闪烁，同LED0

8
Led_txact_on_en_1
RW
0x0
TX流量10ms常亮，同LED0

7
Led_rxact_on_en_1
RW
0x0
RX流量10ms常亮，同LED0

6
Led_gt_on_en_1
RW
0x0
1000M常亮使能，同LED0

5
Led_ht_on_en_1
RW
0x1
**100M速率link‑up常亮使能（默认置1）**

4
Led_bt_on_en_1
RW
0x0
10M速率link‑up常亮使能

3
Led_col_blk_en_1
RW
0x0
冲突闪烁使能

2
Led_gt_blk_en_1
RW
0x0
1000M强制闪烁

1
Led_ht_blk_en_1
RW
0x0
100M强制闪烁

0
Led_bt_blk_en_1
RW
0x0
10M强制闪烁

---

## 4. LED2配置寄存器 EXT_0xA00E(LED2_CFG)

> LED2寄存器位定义和LED0完全相同；硬件默认LED2代表1000Mbps链路状态

Bit
符号
访问
默认
说明

15‑14
Led_src_sel_2
RW
0x0
信号源选择，同LED0

13
Led_act_blk_ind_2
RW
0x0
流量闪烁模式，同LED0

12
Led_fdx_on_en_2
RW
0x0
全双工常亮使能，同LED0

11
Led_hdx_on_en_2
RW
0x0
半双工常亮使能，同LED0

10
Led_txact_blk_en_2
RW
0x1
TX流量Mode2闪烁，同LED0

9
Led_rxact_blk_en_2
RW
0x1
RX流量Mode2闪烁，同LED0

8
Led_txact_on_en_2
RW
0x0
TX流量10ms常亮，同LED0

7
Led_rxact_on_en_2
RW
0x0
RX流量10ms常亮，同LED0

6
Led_gt_on_en_2
RW
0x1
**1000M速率link‑up常亮使能（默认置1）**

5
Led_ht_on_en_2
RW
0x0
100M速率link‑up常亮使能

4
Led_bt_on_en_2
RW
0x0
10M速率link‑up常亮使能

3
Led_col_blk_en_2
RW
0x0
冲突闪烁使能

2
Led_gt_blk_en_2
RW
0x0
1000M强制闪烁

1
Led_ht_blk_en_2
RW
0x0
100M强制闪烁

0
Led_bt_blk_en_2
RW
0x0
10M强制闪烁

---

## 5. LED闪烁时序配置 EXT_0xA00F(LED_BLINK_CFG)

> 配置Blink Mode1、Mode2的占空比、闪烁频率，全部LED共用一套闪烁参数

Bit
符号
访问
默认
说明

15‑7
Reserved
RO
0x0
保留

6‑4
Led_duty
RW
0x0
LED闪烁占空比
000：50%；001：67%；010：75%；011：83%；100：50%；101：33%；110：25%；111：17%

3‑2
Freq_sel_2
RW
0x1
Blink Mode2频率
00=2Hz；01=4Hz；10=8Hz；11=16Hz

1‑0
Freq_sel_1
RW
0x2
Blink Mode1频率
00=2Hz；01=4Hz；10=8Hz；11=16Hz

> 默认参数：Mode2=4Hz，Mode1=8Hz，占空比50%。

---

## 6. 硬件strap引脚默认LED定义

> 上电复位释放瞬间锁存strap引脚，硬件默认LED功能，未软件改写寄存器前生效

引脚
功能
硬件默认行为

LED0(PIN35)
LED0
常亮：10Mbps Link‑up；闪烁：收发数据

LED1(PIN36)
LED1
常亮：100Mbps Link‑up；闪烁：收发数据

LED2(PIN37)
LED2
常亮：1000Mbps Link‑up；闪烁：收发数据

> ⚠️ 引脚同时为strap配置脚：
> 
> 
> 
> - LED0(PIN35)：PHYAD0；
> - LED1(PIN36)：CFG_LDO0；
> - LED2(PIN37)：CFG_LDO1；
> 硬件strap采样发生在RESET_N释放时刻，软件修改寄存器不影响已经锁存的strap值。

---

## 7. 关键使用注意事项

1. **访问扩展寄存器方式**：YT8531的A00B‑A00F属于Common扩展寄存器，需要通过 MII 0x1E（扩展地址偏移）+ 0x1F（扩展数据）访问；先写`0x1E = 0xA00B`，再读写`0x1F`得到/修改LED_GENERAL_CFG的值，其余LED寄存器同理修改0x1E偏移地址。
2. **强制模式优先级**：EXT_0xA00B的Led_x_force_en开启强制模式后，会完全屏蔽LEDx_CFG寄存器逻辑，用于测试。
3. **闪烁模式区分**

- Blink Mode1：用于强制模式、碰撞模式选择0；
- Blink Mode2：用于流量闪烁、碰撞模式选择1；
4. **信号源Led_src_sel_n**：多介质模式（UTP/FIBER自动检测）需要修改源选择位，选择监听UTP、SerDes其中一路或者逻辑与/或；单介质模式默认`00`即可。
5. **回环/Jabber屏蔽位默认开启**：上电默认内部回环、jabber异常时LED不闪烁，如果测试需要看到状态，需要手动清掉Jabber_led_dis、Lpbk_led_dis。
6. LED引脚为开漏/推挽输出，驱动强度可以通过`EXT_0xA010[1‑0] Dr_led`调整。

---

## 附录：寄存器访问示例伪代码（MDIO读写扩展寄存器）

```
// 写EXT_0xA00B (LED_GENERAL_CFG)
mdio_write(phy_addr, 0x1E, 0xA00B);   // 设置扩展寄存器偏移地址
mdio_write(phy_addr, 0x1F, value);    // 写入寄存器数值

// 读EXT_0xA00B
mdio_write(phy_addr, 0x1E, 0xA00B);
val = mdio_read(phy_addr, 0x1F);
```

> 文档来源：Motorcomm YT8531SH‑CA datasheet Draft_04 2021‑12‑28，章节6.1.12~6.1.16。

