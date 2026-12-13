# Unit 5: Arduino Interfacing

**Course:** 23CSE1007 - Processor Architecture and Interfacing  
**Unit:** V - Arduino Interfacing  
**Prepared from:** `Unit_5_IPC_PPT.pptx.pdf` (109 pages). The ESP32-vs-ESP8266 comparison slide is an image - a standard comparison table is added as marked enrichment.

**Syllabus (Unit V):** analog/digital components and their application with Arduino - timers, analog comparators, hardware interrupts - interfacing with peripherals: communication buses, I/O device interfacing - basics of wireless networking - NodeMCU Wi-Fi module (ESP8266/ESP32) - interfacing case studies.

---

## 0. How to use these notes

1. Sections 1-6: sensors (LM35, HC-SR04, PIR) with full sketches and formulas - lab-exam favorites.
2. Sections 7-9: interrupts, timers (preloader calculation is a numerical question), analog comparator.
3. Section 10: the three buses (UART/I2C/SPI) - guaranteed comparison question.
4. Sections 11-13: wireless basics, ESP32, ESP8266 with power modes and pinouts.
5. Use Section 15 for revision and Section 16 for practice.

---

## 1. Analog and digital interfacing recap

| Domain | Arduino Uno facts |
|---|---|
| Digital I/O | 14 pins (0-13), discrete HIGH/LOW; INPUT reads switches/PIR; OUTPUT drives LEDs/relays/buzzers; **PWM pins 3, 5, 6, 9, 10, 11** give pseudo-analog output |
| Analog input | Pins A0-A5 handle continuous signals via the **10-bit ADC (0-1023)**; typical 0-5 V reference; analogRead() converts the signal to an integer; analog pins double as GPIO like pins 0-13 |

**Analog sensing intro:** sensors convert physical data (voltage, current, resistance, temperature, light) into electronic data in analog form; the Arduino's inbuilt ADC converts it to digital.

**ADC recap:** the 10-bit ADC maps 0-5 V onto integers 0-1023 (2^10 = 1024); analogRead() uses the board's operating voltage as reference (5 V on Uno/Mega), so each unit = 5 V / 1024 = **0.00488 V = 4.88 mV**; 0 -> 0 V, 1023 -> 5 V.

**AnalogReadSerial sketch:**

```cpp
void setup() { Serial.begin(9600); }
void loop() {
    int sensorValue = analogRead(A0);
    Serial.println(sensorValue);
    delay(1);              // stability between reads
}
```

---

## 2. Voltage divider and the potentiometer

**Potentiometer:** a 3-terminal variable resistor whose resistance is varied manually to control current flow. Used as a voltage divider:

```text
Vout = Vcc x R2 / (R1 + R2)
```

The wiper output (0-5 V max) read by Arduino converts to 0-1023; it can be scaled to 0-255 (0 -> 0 V, 255 -> 5 V) using:

```text
readValue = analogRead x (255/1024)
```

---

## 3. Temperature sensors and the LM35

Widely used Arduino-compatible temperature sensors: **DHT11, DHT22, LM35, DS18B20, BME280, BMP180**.

### 3.1 The LMxx family

| Sensor | Output scale |
|---|---|
| LM35 | 10 mV per degree **Celsius** |
| LM335 | 10 mV per degree **Kelvin** |
| LM34 | 10 mV per degree **Fahrenheit** |

Example: an LM35 outputting 345 mV means 34.5 degrees C.

### 3.2 LM35 details

- Analog output voltage proportional to temperature, calibrated directly in Celsius; no external calibration needed.
- 3 terminals: **VCC** (4-30 V), **Out** (analog voltage proportional to temperature), **GND**.
- Range: **-55 to +150 degrees C**; sensitivity **10 mV/degree C** (250 mV = 25 degrees C); more precise than a thermistor.
- Features: 0.5 degrees C ensured accuracy at 25 degrees C; less than 60 microamp current drain; low self-heating (0.08 degrees C in still air); nonlinearity only plus/minus 1/4 degree C typical; low-impedance output (0.1 ohm for 1 mA load); suitable for remote applications.

### 3.3 Conversion and sketch

The LM35's OUT pin connects to an Arduino analog pin. Since ADC resolution = 4.88 mV/step and the LM35 gives 10 mV/degree C:

```text
temperatureC = sensorValue x (5000 mV / 1024) / 10 mV = sensorValue x 0.488
```

**Full sketch:**

```cpp
const int sensorPin = A0;
float sensorValue, voltageOut, temperatureC, temperatureF;
void setup() {
    pinMode(sensorPin, INPUT);
    Serial.begin(9600);
}
void loop() {
    sensorValue = analogRead(sensorPin);
    voltageOut = (sensorValue * 5000) / 1024;
    temperatureC = voltageOut / 10;
    temperatureF = (temperatureC * 1.8) + 32;
    Serial.print("Temperature(C): ");
    Serial.print(temperatureC);
    Serial.print("  Temperature(F): ");
    Serial.print(temperatureF);
    Serial.print("  Voltage(mV): ");
    Serial.println(voltageOut);
    delay(1000);
}
```

---

## 4. Reading digital input (push button)

A digital read taps a pin's status; a push button can then control other events. Configure one pin as INPUT for the switch and another as OUTPUT for the effect. **Pull-up or pull-down resistors must be connected** when interfacing a push button (otherwise the pin floats).

---

## 5. Ultrasonic sensor (HC-SR04)

### 5.1 Principle

The sensor emits short, high-frequency sound pulses at regular intervals; they propagate at the speed of sound; a struck object reflects them as echo signals, and the sensor computes distance from the **time of flight** (not sound intensity) - which suppresses background interference. Virtually all sound-reflecting materials are detectable regardless of colour (even transparent films); it sees through dust-laden air and ink mists; some sensors have blind zones of only 20 mm enabling micro-level fill measurement, small-bottle detection, thin-wire detection.

### 5.2 HC-SR04 pins and operation

| Pin | Role |
|---|---|
| VCC | +5 V supply |
| TRIG | Input: held HIGH for **10 microseconds** to start a measurement |
| ECHO | Output: goes HIGH for a period equal to the sound's round-trip time |
| GND | Ground |

