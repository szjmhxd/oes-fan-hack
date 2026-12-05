# 实施：采购、接线、固件

## 采购清单

| 件 | 规格 | 价格 | 备注 |
|---|---|---|---|
| ESP32-C3 SuperMini | 原生 USB，Type-C | 12 元 | 买带排针版 |
| FASTFLAG FDFB4010H05 | 40mm / 5V / 0.13A / 4pin / 液压 | 9.16 元 | 建议买 2 个 |
| 杜邦线 | 母对母，2.54mm | 3 元 | 4 根即可 |
| USB-C 数据线 | 支持数据传输 | 5 元 | 不能是纯充电线 |
| **合计** | | **约 30 元** | |

### 下单时必须确认三件事

**1. 让商家改插头**

> 插头改成 2.54mm 间距 4P 单排针（公针），线长 20cm

默认是 1.25mm 的 GH 接口，杜邦线插不进，需要额外的转接线。改成 2.54 单排针之后杜邦母头直接插。

更省事的版本：

> 线末端压 4 个杜邦母头，线长 20cm，不要插头

这样连杜邦线都不用买。商家不一定肯做，问一句。

**2. 确认蓝线是 PWM 还是测速**

这款商品详情页写「蓝测速、黄温控 PWM」，但标题写「主板 4 线 PWM 调速」。标准 PC 4pin 定义是 **3=TACH（黄）、4=PWM（蓝）**，两者矛盾。

接反不会烧（都是信号线），但 PWM 信号会打到测速脚上，风扇要么全速要么不动，转速也读不到。

**3. 确认电压是 5V**

同一个链接下有 3.3V、5V、12V、24V 多个规格。3.3V 版本接 USB 的 5V 会烧线圈。

## 接线

![接线图](../assets/wiring.svg)

| 风扇线 | 颜色 | 功能 | 接 ESP32-C3 |
|---|---|---|---|
| 正极 | 红 | +5V | `5V` |
| 负极 | 黑 | GND | `GND` |
| 测速 | 蓝 | TACH | `GP1`（开内部上拉） |
| PWM | 黄 | PWM | `GP0` |

**注意颜色定义与标准 PC 4pin 相反**（标准是黄=TACH、蓝=PWM）。这款按商家给的定义接，接之前再确认一次。

### 三个电气细节

**1. 蓝线（PWM）空闲时是 5V**

4pin 风扇内部把 PWM 脚上拉到 5V。接到 3.3V 的 GPIO 上属于超规格使用，长期会消耗 GPIO 的 ESD 二极管。

保险做法：串一个 1k 电阻。不加通常也能工作，但加了一毛钱买个安心。

**2. TACH 上拉先试内部的**

TACH 是开漏输出，必须有上拉才能读。ESP32-C3 的 GPIO 内部上拉约 30~80kΩ，多数情况下够用：

```python
tach = machine.Pin(1, machine.Pin.IN, machine.Pin.PULL_UP)
```

先这么写，能读到 RPM 就不用外接电阻。读不到（概率低）再补 10k 到 3V3。

**3. 5V 引脚可能不是满 5V**

ESP32-C3 SuperMini 的 `5V` 引脚有的批次经过肖特基二极管，实测约 4.7V。风扇能转但转速略低。拿万用表量一下，介意就从 USB 分线单独给风扇供电。

## 固件（MicroPython）

不需要编译工具链，两步搞定。

### 刷入 MicroPython

1. 按住板上 `BOOTSEL`，插 USB → 出现 U 盘 `RPI-RP2`（ESP32-C3 是按住 BOOT 键）
2. 从 micropython.org 下载 ESP32-C3 的 `.uf2` 或 `.bin`
3. 拖进去，自动重启

### main.py

