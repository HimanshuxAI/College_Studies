# Unit 4: Introduction to Microcontrollers (AVR and Arduino)

**Course:** 23CSE1007 - Processor Architecture and Interfacing  
**Unit:** IV - Introduction to Arduino  
**Prepared from:** `Unit4_Final.pdf` (66 pages). Tinkercad and the AVR instruction set appear in the syllabus but not the slides - both are added as clearly-marked enrichment sections.

**Syllabus (Unit IV):** microprocessor vs microcontroller - Arduino boards - AVR ATmega328 8-bit MCU: basics, features, architecture, pin diagram, instruction set - Arduino UNO board architecture - Arduino IDE - Tinkercad - programming basics: structures, variables, data types, arithmetic, constants, flow control, digital and analog I/O, time, math, random, serial.

---

## 0. How to use these notes

1. Sections 1-3 build the microcontroller foundation; the **MCU vs MPU table** is the classic exam question.
2. Section 5 (ATmega328P + Arduino Uno R3 numbers) is pure recall: 32 KB flash, 2 KB SRAM, 1 KB EEPROM, 16 MHz, 14 digital pins, 6 analog inputs, 10-bit ADC.
3. Section 7 (sketch structure) and Section 8 (functions) feed lab questions - practice writing the Blink and sensor sketches by hand.
4. Use Section 13 for revision and Section 14 for practice.

---

## 1. Introduction to microcontrollers

### 1.1 Definition

A **microcontroller (MCU)** is a small computer built inside a single chip, designed to control electronic devices. It integrates:

- **CPU** - executes instructions,
- **Memory** - stores program and data,
- **I/O ports** - connect to sensors, LEDs, motors,
- **Timers/Counters**,
- **Communication interfaces** - UART, SPI, I2C.

In short: a **single-chip computer** that controls and operates electronic devices - washing machines, microwave ovens, traffic lights, remote controls, automatic doors, car systems, Arduino projects.

**History:** the first microcontroller was the **TMS 1000**, developed in **1971 by Texas Instruments**, commercially available from **1974**. It was created to overcome the microprocessor's one drawback: an MPU needs external RAM, ROM, I/O ports, and timers, which raises system size, cost, complexity, and power - making mass-produced smart appliances uneconomical.

### 1.2 How it works (everyday workflows)

**Automatic fan:** temperature sensor -> MCU -> fan. (1) Input: the sensor measures temperature. (2) Processing: is temperature > 30 degrees C? (3) Decision: if yes... (4) Output: signal turns the fan ON.

**Automatic street light:** light sensor -> MCU -> LED street light. The sensor detects darkness, the MCU receives and processes the signal, then switches the light ON.

**Need table:**

| Need | What the MCU does |
|---|---|
| Sense | Reads sensors and switches |
| Process | Performs calculations and decisions |
| Control | Drives motors, LEDs, relays, displays |
| Automate | Performs tasks automatically |
| Communicate | Exchanges data with other devices |
| Reduce hardware | Combines CPU, memory, I/O, timers on one chip |

### 1.3 Advantages of microcontrollers

| Advantage | Description |
|---|---|
| Compact | CPU, memory, and peripherals on one chip |
| Low cost | Fewer external components required |
| Low power | Suitable for battery-powered devices |
| Reliable | Reduced hardware complexity |
| Easy interfacing | Built-in I/O ports for external devices |
| Real-time operation | Fast response for embedded applications |
| Versatile | Home appliances, automobiles, IoT, medical devices |

### 1.4 Main function

MCUs are optimized for **embedded applications** needing processing functionality plus agile, responsive interaction with **digital** (switches, LEDs), **analog** (temperature/light sensors), or **electromechanical** (motors, relays) components.

Workflow: activate components -> receive data from sensors -> process with CPU + program -> produce output -> repeat continuously. The MCU is the central controller coordinating **RAM + ROM + I/O + ADC + DAC + Clock + CPU**.

---

## 2. Microcontroller block diagram

```text
+----------------------------------------------------------------+
|                            CPU                                 |
|   ALU | Control Unit | Registers | PC | IR | SP                |
|         ^                    (pipelining: fetch-decode-execute)|
+----+--------+---------+----------+---------+---------+---------+
     |        |         |          |         |         |
   Clock    Memory    I/O ports  Timers   Serial     ADC/DAC
 (crystal) (ROM+RAM)  (GPIO)           (UART/SPI/I2C)   |
     |        |         |          |         |         |
     +--------+----+----+----------+---------+---------+
                   |
            Interrupt controller + Watchdog timer
```