Working: the trigger makes the module emit **8 pulses of 40 kHz** ultrasound and start a timer; the timer stops when the echo returns; the echo pin's HIGH width = round-trip time. Range: **2 cm - 400 cm**.

**Specifications:** +5 V DC; quiescent current < 2 mA; working current 15 mA; effectual angle < 15 degrees; resolution 0.3 cm; measuring angle 30 degrees; trigger pulse 10 microseconds; 45 x 20 x 15 mm.

### 5.3 Distance formula (with the slide's example)

```text
Distance = Speed x Time
Sound speed = 340 m/s = 0.034 cm/microsecond
Object 20 cm away -> wave needs ~588 microseconds round trip
Echo pin gives DOUBLE the one-way time, so:
distance (cm) = duration x 0.034 / 2
```

### 5.4 Advantages and disadvantages

| Advantages | Disadvantages |
|---|---|
| Inaudible ultrasonic frequencies (low-noise environments) | Has a minimum sensing distance |
| Independent of surface colour/optical reflectivity (glass, shiny aluminium fine) | Temperature, pressure, humidity, turbulence, airborne particles affect readings |
| Low power, simple, inexpensive | Low-density targets (foam, cloth) absorb sound; hard to sense at long range |
| Excellent repeat accuracy for digital outputs | Needs direct line of sight and minimum object surface area |
| Low switching hysteresis lets you ignore background objects | Smooth surfaces reflect better than rough ones |
| | Cannot distinguish shape/size - use TWO sensors and read the overlap region |

### 5.5 Applications

Speed/direction measurement between objects, obstacle avoidance robots (biped, pathfinding), depth measurement, object plotting by revolving the sensor, non-destructive testing, depth of pits/wells through water, embedded systems, burglar alarms.

### 5.6 Interfacing sketch

```cpp
const int trigPin = 9;
const int echoPin = 12;
long duration;
int distance;
void setup() {
    pinMode(trigPin, OUTPUT);
    pinMode(echoPin, INPUT);
    Serial.begin(9600);
}
void loop() {
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);       // 10 microsecond trigger
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH); // round-trip time
    distance = duration * 0.034 / 2;
    Serial.print("Distance in cm: ");
    Serial.println(distance);
}
```

---

## 6. PIR (Passive Infrared) sensor

### 6.1 Principle

Every living object above 0 degrees C emits infrared (thermal) radiation, invisible to the eye. PIR sensors detect this emitted/reflected IR: small, inexpensive, low power, easy to use - common in homes, medical facilities, factories.

**Working:** the PIR uses a **pyroelectric element (RE200B)** split into **two slots** wired to cancel each other, feeding a differential amplifier and a comparator; a **lens cap** increases range and sensitivity.

- **Idle:** both slots detect the same IR -> zero differential -> comparator output zero.
- **Warm object enters:** it intercepts one slot -> POSITIVE differential change (Part A).
- **Warm object leaves:** NEGATIVE differential change (Part B). Both pulses together signal a moving warm body.

### 6.2 Pins and modes

| Pin | Role |
|---|---|
| 1 GND | Ground |
| 2 Output | HIGH (3.5 V) when motion is detected |
| 3 VCC | +5 V supply |

| Mode | Jumper | Behaviour |
|---|---|---|
| **Single trigger** | LOW | Output HIGH on motion, drops LOW after delay tsel EVEN IF motion continues, LOW for a while, HIGH again on continued motion -> HIGH/LOW pulses |
| **Repeat trigger** | HIGH | Output stays HIGH as long as the object moves; after motion stops it stays HIGH up to delay tsel -> one continuous HIGH |

**Two onboard potentiometers:** **sensitivity adjust** (clockwise = more sensitive; max range about 6 m) and **time-delay adjust** (sets tsel). The lens cap achieves low cost AND high sensitivity and reshapes the sensing pattern.

### 6.3 Interfacing sketch (with warm-up)

```cpp
const int PIR_SENSOR_OUTPUT_PIN = 4;
int warm_up;
void setup() {
    pinMode(PIR_SENSOR_OUTPUT_PIN, INPUT);
    Serial.begin(9600);
    delay(20000);                  // power-on warm-up delay
}
void loop() {
    int sensor_output = digitalRead(PIR_SENSOR_OUTPUT_PIN);
    if (sensor_output == LOW) {
        if (warm_up == 1) {
            Serial.print("Warming Up\n\n");
            warm_up = 0;
            delay(2000);
        }
        Serial.print("No object in sight\n\n");
        delay(1000);
    } else {
        Serial.print("Object detected\n\n");
        warm_up = 1;
        delay(1000);
    }
}
```

---

## 7. Hardware interrupts

### 7.1 What interrupts are and why

Interrupts let a program **respond to events when they occur** and ignore them until then.

- External events: UART ready with/for the next character, signal change on a pin, edge count on a pin.
- Internal events: power failure, arithmetic exception, timer tick.

**Need (course list):** detect pin changes (rotary encoders, button presses); watchdog timing ("interrupt me if nothing happens in 8 seconds"); timer interrupts (compare/overflow); SPI, I2C, USART data transfers; ADC conversion complete; EEPROM ready; flash memory ready.

### 7.2 The AVR interrupt model

When an interrupt event occurs:

1. The processor performs an automatic procedure call: pushes the current **PC** and jumps to that interrupt's address (each event has its own address in the **interrupt vector table** at program address 0).
2. The **global interrupt enable bit in SREG is automatically cleared** - nested interrupts disabled (set it manually inside the handler if nesting is desired).
3. The **interrupt handler** (ISR) does its work and returns via **RETI**, which automatically re-sets the global enable bit; **one program instruction always executes after RETI**.

Interrupt types:

| Type | Behaviour when disabled |
|---|---|
| Type 1 (flag-based) | The event IS remembered: a flag sets; when the interrupt is re-enabled, it fires and the flag resets |
| Type 2 (level-based) | The event is NOT remembered: only the current LEVEL matters; if the level goes away before enabling, nothing happens |

Handler discipline: the handler is invisible to the main program except through side effects (flags/variables); it changes program timing, so it **must save and restore any registers it uses, including SREG**.

