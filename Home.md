# Pico Relay with voltage sensor and RTC
DIY Programmable relay with voltage sensor and real time clock for Raspberry Pi Pico. It can measure input voltage (max 30v dc) and has a high precision real time clock chip DS3231. So you can program your relay based on voltage and/or time. Sample micropython code is provided for programming Raspberry Pi Pico (Pico not included). The circuit is powered by 5v-30v dc input and the relay can handle 110v/220v AC up to 6A.


<IMG height="400px" alt="Pico Relay PCB" src="https://github.com/thewestlabs/pico-relay/blob/main/Pico%20Relay%20V2.2.png" />


# Whats included?
The fully assembled PCB contains the following components:

- Relay (Max 6A 220V/110V AC, 6A 30VDC)
- Female headers for Raspberry Pi Pico
- Genuine Maxim DS3231MZ+TRL RTC chip
- Battery holder for CR1220 Lithium coin cell battery
- Female headers for optional I2C display
- Female headers for optional UART Bluetooth module ([amazon](https://www.amazon.com/dp/B074VXZ1XZ))
- [Example program](https://github.com/thewestlabs/pico-relay) to read voltage/time and toggle relay