| Component | Function |
|---|---|
| CPU | Brain: fetches from ROM, decodes, executes (**pipelining**); controls memory and peripherals |
| ALU / Control unit / Registers | Arithmetic-logic / coordination / fast temporary storage |
| PC / IR / SP | Address of the next instruction / current instruction / top of stack |
| Clock | Crystal oscillator (MHz range) provides timing; speed depends on the crystal - the **ATmega328P runs at 16 MHz** |
| Registers (3 kinds) | General-purpose (temporary data), special-purpose (PC, SP), peripheral (configure/control/monitor GPIO, timers, ADC) |
| Memory | **RAM** = temporary data; **ROM** = permanent program; stored per **Harvard** (separate buses for code and data) or **Von Neumann** (shared memory) architecture |
| I/O ports (GPIO) | General-Purpose Input/Output pins: each configurable as INPUT (button, switch, temperature/PIR sensor) or OUTPUT (LED, buzzer, motor driver, display); **alternate functions** possible |
| Timers | Hardware measuring/generating time intervals by counting clock pulses: clock source -> **prescaler** (divides frequency) -> timer/counter register -> compare register -> control register -> interrupt flag/notify |
| Serial interfaces | UART, I2C, SPI (one bit at a time); newer MCUs add Ethernet, USB |
| ADC | Converts analog sensor voltages into digital numbers for the CPU |
| DAC | Converts digital data into analog voltage (DSP, music players, digital potentiometers) |
| Interrupts | Pause the current task, service the urgent event, then return to task 1 |
| Watchdog timer (WDT) | Automatically resets the MCU if the program gets stuck or stops responding |

### 2.1 GPIO alternate functions (know these four)

| Function | Full form | Purpose |
|---|---|---|
| GPIO | General Purpose Input/Output | Read inputs or control external devices |
| UART | Universal Asynchronous Receiver/Transmitter | Serial communication (PC, GPS, Bluetooth module) |
| SPI | Serial Peripheral Interface | High-speed communication with sensors, displays, memory |
| I2C | Inter-Integrated Circuit | Multiple devices over two main signal lines |
| PWM | Pulse Width Modulation | LED brightness, motor speed, servo position (duty-cycle control) |

### 2.2 Common MCU CPU cores (course table)

| Microcontroller | CPU/Core used | Example |
|---|---|---|
| 8051 | 8-bit CPU | AT89C51 |
| AVR | 8-bit RISC CPU | **ATmega328P (Arduino Uno)** |
| PIC | 8/16/32-bit CPU | PIC16, PIC18 |
| ARM Cortex-M | 32-bit RISC CPU | STM32, many NXP MCUs |
| MSP430 | 16-bit CPU | TI MSP430 |
| ESP32 | 32-bit Xtensa or RISC-V | ESP32-C3 uses RISC-V |
| RP2040 | ARM Cortex-M0+ | Raspberry Pi Pico |

---

## 3. Microcontroller vs Microprocessor (guaranteed exam table)

| Aspect | Microcontroller | Microprocessor |
|---|---|---|
| CPU | Tiny micro-CPU at a lower frequency | General-purpose CPU at a higher frequency |
| Speed | Slower operation | Faster operations |
| Peripherals | All inside (timer, counter, RTC) | Some components external |
| Application | Real-time embedded systems | Personal desktops and laptops |
| Design | Computer-system architecture considered first | Organization done on the basis of architecture |
| Examples | 8051, PIC, MSP430, STM | x86, Motorola, Broadcom, Pentium |
| Cost | Less expensive | High |
| Computation | Simpler tasks | Very high capacity; complex tasks |
| Power | Less consumption | High consumption/dissipation; needs external cooling |
| Priority | Optimized **interrupt latency** | **Instruction throughput** prioritized over interrupt latency |

---

## 4. The AVR microcontroller family

- **AVR** is a family of **8-bit RISC** microcontrollers, developed by **Atmel in 1996** (now Microchip Technology).
- Designed for embedded systems needing fast, efficient, low-power operation; CPU + memory + peripherals on one chip.
- Why AVR: high-speed instruction execution, low power, easy programming, cost-effective, ideal for embedded/IoT.
- Families: **ATtiny, ATmega, XMEGA**; the most popular are **ATmega168 and ATmega328P** (more memory and peripherals than smaller AVRs).

---

## 5. Arduino architecture and the Uno R3

### 5.1 Architecture

Arduino's processor uses the **Harvard architecture**: program code and data have **separate memories**. Code is stored in **flash program memory**; data lives in data memory.

**ATmega328 memory and clock (memorize these numbers):**

| Resource | Size |
|---|---|
| Flash (program) | **32 KB** (0.5 KB used by the bootloader) |
| SRAM (data) | **2 KB** |
| EEPROM | **1 KB** |
| Clock | **16 MHz** |