**Interrupt vectors:** a table in memory (typically at program address 0) holding the first instruction of each handler; if interrupts are unused, that memory is ordinary program space; the RESET routine (vector 0) sets up the stack pointer.

### 7.3 External and pin-change interrupts on the ATmega328P

| Source | Pins | Trigger options |
|---|---|---|
| **INT0** | PORTD[2] (digital pin 2) | Range of event options (level/edge, configured via control registers) |
| **INT1** | PORTD[3] (digital pin 3) | Same options |
| **PCINT[23:0]** | Any pin signal CHANGE (toggle) | PCINT[7:0] = PORTB[7:0], PCINT[14:8] = PORTC[6:0], PCINT[23:16] = PORTD[7:0] |

Input pulses must be slower than the I/O clock rate.

---

## 8. Timers and timer interrupts

### 8.1 Timer concept and the Uno's three timers

A **timer is a kind of interrupt** - a clock measuring event intervals by counting pulses. The Uno's 16 MHz clock means one count takes 1/16,000,000 s = **62 nanoseconds** (one instruction step).

| Timer | Size | Used by |
|---|---|---|
| Timer0 | 8-bit | delay(), millis() |
| Timer1 | 16-bit | Servo library |
| Timer2 | 8-bit | tone() |

Timer pins: **T0 = GPIO6, T1 = GPIO11, TOSC1 = GPIO9, TOSC2 = GPIO10, ICP1 = GPIO8** - ICP1 is the **input-capture pin**: an external pulse on it generates a timestamp telling when the signal arrived.

Applications: turn devices on/off at a programmed time; generate precision output signals (period, duty cycle, frequency - e.g., complex waveforms to control DC motor speed); measure period/duty/frequency of incoming signals; count external events.

### 8.2 Timer control registers (Timer1 format)

```text
TCCR1B:  ICNC1 ICES1  -  WGM13 WGM12  CS12 CS11 CS10
TCCR1A:  COM1A1 COM1A0 COM1B1 COM1B0 COM1C1 COM1C0  WGM11 WGM10
```

TCCRnA/B hold the main control bits: prescaler selection (CS bits) and timer mode (WGM bits).

**Prescaler table (CS12 CS11 CS10):**

| CS12 | CS11 | CS10 | Effect |
|---|---|---|---|
| 0 | 0 | 0 | No clock - timer STOP |
| 0 | 0 | 1 | CLK I/O / 1 (no prescaling) |
| 0 | 1 | 0 | CLK I/O / 8 |
| 0 | 1 | 1 | CLK I/O / 64 |
| 1 | 0 | 0 | CLK I/O / 256 |
| 1 | 0 | 1 | CLK I/O / 1024 |
| 1 | 1 | 0 | External clock on T1, falling edge |
| 1 | 1 | 1 | External clock on T1, rising edge |

### 8.3 TCNTn preloader calculation (numerical)

The timer/counter register **TCNTn** controls the count and sets a **preloader** value:

```text
TCNTn = 65535 - (16 x 10^6 x Time in seconds / Prescaler value)
Example (Timer1, 2 seconds, prescaler 1024):
TCNT1 = 65535 - (16,000,000 x 2 / 1024) = 65535 - 31250 = 34285
```

### 8.4 Timer interrupts

| Interrupt | When | ISR | Enable bit | Flag |
|---|---|---|---|---|
| Overflow | Timer reaches its maximum (65535 for 16-bit) | `ISR(TIMERx_OVF_vect)` | TOIEx in **TIMSKx** | - |
| Output compare match | TCNT matches OCRnA/B | `ISR(TIMERx_COMPy_vect)` | OCIExy in TIMSKx | OCFxy set in **TIFRx** |
| Input capture | Capture event on ICP pin | `ISR(TIMERx_CAPT_vect)` | ICIEx in TIMSKx | ICFx in TIFRx |

(TIFRx = Timer Interrupt Flag Register; TIMSKx = Timer Interrupt Mask Register; OCRnA/B = Output Compare Registers.)

---

## 9. Analog comparator

The MCU has an internal analog comparator comparing the voltages at its positive (**AIN0**) and negative (**AIN1**) inputs. The comparator output **ACO** is set when the positive pin's voltage exceeds the negative pin's. ACO can trigger the **Timer/Counter1 input capture** or a separate interrupt (on output rising, falling, or toggle). The course slides map AIN0 (positive) to GPIO12 and AIN1 (negative) to GPIO13; note that the ATmega328P datasheet places AIN0/AIN1 on PD6/PD7 (Arduino pins 6/7) - quote whichever your instructor follows.

---

## 10. Communication interfaces

The Uno supports three interfaces: **Serial (UART), I2C, SPI**. Serial is the most common - Uno/Nano/Mega boards are themselves programmed over serial.

| Interface | Pins on Uno | Wires | Speed/notes |
|---|---|---|---|
| UART/Serial | 0 (RX), 1 (TX) | 2 (TX, RX) | Two devices only; shared with USB upload |
| I2C (TWI) | A4 = SDA, A5 = SCL | 2 (data, clock) | Multi-device bus; acknowledgment-based |
| SPI | 10 = SS, 11 = MOSI, 12 = MISO, 13 = SCK | 4 | **Fastest**; full duplex |

### 10.1 UART / Serial communication

**UART** (Universal Asynchronous Receiver/Transmitter) is a hardware circuit for serial communication between two devices: one wire transmits (TX), the other receives (RX); only TWO UART devices connect together. Data is converted to bits and split into **packets**, each containing a **start bit, data frame, parity bit, stop bits**, sent out on TX.

**Receiving:** the receiver checks the packet's parity by counting 1s; if correct, it strips start/parity/stop bits to recover the data frame (several packets may rebuild a byte) and stores the byte in the UART buffer. Data loss (a flipped bit) comes from transmission distance, magnetic radiation, and mismatched baud rates.

**Arduino UART:** the Uno has one UART on pins 0 (RX0) and 1 (TX0) - the same pins the IDE uses via USB, so **disconnect wires on pins 0/1 while uploading sketches**.

**Serial functions:**

