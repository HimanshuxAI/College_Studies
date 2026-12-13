# Unit 4: End Nodes & Gateways for IoT

**Course:** 23CSE3013 - Internet of Things  
**Unit:** IV - End Nodes & Gateways for IoT (9 hours) | **CO4: Choose appropriate IoT hardware platforms, gateways, and cloud services according to constraint and non-constraint conditions**  
**Prepared from:** `Unit_4_IoT.pptx` (113 slides) - Prof. Ujjwala N. Salunkhe. Syllabus: NodeMCU ESP32/8266 posting sensor data to gateway (pin configuration, Station/AP/STA-AP modes, NodeMCU as web server); basics of RPi board, pin diagram, pin configurations, installing OS on RPi (headless), connecting to network; programming in Python; edge device interfaces - digital input/output, PWM, I2C, SPI; sensors; ultrasonic sensor; servo motor.

---

## 0. How to use these notes

1. Section 1 frames the unit: **ESP32/ESP8266 = constrained end nodes; Raspberry Pi = gateway-class node** - the CO4 "choose per constraints" logic.
2. The **ESP32 vs ESP8266 table** (Section 4) and the **I2C vs SPI table** (Section 9.4) are the two guaranteed exam tables.
3. Sections 10-12 carry the **program-based questions** (RPi.GPIO functions, sensor interfacing code, servo/LCD) - practise writing them by hand.
4. Learn the **power-mode table** (Section 2.3) and the **pin-map tables** (Sections 2.2 and 7.3); examiners love exact numbers.
5. Revise with Sections 15-16 and practise with Section 17.

---

## 1. Unit map: end nodes vs gateways

| Role | Hardware | Why |
|---|---|---|
| **End node / constrained device** | ESP32, ESP8266 (NodeMCU) | Microcontroller SoC; Wi-Fi (and BT on ESP32) on chip; low cost, low power; programmed via Arduino IDE |
| **Gateway-class node** | Raspberry Pi (3/4) | Full **SBC (Small Board Computer)** running an **OS**; bridges sensor networks to the Internet/cloud; programmable in Python |

Flow to remember: sensor -> end node (ESP) -> gateway (RPi) -> cloud.

---

## 2. ESP32

### 2.1 What it is

- A **low-cost, low-power SoC series by Espressif Systems** with **Wi-Fi + dual-mode Bluetooth**; key feature: **dual-core or single-core Tensilica Xtensa LX6** microprocessor at **up to 240 MHz**.
- Highly integrated: built-in **antenna switches, RF balun, power amplifier, low-noise receive amplifier, filters, power-management modules, touch-sensitive pins, built-in hall-effect sensor and temperature sensor** - engineered for mobile devices, wearables, and IoT.
- **ESP32-WROOM-32** is the popular IoT module; its main part is the **ESP32-D0WDQ6 chip**, carrying an on-chip **Wi-Fi module, Bluetooth Low Energy module, and Bluetooth module** - one board instead of many off-the-shelf parts.
- Very low cost: about **Rs. 300**. **Two cores**, each controllable **separately**; variable clock **80-240 MHz**; special **ultra-low-power co-processor** - you can power off the main processors and let the ULP co-processor monitor peripherals (like GPIO pins) at low power.

### 2.2 ESP32 pinouts (WROOM-32)

| Pin group | Details |
|---|---|
| **Supply** | 5 V and 3.3 V power pins (can supply other devices/modules) |
| **GND** | 3 ground pins |
| **ADC** | **16 ADC pins** convert analog sensor voltages to digital; some converters connect to the **internal amplifier** for precise small-voltage measurement |
| **DAC** | **Two** digital-to-analog converters, **8-bit** accuracy |
| **Touchpads** | **10 pins** sensitive to capacitance changes - connect to PCB pads as **touch switches** |
| **SPI** | **Two** SPI interfaces (displays, SD/microSD cards, external flash, more) |
| **I2C** | **SDA** and **SCL** pins |
| **UART** | **Two** UART interfaces; transfer up to **5 Mbps**; **UART0 has CTS and RTS** |
| **EN** | Enable pin: **HIGH = enable, LOW = disable** the module |
| **GPIO** | **32 GPIO pins** with internal pull-up/pull-down; **GPIO6-GPIO11** (SCK/CLK, SDO/SD0, SDI/SD1, SHD/SD2, SWP/SD3, SCS/CMD) serve the **internal flash SPI** - **do not use them** |
| **PWM** | **Almost all I/O pins** support PWM (motors, LED light and colour, etc.) |

### 2.3 ESP32 power modes (5 modes - memorize the currents)

| Mode | What is active | Current |
|---|---|---|
| 1. All active | All Wi-Fi + Bluetooth transmitter/receiver parts | **80-260 mA** |
| 2. Modem sleep | Processor active; Wi-Fi and Bluetooth disabled | **3-20 mA** |
| 3. Light sleep | Main processor stops; **RTC + ULP co-processor** active | **~0.8 mA** |
| 4. Deep sleep (RTC only) | Only RTC unit active; Wi-Fi/BT communication data stored in RTC memory | **10-150 uA** |
| 5. Hibernation | All disabled except RTC timer + some RTC-connected I/O; timer or pins wake the chip | **~2.5 uA** |

### 2.4 Advantages, disadvantages, projects

- **Advantages:** successor to the ESP8266; pocket-friendly; **ultra-low power** via fine-resolution clock gating, multiple power modes, dynamic power scaling; **many more GPIOs** than ESP8266.
- **Disadvantages:** costs more than the ESP8266 (the text slide quotes $6-12 vs $4-6; the comparison table quotes $4-6 vs $2-4 - quote the table).
- **Projects:** smart home; sensor-based (all-in-one weather station shield, barometric sensor); data logging (temperature to MicroSD); web-based (ESP32 Access Point hosting a web server).

---

## 3. ESP8266 (ESP-12E NodeMCU)

- The dev board carries the **ESP-12E module** with the **ESP8266 chip: Tensilica Xtensa 32-bit LX106 RISC** microprocessor at **80-160 MHz adjustable** clock, **RTOS support**.
- **128 KB RAM + 4 MB flash** - just enough for the large strings of web pages and JSON/XML data IoT devices handle.
- **802.11 b/g/n HT40 Wi-Fi transceiver** integrated: it can **join a Wi-Fi network and reach the Internet**, or **create its own network** for other devices to connect to - making NodeMCU very versatile.

### 3.1 Power requirement

- Operating voltage **3.0-3.6 V** -> the board has an **LDO voltage regulator** holding **3.3 V**, supplying up to **600 mA** (the ESP8266 pulls up to **80 mA during RF transmissions**). Regulator output is broken out as the **3V3 pin** for external components.
- Power via the on-board **Micro-B USB connector**, or through the **VIN pin** from a regulated 5 V source.

### 3.2 Peripherals and I/O

**17 GPIO pins** broken out to headers on both sides, assignable to:

- **ADC channel** - a **10-bit** ADC (1 channel)
- **UART interface** - used to **load code serially**
- **PWM outputs** - dimming LEDs, controlling motors
- **SPI, I2C** - hooking up sensors and peripherals
- **I2S interface** - adding **sound** to projects

### 3.3 On-board switches, LED, and serial bridge