### 5.2 Arduino Uno R3 features

| # | Feature |
|---|---|
| 1 | 16 MHz clock |
| 2 | 32 KB flash memory |
| 3 | 2 KB SRAM |
| 4 | **14 digital I/O pins** with internal pull-up resistors (disabled by default; enable via INPUT_PULLUP) |
| 5 | **6 analog input pins (A0-A5)** with **10-bit resolution** |
| 6 | All I/O on 0.1-inch pin headers |
| 7 | 20 mA max per pin (feature table), 200 mA max for the ATmega328 package (the pin-diagram section quotes up to 40 mA per digital pin - quote the feature table's 20 mA unless your instructor says otherwise) |
| 8 | Powered via USB (5 V at 500 mA) or the center-positive 5.5 mm/2.1 mm barrel jack (9-12 V at 2 A DC) |

### 5.3 On-board components

| Component | Role |
|---|---|
| ATmega168/328 | The 'brain'; the program loads here and runs the main loop until power-off |
| 16 MHz crystal | The 'heartbeat' setting the ATmega's speed (onboard oscillator) |
| 5 V and 3.3 V regulators | With filtering capacitors; automatic switching between external and USB power |
| FTDI USB chip | USB-to-serial communication with the computer; on the Uno R3, **ATmega16U2 replaces the FT232RL** |

### 5.4 Pin diagram essentials

The Uno R3's ATmega328 is a 28-pin MCU exposed as 14 digital + 6 analog pins, a 16 MHz crystal, USB, power jack, ICSP header, and reset button.

| Pin group | Details |
|---|---|
| Digital D0-D13 | 14 digital I/O pins; **pin 0 = RX, pin 1 = TX** (serial); **pins 2, 3 = external interrupts**; **pins 3, 5, 6, 9, 10, 11 = PWM**; **pin 13 = onboard LED** |
| Analog A0-A5 | 6 analog inputs, 10-bit resolution each |
| SPI | Pins 10 (SS), 11 (MOSI), 12 (MISO), 13 (SCK) - via the SPI library |
| Serial | TX (1), RX (0) - TTL serial, wired to the ATmega16U2 USB-to-TTL chip |
| ARef | Analog reference voltage for analogReference() |
| IOREF | Voltage reference for shields |
| Reset | Resets the MCU when LOW |
| ICSP | In-circuit serial programming header (program the ATmega/bootloader directly) |
| TWI (I2C) | **A4 = SDA, A5 = SCL** via the Wire library |
| ATmega ports | **PORTD** = D0-D7, **PORTB** = D8-D13, **PORTC** = A0-A5 (pins 14-19); pins default to nothing until configured |

**Communication interfaces summary:** Serial (pins 0/1 through the USB-serial converter - also how boards are programmed), **I2C/TWI (A4=SDA, A5=SCL)**, **SPI (10=SS, 11=MOSI, 12=MISO, 13=SCK)**.

---

## 6. Arduino programming: IDE, sketches, structure

### 6.1 Terminology

| Term | Meaning |
|---|---|
| I/O board | The 'brain' - the microcontroller board you program from your computer |
| Shield | A device that plugs into the I/O board, extending its capabilities |
| Sketch | A program written for the board (saved as **.ino**) |
| Sensor / Module | Input components (analog/digital) / serial data devices (GPS, etc.) |
| Pin | An input or output connected to something |
| Digital | Value is either HIGH or LOW |
| Analog | A ranged value (analogWrite uses 0-255; analogRead returns 0-1023) |

**IDE:** programs written in the Arduino Software (IDE) are called **sketches**, written in the built-in text editor and saved with the **.ino** extension.

### 6.2 Sketch structure

```cpp
void setup() {
    // runs ONCE: variable declarations, pinMode, Serial.begin
}

void loop() {
    // runs repeatedly until the board is turned off
}
```

**Blink example:**

```cpp
int led = 13;
void setup() {
    pinMode(led, OUTPUT);          // sets pin 13 as output
}
void loop() {
    digitalWrite(led, HIGH);       // LED on
    delay(1000);                   // wait 1 second
    digitalWrite(led, LOW);        // LED off
    delay(1000);                   // wait 1 second
}
```

### 6.3 Control structures and operators

Control: `if, else, for, while, do...while, switch...case, break, continue, return, goto`. Arithmetic operators: `+ - * / % =`.

```cpp
// break: exit a loop early
int threshold = 40;
for (int x = 0; x < 255; x++) {
    analogWrite(PWMpin, x);
    sens = analogRead(sensorPin);
    if (sens > threshold) {   // bail out on sensor detect
        x = 0;
        break;
    }
    delay(50);
}
```

---

## 7. Variables, data types, and constants

**Variable:** a named storage for a numerical value that can change (constants never do). Declared then optionally assigned:

```cpp
int inputVariable = 0;        // declare + initialize
inputVariable = analogRead(2); // assign value from analog pin 2
```

**Data types:** `void` (function returns nothing), `boolean/bool` (true/false), `char`, `unsigned char`, **`byte`** (8-bit unsigned, 0-255; `byte var = val;`), `int`, `unsigned int`, `long`, `unsigned long`, `short`, `float`, `double`, `word`, `string`/`String()`, `array`, `size_t`.

**Constants** (predefined expressions that make code readable):

| Group | Values | Meaning |
|---|---|---|
| Level | HIGH / LOW | The only two digital pin levels |
| Mode | INPUT / OUTPUT / INPUT_PULLUP | pinMode() changes the pin's electrical behavior |
| Boolean | true / false | false = 0; true = any non-zero integer (-1, 2, -200 are all true) |
| LED | LED_BUILTIN | Pin number of the onboard LED (pin 13 on most boards) |

---

## 8. Arduino functions (six groups)

| Group | Functions |
|---|---|
| Digital I/O | pinMode(), digitalRead(), digitalWrite() |
| Analog I/O | analogRead(), analogReference(), analogWrite() |
| Math | abs(), constrain(), map(), max(), min(), pow(), sq(), sqrt() |
| Random | random(), randomSeed() |
| Time | delay(), delayMicroseconds(), micros(), millis() |
| Communication | Serial, SPI, Stream, Wire |

### 8.1 Digital I/O

```cpp
pinMode(13, OUTPUT);          // set pin 13 as output
pinMode(12, INPUT);           // set pin 12 as input
val = digitalRead(12);        // read: HIGH or LOW
digitalWrite(13, HIGH);       // set pin 13 ON
digitalWrite(11, LOW);        // set pin OFF
```

### 8.2 Analog I/O

- **analogWrite(pin, value):** writes a **PWM wave**; value = duty cycle 0 (always off) to 255 (always on). Example: `analogWrite(9, val / 4);`
- **analogRead(pin):** reads the analog pin. The Arduino has a multichannel **10-bit ADC**: input voltages between 0 and the operating voltage (5 V or 3.3 V) map to integers **0-1023**. On the Uno this yields a resolution of 5 V / 1024 = **0.0049 V (4.9 mV) per unit**. Example: `analogRead(A0);`

---

## 9. Sketch examples (write these from memory)

**Temperature sensor (analog):**

```cpp
void setup() {
    Serial.begin(9600);
}
void loop() {
    int sensorValue = analogRead(A1);
    float t = sensorValue * 0.488;
    Serial.print("t = ");
    Serial.print(t);
    Serial.println("*C");
    delay(500);
}
```

**PIR sensor (digital motion detect):**

```cpp
int readVal;
void setup() {
    Serial.begin(9600);
    pinMode(13, INPUT);     // PIR output into pin 13
    pinMode(2, OUTPUT);     // LED/alarm on pin 2
}
void loop() {
    readVal = digitalRead(13);
    if (readVal == HIGH) {
        Serial.println("OBJECT DETECTED");
        digitalWrite(2, HIGH);
        delay(500);
    } else {
        Serial.println("OBJECT NOT DETECTED");
        digitalWrite(2, LOW);
    }
}
```

**Ultrasonic sensor (HC-SR04, trig/echo):**

```cpp
int trigpin = 8;
int echopin = 9;
long dist, duration;
void setup() {
    Serial.begin(9600);
    pinMode(trigpin, OUTPUT);
    pinMode(echopin, INPUT);
}
void loop() {
    digitalWrite(trigpin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigpin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigpin, LOW);
    duration = pulseIn(echopin, HIGH);   // round-trip time in microseconds
    dist = duration * 0.034 / 2;         // sound speed conversion, /2 for round trip
    Serial.println(dist);
    if (dist < 200 || dist <= 0) {
        Serial.println("Water Necessary");
    } else if (dist > 200) {
        Serial.print("Water Indicated, DISTANCE: ");
        Serial.println(dist);
    }
}
```

---

## 10. Arduino boards, shields, and packages

- **Types:** Uno R3, Leonardo, Micro, Nano, Mini, Mega, Due, M0 Pro, Esplora, Yun - differing in I/O channel count and processor.
- **Family highlights:**
  - **Uno R3:** the standard board (this unit's board).
  - **LilyPad Arduino:** wearable **e-textile** technology by **Leah Buechley**; large connecting pads, flat back, sewn into clothing with conductive thread; washable; has its own input/output/power/sensor boards.
  - **Mega R3:** **54 digital I/O pins** (14 PWM), **16 analog inputs**, USB, power jack, reset button.
  - **Leonardo:** another family member (USB-native MCU).
- **Shields:** plug-in boards extending capabilities (motor shields, Ethernet shields, and so on).
- **ATmega328P IC packages (4):** 32-lead **TQFP** (thin quad flat pack with leads), 28-pin **SPDIP** (shrink plastic DIP), 32-pad **VQFN** (very-thin quad flat no-leads), 28-pad **VQFN/MLF** (micro lead frame). Pinouts vary slightly between packages.

---

## 11. Enrichment 1: Tinkercad (syllabus topic, not in slides)

**Tinkercad** (Autodesk, free, browser-based) simulates Arduino circuits without hardware:

1. Create a circuit: drag an Arduino Uno, breadboard, LEDs/resistors/sensors, and wire them.
2. Write the sketch in the built-in code editor (same .ino language).
3. Click **Start Simulation** - the virtual board runs the sketch; Serial Monitor output appears live.
4. Value: zero-cost experimentation, circuit validation before buying components, classroom-safe testing of sensor sketches (the PIR/ultrasonic examples above simulate perfectly).

## 12. Enrichment 2: AVR instruction set (syllabus topic, not in slides)

Standard ATmega328P (AVR) facts:

- **RISC design:** about **131 instructions**, most executing in a **single clock cycle** (hence 16 MIPS at 16 MHz).
- **32 general-purpose 8-bit registers** (R0-R31) directly connected to the ALU - each ARITHMETIC instruction can operate on any register.
- **Harvard architecture:** separate flash (program) and SRAM (data) with dedicated buses; single-level instructions (no microcode).
- Instruction categories:

| Category | Examples |
|---|---|
| Arithmetic/logic | ADD, ADC, SUB, SUBI, AND, OR, EOR, COM, NEG, MUL, INC, DEC |
| Branch | JMP, CALL, RCALL, RET, BRNE, BREQ, CP, CPI, SBRC |
| Data transfer | MOV, LDI, LD, LDD, ST, STD, IN, OUT, PUSH, POP, LPM |
| Bit and bit-test | SBI, CBI, SBIC, SBIS, BSET, BCLR, BST, BLD, SEI, CLI |
| MCU control | NOP, SLEEP, WDR (watchdog reset), BREAK |

- Contrast with 8086 (Unit 2): the 8086 has variable-length CISC instructions with memory-to-memory operations; AVR uses fixed 16/32-bit RISC instructions and only load/store reach memory.

---

## 13. Scenario answer frameworks

### 13.1 Design sketch: read a sensor, act on it

```text
1. setup(): Serial.begin(9600); pinMode(sensorPin, INPUT); pinMode(actuatorPin, OUTPUT);
2. loop(): read the sensor (digitalRead or analogRead);
3. decide with if/else on a threshold (e.g., PIR HIGH, distance < 200);
4. act: digitalWrite the actuator, print to Serial;
5. delay() to pace the loop.
(Pattern: the PIR and ultrasonic sketches in Section 9.)
```

### 13.2 MCU vs MPU answer skeleton

```text
1. Definition: single-chip computer vs CPU-only chip.
2. Peripherals: integrated (timers, ADC, RTC) vs external.
3. Speed/cost/power: slower-cheaper-cooler vs faster-costlier-hotter.
4. Applications: real-time embedded vs desktop/laptop.
5. Design priority: interrupt latency vs instruction throughput.
6. Examples: 8051/PIC/AVR/STM32 vs x86/Pentium.
```

---

## 14. Common exam mistakes

1. Swapping the memory numbers: 32 KB flash (0.5 KB bootloader), 2 KB SRAM, 1 KB EEPROM.
2. Saying analogRead returns 0-255 (that is analogWrite's PWM range); analogRead is 0-1023 (10-bit ADC).
3. Forgetting the ADC resolution: 5 V / 1024 = 4.9 mV per unit.
4. Wrong PWM pins: 3, 5, 6, 9, 10, 11 (pins 2/3 are external interrupts, not PWM).
5. Wrong I2C pins: A4 = SDA, A5 = SCL; SPI = 10 SS, 11 MOSI, 12 MISO, 13 SCK.
6. Saying Arduino uses Von Neumann - it uses **Harvard** (separate flash and data memory).
7. Claiming the first MCU was Intel - it was TI's TMS 1000 (1971).
8. Mixing Uno power specs: USB 5 V at 500 mA; barrel jack 9-12 V at 2 A.
9. In sketches, forgetting pinMode() in setup() before using a pin.
10. Confusing setup() (once) with loop() (forever).
11. AVR: forgetting it is 8-bit RISC with 32 registers and mostly single-cycle instructions.
12. In MCU vs MPU answers, omitting the interrupt-latency vs throughput design priority.

---

## 15. Rapid revision

### 15.1 One-line definitions

| Term | Definition |
|---|---|
| Microcontroller | Single-chip computer (CPU + memory + I/O + timers + comm) controlling devices |
| TMS 1000 | First microcontroller: TI, 1971, commercial 1974 |
| GPIO | Programmable pin configurable as input or output (with alternate functions) |
| UART / SPI / I2C / PWM | Serial link / fast peripheral bus / two-wire multi-device bus / duty-cycle-controlled signal |
| Watchdog timer | Timer that resets the MCU if software hangs |
| ADC / DAC | Analog-to-digital / digital-to-analog converter |
| Harvard architecture | Separate program and data memories (Arduino/AVR) |
| AVR | Atmel's 8-bit RISC MCU family (1996; ATtiny/ATmega/XMEGA) |
| ATmega328P | 8-bit RISC MCU: 32 KB flash, 2 KB SRAM, 1 KB EEPROM, 16 MHz, 32 registers |
| Arduino Uno R3 | Board with 14 digital + 6 analog (10-bit) pins, USB/barrel power, ATmega16U2 USB-serial |
| Sketch | Arduino program saved as .ino |
| setup() / loop() | One-time init / infinite repetition functions |
| LED_BUILTIN | Constant for the onboard LED pin (13 on most boards) |
| analogRead / analogWrite | 10-bit read (0-1023, 4.9 mV/unit) / PWM write (0-255) |
| millis() / delay() | Milliseconds since start / pause execution |
| Shield | Plug-in board extending the I/O board |
| LilyPad | Washable wearable e-textile Arduino (Leah Buechley) |
| Tinkercad | Free browser Arduino circuit simulator (enrichment) |
| Prescaler | Divider that reduces the clock frequency feeding a timer |
| ICSP | In-circuit serial programming header |

### 15.2 Mnemonics

- MCU contents: **C-M-I-T-C** = "Cool Micros Include Timers and Comm" (CPU, Memory, I/O, Timers, Communication).
- Uno numbers: **"32-2-1-16"** = 32 KB flash, 2 KB SRAM, 1 KB EEPROM, 16 MHz.
- Uno pins: **"14 D + 6 A, PWM on 3-5-6-9-10-11, INT on 2-3, LED on 13."**
- ADC rule: **"10-bit -> 0-1023; 4.9 mV per step."**
- Sketch skeleton: **"setup once, loop forever."**

### 15.3 Quick reference

```text
Memory  : flash 32 KB (0.5 boot) | SRAM 2 KB | EEPROM 1 KB | 16 MHz
Pins    : D0-D13 (0=RX,1=TX,2/3=INT,13=LED) | A0-A5 (10-bit)
Buses   : SPI 10-13 | I2C A4(SDA)/A5(SCL) | Serial 0/1 via 16U2
Ports   : PORTD=D0-D7 | PORTB=D8-D13 | PORTC=A0-A5
Functions: pinMode/digitalRead/digitalWrite | analogRead/Write
          abs/constrain/map | random | delay/millis | Serial/SPI/Wire
Sketch  : int x; setup(){pinMode;} loop(){digitalWrite; delay;}
```

---

## 16. Practice questions

### 16.1 MCQs

1. The first microcontroller (1971) was:
   - A) Intel 8051
   - B) TI TMS 1000
   - C) PIC16
   - D) AVR ATmega