| Function | Purpose | Example |
|---|---|---|
| Serial.begin(baud) | Initiate serial communication | Serial.begin(9600) |
| Serial.print(data, format) | Send ASCII (human-readable) text; optional format | Serial.print(123); Serial.print("123"); Serial.print(12, HEX) |
| Serial.println(data) | Like print + carriage return | Serial.println(t) |
| Serial.write(byte) | Write BINARY data; returns bytes written | Serial.write(65) |
| Serial.available() | Number of bytes available to read | if (Serial.available() > 0) |
| Serial.read() | Read incoming data byte | data = Serial.read() |
| Serial.readString() | Read the incoming string | String s = Serial.readString() |

### 10.2 I2C (Inter-Integrated Circuit / TWI)

- A serial bus protocol also called **TWI (Two Wire Interface)**: **SDA** (serial data) and **SCL** (serial clock).
- **Acknowledgment-based:** the transmitter checks for an ACK from the receiver after each transfer.
- Works in **master mode** and **slave mode**: the master initiates communication using the slave's **7-bit or 10-bit unique address**; the slave responds only when addressed. Only the master controls SCL.
- Open-drain lines can pull low but not drive high -> **pull-up resistors required on SDA and SCL** (value depends on the devices).
- Applications: RTC (real-time clock), external EEPROM, gyro/magnetometer sensors.
- Uno wiring: **A4 = SDA, A5 = SCL** (also broken out near AREF); one I2C module, two locations.

**Wire library functions:**

| Function | Purpose |
|---|---|
| Wire.write(data) | Transmit a byte, string, or array to master/slave; returns bytes written (Wire.write(7), Wire.write("i2c"), Wire.write(a, 6)) |
| Wire.available() | Master or slave checks whether requested data is available; returns the byte count |
| Wire.read() | Master reads slave data / slave reads master data |

### 10.3 SPI (Serial Peripheral Interface)

- Synchronous serial protocol for fast communication with one or more peripherals over short distances (or between two MCUs).
- **Full duplex** - sends and receives simultaneously; the **fastest** of USART/SPI/I2C; used for screens and SD-card writes where high data rates matter.
- Four lines: **SCK** (clock synchronizing transfer), **MISO** (master in, slave out - peripheral sends to controller), **MOSI** (master out, slave in - controller sends to peripherals), **SS** (slave select - chooses the specific slave).
- Modern naming: Controller/Peripheral -> **CIPO** (controller in, peripheral out), **COPI** (controller out, peripheral in), **CS** (chip select). When a device's CS is LOW it communicates; HIGH it ignores - this lets many devices share CIPO/COPI/SCK.
- Uno pins: **SCK = 13, MISO = 12, MOSI = 11, SS = 10** (ICSP header: SCK = 3, MISO = 1, MOSI = 4).

**SPISettings parameters for a new device:** (1) maximum SPI speed (e.g., 15000000 for a 15 MHz-rated chip - Arduino picks the best equal-or-lower speed), (2) bit order **MSBFIRST or LSBFIRST** (most chips use MSB first), (3) SPI mode (clock polarity + phase). The SPI standard is loose - always check the device datasheet.

**The four SPI modes:**

| Mode | Clock polarity (CPOL) | Clock phase (CPHA) | Output edge | Data capture |
|---|---|---|---|---|
| MODE0 | 0 | 0 | Falling | Rising |
| MODE1 | 0 | 1 | Rising | Falling |
| MODE2 | 1 | 0 | Rising | Falling |
| MODE3 | 1 | 1 | Falling | Rising |

---

## 11. Basics of wireless networking

Computer networks connected **without wires** are wireless networks: nodes communicate using **radio waves**, letting devices roam within coverage. Types include wireless **LANs, MANs, and WANs**.

**Access point:** the device letting multiple wireless devices connect together - like a hub/switch for wireless - and usable to extend a wired network to wireless devices. Three categories: **standalone access point, multifunction access point, controlled access point**.

---

## 12. NodeMCU ESP32

- Low-cost, low-power **System on Chip (SoC)** from **Espressif Systems** with **Wi-Fi + dual-mode Bluetooth**; main chip **ESP32-D0WDQ6**.
- Processor: dual-core (or single-core) **Tensilica Xtensa LX6**, up to **240 MHz** (variable 80-240 MHz); each core controllable separately; a special **ultra-low-power coprocessor** can monitor peripherals (e.g., GPIO) while the main processors are powered off.
- Highly integrated: antenna switches, RF balun, power amplifier, low-noise receive amplifier, filters, power management, touch-sensitive pins, built-in hall-effect and temperature sensors - engineered for mobile, wearables, IoT. Cost: about Rs 300.

### 12.1 ESP32 pinout highlights

| Resource | Count/notes |
|---|---|
| Supply pins | 5 V and 3.3 V (can power other modules) |
| GND | 3 ground pins |
| ADC | **16 channels** (some connected to an internal amplifier for precise small voltages) |
| DAC | **2 channels, 8-bit** |
| Touchpads | **10 capacitive-touch pins** (usable as touch switches) |
| SPI | 2 interfaces (displays, SD/microSD, external flash) |
| I2C | SDA + SCL |
| UART | **2 interfaces** (up to 5 Mbps; UART0 has CTS/RTS) |
| GPIO | **32 pins** with internal pull-up/down (GPIO6-11 serve the internal flash SPI - avoid using them) |
| PWM | Almost all output pins support PWM (motors, LED brightness/colour) |
| EN | Enable pin: HIGH = module enabled, LOW = disabled |

### 12.2 ESP32 power modes (memorize the currents)

| Mode | What runs | Current |
|---|---|---|
| Active | All Wi-Fi + Bluetooth transmitter/receiver | **80-260 mA** |
| Modem-sleep | Processor active, Wi-Fi/BT disabled | 3-20 mA |
| Light-sleep | Main processor stopped; RTC + ULP coprocessor active | ~0.8 mA |
| Deep-sleep | Only RTC active; Wi-Fi/BT data stored in RTC memory | 10-150 microamp |
| Hibernation | Only RTC timer + RTC-connected I/O; RTC timer or pins wake it | ~2.5 microamp |

Advantages: low cost, ultra-low power with fine-resolution clock gating, multiple power modes, dynamic power scaling, more GPIOs than the ESP8266. Disadvantage: slightly costlier than ESP8266.