- Two buttons: **RST** (top-left; resets the chip) and **FLASH** (bottom-left; download button used while **upgrading firmware**).
- One **user-programmable LED connected to the D0 pin**.
- **CP2102 USB-to-UART bridge controller (Silicon Labs)** converts USB to serial so a computer can program and talk to the ESP8266.

### 3.4 Advantages, disadvantages, projects

- **Advantages:** low cost, reliability, easy market availability.
- **Disadvantages:** documentation was largely in **Mandarin** until the ESP8266 community translated programming details.
- **Projects:** geolocation tracking; wireless web server; pressure sensors on railway tracks to detect animal presence and raise alarms (avoiding animal deaths); smart plugs; humidity/temperature monitoring; even a DIY personal assistant (SIRI/Google Assistant/Alexa style).

---

## 4. ESP32 vs ESP8266 (the exam table)

| Feature | ESP32 | ESP8266 |
|---|---|---|
| CPU | **Dual-core Xtensa LX6 @ 160/240 MHz** | Single-core Xtensa LX106 @ 80/160 MHz |
| RAM | **520 KB SRAM** | 160 KB SRAM |
| ADC channels | **12-bit, up to 18 channels** | 10-bit, 1 channel |
| DAC support | **Yes (2 channels)** | Not available |
| Bluetooth | **Yes (Classic + BLE)** | Not available |
| Touch sensors | **Yes (up to 10)** | Not available |
| PWM | **Available on all GPIOs** | Limited GPIOs |
| I2C interfaces | **2 hardware** | 1 (software-based) |
| I2S interfaces | **2 fully featured** | 1 (limited) |
| CAN interface | Available (some variants) | Not available |
| Development framework | ESP-IDF, Arduino, MicroPython, etc. | Arduino, NodeMCU (Lua), MicroPython |
| RTOS support | **Built-in FreeRTOS** | Limited (external only) |
| Power consumption | Higher, **more modes** | Lower, fewer modes |
| GPIO pins | **30-36** | 17 |
| Typical price | $4-6 | $2-4 |

**Selection line (CO4):** need BLE, more ADC channels, DAC, dual-core muscle, or hardware PWM everywhere -> **ESP32**; need the cheapest possible Wi-Fi node with light duty -> **ESP8266**.

---

## 5. NodeMCU Wi-Fi modes

### 5.1 The three modes

| Mode | Behaviour |
|---|---|
| **Station (STA)** | ESP connects to an **existing Wi-Fi network as a client** - like a phone or laptop; can access the Internet and talk to other devices on that network |
| **Access Point (AP)** | ESP **creates its own network**; phones/computers connect directly to it - useful as a **central hub** for data exchange |
| **STA + AP** | Combines both: joins an existing network as client **while hosting its own network** - the ESP acts as an **intermediary between networks** |

### 5.2 Code essentials (Arduino IDE)

```c
// Station mode
WiFi.begin(ssid, password);              // connect
while (WiFi.status() != WL_CONNECTED) { delay(1000); }
Serial.println(WiFi.localIP());          // e.g. 192.168.1.3

// Access Point mode
WiFi.softAP(ssid, password);             // e.g. "Voyager31"/"DivideByZero"
Serial.println(WiFi.softAPIP());         // default 192.168.4.1

// Combined mode
WiFi.mode(WIFI_AP_STA);
WiFi.softAP(AP_SSID, AP_PASS);
WiFi.begin(WIFI_SSID, WIFI_PASS);
```

**Verification logic (often asked):**

- In **STA** mode the serial monitor prints an IP (e.g., 192.168.1.3) that you can **ping** from a shell; if the LAN is online, the ESP reaches any device on the web.
- In **AP-only** mode the ESP answers pings at **192.168.4.1**, but **websites time out / DNS fails** - the ESP itself is not connected to the Internet, so its subnet has **no route out**. Two stations connected to the same ESP AP **can ping each other** (same network).

---

## 6. Introduction to Raspberry Pi

- Earlier IoT platforms (ESP boards) are programmed through the **Arduino IDE**; the **Raspberry Pi 3 supports an operating system** through which it is programmed.
- The Raspberry Pi is the **most popular SBC (Small Board Computer)** in the world; it does nearly everything a desktop computer does and suits learners of all ages; it ships with the software needed for basic computing.
- To extend functionality you run an **OS**: the bridge between the user and Raspberry hardware - the crucial program that develops and executes programs, enables hardware-software communication, manages **CPU, memory, disk drives, printers**, establishes the **user interface**, and provides services for application software.
- **Raspbian is the official Raspberry Pi OS**; alternative operating systems also run on the Pi (the deck shows an OS-support slide).

---

## 7. Raspberry Pi GPIO pins

### 7.1 The header

- **GPIO (General Purpose Input/Output) pins** work as input or output, connecting the Pi to general-purpose I/O devices.
- GPIO is exposed over a **standard male header**; the **Raspberry Pi 3 Model B has a single 40-pin expansion header labelled "J8"** providing **28 GPIO pins** (pins 1, 2, 39, 40 are power/ground markers).

### 7.2 Two pin-numbering schemes

| Scheme | Refers to | RPi.GPIO name |
|---|---|---|
| **GPIO (BCM) numbering** | The number on the **Broadcom SoC** - always check the pin mapping | `GPIO.setmode(GPIO.BCM)` |
| **Physical numbering** | The **pin position on the 40-pin P1 header** - simple to count | `GPIO.setmode(GPIO.BOARD)` |

**Example (exam favourite):** physical pin **40** of the P1 header is **GPIO21** on the SoC:

```python
GPIO.setmode(GPIO.BCM);  GPIO.setup(21,  GPIO.OUT)
GPIO.setmode(GPIO.BOARD); GPIO.setup(40, GPIO.OUT)
```

### 7.3 Pin capabilities (pin-map table)

| Function | Pins |
|---|---|
| **PWM - software** | Available on **all pins** |
| **PWM - hardware** | **GPIO12, GPIO13, GPIO18, GPIO19** |
| **SPI0** | MOSI GPIO10; MISO GPIO9; SCLK GPIO11; CE0 GPIO8; CE1 GPIO7 |
| **SPI1** | MOSI GPIO20; MISO GPIO19; SCLK GPIO21; CE0 GPIO18; CE1 GPIO17; CE2 GPIO16 |
| **I2C** | Data GPIO2; Clock GPIO3 |
| **I2C EEPROM** | EEPROM Data GPIO0; EEPROM Clock GPIO1 |
| **Serial (UART)** | TX GPIO14; RX GPIO15 |

---

## 8. Programming the Raspberry Pi (Python and WiringPi)

### 8.1 RPi.GPIO functions

`RPi.GPIO` comes **preinstalled on Raspbian** (manual install: `pip install RPi.GPIO`); import it with `import RPi.GPIO as GPIO`.

| Function | Purpose |
|---|---|
| `GPIO.setmode(GPIO.BCM / GPIO.BOARD)` | Choose the pin-numbering system (BCM vs Physical) |
| `GPIO.setup(channel, direction, initial=..., pull_up_down=...)` | Set a pin as `GPIO.OUT` or `GPIO.IN`; optionally an initial value (`GPIO.HIGH`) and a pull resistor (`GPIO.PUD_UP` / `GPIO.PUD_DOWN`) |
| `GPIO.output(channel, state)` | Write the output state - `GPIO.HIGH` or `GPIO.LOW` (e.g., `GPIO.output(7, GPIO.HIGH)`) |
| `GPIO.input(channel)` | Read a pin's value (e.g., `GPIO.input(9)`) |
| `GPIO.setwarnings(False)` | Silence warnings |
| `GPIO.cleanup()` | Release the GPIO pins |