2. The ATmega328P is a:
   - A) 16-bit CISC MCU
   - B) 8-bit RISC MCU
   - C) 32-bit RISC CPU
   - D) 4-bit MCU

3. Arduino Uno's SRAM is:
   - A) 1 KB
   - B) 2 KB
   - C) 32 KB
   - D) 512 B

4. The Uno's flash memory is:
   - A) 32 KB
   - B) 2 KB
   - C) 1 KB
   - D) 64 KB

5. Arduino Uno operates at:
   - A) 8 MHz
   - B) 16 MHz
   - C) 20 MHz
   - D) 1 MHz

6. How many digital I/O pins does the Uno R3 have?
   - A) 6
   - B) 13
   - C) 14
   - D) 20

7. analogRead() returns values between:
   - A) 0-255
   - B) 0-511
   - C) 0-1023
   - D) 0-4095

8. The Uno's ADC resolution per unit is about:
   - A) 4.9 mV
   - B) 19.5 mV
   - C) 1 mV
   - D) 0.5 V

9. I2C (TWI) on the Uno uses pins:
   - A) 0 and 1
   - B) A4 and A5
   - C) 10 and 11
   - D) 2 and 3

10. SPI's MOSI pin is digital pin:
    - A) 10
    - B) 11
    - C) 12
    - D) 13

