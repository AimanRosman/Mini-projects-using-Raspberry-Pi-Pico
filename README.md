# Raspberry Pi Pico Mini Projects

Three standalone CircuitPython projects demonstrating sensor input, I2C displays, digital outputs, PWM servo control, and simple event handling on the Raspberry Pi Pico family.

Each example runs independently as `code.py` on the board. These are educational hardware demonstrations; the safe and door examples do not implement a secure lock or a safety-rated door controller.

## Projects

| Project | What the code does | Main components |
| --- | --- | --- |
| [Temperature and Humidity Monitor](Temperature%20and%20Humidity%20Monitor.py) | Displays DHT11 readings and pulses a buzzer above 27 °C or 48% relative humidity | DHT11, 128 × 32 SSD1306 OLED, buzzer |
| [Lock Safe System](Lock%20Safe%20System.py) | Uses an IR sensor to display door state, sound an alert, and count open-state transitions in memory | Digital IR sensor, SSD1306 OLED, buzzer |
| [Door Control System](Door%20Control%20System.py) | Alerts when an object is closer than 10 cm; a button moves a servo to 90°, waits two seconds, then returns to 0° | HC-SR04, servo, push button, SSD1306 OLED, buzzer |

The door opens on a button press; the distance sensor provides the presence alert. `CLOSE_DISTANCE` is declared in the script but is not used. The safe example treats a HIGH IR input as the open/alarm state, so confirm your sensor's polarity and mounting before using it.

## Hardware wiring

The scripts share the following assignments. Pin names are Pico GPIO labels, not physical header pin numbers.

| Signal | GPIO | Used by |
| --- | --- | --- |
| OLED SDA | GP0 | All examples |
| OLED SCL | GP1 | All examples |
| DHT11 data / IR digital output / push button | GP2 | Temperature / safe / door respectively |
| Buzzer signal | GP3 | All examples |
| Servo signal | GP4 | Door |
| HC-SR04 echo | GP20 | Door |
| HC-SR04 trigger | GP21 | Door |

Connect the door button between GP2 and ground; the code enables an internal pull-up. Use a common ground where required. Match supply and logic levels to the exact components: Pico GPIO is a 3.3 V interface, and a 5 V HC-SR04 echo output requires suitable level shifting before GP20. Provide appropriate external servo power rather than powering a servo from a GPIO pin.

## Install on the board

1. Install CircuitPython firmware for your exact board model using its BOOTSEL drive. The repository includes an archived **Pico W CircuitPython 9.2.0** UF2; do not assume that image matches a non-W Pico or another model.
2. When the `CIRCUITPY` drive appears, copy the required drivers from this repository's `lib/` into its `lib/` directory.
3. Copy `font5x8.bin` to the root of `CIRCUITPY` for the text renderer.
4. Choose one project script, copy it to the root of `CIRCUITPY`, and name that copy `code.py`.
5. Connect a serial console to review readings and errors. CircuitPython starts `code.py` automatically.

Do not copy all three projects as running entry points: they share pins and each has an infinite main loop.

### Required drivers

| Driver | Purpose |
| --- | --- |
| `adafruit_ssd1306.py` | OLED display, all projects |
| `adafruit_framebuf.py` and `font5x8.bin` | Display text rendering |
| `adafruit_bus_device/` | I2C helper used by the display driver |
| `adafruit_dht.py` | Temperature/humidity example |
| `adafruit_hcsr04.py` | Door distance measurement |
| `adafruit_motor/` | Door servo control |

CircuitPython supplies `board`, `busio`, `digitalio`, `pwmio`, and `time`. The bundled drivers are source files; confirm their compatibility with the firmware you choose. Desktop `pip install` is not the deployment process for these board examples.

## Expected behavior and checks

- **Temperature:** confirm readings appear in the console and on the OLED. The buzzer pulses when temperature is greater than `TEMP_THRESHOLD` or humidity is greater than `HUMIDITY_THRESHOLD`. Thresholds are constants near the top of the script.
- **Safe:** verify both input states with the sensor mounted. A transition to the configured open state increments the counter once; repeated reads in the same state do not keep incrementing it. Power cycling resets the counter.
- **Door:** confirm the distance alert, press the button, and check the 90° open / two-second wait / 0° close sequence with the mechanism unloaded.

## Project photos

Existing project images show the demonstration builds:

| Temperature monitor | Door controller |
| --- | --- |
| ![Temperature and humidity build](https://github.com/user-attachments/assets/1bd40e2e-4f84-4e8c-8478-6f6daea0d11d) | ![Door control build](https://github.com/user-attachments/assets/e442b466-8074-44e9-89f9-21f36a09531d) |

## Limitations

- The examples use blocking delays. During the door's two-second wait, the loop does not read the distance sensor or button; there is no obstruction interlock or manual emergency control.
- The safe project is an indicator/alarm and counter, with no authentication, locking actuator, or persistent event log.
- Sensor errors are printed and displayed, but there is no supervised fault handling or watchdog policy in the project code.
- No automated hardware test, wiring certification, or compatibility matrix is included. Bench-test each circuit before attaching a mechanism.
- No network/API integration or credential configuration is used by these three scripts.

## Licensing

No repository-level license file is included. The bundled Adafruit drivers carry their own copyright and license notices; preserve those notices and confirm permissions before redistributing project code or assets.
