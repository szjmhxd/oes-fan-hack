# 硬件事实与风扇控制机制

## 设备规格

| 项 | OES | OES Plus |
|---|---|---|
| SoC | Amlogic A311D（G12B，6 核 4×A73 + 2×A53） | 同 |
| 内存 | 4GB | 4GB |
| 系统存储 | 8GB eMMC | 8GB eMMC |
| 硬盘接口 | SATA 3.0 × 3 | SATA 3.0 × 3 |
| 网口 | 千兆 × 1 | 千兆 × 1 + 300M × 1 |
| **USB** | **USB 2.0 × 1** | **USB 2.0 × 1** |
| 风扇 | 40×40mm 液压 × 1 | 同 |
| 电源 | 12V / 3A 圆孔（5.5×2.1） | 同 |
| 尺寸 | 170×128×50mm | 170×128×56mm |

**USB 只有一个，而且是 2.0（500mA / 2.5W）。** 这是整个方案的硬约束，几乎所有取舍都由它决定。

## 为什么飞牛的风扇应用管不了它

飞牛应用中心的「风扇控制」和社区版 FanControlServer，底层逻辑都是同一个：

```
读温度 → 查曲线 → 写 /sys/class/hwmon/hwmonN/pwmX
```

这个 `pwmX` 节点来自主板上的 **SuperIO 芯片**——Nuvoton nct6775~6798 系列或 ITE it87xx 系列。x86 NAS 主板普遍用这类芯片管理机箱风扇。

OES 是 ARM 盒子，没有 SuperIO，`/sys/class/hwmon` 里只有 CPU 温度（`coretemp` 或 `thermal_zone`）、NVMe 温度和 eMMC 温度，**没有任何 `pwm*` 节点**。

验证方法：

```bash
ls -l /sys/class/hwmon/
# 只有 coretemp / thermal / nvme，没有 it87 / nct6775
```

所以这条路从根上不成立，装什么应用都没用。

## 原装风扇的真实控制方式

OES 的风扇挂在 `gpio-fan` 驱动下，是一个**开关型**控制，不是真 PWM。

设备树里定义了一个 GPIO 控制风扇供电的通断，内核把它包装成 hwmon 设备，暴露 `fan1_target` 或 `pwm1` 节点。写入非零值 → GPIO 拉高 → 风扇转；写 0 → 风扇停。

**这里没有占空比的概念。** 你能控制的只有「转」和「不转」，中间没有档位。

### 为什么手动写入会被覆盖

两层机制：

**第一层：`pwm-fancontrol.service`**
飞牛自带的服务，以 60°C 为阈值。低于阈值时强制写 0（关闭风扇）。机器待机才 40 度，所以风扇永远不转。

**第二层：`gpio-fan` 驱动自检**
驱动内部约每 2.5 秒做一次状态自检，把寄存器重置回默认值。手动 `echo` 进去的值在 2.5 秒内就被冲掉。

现象就是：`echo` 一下，风扇转两秒，然后停。

### 抢救方案

停掉服务，用高频循环持续写入：

```bash
sudo systemctl stop pwm-fancontrol.service
sudo systemctl disable pwm-fancontrol.service
```

```bash
#!/bin/bash
# /usr/local/bin/fan-keep.sh
HW=$(for d in /sys/class/hwmon/hwmon*; do
       [ "$(cat $d/name 2>/dev/null)" = "gpio-fan" ] && echo $d && break
     done)
NODE=$HW/fan1_target
[ -f "$NODE" ] || NODE=$HW/pwm1
while true; do
  echo 255 > "$NODE" 2>/dev/null
  sleep 1
done
```

**必须用 `while true; sleep 1`，不能用 systemd timer 30 秒一次。** 驱动 2.5 秒就重置，低频写入压不住。

**代价：只能全速常转，做不到调速。** 40mm 风扇全速的噪音在安静环境里是明显的。这就是要改外置的原因。

## 拆机观察

主板布局：SoC 上方有铝挤散热片，散热片上侧挂一个 40mm 风扇，风向朝外排。风扇是 2 线（红黑），通过一个小插座连到主板。

3 个 2.5 寸硬盘位紧贴主板，硬盘与硬盘之间没有风道隔离。这是社区反馈「硬盘温度偏高」的结构性原因——不是风扇不够快，是风走不到硬盘上。

这也解释了为什么单纯提高原装风扇转速收益有限：**风道设计的问题，不是风量的问题。**

## 结论

| 问题 | 结论 |
|---|---|
| 能不能让飞牛接管原装风扇调速 | 不能。gpio-fan 是开关型，且被驱动重置 |
| 能不能全速常转 | 能。守护脚本高频写入即可 |
| 全速常转够不够 | 散热够，噪音不够 |
| 主板有没有 4pin PWM 座 | 没有。ARM 盒子无 SuperIO |
| 能不能加装标准 4pin 风扇 | 可以，但必须外置供电 + 外置控制器 |

下一条：所有候选路线和被否掉的原因 → [02-options.md](02-options.md)