11. The onboard LED is connected to:
    - A) pin 0
    - B) pin 2
    - C) pin 13
    - D) A5

12. Arduino architecture is:
    - A) Von Neumann
    - B) Harvard
    - C) CISC
    - D) Microcoded

13. The Uno R3's USB-serial chip is:
    - A) FT232RL
    - B) ATmega16U2
    - C) CH340
    - D) CP2102

14. Which function runs exactly once?
    - A) loop()
    - B) setup()
    - C) main()
    - D) start()

15. LilyPad Arduino is designed for:
    - A) gaming
    - B) wearable e-textiles
    - C) industrial PLCs
    - D) servers

#### MCQ answers

| Q | Answer | Reason |
|---|---|---|
| 1 | B | TMS 1000, TI 1971 |
| 2 | B | AVR = 8-bit RISC family |
| 3 | B | 2 KB SRAM |
| 4 | A | 32 KB flash (0.5 KB bootloader) |
| 5 | B | 16 MHz crystal |
| 6 | C | 14 digital I/O pins |
| 7 | C | 10-bit ADC -> 0-1023 |
| 8 | A | 5 V / 1024 = 4.9 mV |
| 9 | B | A4 = SDA, A5 = SCL |
| 10 | B | 11 = MOSI, 12 = MISO, 13 = SCK, 10 = SS |
| 11 | C | LED_BUILTIN = pin 13 |
| 12 | B | Separate program/data memories |
| 13 | B | ATmega16U2 replaced FT232RL on R3 |
| 14 | B | setup() runs once |
| 15 | B | LilyPad = wearable e-textile (Leah Buechley) |