Projects: smart-home setups, all-in-one weather station shield, barometric sensors, data logging to MicroSD, ESP32 access point (AP) web servers.

---

## 13. NodeMCU ESP8266 (ESP-12E)

- The NodeMCU board carries the **ESP-12E module** with the **ESP8266** chip: a **Tensilica Xtensa 32-bit LX106 RISC** microprocessor at **80-160 MHz** (adjustable), supporting **RTOS**.
- Memory: **128 KB RAM** and **4 MB flash** - enough for web-page strings, JSON/XML data.
- **802.11 b/g/n HT40 Wi-Fi transceiver**: connects to a Wi-Fi network/Internet OR hosts its own network for other devices.
- Power: operating range 3.0-3.6 V; an onboard **LDO regulator holds 3.3 V (up to 600 mA)** while the ESP8266 pulls up to ~80 mA during RF transmissions; powered via **Micro-USB** or the **VIN pin** (regulated 5 V).
- Peripherals/IO: **17 GPIO** pins; **1 x 10-bit ADC channel**; 1 UART (loads code serially); PWM outputs (LED dimming, motors); SPI and I2C; **I2S** interface for sound.
- Buttons: **RST** (reset) and **FLASH** (download, for firmware upgrades); a user-programmable **LED on pin D0**.
- USB bridge: **CP2102** USB-to-UART controller (Silicon Labs) - lets the computer program and talk to the chip.
- Advantages: low cost, reliable, easily available. Disadvantage: documentation was historically in Mandarin (the community has translated much).

Projects: geolocation tracking, wireless web server, pressure sensors on railway tracks to detect animals and raise alarms, smart plugs, humidity/temperature monitoring, a personal voice assistant.

### 13.1 ESP32 vs ESP8266 comparison (enrichment for the image slide)

| Aspect | ESP32 | ESP8266 (NodeMCU) |
|---|---|---|
| CPU | Dual-core Xtensa LX6 @ up to 240 MHz | Single-core LX106 @ 80-160 MHz |
| Bluetooth | Yes (classic + BLE) | No |
| GPIO | 34 available (32 usable; avoid 6-11) | 17 |
| ADC | 16 channels (12-bit) | 1 channel (10-bit) |
| DAC / touch / hall | 2 DACs, 10 touchpads, hall sensor | None |
| UART / SPI / I2C | 2 / 2 / 1+ | 1 / 1(2)/ 1 |
| Power modes | 5 (down to ~2.5 microamp) | Fewer (modem-sleep/deep-sleep) |
| Price | Slightly higher | Lowest |

---

## 14. Scenario answer frameworks

### 14.1 Choosing a sensor

```text
1. Quantity to measure (distance / motion / temperature)?
2. Distance + any surface -> HC-SR04 ultrasonic (time-of-flight, colour-blind).
3. Human motion present/absent -> PIR (IR differential, cheap, low power).
4. Continuous temperature -> LM35 (10 mV/degree C, analog, no calibration).
5. Quote conversion formulas: LM35 x 0.488; HC-SR04 duration x 0.034 / 2.
```

### 14.2 Choosing a communication bus

```text
1. Two devices, simple/PC link -> UART.
2. Many low-speed devices on two wires -> I2C (addresses, pull-ups, ACK).
3. Few devices, high speed, full duplex -> SPI (CS per device, 4 modes).
4. Internet/Wi-Fi needed -> ESP8266 (cheap) or ESP32 (faster, BLE, dual-core).
```

### 14.3 Timer preloader numerical

```text
TCNT1 = 65535 - (16 MHz x time / prescaler)
Example: 2 s with prescaler 1024 -> 65535 - 31250 = 34285.
State the timer (16-bit max 65535), the prescaler choice, and the overflow ISR.
```

---

## 15. Common exam mistakes

1. LM35 scale confusion: LM35 = Celsius, LM335 = Kelvin, LM34 = Fahrenheit (all 10 mV/degree).
2. Using 0.488 for the wrong direction: temperatureC = sensorValue x 0.488 (not voltageOut).
3. Forgetting the divide-by-2 in the ultrasonic distance (echo time is round trip).
4. Quoting HC-SR04 trigger width wrong: 10 MICROseconds (not milliseconds).
5. Mixing PIR modes: single trigger pulses HIGH/LOW during motion; repeat trigger holds HIGH.
6. Omitting the PIR 20-second warm-up delay in the sketch.
7. Saying the SREG bit stays set during an ISR - it auto-clears on entry and auto-sets on RETI.
8. Confusing Type 1 (flag remembered) with Type 2 (level, not remembered) interrupts.
9. INT0/INT1 pins: 2 and 3 (not 0/1, which are serial).
10. Timer mix-up: Timer0 = delay/millis, Timer1 = servo, Timer2 = tone.
11. TCNT1 arithmetic: 16x10^6 (not 16x10^10); 2 s at /1024 gives 34285.
12. Forgetting pull-up resistors on I2C lines (open-drain cannot drive high).
13. Saying SPI is half duplex or I2C is fastest - SPI is full duplex and the fastest of the three.
14. ESP32: using GPIO6-11 (internal flash) or quoting one power mode instead of five.
15. ESP8266: forgetting the 3.3 V LDO limit (600 mA) and the CP2102 USB bridge.

---

## 16. Rapid revision

### 16.1 One-line definitions

