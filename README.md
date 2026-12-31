# -LED-Blink-Using-Arduino-Uno
This project uses an Arduino Uno to blink a green LED on and off every second, with a 1kΩ resistor to limit the current. It's a beginner project that covers basic wiring, writing and uploading code with PlatformIO
# 1. Objective / Problem Statement

To make an LED turn on and off every second using an Arduino Uno, and to learn the basics of wiring, coding and uploading.

# 2. Tools

**Software:** VS Code, PlatformIO (runs on Python), Claude

**Hardware:** Arduino Uno, green LED, 1kΩ resistor, connecting wires, USB cable

# 3. Process (How We Approached the Problem)

1. **Wiring:** Pin 8 → 1kΩ resistor → LED long leg (+). LED short leg (−) → GND.
2. **Project setup:** Created a new PlatformIO project with Board **Arduino Uno** and Framework **Arduino**.
3. **Code:** Wrote this in `src/main.cpp`:

```cpp
#include <Arduino.h>

const int LED_PIN = 8;

void setup() {
  pinMode(LED_PIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_PIN, HIGH);
  delay(1000);
  digitalWrite(LED_PIN, LOW);
  delay(1000);
}
```

4. **Upload:** Connected the board by USB and clicked Upload.
5. **Troubleshooting:**
   - The build failed at first because the code was inside an ESP32 (ESP-IDF) project. A new Arduino Uno project fixed this.
   - The LED did not blink at first. Connecting it to 5V showed that the LED, resistor and GND were working.

# 4. Result

The LED blinks: 1 second on, 1 second off.

![LED blink circuit](images/result.jpg)

# 5. Conclusion

This project showed how to use `pinMode()`, `digitalWrite()` and `delay()`, why an LED needs a resistor, and how to test hardware separately from code.

# 6. Scope

- Control the LED from a keyboard using the Serial Monitor
- Build a traffic light with three LEDs
- Make a distance alarm with an ultrasonic sensor
- Control the LED over Wi-Fi

# 7. References

- [Arduino Blink example](https://docs.arduino.cc/built-in-examples/basics/Blink/)
- [PlatformIO documentation](https://docs.platformio.org/)
-