### 8.2 Worked example: control an LED with a switch (Python, BOARD numbering)

```python
import RPi.GPIO as GPIO
LED = 32            # pin 32 BOARD = GPIO18 BCM
Switch_input = 29   # pin 29 BOARD = GPIO27 BCM
GPIO.setwarnings(False)
GPIO.setmode(GPIO.BOARD)
GPIO.setup(LED, GPIO.OUT)
GPIO.setup(Switch_input, GPIO.IN, pull_up_down=GPIO.PUD_UP)
while True:
    if GPIO.input(Switch_input):
        GPIO.output(LED, GPIO.LOW)
    else:
        GPIO.output(LED, GPIO.HIGH)
```

### 8.3 WiringPi (C library)

- **WiringPi** is a **C library** giving easy access to the Pi's GPIO, designed to mirror Arduino's **Wiring** package; it supports the **UART port, SPI, I2C, and PWM**.

```c
#include <wiringPi.h>
#include <stdio.h>
int LED = 26;          /* wiringPi 26 = GPIO12 BCM = pin 32 */
int switchinput = 21;  /* wiringPi 21 = GPIO5  BCM = pin 29 */
int main() {
    wiringPiSetup();
    pinMode(LED, OUTPUT);
    pullUpDnControl(switchinput, PUD_UP);
    while (1) {
        if (digitalRead(switchinput)) digitalWrite(LED, LOW);
        else                          digitalWrite(LED, HIGH);
    }
}
```

- The same library exists for Python (`wiringpi`): `wiringpi.wiringPiSetup()`, `wiringpi.pinMode(ledPin, 1)`, then `digitalWrite` alternating 1/0 with `time.sleep(1)` blinks an LED.

---

## 9. Communication channels on the RPi

To talk to the external world the RPi supports **GPIO channels (all digital)** plus three buses: **SPI, I2C, UART**.

### 9.1 SPI (Serial Peripheral Interface)

- Developed by **Motorola in 1979**; sends **1 bit at a time via one channel**; a **synchronous** interface for **short distances** - data is sent in blocks/frames and the two devices are **synchronized by a clock**.
- One device is the **Master** (dictates the clock cycle); the other is the **Slave**; communication is normally **full duplex** (both can send simultaneously).
- The **Raspberry Pi 4 has 7 SPI busses** (per the slide).

**Data transmission:**

1. The master sends a **clock signal** and selects a slave through the **CS/SS line** - it drives the line **logic 0** because it is **active-low**.
2. If a wait period is needed (e.g., an ADC conversion), the master waits before clocking.
3. Full duplex: master -> slave on **MOSI**, slave -> master on **MISO**, synchronized by the **serial clock**.
4. Flexible choice of **rising or falling edge** to sample or shift data.

**The four SPI modes:** differ in **clock polarity (CPOL)** and **clock phase (CPHA)**, each 0 or 1. **CPOL 0 = LOW idle state, CPOL 1 = HIGH idle state**; **CPHA 0 = data sent on the falling edge, CPHA 1 = data sent on the rising edge** (slide wording). Master and slave must **agree on one of the four modes** before sending data.

**Advantages:** full duplex; high speed; good signal integrity; simple hardware interfacing.  
**Disadvantages:** needs **more pins than I2C**; **no formal standard**; typically **only one master**; **no hardware slave acknowledgment**.

**Setup:** `sudo apt-get install python3-spidev` (optionally with `python-spidev`); enable SPI with the desktop configuration manager or `sudo raspi-config`.

### 9.2 I2C (Inter-Integrated Circuit)

- A **serial bus interface connection protocol**, also called **TWI (Two-Wire Interface)**: only two wires - **SDA (serial data)** and **SCL (serial clock)**.
- **Acknowledgment-based**: the transmitter checks for an **ACK** from the receiver after transmitting, confirming successful reception.
- Works in **master mode and slave mode**. The **master alone controls SCL**; SDA exchanges data. Every device has a **7-bit or 10-bit unique address** - the master must address devices by that address; a slave responds only when addressed.
- **Open-drain bus**: devices can pull the line **low but cannot drive it high** (unknown state otherwise) -> **pull-up resistors are required on SCL and SDA**.
- Applications: reading **RTC (real-time clocks)**, accessing **external EEPROM**, sensor modules such as **gyros and magnetometers**.

### 9.3 I2C vs SPI (the exam table)

| Feature | I2C | SPI |
|---|---|---|
| Type | **Multi-master, multi-slave** | **Single-master, multi-slave** |
| Wires needed | **2 (SDA, SCL)** | **4+ (MOSI, MISO, SCLK, CS)** |
| Speed | **100 kHz to 3.4 Mbps** (commonly 400 kHz) | **Up to 20+ Mbps** |
| Addressing | **7-bit or 10-bit ID** | One **chip-select per device** |
| Bus sharing | **Excellent** (single bus for many) | Limited (needs extra GPIOs) |
| Full-duplex | **No** | **Yes** |
| Complexity | Simple wiring | More GPIOs and wiring |
| Best for | **Multiple sensors, RTCs, EEPROMs** | **High-speed ADCs, displays, SD cards** |

**When to use each:**

- **I2C:** many low-speed sensors; fewer GPIOs available; devices support I2C only.
- **SPI:** high-speed communication needed; full-duplex transfer; precise timing matters.

| Use case | Preferred interface | Reason |
|---|---|---|
| Multiple sensors | **I2C** | Simple wiring, addressing |
| Fast displays | **SPI** | High speed needed |
| Analog sensors (MCP3008) | **SPI** | SPI-based chip |
| RTC module (DS3231) | **I2C** | I2C-compatible, low bandwidth |
| SD card logging | **SPI** | Fast data transfer |

---

## 10. Analog read on the RPi (with worked numerical)

- The Pi's GPIOs read **only digital** signals: HIGH (3.3 V) or LOW (0 V) - **no in-between voltages**.
- To read varying voltages, connect an **external ADC chip** (or a microcontroller with inbuilt ADC) between sensor and Pi, over **I2C or SPI**:
  - **MCP3008:** 8-channel, 10-bit ADC over **SPI** - low cost; precision similar to an Arduino Uno.
  - **ADS1115:** 4-channel, 16-bit ADC over **I2C** (ADS1x15 family for more precision/features).

**Worked numerical (slide example):** reference voltage = operating voltage = 3.3 V, 1024 units:

```text
Each unit = 3.3 V / 1024 = 0.00322 V = 3.22 mV
e.g., reading 512  ->  512 x 3.22 mV = 1.65 V
```

**MCP3008 read (spidev):**

```python
import spidev, time
spi = spidev.SpiDev(); spi.open(0, 0)     # Bus 0, Device 0

def analog_read(channel):
    r = spi.xfer2([1, (8 + channel) << 4, 0])   # SPI transaction
    return ((r[1] & 3) << 8) + r[2]             # filter data bits

while True:
    reading = analog_read(0)
    voltage = reading * 3.3 / 1024
    print("Reading=%d Voltage=%f" % (reading, voltage))
    time.sleep(1)
```