---

### 14.2 Short-answer questions

**Q1. Define a microcontroller and list its on-chip components.**

**Answer:** A single-chip computer controlling electronic devices; contains CPU, memory (RAM/ROM), I/O ports, timers/counters, and communication interfaces (UART, SPI, I2C) - plus ADC/DAC, interrupts, and a watchdog on typical parts.

---

**Q2. Why were microcontrollers developed?**

**Answer:** To overcome the microprocessor's drawback of needing external RAM, ROM, I/O, and timers, which made computerized consumer appliances expensive; integrating everything on one chip gives compact, low-cost, low-power, reliable systems.

---

**Q3. Differentiate RAM and ROM in a microcontroller.**

**Answer:** RAM holds temporary data during execution; ROM (flash/EEPROM) stores the program permanently. In the ATmega328P: 2 KB SRAM vs 32 KB flash + 1 KB EEPROM.

---

**Q4. What is a watchdog timer?**

**Answer:** A special timer that automatically resets the microcontroller if the program gets stuck or stops responding, keeping embedded systems self-recovering.

---

**Q5. List the Arduino Uno R3's memory and clock specifications.**

**Answer:** 32 KB flash (0.5 KB for the bootloader), 2 KB SRAM, 1 KB EEPROM, 16 MHz clock.