| Term | Definition |
|---|---|
| ADC unit | 4.88 mV per count (5 V / 1024) |
| LM35 | Analog temperature sensor, 10 mV/degree C, -55 to +150 degrees C, no calibration |
| Potentiometer | 3-terminal variable resistor; Vout = Vcc x R2/(R1+R2) |
| HC-SR04 | Ultrasonic ranger: 10 microsecond trigger, 8 pulses at 40 kHz, echo = round-trip time, 2-400 cm |
| Distance formula | distance = duration x 0.034 / 2 (cm) |
| PIR | Passive infrared motion sensor: pyroelectric 2-slot element, differential amplifier, comparator |
| PIR modes | Single trigger (jumper LOW) vs repeat trigger (jumper HIGH); tsel via potentiometer |
| Interrupt model | Push PC -> jump to vector -> SREG cleared -> ISR -> RETI re-enables |
| Type 1 / Type 2 interrupt | Flag-remembered vs level (not remembered) |
| INT0 / INT1 | External interrupts on pins 2 / 3 |
| PCINT[23:0] | Pin-change (toggle) interrupts across PORTB/C/D |
| Timer0/1/2 | 8-bit delay/millis | 16-bit servo | 8-bit tone |
| 62 ns | One clock count at 16 MHz |
| Prescaler | Divides 16 MHz by 1/8/64/256/1024 (CS bits in TCCR1B) |
| TCNT1 preloader | 65535 - (16 MHz x time / prescaler); 2 s @ /1024 = 34285 |
| Timer interrupts | OVF (TOIEx), compare (OCIExy/OCFxy), capture (ICIEx/ICFx) in TIMSKx/TIFRx |
| Analog comparator | AIN0 vs AIN1; ACO set when plus > minus; can trigger Timer1 capture |
| UART packet | Start bit + data frame + parity bit + stop bits |
| I2C | Two-wire (SDA/SCL) multi-slave bus, ACK-based, open-drain + pull-ups, A4/A5 |
| SPI | 4-wire (SCK/MOSI/MISO/SS) full-duplex fastest bus; CS low = selected |
| SPI modes | MODE0-3 by CPOL/CPHA combinations |
| Access point | Wireless hub device (standalone/multifunction/controlled) |
| ESP32 | Espressif dual-core LX6 SoC, 240 MHz, Wi-Fi + BT, 16 ADC, 2 DAC, 10 touch, 5 power modes |
| ESP8266 | Single-core LX106 @ 80-160 MHz, 4 MB flash, Wi-Fi only, 17 GPIO, 1 ADC, CP2102 |
| ESP32 power modes | Active 80-260 mA / modem-sleep 3-20 / light 0.8 mA / deep 10-150 uA / hibernation 2.5 uA |

### 16.2 Mnemonics

- LM family: **C-K-F** = "Celsius, Kelvin, Fahrenheit" (LM35, LM335, LM34).
- HC-SR04 sequence: **"Low-2, High-10, Low, pulseIn, x0.034/2."**
- PIR pots: **S-T** = Sensitivity (max 6 m), Time-delay (tsel).
- Buses: **"UART for two, I2C for a crew, SPI for speed."**
- Timers: **"0 delays, 1 servos, 2 sings."**
- ESP32 modes: **A-M-L-D-H** = Active, Modem, Light, Deep, Hibernation (currents shrink each step).
- Prescaler choices: **1-8-64-256-1024.**

### 16.3 Quick reference

```text
LM35      : tempC = analogRead x 0.488
HC-SR04   : dist = pulseIn(echo) x 0.034 / 2   (trig 10 us)
PIR       : out 3.5 V on motion; warm-up 20 s; jumper LOW=single, HIGH=repeat
ISR       : ISR(TIMER1_OVF_vect); SREG auto-cleared; RETI restores
TCNT1     : 65535 - (16000000 x t / prescaler)
Prescalers: 1, 8, 64, 256, 1024
UART      : begin/print/println/write/available/read/readString
I2C       : Wire.write/available/read; A4 SDA, A5 SCL; pull-ups!
SPI       : 13 SCK, 12 MISO, 11 MOSI, 10 SS; MODE0-3
ESP32     : 240 MHz, 2 cores, BT, 16 ADC, 2 DAC, 10 touch, 5 power modes
ESP8266   : 160 MHz, Wi-Fi only, 17 GPIO, 1 ADC, 4 MB flash, CP2102
```

---

## 17. Practice questions

### 17.1 MCQs

1. analogRead() on the Uno returns 0-1023, where 1023 corresponds to:
   - A) 1 V
   - B) 3.3 V
   - C) 5 V
   - D) 10 V

2. The LM35 outputs:
   - A) 10 mV/K
   - B) 10 mV/degree C
   - C) 10 mV/degree F
   - D) 1 mV/degree C

3. For sensorValue = 500, the LM35 temperature is about:
   - A) 24.4 degrees C
   - B) 34.5 degrees C
   - C) 50 degrees C
   - D) 48.8 degrees C

4. HC-SR04's trigger pulse must last:
   - A) 2 microseconds
   - B) 10 microseconds
   - C) 10 milliseconds
   - D) 1 second

5. HC-SR04 measures distances from:
   - A) 1-10 cm
   - B) 2-400 cm
   - C) 10-100 cm
   - D) 400-1000 cm

6. The HC-SR04 emits how many 40 kHz pulses per trigger?
   - A) 1
   - B) 4
   - C) 8
   - D) 16

7. The PIR sensor's detection element is:
   - A) photodiode
   - B) pyroelectric (RE200B)
   - C) thermistor
   - D) LDR

8. PIR repeat-trigger mode is selected with the jumper at:
   - A) LOW
   - B) HIGH
   - C) removed
   - D) ground

9. INT0 and INT1 are on Arduino pins:
   - A) 0 and 1
   - B) 2 and 3
   - C) 12 and 13
   - D) A4 and A5

10. After RETI, the global interrupt enable bit is:
    - A) cleared
    - B) automatically set
    - C) unchanged
    - D) inverted

11. Timer1 on the Uno is used by:
    - A) delay()
    - B) the Servo library
    - C) tone()
    - D) millis()

12. One timer count at 16 MHz equals:
    - A) 62 ns
    - B) 62 microseconds
    - C) 1 ms
    - D) 6.25 ns

13. With prescaler 1024, the TCNT1 preloader for 2 s is:
    - A) 34285
    - B) 3036
    - C) 65535
    - D) 31250

14. The fastest Arduino bus is:
    - A) UART
    - B) I2C
    - C) SPI
    - D) OneWire