---

## 11. UART / Serial communication

- **UART = Universal Asynchronous Receiver/Transmitter**: a **hardware circuit** for serial communication between two devices.
- Connection is simple: one wire transmits (**TX**), one receives (**RX**); **only two UART devices** can be connected together. UART converts data into **packets** for sending and rebuilds data from received packets.

**Sending:** the transmitter converts data bytes to **bits**, splits them into **packets**, and sends each packet via TX. Every packet contains: **start bit, data frame, parity bit, stop bits**.

**Receiving:**

1. The receiver checks the packet (via RX) for errors by **counting the 1s and comparing with the parity bit**.
2. If clean, it **strips start, stop, and parity bits** to recover the data frame; several packets may be needed to rebuild the whole byte.
3. The rebuilt byte goes into the **UART buffer**.
4. The parity bit detects **data loss** - a bit that changed state in transit. Causes of bit flips: **transmission distance, magnetic radiation, mismatched baud rates**, among others.

---

## 12. Sensor interfacing cookbook (with RPi)

### 12.1 Ultrasonic sensor (HC-SR04 style)

Send a 10-microsecond HIGH pulse on TRIG; time the echo pulse on ECHO; distance uses the speed of sound:

```python
GPIO.output(TRIG_PIN, GPIO.HIGH); time.sleep(0.00001)   # 10 us
GPIO.output(TRIG_PIN, GPIO.LOW)
# measure pulse_duration between echo rise and fall
distance = pulse_duration * 34300 / 2                   # cm
# equivalent shortcut: distance = round(pulse_duration * 17150, 2)
```

(with `TRIG_PIN = 11`, `ECHO_PIN = 18`, BCM numbering; the factor 34300/2 = 17150 converts round-trip time to one-way distance in cm.)

### 12.2 Case study: DHT11 - can it use I2C?

**No.** The DHT11 speaks a proprietary single-wire digital protocol, not I2C - connect its data pin to a **GPIO** (e.g., BCM 17 / `board.D17`) and use the Adafruit library:

```bash
pip3 install adafruit-circuitpython-dht
sudo apt install libgpiod2
```

```python
import time, board, adafruit_dht
dhtDevice = adafruit_dht.DHT11(board.D17)
while True:
    try:
        temperature_c = dhtDevice.temperature
        humidity = dhtDevice.humidity
        print("Temp: {:.1f} C  Humidity: {}%".format(temperature_c, humidity))
    except RuntimeError as error:   # DHT reads fail often - keep going
        print(error.args[0])
    time.sleep(2.0)
```

### 12.3 DS18B20 temperature sensor (1-Wire)

1. Install the library: `sudo pip3 install w1thermsensor`.
2. Enable the interface: Raspberry Pi Configuration -> **Interfaces tab -> enable 1-Wire** -> reboot.
3. Code:

```python
import time
from w1thermsensor import W1ThermSensor
sensor = W1ThermSensor()
while True:
    temperature = sensor.get_temperature()
    print("The temperature is %s celsius" % temperature)
    time.sleep(1)
```

**Making it IoT:** sign up on **Dataplicity**, paste the generated code into the Pi's terminal - it downloads files, **registers the device with the Dataplicity server**, configures the system, and runs the **remote agent**; click Done to open a **remote shell**, then `sudo python temperature.py`. Result: an IoT-based temperature monitor (RPi + DS18B20 + Dataplicity).

### 12.4 IR sensor and PIR motion sensor

```python
# IR sensor + buzzer (BOARD): sensor = 16, buzzer = 18
if GPIO.input(sensor):
    GPIO.output(buzzer, True)   # "Object Detected"
else:
    GPIO.output(buzzer, False)

# PIR motion + LED (BOARD): PIR_input = 29, LED = 32
if GPIO.input(PIR_input):
    GPIO.output(LED, GPIO.HIGH)   # motion detected
else:
    GPIO.output(LED, GPIO.LOW)
```

### 12.5 Accelerometers over I2C: ADXL345 and MPU6050

**ADXL345 setup:** enable I2C in the Pi configuration; `sudo apt-get install python3-dev python3-pip python3-smbus i2c-tools -y`; detect with `sudo i2cdetect -y 1`; then:

```python
import time, board, busio, adafruit_adxl34x
i2c = busio.I2C(board.SCL, board.SDA)
accelerometer = adafruit_adxl34x.ADXL345(i2c)
while True:
    print("%f %f %f" % accelerometer.acceleration)
    time.sleep(1)
```

**MPU6050** (one slide line says MPU9250; the module interfaced is the MPU6050) talks **I2C at address 0x68**:

- Library route: `from mpu6050 import mpu6050; sensor = mpu6050(0x68)`; read `get_accel_data()`, `get_gyro_data()`, `get_temp()`.
- Raw **smbus** route: registers **PWR_MGMT_1 = 0x6B, SMPLRT_DIV = 0x19, CONFIG = 0x1A, GYRO_CONFIG = 0x1B, INT_ENABLE = 0x38**; data registers **ACCEL XOUT_H = 0x3B (Y 0x3D, Z 0x3F)** and **GYRO XOUT_H = 0x43 (Y 0x45, Z 0x47)**; `read_raw_data` concatenates high<<8 | low and converts to signed (>32768 -> minus 65536); scale: **acceleration / 16384.0**, **gyro / 131.0** (full-scale range +/- 250 as per the sensitivity scale factor).

---

## 13. Actuators and displays

### 13.1 Servo motor (PWM)

- A servo is a **DC-motor type** device converting electrical energy to mechanical via magnetic force; unlike a continuously rotating DC motor, it rotates **to a specified angle** (not continuous, not a full 360 degrees); **precise control of a narrow range** comes from **position information carried by a PWM signal**.
- Most servos span **0-180 degrees**. Popular models: **SG90 (Tower Pro)** - small, light, high output power, rotates **180 degrees (90 each way)**; **MG996R** - high-torque digital servo, rotates **120 degrees (60 each way)**; both share a similar duty cycle and PWM period. Three wires: **ground, signal, power**.

| Position | Angle | Duty cycle | Duty % |
|---|---|---|---|
| Left | -90 degrees | 1 ms | 5% |
| Neutral | 0 degrees | 1.5 ms | 7.5% |
| Right | +90 degrees | 2 ms | 10% |

```python
import RPi.GPIO as GPIO
from time import sleep
GPIO.setmode(GPIO.BOARD)
GPIO.setup(11, GPIO.OUT)          # servo signal pin
pwm = GPIO.PWM(11, 50)            # 50 Hz PWM
pwm.start(0)
pwm.ChangeDutyCycle(5)   # left  -90 degrees
sleep(1)
pwm.ChangeDutyCycle(7.5) # neutral
sleep(1)
pwm.ChangeDutyCycle(10)  # right +90 degrees
sleep(1)
pwm.stop(); GPIO.cleanup()
```

### 13.2 LCD (16x2)