---

**Q6. What are the three communication interfaces of the Arduino Uno and their pins?**

**Answer:** Serial (pins 0 RX / 1 TX through the USB-serial converter), I2C/TWI (A4 = SDA, A5 = SCL, via the Wire library), SPI (10 = SS, 11 = MOSI, 12 = MISO, 13 = SCK, via the SPI library).

---

**Q7. Explain HIGH/LOW and true/false constants.**

**Answer:** HIGH/LOW are the only two digital pin levels. false = 0; true = any non-zero integer (so -1, 2, -200 are all true in a Boolean sense).

---

**Q8. What are the four IC packages of the ATmega328P?**

**Answer:** 32-lead TQFP, 28-pin SPDIP, 32-pad VQFN, and 28-pad VQFN (MLF); pinouts vary slightly between packages.

---

### 14.3 Long-answer questions

**Q1. Differentiate microprocessor and microcontroller.**

**Answer:** Section 3 table: CPU speed/frequency, integrated peripherals, speed of operation, applications, design approach, cost, computational capacity, power consumption, and the interrupt-latency vs instruction-throughput design priority, with examples on both sides.

---

**Q2. Explain the block diagram of a microcontroller with the function of each block.**

**Answer:** Section 2 diagram and table: CPU (ALU, control, registers, PC/IR/SP, pipelining), clock (crystal), memory (RAM/ROM, Harvard vs Von Neumann), GPIO (input/output/alternate functions), timers (prescaler/counter/compare), serial (UART/SPI/I2C), ADC, DAC, interrupts, watchdog.