15. ESP32 deep-sleep current is about:
    - A) 80-260 mA
    - B) 3-20 mA
    - C) 10-150 microamp
    - D) 2.5 microamp

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | C | 1023 = full 5 V reference |
| 2 | B | LM35 = Celsius; 335 = K; 34 = F |
| 3 | A | 500 x 0.488 = 244 mV = 24.4 C |
| 4 | B | Trigger HIGH for 10 microseconds |
| 5 | B | 2 cm - 400 cm range |
| 6 | C | Eight 40 kHz bursts |
| 7 | B | Pyroelectric RE200B, two slots |
| 8 | B | Jumper HIGH = repeat trigger |
| 9 | B | INT0 = D2, INT1 = D3 |
| 10 | B | RETI re-enables automatically |
| 11 | B | Timer1 (16-bit) = Servo library |
| 12 | A | 1/16,000,000 s = 62 ns |
| 13 | A | 65535 - 31250 = 34285 |
| 14 | C | SPI is the fastest, full duplex |
| 15 | C | Deep-sleep keeps only the RTC |

---

### 17.2 Short-answer questions

**Q1. What is the ADC step size of the Arduino Uno and how is an LM35 reading converted?**

**Answer:** 10-bit ADC over 5 V -> 4.88 mV per step; LM35 gives 10 mV/degree C, so temperatureC = sensorValue x (5000/1024)/10 = sensorValue x 0.488.

---

**Q2. Why are pull-up/pull-down resistors needed for push buttons, and pull-ups for I2C?**

**Answer:** A button input floats to an unknown level without a pull resistor, giving false reads. I2C lines are open-drain (can pull low, not high), so external pull-ups on SDA/SCL restore the high level.

---

**Q3. State the HC-SR04 working principle in four steps.**

**Answer:** (1) MCU applies a 10-microsecond trigger; (2) module emits 8 pulses of 40 kHz and starts a timer; (3) the echo returns and the timer stops; (4) the echo pin stays HIGH for the round-trip time -> distance = duration x 0.034/2.

---

**Q4. Differentiate the two PIR trigger modes.**

**Answer:** Single trigger (jumper LOW): output goes HIGH on motion, drops LOW after tsel even if motion continues, pulsing HIGH/LOW. Repeat trigger (jumper HIGH): output stays HIGH while motion continues and remains HIGH for tsel after motion stops.

---

**Q5. What happens when an interrupt fires on the AVR?**

**Answer:** The current PC is pushed and control jumps to the event's vector address; the SREG global-interrupt bit auto-clears (nesting disabled); the ISR runs, saves/restores the registers it uses (including SREG), and RETI re-sets the enable bit, after which one instruction always executes.

---

**Q6. List the Arduino Uno's three timers with widths and library users.**

**Answer:** Timer0: 8-bit, used by delay() and millis(); Timer1: 16-bit, used by the Servo library; Timer2: 8-bit, used by tone(). Pins: T0 = 6, T1 = 11, TOSC1/2 = 9/10, ICP1 = 8.

---

**Q7. Name the four SPI lines and the four SPI modes.**

**Answer:** Lines: SCK (clock), MOSI/COPI (controller out), MISO/CIPO (controller in), SS/CS (select). Modes combine CPOL/CPHA: MODE0 (0,0), MODE1 (0,1), MODE2 (1,0), MODE3 (1,1) - determining output edge and capture edge.

---

**Q8. Compare ESP32 and ESP8266 in four points.**

**Answer:** ESP32: dual-core LX6 @ 240 MHz, Bluetooth classic + BLE, 16 ADC channels + 2 DACs + 10 touchpads, 5 power modes, slightly costlier. ESP8266: single-core LX106 @ 80-160 MHz, Wi-Fi only, 17 GPIO with 1 ADC, cheapest and most available.

---

### 17.3 Long-answer questions

**Q1. Explain analog and digital input reading on the Arduino with the LM35 example.**

**Answer:** Analog: 10-bit ADC, 0-1023, 4.88 mV/step; potentiometer divider Vout = Vcc x R2/(R1+R2); LM35 theory (pins, range, 10 mV/degree C); conversion x 0.488; the full Celsius/Fahrenheit sketch (Section 3.3); digital reading needs pull resistors.

---

**Q2. Explain the HC-SR04 ultrasonic sensor: pins, working, formula, advantages, disadvantages, and sketch.**

**Answer:** Sections 5.1-5.6: pins (VCC/TRIG/ECHO/GND), 8 pulses of 40 kHz, echo timing, distance = duration x 0.034/2 with the 20 cm/588 microsecond example, the advantage/disadvantage table, applications, and the trigPin/echoPin sketch.

---

**Q3. Explain the PIR sensor's construction, working, modes, and interfacing sketch.**

**Answer:** Pyroelectric two-slot element + differential amplifier + comparator + lens; idle vs motion (positive Part A, negative Part B); pins; single vs repeat trigger modes; the two potentiometers; the warm-up sketch (Section 6.3).

---

**Q4. Explain the AVR interrupt model, interrupt types, and external interrupts of the ATmega328P.**

**Answer:** Section 7: event sources, automatic vector jump, SREG auto-clear, RETI behaviour, handler invisibility (save/restore SREG), vector table at address 0; Type 1 vs Type 2; INT0/INT1 on pins 2/3 with configurable triggers and PCINT[23:0] toggle interrupts on all ports.

---

**Q5. Explain the Arduino timer subsystem: timers, prescalers, registers, and timer interrupts.**

**Answer:** Section 8: the 62 ns count, Timer0/1/2 roles and pins, applications, TCCR1A/B bit format, the CS prescaler table, TCNT1 preloader formula with the 2 s = 34285 worked example, and the OVF/compare/capture interrupts with TIMSKx/TIFRx.

---

**Q6. Explain the analog comparator of the ATmega328P.**

**Answer:** Compares AIN0 (positive) vs AIN1 (negative); ACO sets when plus exceeds minus; can trigger Timer1 input capture or a dedicated interrupt on rising/falling/toggle; note the slide's GPIO12/13 mapping and the datasheet's PD6/PD7 (pins 6/7).

---

**Q7. Compare UART, I2C, and SPI with the Arduino Uno pin mapping.**

**Answer:** Section 10: UART two-wire packets with parity (pins 0/1, disconnect while uploading; the seven Serial functions); I2C two-wire multi-slave addressing (A4/A5, Wire.write/available/read, open-drain pull-ups); SPI four-wire full-duplex fastest (10-13 + ICSP, CS selection, SPISettings, four modes). Close with a selection rule per workload.