- The **16x2 LCD** (16 columns, 2 rows) is the most common alphanumeric display; variants include **16x1 and 16x4**. Each character = **5x10 = 50 pixels**; the panels are compatible with the **Hitachi HD44780 driver** controlling the pixels.
- Parallel (Adafruit) wiring: `lcd_rs = D26, lcd_en = D19, lcd_d7 = D27, lcd_d6 = D22, lcd_d5 = D24, lcd_d4 = D25, backlight = D4`; then `character_lcd.Character_LCD_Mono(...)`, write with `lcd.message` and position with `lcd.cursor_position(column, row)`, clear with `lcd.clear()`.
- **LCD via I2C backpack:** VCC -> 5 V (pin 4); GND -> GND (pin 6); **SDA -> GPIO2 (pin 3)**; **SCL -> GPIO3 (pin 5)**. Add kernel modules (`i2c-bcm2835`, `i2c-bcm2708`, `i2c-dev`) to `/etc/modules`, reboot, run `sudo i2cdetect -y 1` - the backpack shows at **0x27 or 0x3F** (note the address for later use).

---

## 14. Common exam mistakes

1. Swapping the roles: ESP32/8266 are **end nodes**, the RPi is the **gateway-class SBC running an OS**.
2. Saying ESP8266 has Bluetooth or a DAC - **neither**; BLE (Classic + BLE) is **ESP32-only**.
3. Writing ESP32 ADC as 10-bit/1 channel - that is the **ESP8266**; ESP32 is **12-bit, up to 18 channels** (the pinout slide also cites 16 ADC pins - quote the table for the comparison question).
4. Confusing power-mode currents: light sleep **0.8 mA** (RTC + ULP), deep sleep **10-150 uA** (RTC only), hibernation **2.5 uA** (RTC timer + pins only).
5. Using GPIO6-GPIO11 on ESP32 - they belong to the **internal flash SPI**.
6. Saying AP mode gives Internet - AP-only has **no route out** (websites time out); stations on the same AP ping each other only.
7. Mixing BCM and BOARD: physical pin **40 = GPIO21 (BCM)**; BCM numbers refer to the **SoC**, BOARD to the **P1 header position**.
8. Forgetting hardware PWM is only on **GPIO12/13/18/19** (software PWM works on all pins).
9. Calling SPI multi-master or I2C single-master - **SPI = single-master multi-slave; I2C = multi-master multi-slave**.
10. Missing I2C's **pull-up resistors** (open-drain bus) or its **ACK-based** nature.
11. Quoting I2C speed as 20+ Mbps - I2C is **100 kHz-3.4 Mbps (commonly 400 kHz)**; **SPI** reaches 20+ Mbps.
12. UART packet order: **start bit, data frame, parity bit, stop bits** - not parity first; and only **two** UART devices connect.
13. Interfacing DHT11 through I2C - it is a **single-wire GPIO** sensor with the Adafruit library.
14. Forgetting the RPi needs an **external ADC** (MCP3008 via SPI, ADS1115 via I2C) because GPIOs are digital-only.
15. Ultrasonic formula: distance = **pulse_duration x 34300 / 2** cm (the /2 is the round trip) - equivalently x 17150.
16. Servo numbers: neutral = **1.5 ms = 7.5%** duty at **50 Hz**; left 5%, right 10%; SG90 = 180 degrees, MG996R = 120 degrees.
17. MPU6050 address is **0x68**; the I2C LCD backpack is **0x27 or 0x3F**.
18. Saying the 16x2 LCD character grid is 5x8 per the slides - the deck states **5x10 = 50 pixels** per character with the **HD44780** driver.

---

## 15. Rapid revision

### 15.1 One-line definitions

| Term | Definition |
|---|---|
| ESP32 | Espressif low-cost low-power SoC; dual-core LX6 up to 240 MHz; Wi-Fi + dual-mode BT; ULP co-processor |
| ESP32-WROOM-32 | Popular IoT module built on the ESP32-D0WDQ6 chip |
| ULP co-processor | Ultra-low-power processor monitoring peripherals while the main cores are off |
| ESP32 power modes | 5 levels: 80-260 mA -> 3-20 mA -> 0.8 mA -> 10-150 uA -> 2.5 uA |
| EN pin | ESP32 enable: HIGH on, LOW off |
| ESP8266 / ESP-12E | NodeMCU module: LX106 @ 80-160 MHz, 128 KB RAM, 4 MB flash, 802.11 b/g/n HT40 |
| LDO regulator | Holds ESP8266 supply at 3.3 V, up to 600 mA (RF peaks 80 mA) |
| CP2102 | Silicon Labs USB-to-UART bridge used to program the NodeMCU |
| RST / FLASH buttons | Reset / firmware-download buttons on NodeMCU |
| STA mode | ESP joins an existing Wi-Fi network as a client |
| AP mode | ESP creates its own network (default IP 192.168.4.1, no Internet route) |
| STA+AP (WIFI_AP_STA) | Client on one network + hub of its own simultaneously |
| SBC | Small Board Computer - the Raspberry Pi category |
| Raspbian | Official Raspberry Pi OS |
| J8 header | RPi 3 Model B 40-pin expansion header exposing 28 GPIO |
| BCM vs BOARD | SoC GPIO number vs P1-header physical position |
| Hardware PWM pins | GPIO12, 13, 18, 19 (software PWM: all pins) |
| SPI0 / SPI1 | MOSI 10/20, MISO 9/19, SCLK 11/21, CE 8+7 / 18+17+16 |
| I2C pins | Data GPIO2, Clock GPIO3 (EEPROM: GPIO0/GPIO1); UART: TX GPIO14, RX GPIO15 |
| RPi.GPIO | Preinstalled Python GPIO package; setmode/setup/output/input/cleanup |
| WiringPi | C library mirroring Arduino Wiring; supports UART, SPI, I2C, PWM |
| SPI | Motorola 1979; synchronous serial, full duplex, master clocks, CS active-low |
| CPOL / CPHA | Clock polarity (idle level) and phase (edge); four SPI modes |
| I2C / TWI | Two-wire (SDA+SCL) acknowledgment-based bus; 7/10-bit addresses; open-drain + pull-ups |
| MCP3008 | 8-channel 10-bit SPI ADC (Uno-like precision) |
| ADS1115 | 4-channel 16-bit I2C ADC |
| UART packet | Start bit, data frame, parity bit, stop bits; only two devices; buffer on receive |
| Parity bit | Receiver counts 1s to detect data loss (distance, radiation, baud mismatch) |
| DHT11 | Single-wire temp/humidity sensor; adafruit-circuitpython-dht; NOT I2C |
| DS18B20 | 1-Wire digital temperature sensor; w1thermsensor library |
| Dataplicity | Remote-shell service: agent registers the Pi, enabling web terminal access |
| ADXL345 | I2C accelerometer (adafruit_adxl34x; i2cdetect -y 1) |
| MPU6050 | I2C accel+gyro+temp at 0x68; accel /16384, gyro /131 |
| Servo motor | PWM-positioned DC motor, 0-180 degrees; 1/1.5/2 ms = 5/7.5/10% duty |
| SG90 / MG996R | 180-degree hobby servo / 120-degree high-torque digital servo |
| 16x2 LCD | 16 cols x 2 rows, 5x10 pixels per char, HD44780 driver; I2C backpack 0x27/0x3F |

### 15.2 Mnemonics