```python
import machine, sys, select, time

PWM_PIN  = 0
TACH_PIN = 1
FREQ     = 25000

pwm = machine.PWM(machine.Pin(PWM_PIN), freq=FREQ, duty_u16=65535)

tach = machine.Pin(TACH_PIN, machine.Pin.IN, machine.Pin.PULL_UP)
pulses = 0

def _on_tach(pin):
    global pulses
    pulses += 1

tach.irq(trigger=machine.Pin.IRQ_FALLING, handler=_on_tach)

# 启动 kick：先全速 2 秒，避免低速堵转
time.sleep(2)
pwm.duty_u16(int(65535 * 0.5))

buf = ""
last = time.ticks_ms()

while True:
    if select.select([sys.stdin], [], [], 0)[0]:
        buf += sys.stdin.read(1)
        if buf.endswith("\n"):
            cmd = buf.strip().upper()
            buf = ""
            if cmd.startswith("DUTY "):
                d = max(0, min(100, int(cmd[5:])))
                pwm.duty_u16(int(65535 * d / 100))
                print("OK")
            elif cmd == "RPM":
                now = time.ticks_ms()
                dt = time.ticks_diff(now, last) / 1000.0
                rpm = int(pulses / 2 / dt * 60) if dt > 0 else 0
                pulses = 0
                last = now
                print("RPM %d" % rpm)
            elif cmd == "PING":
                print("PONG")
```

**RPM 计算原理**：4pin 风扇每转一圈输出 2 个脉冲（两个磁极），所以 `转速 = 脉冲数 / 2 / 秒数 × 60`。

## 飞牛端

### 依赖

```bash
sudo apt install python3-serial
```

ESP32-C3 的 USB CDC 走内核 `cdc_acm` 驱动，不需要装任何东西，插上就是 `/dev/ttyACM0`。

### 权限

`/dev/ttyACM0` 默认属 `dialout` 组，普通用户打不开：

```bash
sudo usermod -aG dialout $USER
# 重新登录生效
```

或者脚本直接跑 root。

### 控制脚本

```python
#!/usr/bin/env python3
import glob, serial, sys

def find_port():
    for pat in ('/dev/serial/by-id/*', '/dev/ttyACM*'):
        hits = glob.glob(pat)
        if hits:
            return hits[0]
    sys.exit("device not found")

ser = serial.Serial(find_port(), 115200, timeout=1)

def set_duty(p):
    ser.write(("DUTY %d\n" % p).encode())
    ser.flush()
    ser.readline()

def get_rpm():
    ser.write(b"RPM\n")
    return ser.readline().decode().strip()

if __name__ == "__main__":
    set_duty(50)
    print(get_rpm())
```

**一定要用 `/dev/serial/by-id/` 而不是 `/dev/ttyACM0`。** 重启后编号会变。

### 温控循环

```bash
#!/bin/bash
# /usr/local/bin/fan-curve.sh
DEV=$(ls /dev/serial/by-id/* 2>/dev/null | head -1)
[ -z "$DEV" ] && exit 0

T_RAW=$(cat /sys/class/thermal/thermal_zone*/temp 2>/dev/null | sort -n | tail -1)
[ -z "$T_RAW" ] && { printf "DUTY 100\n" > "$DEV"; exit 0; }
T=$(( T_RAW / 1000 ))

if   [ $T -le 38 ]; then D=30
elif [ $T -le 45 ]; then D=40
elif [ $T -le 52 ]; then D=55
elif [ $T -le 60 ]; then D=75
else D=100; fi

STATE=/run/fan-duty
PREV=$(cat "$STATE" 2>/dev/null || echo 40)
# 降温迟滞：降幅小于 10% 就不动
if [ "$D" -lt "$PREV" ] && [ $((PREV - D)) -lt 10 ]; then D=$PREV; fi
echo "$D" > "$STATE"
printf "DUTY %d\n" "$D" > "$DEV"
```

```ini
# /etc/systemd/system/fan-curve.service
[Unit]
Description=External fan curve

[Service]
Type=oneshot
ExecStart=/usr/local/bin/fan-curve.sh
```

```ini
# /etc/systemd/system/fan-curve.timer
[Unit]
Description=Run external fan curve

[Timer]
OnBootSec=30s
OnUnitActiveSec=30s

[Install]
WantedBy=timers.target
```

```bash
sudo chmod +x /usr/local/bin/fan-curve.sh
sudo systemctl enable --now fan-curve.timer
```

## 验证顺序

别一次接完就上电。按这个顺序排查，出错好定位：

1. **只接 5V 和 GND**，风扇应该全速转 → 验证供电和风扇本身
2. **接上 PWM**，`DUTY 30` 应该明显降速 → 验证 PWM 通路和极性
3. **接上 TACH**，`RPM` 应该有合理数值（6000 转的风扇空载约 5500~6200）→ 验证测速
4. **接进温控循环**，看 30 秒一轮的 duty 是否随温度变化

任何一步不通，就停在那一层查，别往下走。

下一条：踩坑清单 → [04-pitfalls.md](04-pitfalls.md)