---

**Q3. Describe the Arduino Uno R3 board architecture and features.**

**Answer:** ATmega328 at 16 MHz; 32 KB flash / 2 KB SRAM / 1 KB EEPROM; 14 digital pins (special functions: 0/1 serial, 2/3 interrupts, PWM pins, 13 LED); 6 analog inputs at 10 bits; regulators; ATmega16U2 USB-serial; barrel jack/USB power; pin headers.

---

**Q4. Explain the Arduino sketch structure with the Blink example.**

**Answer:** setup() runs once (pinMode, Serial.begin), loop() repeats forever; write the Blink listing (Section 6.2) and explain digitalWrite/delay; mention sketches are .ino files written in the IDE.

---

**Q5. Explain digital and analog I/O functions with examples.**

**Answer:** pinMode/digitalRead/digitalWrite syntax and examples; analogWrite PWM duty 0-255; analogRead 10-bit 0-1023 with 4.9 mV resolution; the A0/A1 sensor-reading example.

---

**Q6. Write a sketch to interface a PIR sensor that turns on an LED and prints a message.**

**Answer:** Section 9's PIR sketch: setup (Serial, pinModes), loop (digitalRead, if HIGH -> LED HIGH + message, else LED LOW), with delay pacing.

---

**Q7. Explain the ultrasonic sensor interfacing sketch.**

**Answer:** Section 9: trigger a 10-microsecond pulse, read the echo with pulseIn, compute distance = duration x 0.034 / 2, and branch on the distance threshold.

---

**Q8. Explain the ATmega328P's Harvard architecture and AVR instruction set features.**

**Answer:** Separate flash (program) and SRAM (data) buses; RISC: ~131 instructions, mostly single-cycle, 32 general registers, fixed-length instructions, load/store memory access; category table (Section 12 enrichment); contrast with the 8086's CISC style.

---

## 15. Glossary

| Term | Meaning |
|---|---|
| MCU | Microcontroller: single-chip computer for control tasks |
| GPIO | General-purpose input/output pin |
| Alternate function | Second role of a pin (UART/SPI/I2C/PWM) |
| Prescaler | Circuit dividing the clock frequency for timers |
| Compare register | Value compared against the timer count to fire events |
| Interrupt flag | Indicator that a timer/peripheral event occurred |
| Watchdog (WDT) | Auto-reset timer guarding against hangs |
| Duty cycle | Percentage of ON time in a PWM wave |
| pulseIn() | Function measuring a pulse's duration (echo timing) |
| Bootloader | 0.5 KB flash resident loader that installs sketches |
| ICSP | In-circuit serial programming header |
| IOREF | Pin providing the board's operating voltage reference to shields |
| ARef | Analog reference voltage input for the ADC |
| TWI | Two-wire interface = I2C |
| Shield | Expansion board stacking onto the Arduino |

---

## 16. Unit 4 checklist

- [ ] Define the MCU and list its on-chip components; name TMS 1000 (TI, 1971).
- [ ] Write the MCU-vs-MPU table including the interrupt-latency priority row.
- [ ] Draw the MCU block diagram: CPU parts, clock, memory, GPIO, timers, serial, ADC/DAC, interrupts, watchdog.
- [ ] Explain GPIO input vs output with examples and the four alternate functions.
- [ ] Tabulate the timer components (clock source to interrupt flag).
- [ ] State AVR facts: 8-bit RISC, Atmel 1996, ATtiny/ATmega/XMEGA.
- [ ] Recite ATmega328P numbers: 32 KB flash (0.5 KB boot), 2 KB SRAM, 1 KB EEPROM, 16 MHz.
- [ ] List Uno R3 features: 14 digital, 6 analog (10-bit), PWM/interrupt/LED pins, power options.
- [ ] Map PORTB/C/D to the header pins and name the three communication interfaces with pins.
- [ ] Define sketch, shield, sensor, HIGH/LOW, LED_BUILTIN; explain setup()/loop().
- [ ] Write Blink, temperature-sensor, PIR, and ultrasonic sketches from memory.
- [ ] Explain analogRead (0-1023, 4.9 mV) vs analogWrite (0-255 PWM).
- [ ] Describe the Arduino family (Uno, LilyPad, Mega) and the four ATmega328P packages.
- [ ] Explain Tinkercad simulation and the AVR RISC instruction-set highlights (enrichment).

---

**Next chapter when you are ready:** Unit 5 - Arduino Interfacing (analog/digital components, timers, analog comparators, hardware interrupts, communication buses, I/O device interfacing, wireless basics, NodeMCU, and project case studies).