- ESP32 power ladder: **"All Active - Modem Off - Light Sleep - Deep Sleep - Hibernate"** with currents **"hundreds, tens, under-one-milli, micros, micros"**.
- ESP32-only extras over ESP8266: **"Bluetooth, DAC, Touch, CAN, Dual-core, More-ADC"**.
- Wi-Fi modes: **"Client, Host, Both"** = STA, AP, STA+AP.
- RPi buses: **"SPI Speeds, I2C Shares, UART Pairs"** (SPI = speed, I2C = shared bus + addresses, UART = one pair).
- I2C vs SPI core line: **"I2C: two wires, addresses, multi-master, no duplex; SPI: four wires, chip-select, one master, full duplex."**
- UART packet: **"Start-Data-Parity-Stop"** (S-D-P-S).
- Servo duty: **"5-7.5-10 for left-neutral-right."**

### 15.3 Quick reference

```text
ESP32   : dual-core LX6 240 MHz | 520 KB SRAM | 12-bit ADC x18 | 2 DAC | BT C+BLE
          | 10 touch | 32 GPIO (avoid 6-11) | 2 SPI, 2 UART (5 Mbps), I2C SDA/SCL
          | power: 80-260 mA / 3-20 mA / 0.8 mA / 10-150 uA / 2.5 uA | ~Rs. 300
ESP8266 : LX106 80-160 MHz | 128 KB RAM + 4 MB flash | 802.11 b/g/n | 17 GPIO
          | 10-bit ADC x1 | LDO 3.3 V 600 mA | CP2102 bridge | RST+FLASH | LED on D0
Modes   : STA = client | AP = hub (192.168.4.1, no internet) | WIFI_AP_STA = both
RPi     : SBC + OS (Raspbian) | 40-pin J8, 28 GPIO | BCM vs BOARD (pin40 = GPIO21)
          | HW PWM 12/13/18/19 | I2C GPIO2/3 | UART TX14/RX15
SPI     : Motorola 1979 | sync, full duplex | CS active-low | 4 modes (CPOL, CPHA)
          | 20+ Mbps | more pins | one master | no slave ACK
I2C     : SDA+SCL | ACK-based | 7/10-bit address | open-drain -> pull-ups
          | 100 kHz-3.4 Mbps (400 kHz common) | multi-master | RTC/EEPROM/gyro
ADC     : RPi GPIOs digital only | MCP3008 SPI 8-ch 10-bit | ADS1115 I2C 4-ch 16-bit
          | 3.3 V / 1024 = 3.22 mV per unit
UART    : TX/RX | start-data-parity-stop | parity = 1s count | buffer | 2 devices only
Sensors : ultrasonic d = t*34300/2 cm | DHT11 GPIO single-wire | DS18B20 1-Wire
          | IR pin16/buzzer18 | PIR 29->LED 32 | ADXL345 I2C | MPU6050 0x68
Actuators: servo 50 Hz PWM 5/7.5/10% | LCD 16x2 HD44780, I2C backpack 0x27/0x3F
```

---

## 16. Exam scenario frameworks (CO4 = "choose per constraints")

### 16.1 "Select the platform" answer

```text
1. Extract constraints: cost, power budget, Wi-Fi/BLE need, ADC/DAC need,
   OS/processing need, GPIO count.
2. Constrained battery node with wireless -> ESP32 (BLE/DAC/more ADC) or
   ESP8266 (cheapest Wi-Fi only).
3. Gateway duties (OS, cloud bridging, multiple buses, heavy processing)
   -> Raspberry Pi.
4. Justify with the comparison table rows (Section 4).
```

### 16.2 "Which interface for this peripheral?" answer

```text
1. Name the peripheral class (sensor cluster, fast display, RTC, SD card,
   analog sensor).
2. Apply the use-case table (Section 9.3): I2C for many low-speed shared-bus
   devices; SPI for high-speed/full-duplex (MCP3008, displays, SD).
3. Add one line on wiring/addressing trade-off.
```

### 16.3 "Write a program" answer

```text
1. import RPi.GPIO as GPIO; setmode(BCM or BOARD); setup() pins with
   direction (+ pull_up_down for inputs).
2. Loop: input()/output() (or PWM: GPIO.PWM(pin, 50) + ChangeDutyCycle).
3. cleanup() at the end; explain the wiring pins used.
```

---

## 17. Practice questions

### 17.1 MCQs

1. The ESP32's processor is:
   - A) ARM Cortex-M4
   - B) Tensilica Xtensa LX6 up to 240 MHz
   - C) Tensilica Xtensa LX106 only
   - D) Broadcom BCM2711

2. Which feature does the ESP32 have but the ESP8266 lacks?
   - A) Wi-Fi
   - B) 10-bit ADC
   - C) Bluetooth Classic + BLE
   - D) UART

3. The ESP8266 NodeMCU has how many GPIO pins?
   - A) 13
   - B) 17
   - C) 32
   - D) 40

4. In ESP32 deep sleep (only the RTC unit active), current draw is:
   - A) 80-260 mA
   - B) 3-20 mA
   - C) about 0.8 mA
   - D) 10-150 uA

5. The ESP32 mode drawing about 2.5 uA keeps alive:
   - A) both cores
   - B) Wi-Fi and Bluetooth
   - C) the RTC timer and some RTC-connected I/O pins
   - D) the ULP only

6. Which ESP32 pins are reserved for internal flash SPI (avoid using)?
   - A) GPIO0-GPIO5
   - B) GPIO6-GPIO11
   - C) GPIO12-GPIO15
   - D) GPIO34-GPIO39

7. The default IP address of an ESP8266 access point is:
   - A) 192.168.1.1
   - B) 192.168.4.1
   - C) 10.0.0.1
   - D) 172.16.0.1

8. Physical pin 40 of the RPi P1 header corresponds to which BCM GPIO?
   - A) GPIO18
   - B) GPIO20
   - C) GPIO21
   - D) GPIO40

9. Hardware PWM on the Raspberry Pi is available on:
   - A) all GPIO pins
   - B) GPIO12, 13, 18, 19
   - C) GPIO2 and GPIO3 only
   - D) GPIO14 and GPIO15 only

10. Which statement about I2C and SPI is TRUE?
    - A) SPI is multi-master; I2C is single-master
    - B) I2C is multi-master; SPI is single-master
    - C) Both are multi-master
    - D) Both are single-master

11. I2C needs pull-up resistors because the bus is:
    - A) push-pull
    - B) open-drain
    - C) tri-state
    - D) differential

12. Commonly quoted I2C speed is:
    - A) 400 kHz
    - B) 20 Mbps
    - C) 115.2 kbps
    - D) 1 Gbps

13. Which ADC pairs correctly?
    - A) MCP3008 - 4-channel 16-bit I2C
    - B) ADS1115 - 8-channel 10-bit SPI
    - C) MCP3008 - 8-channel 10-bit SPI
    - D) ADS1115 - 8-channel 12-bit UART

14. A UART packet consists of:
    - A) stop bit, parity, data, start
    - B) start bit, data frame, parity bit, stop bits
    - C) address, data, CRC
    - D) preamble, header, payload

