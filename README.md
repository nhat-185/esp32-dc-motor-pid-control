# ESP32 DC Motor Control & Monitoring

**Speed and position control · Relay-feedback PID auto-tuning · Custom PCB · C# WinForms**

This four-person project combines a custom controller board with a Windows application for testing a DC motor. The ESP32 reads the encoder and controls the motor locally. From the desktop, an operator can set a target speed or angle, change direction, adjust PID gains, and plot measured speed over Wi-Fi.

**My contribution** — I designed the circuit schematic and PCB layout in Altium Designer, prepared the technical documentation, and participated in system integration and review. The firmware, control algorithms, and desktop application were team efforts.

[Control firmware](firmware/esp32-dif/main/BTL_DLMT_main.c) · [Altium files](hardware/altium/) · [Windows application](software/csharp-winforms/) · [PID tuning](#pid-tuning)

## Prototype and measured response

![Physical DC motor test rig and the WinForms speed trace for a 200 RPM command](images/speed-response-200-rpm.png)

*The blue trace shows measured speed. In this run, the motor briefly exceeded the 200 RPM setpoint before returning close to it. The screenshot shows a single run. A comparison of manual and automatic tuning would require separate trials under the same load.*

## System architecture

```mermaid
flowchart TD
    UI["C# WinForms"] -->|"Setpoints, gains, Auto Tune"| MCU["ESP32 · ESP-IDF"]
    MCU -->|"Speed and PID gains"| UI
    MCU -->|"PWM and direction"| DRV["L298N motor driver"]
    DRV -->|"Motor voltage"| MOT["DC motor"]
    MOT -->|"Shaft rotation"| ENC["Optical encoder"]
    ENC -->|"Feedback pulses"| MCU
```

The desktop application exchanges HTTP requests and responses with the ESP32 over Wi-Fi. The firmware runs the feedback loop locally, so each control update can use encoder measurements without waiting for a desktop request.

| Mode | Operator input | Firmware behavior |
| --- | --- | --- |
| Speed control | Target RPM and direction | Filters the measured speed with an IIR filter and adjusts PWM using a PID controller. |
| Position control | Target angle in degrees | Uses encoder feedback and a separate set of gains to drive the shaft toward the requested angle. |
| Speed auto-tuning | Target RPM and **Auto Tune** command | Excites the motor with alternating PWM levels, measures the response, and calculates speed-loop gains. |

The speed controller limits the integral term and resets its accumulated error and previous error when the commanded direction reverses.

## PID tuning

The speed loop supports **manual gain entry** and **automatic gain estimation**. In manual mode, the operator enters the proportional, integral, and derivative gains in WinForms. For automatic tuning, the ESP32 runs a relay-feedback experiment and applies the Ziegler–Nichols rules. The position loop uses separate gains.

1. WinForms sends an HTTP request to `/autotune`.
2. The ESP32 switches the PWM command above and below a baseline as measured speed crosses the setpoint.
3. The firmware estimates the oscillation amplitude from half the peak-to-peak speed variation. It averages four periods measured between five successive upward crossings.
4. The ESP32 computes the gains. WinForms reads them through `/get_kp`, `/get_ki`, and `/get_kd` and displays them for review.

<details>
<summary><strong>Gain equations and implementation details</strong></summary>

For a PWM step of magnitude $d$ around the baseline and a measured speed oscillation amplitude $a$, the estimated ultimate gain is

$$
K_u = \frac{4d}{\pi a}
$$

With the estimated ultimate period $T_u$ in seconds, the parallel PID gains are

$$
K_p = 0.6K_u, \qquad K_i = \frac{1.2K_u}{T_u}, \qquad K_d = 0.075K_uT_u
$$

These estimates provide a starting point for manual refinement. The response can change with motor load, measurement noise, and the chosen operating point.

[View the controller implementation](firmware/esp32-dif/main/BTL_DLMT_main.c)

</details>

## Hardware design

<p align="center">
  <img src="images/motor-prototype.png" width="550" alt="Three views of the assembled test rig showing the motor, mounting frame, wiring, and electronics">
</p>

*Assembled prototype viewed from the front and sides.*

The board connects the ESP32, L298N motor driver, and optical encoder. The schematic documents the electrical connections, while the board rendering shows the component layout.

| Circuit schematic | PCB layout in Altium |
| :---: | :---: |
| [![Circuit schematic](images/Schematic.png)](images/Schematic.png) | [![PCB rendering](images/PCB%20Visualization.png)](images/PCB%20Visualization.png) |

Select either image for the full-size design. The [editable Altium project](hardware/altium/) contains the design files.

## Opening the project

| Component | Location | How to inspect it |
| --- | --- | --- |
| Hardware | [hardware/altium/](hardware/altium/) | Open the project in Altium Designer to inspect the schematic and PCB. |
| Firmware | [firmware/esp32-dif/](firmware/esp32-dif/) | Open the project root in an ESP-IDF environment. Check GPIO assignments and local Wi-Fi settings before building. |
| Desktop app | [software/csharp-winforms/](software/csharp-winforms/) | Open the solution in Visual Studio and check the ESP32 address used by the HTTP client. |

The firmware directory is named `esp32-dif` in this repository. The development framework is **ESP-IDF**. Running the complete system requires the physical motor, driver, controller, and encoder.

## Limitations and next steps

- **Tuning status.** The desktop client waits a fixed interval before fetching the gains. A completion flag and timeout would distinguish a finished test from a slow or failed one.
- **Performance testing.** Repeat the same speed step under controlled loads and compare overshoot, settling time, and steady-state error for manual and auto-tuned gains.
- **Fault handling.** Extend the prototype with explicit responses to encoder faults and communication loss.

---

*Computer-Based Measurement and Control · Ho Chi Minh City University of Technology (HCMUT), Vietnam · 2026*