---

**Q8. Explain the ESP32 and ESP8266 NodeMCU modules with their features and compare them.**

**Answer:** ESP32: Espressif SoC, LX6 dual-core 240 MHz, Wi-Fi + BT, pinout table (16 ADC, 2 DAC, 10 touch, 2 SPI, 2 UART, 32 GPIO, EN), five power modes with currents, advantages/projects. ESP8266: ESP-12E, LX106 80-160 MHz + RTOS, 128 KB RAM + 4 MB flash, 802.11 b/g/n, 3.3 V LDO 600 mA, 17 GPIO + 1 ADC + I2S, RST/FLASH buttons, D0 LED, CP2102 bridge, advantages/projects; close with the comparison table (Section 13.1).

---

## 18. Glossary

| Term | Meaning |
|---|---|
| Time of flight | Time a sound pulse takes to reach an object and return; basis of ultrasonic ranging |
| Pyroelectric sensor | IR-detecting element (RE200B) at the heart of a PIR |
| Differential amplifier | Amplifies the difference between the PIR's two slots |
| tsel | User-adjustable PIR output delay (time-delay potentiometer) |
| ISR | Interrupt service routine invoked by a vector |
| RETI | Return-from-interrupt instruction; re-sets the global interrupt enable |
| SREG | AVR status register holding the global interrupt enable bit |
| Interrupt vector table | Memory table (at address 0) of each handler's first instruction |
| Prescaler | Divider (1/8/64/256/1024) slowing the clock into a timer |
| Preloader | TCNTn starting value that delays overflow to the wanted interval |
| OCRnA/B | Output compare registers; match fires a compare interrupt |
| ICP1 | Input-capture pin timestamping external pulses |
| ACO | Analog comparator output bit (set when AIN0 > AIN1) |
| Parity bit | UART error-check bit counting 1s in the data frame |
| Open drain | Line that can pull low only; needs pull-ups to go high |
| MSBFIRST / LSBFIRST | SPI bit order: most/least significant bit first |
| CPOL / CPHA | SPI clock polarity and phase defining the four modes |
| SoC | System on chip: CPU + Wi-Fi + BT + peripherals on one die (ESP32) |
| ULP coprocessor | ESP32's ultra-low-power processor running during light/deep sleep |
| LDO regulator | Low-dropout regulator holding ESP8266 supply at 3.3 V |
| CP2102 | USB-to-UART bridge on the NodeMCU |
| I2S | Digital sound interface on the ESP8266 |

---

## 19. Unit 5 checklist

- [ ] State the ADC step (4.88 mV) and convert LM35 readings (x 0.488).
- [ ] Draw the potentiometer divider and write Vout = Vcc x R2/(R1+R2).
- [ ] Explain HC-SR04 pins, the 8-pulse/40 kHz mechanism, and the distance formula.
- [ ] List HC-SR04 specs (2-400 cm, 0.3 cm resolution, 15 mA, 10 microseconds trigger).
- [ ] Give ultrasonic advantages/disadvantages and applications.
- [ ] Explain PIR two-slot differential working, idle/motion states, pins, and both trigger modes.
- [ ] Write the PIR sketch including the warm-up delay.
- [ ] Walk through the AVR interrupt model (vector jump, SREG, RETI) and Type 1 vs Type 2.
- [ ] Map INT0/INT1 to pins 2/3 and PCINT groups to the ports.
- [ ] Assign Timer0/1/2 to delay/millis, Servo, tone; draw TCCR1A/B bit formats.
- [ ] Recite the prescaler table and compute TCNT1 preloaders (2 s -> 34285).
- [ ] Explain the analog comparator (AIN0/AIN1, ACO, capture trigger).
- [ ] Compare UART/I2C/SPI: wires, speed, devices, pins, and functions (Serial.*, Wire.*, SPISettings).
- [ ] Describe the four SPI modes (CPOL/CPHA).
- [ ] Define wireless network types and the three access-point categories.
- [ ] List ESP32 features (dual-core 240 MHz, 16 ADC, 2 DAC, 10 touch, 5 power modes) and the ESP8266 facts (LX106, 4 MB flash, 17 GPIO, CP2102).
- [ ] Compare ESP32 vs ESP8266 and name example projects for each.

---

## 20. Full-course checklist (PAI Units 1-5)

- [ ] **U1:** microcomputer block diagram, Von Neumann vs Harvard, CISC vs RISC, language hierarchy, assembler/linker/loader/locator/debugger/emulator, NASM sections, DB-DW-DD-DQ-DT + DUP, directives (EQU/%assign/%define/EXTRN/PUBLIC/ORG), NEAR/FAR + reentrant/recursive + macros, gdb.
- [ ] **U2:** 8086 facts, BIU/EU + 6-byte queue, register groups + special functions, 9 flags with bit layout, PA = Seg x 10H + Offset, all 12 addressing modes with EA/PA calculations, processor-control instructions, sample programs.
- [ ] **U3:** 8086 vs 80386 table, DX features (4 GB/64 TB/4 KB pages), CPU + MMU + bus-interface blocks, EA = Base + (Index x Scale) + Displacement, full register set (FS/GS, EFLAGS system flags, GDTR/LDTR/IDTR/TR, CR, DR, TR), real/protected/V86, real-mode translation, 11 addressing modes, real-mode instruction set, pin groups.
- [ ] **U4:** MCU vs MPU, block diagram blocks, ATmega328P numbers (32 KB/2 KB/1 KB/16 MHz), Uno R3 pins and ports, sketch structure, data types/constants, function groups, Blink + sensor sketches, Arduino family/packages, Tinkercad + AVR RISC set.
- [ ] **U5:** LM35 conversion, HC-SR04 theory + sketch, PIR modes + sketch, interrupt model + vectors + INT0/INT1/PCINT, timers/prescalers/TCNT preloaders + timer interrupts, analog comparator, UART/I2C/SPI comparison, ESP32 and ESP8266 features/power modes/comparison.

---

**Congratulations: the PAI course is complete.** All five units now live in `College_Studies/Processor_Architecture/01_Study_Notes/`, alongside your Data Engineering and Operating System sets in `College_Studies/`.