15. For a 50 Hz hobby servo, the neutral (0 degrees) duty cycle is:
    - A) 1 ms (5%)
    - B) 1.5 ms (7.5%)
    - C) 2 ms (10%)
    - D) 2.5 ms (12.5%)

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | Dual/single-core LX6, up to 240 MHz |
| 2 | C | ESP8266 has no Bluetooth |
| 3 | B | 17 GPIO on NodeMCU |
| 4 | D | RTC-only mode = 10-150 uA |
| 5 | C | Hibernation: RTC timer + RTC I/O, 2.5 uA |
| 6 | B | GPIO6-11 = internal flash SPI |
| 7 | B | softAPIP default 192.168.4.1 |
| 8 | C | Pin 40 BOARD = GPIO21 BCM |
| 9 | B | Hardware PWM on 12/13/18/19 |
| 10 | B | I2C multi-master, SPI single-master |
| 11 | B | Open-drain lines need pull-ups |
| 12 | A | 100 kHz-3.4 Mbps, commonly 400 kHz |
| 13 | C | MCP3008 = 8-ch 10-bit SPI |
| 14 | B | Start-data-parity-stop |
| 15 | B | Neutral = 1.5 ms = 7.5% |

---

### 17.2 Short-answer questions

**Q1. Give five key features of the ESP32.**

**Answer:** Dual-core Xtensa LX6 up to 240 MHz (cores separately controllable); Wi-Fi + dual-mode Bluetooth; 520 KB SRAM; 12-bit ADC up to 18 channels + two 8-bit DACs; ultra-low-power co-processor with five power modes down to 2.5 uA; rich integration (touch pins, hall sensor, temperature sensor). (Any five.)

---

**Q2. List the five ESP32 power modes with their current ranges.**

**Answer:** All active (Wi-Fi + BT): 80-260 mA; modem sleep (processor on, radios off): 3-20 mA; light sleep (RTC + ULP): ~0.8 mA; deep sleep (RTC only, radio data in RTC memory): 10-150 uA; hibernation (RTC timer + RTC I/O only, wake by timer/pins): ~2.5 uA.

---

**Q3. What peripherals can the ESP8266 NodeMCU's 17 GPIO pins serve?**

**Answer:** A 10-bit ADC channel (1); UART (loads code serially); PWM outputs (LED dimming, motor control); SPI and I2C for sensors/peripherals; I2S for sound. Plus RST/FLASH buttons, D0 LED, CP2102 USB-UART bridge.

---

**Q4. Differentiate STA, AP, and STA+AP NodeMCU modes.**

**Answer:** STA: joins an existing Wi-Fi network as a client (Internet access). AP: creates its own network for direct connections (default IP 192.168.4.1; no Internet route). STA+AP (WiFi.mode(WIFI_AP_STA)): client on one network while hosting its own - acts as an intermediary between networks.

---

**Q5. Explain BCM vs BOARD pin numbering on the Raspberry Pi.**

**Answer:** BCM (GPIO) numbering refers to the Broadcom SoC pin numbers - always consult the mapping; BOARD (physical) numbering refers to the pin's position on the 40-pin P1 header - simply count. In RPi.GPIO: `GPIO.setmode(GPIO.BCM)` or `GPIO.setmode(GPIO.BOARD)`; physical pin 40 = GPIO21 BCM.

---

**Q6. Give any four differences between I2C and SPI.**

**Answer:** Multi-master vs single-master; 2 wires (SDA/SCL) vs 4+ (MOSI/MISO/SCLK/CS); 100 kHz-3.4 Mbps (commonly 400 kHz) vs 20+ Mbps; addressing by 7/10-bit ID vs per-device chip-select; no full duplex vs full duplex; excellent bus sharing vs extra GPIOs; simple wiring vs more wiring. (Any four.)

---

**Q7. Why does the Raspberry Pi need an external ADC? Name two popular chips.**

**Answer:** RPi GPIOs are digital-only (HIGH 3.3 V / LOW 0 V - no in-between voltages), so varying sensor voltages need an external ADC over I2C or SPI: MCP3008 (8-channel, 10-bit, SPI) or ADS1115 (4-channel, 16-bit, I2C). With a 3.3 V reference and 1024 units, one unit = 3.22 mV.

---

**Q8. How does a servo motor's PWM signal map to position?**

**Answer:** A 50 Hz PWM signal's duty cycle encodes the angle: 1 ms (5%) = -90 degrees (left), 1.5 ms (7.5%) = 0 degrees (neutral), 2 ms (10%) = +90 degrees (right); most servos span 0-180 degrees (SG90), with the MG996R spanning 120 degrees; three wires: ground, signal, power.

---

### 17.3 Long-answer questions

**Q1. Describe the ESP32: SoC features, the WROOM-32 module, and the complete pinout groups.**

**Answer:** Espressif SoC, LX6 up to 240 MHz, Wi-Fi + dual-mode BT, integration list (antenna switches, RF balun, PA, LNA, filters, power management, touch pins, hall + temperature sensors); WROOM-32 = D0WDQ6 chip with on-chip Wi-Fi/BLE/BT; two separately controlled cores, 80-240 MHz, ULP co-processor; then every pinout group: supply (5 V/3.3 V), 3x GND, 16 ADC, 2x 8-bit DAC, 10 touchpads, 2 SPI, I2C SDA/SCL, 2 UART (5 Mbps, UART0 CTS/RTS), EN, 32 GPIO (avoid 6-11), PWM on almost all pins; cost ~Rs. 300; advantages/disadvantages + projects.

---

**Q2. Explain the ESP8266 NodeMCU: module, memory, power requirement, peripherals, switches/LED, and serial bridge.**

**Answer:** ESP-12E with LX106 32-bit RISC @ 80-160 MHz + RTOS; 128 KB RAM + 4 MB flash for web-page/JSON strings; 802.11 b/g/n HT40 (join or create networks); power: 3.0-3.6 V via LDO at 3.3 V/600 mA (RF peaks 80 mA), 3V3 pin out, Micro-B USB or VIN 5 V; 17 GPIO with 10-bit ADC, UART, PWM, SPI/I2C/I2S; RST + FLASH buttons, D0 LED; CP2102 USB-UART bridge; advantages/disadvantages (Mandarin docs) + projects (railway animal alarm, smart plugs, web server, assistant).

---

**Q3. Compare ESP32 and ESP8266 in tabular form and state when each should be chosen.**

**Answer:** The full 15-row table (Section 4): CPU, RAM, ADC, DAC, Bluetooth, touch, PWM, I2C, I2S, CAN, frameworks, RTOS, power, GPIO count, price. Choice line: ESP32 for BLE/DAC/touch/many-ADC/dual-core applications; ESP8266 for the cheapest Wi-Fi-only nodes; note both run Arduino/MicroPython, ESP32 adds ESP-IDF and built-in FreeRTOS.

---

**Q4. Explain the NodeMCU Wi-Fi modes with code and the connectivity verification for each.**

**Answer:** STA (WiFi.begin + WL_CONNECTED loop + localIP; ping the IP; Internet reachable if LAN is online); AP (softAP with SSID/password; softAPIP default 192.168.4.1; pings answered but websites time out - no route to the Internet; two stations on the AP can ping each other); STA+AP (WiFi.mode(WIFI_AP_STA), softAP + begin, both IPs printed; intermediary role). Include the sketch snippets from Section 5.2.

---

**Q5. Describe the Raspberry Pi GPIO system: header, numbering schemes, capabilities, and the RPi.GPIO programming functions with the LED-switch example.**

**Answer:** 40-pin J8 header with 28 GPIO on RPi 3 Model B; BCM vs BOARD numbering (pin 40 = GPIO21 example); capabilities: software PWM all pins, hardware PWM 12/13/18/19; SPI0/SPI1 pin maps; I2C GPIO2/3 (+ EEPROM 0/1); UART TX14/RX15; RPi.GPIO functions (setmode, setup with initial/pull_up_down, output, input, cleanup); the LED-switch program (Section 8.2) and the WiringPi C equivalent.

---

**Q6. Explain SPI and I2C in detail and compare them; give the use-case table.**

**Answer:** SPI: Motorola 1979, synchronous, master/slave, full duplex, CS active-low, MOSI/MISO with shared clock, rising/falling edge sampling, four CPOL/CPHA modes, advantages (speed, duplex, signal integrity) and disadvantages (pins, no standard, one master, no ACK), spidev installation. I2C: TWI, SDA/SCL, ACK-based, master/slave modes, 7/10-bit addressing, open-drain + pull-ups, applications (RTC, EEPROM, gyro/magnetometer). Then the 8-row comparison table + when-to-use + the five use cases (Section 9.3).

---

**Q7. Explain UART serial communication: connection, packet structure, and the receive-side procedure.**

**Answer:** UART definition (hardware circuit, asynchronous serial); TX/RX single pair, only two devices; sending: bytes -> bits -> packets (start bit, data frame, parity bit, stop bits) out via TX; receiving: error check by counting 1s vs parity bit, strip framing bits, rebuild byte from frames into the UART buffer; parity detects bit flips caused by distance, magnetic radiation, baud mismatch.

---

**Q8. Describe the interfacing of any three sensors/devices with the RPi, including libraries and code outline.**

**Answer:** Pick three: ultrasonic (TRIG pulse 10 us, echo timing, distance = duration x 34300/2 cm); DHT11 (not I2C - single-wire GPIO, adafruit-circuitpython-dht + libgpiod2, board.D17, temperature/humidity with RuntimeError handling); DS18B20 (w1thermsensor, 1-Wire interface enabled + reboot, get_temperature; Dataplicity remote-shell IoT extension); MPU6050 (I2C 0x68, mpu6050 library or smbus registers, accel/16384 and gyro/131 scaling); IR/PIR digital read examples; servo PWM (5/7.5/10%); LCD 16x2 (HD44780, parallel pin map or I2C backpack at 0x27/0x3F via i2cdetect).

---

## 18. Glossary

| Term | Meaning |
|---|---|
| SoC | System on Chip - CPU, radio, and peripherals on one chip (ESP32/ESP8266) |
| LX6 / LX106 | Tensilica Xtensa cores: dual-core in ESP32, single-core in ESP8266 |
| ULP | Ultra-Low-Power co-processor of the ESP32 |
| RF balun | Balanced-unbalanced transformer integrated in the ESP32 radio front end |
| Hall-effect sensor | Magnetic-field sensor built into the ESP32 |
| LDO regulator | Low-dropout linear regulator (3.3 V rail on NodeMCU) |
| HT40 | 40 MHz-wide 802.11n channel mode supported by the ESP8266 radio |
| softAP | ESP function creating a software access point |
| WL_CONNECTED | ESP Wi-Fi status constant meaning successfully joined |
| SBC | Small Board Computer (Raspberry Pi category) |
| J8 / P1 | The Pi's 40-pin expansion header labels |
| BCM | Broadcom SoC GPIO numbering scheme |
| WiringPi | Arduino-style C (and Python) GPIO library for the Pi |
| MOSI / MISO | SPI Master-Out-Slave-In / Master-In-Slave-Out data lines |
| SCLK / CS(SS) | SPI serial clock / chip-select (active-low slave select) |
| CPOL / CPHA | SPI clock polarity and phase - define the 4 modes |
| SDA / SCL | I2C serial data / serial clock lines |
| TWI | Two-Wire Interface = I2C |
| SMBus | System Management Bus - I2C access API (python3-smbus) |
| i2cdetect | Command-line I2C address scanner (`-y 1` = bus 1) |
| spidev / SpiDev | Linux SPI driver / Python SPI interface |
| xfer2 | spidev full-duplex transaction keeping CS asserted |
| Baud rate | UART symbols-per-second setting; mismatches corrupt data |
| HC-SR04-style trig/echo | Ultrasonic ranging: trigger pulse in, echo pulse timed |
| 1-Wire | DS18B20's single-wire bus protocol |
| Dataplicity agent | Remote-access daemon linking the Pi to a browser terminal |
| Duty cycle | Fraction of the PWM period spent HIGH (servo position encoding) |
| HD44780 | Hitachi driver IC inside character LCDs |
| I2C backpack | PCF8574-based adapter (0x27/0x3F) driving an LCD over I2C |

---

## 19. Unit 4 checklist

- [ ] State ESP32's core features (LX6, 240 MHz, dual-mode BT, ULP) and the WROOM-32/D0WDQ6 lineage.
- [ ] Recite all ESP32 pinout groups (16 ADC, 2 DAC, 10 touch, 2 SPI, 2 UART @ 5 Mbps, EN, 32 GPIO, avoid 6-11).
- [ ] Reproduce the 5-mode power table with current ranges.
- [ ] Describe ESP8266: LX106 @ 80-160 MHz, 128 KB RAM + 4 MB flash, 802.11 b/g/n, LDO 3.3 V/600 mA, 17 GPIO, CP2102.
- [ ] Fill the 15-row ESP32 vs ESP8266 table and justify a platform choice (CO4).
- [ ] Explain STA, AP, and STA+AP modes with code and the 192.168.4.1/no-Internet reasoning.
- [ ] Describe the RPi as an SBC + OS role + Raspbian.
- [ ] Explain the 40-pin J8 header, 28 GPIO, BCM vs BOARD numbering (pin 40 = GPIO21).
- [ ] List pin capabilities: HW PWM 12/13/18/19, SPI0/SPI1 maps, I2C GPIO2/3, UART TX14/RX15.
- [ ] Write RPi.GPIO programs (setmode/setup/output/input/cleanup) and the LED-switch example.
- [ ] Explain SPI (Motorola 1979, master/slave, full duplex, CS active-low, 4 modes, pros/cons).
- [ ] Explain I2C (TWI, SDA/SCL, ACK, 7/10-bit addressing, open-drain + pull-ups).
- [ ] Fill the I2C vs SPI table + the five use cases.
- [ ] Do the analog-read numerical (3.3/1024 = 3.22 mV) and name MCP3008/ADS1115.
- [ ] Explain UART packets (start-data-parity-stop) and the receive procedure.
- [ ] Interface ultrasonic, DHT11 (why not I2C), DS18B20 (+Dataplicity), IR, PIR, ADXL345, MPU6050 (0x68).
- [ ] Explain servo PWM duty (5/7.5/10% at 50 Hz) and 16x2 LCD (HD44780, I2C backpack 0x27/0x3F).

---

**Next chapter when you are ready:** Unit 5 - the final unit of 23CSE3013 (say "unit 5" to build it).
