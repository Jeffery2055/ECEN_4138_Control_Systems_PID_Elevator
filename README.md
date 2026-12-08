# ECEN_4138_Control_Systems_PID_Elevator

## Introduction

This project is a small elevator controlled by an Arduino microcontroller. It uses PID (Proportional Integral Derivative) control to move a small elevator between different floor positions. An ultrasonic sensor is used to keep a constant measurement of the elevator's position which the Arduino uses to calculate that error from the desired position and adjust the motor speed as needed. The goal of this project was to modify and retest an existing project from Spring of 2026, using differing weights to test the resiliency of the PID control, and swapping the motor out for one that can handle more than 5V.

![Complete PID Elevator design](PID_images/IMG_0602.jpg)

_Figure 1: Image of fully assembled elevator_

## Methodology

### Circuit Design

The Arduino connects using the Arduino Motor Shield so that it can control the speed and direction of the DC motor. The Arduino uses 3 pins, pin 12 sets the motor direction, pin 3 sends the PWM signal to the motor, and pin 9 Controls the brake to stop the motor when it reaches the desired location. The HC-SR04 ultrasonic sensor is used to continuously measure the position of the elevator and is wired to GND, 5V, trigger on pin 6 and echo on pin 7. The motor runs on its own power supply to prevent voltage drops from affecting the Arduino.

The Arduino connects to a motor shield that controls both the speed and direction of the DC motor. The motor shield is controlled using three Arduino pins: pin 12 sets the motor direction, pin 3 sends the PWM signal to control motor speed, and pin 9 controls the brake to stop the motor when the carriage reaches the desired floor. The HC-SR04 ultrasonic sensor is used to continuously measure the height of the carriage and is wired to GND, 5V, trigger on pin 6 and echo is on pin 7. The motor runs on its own separate power supply to prevent voltage drops from affecting the Arduino and causing unreliable behavior. The full circuit schematic is shown in Figure 2.

<img width="250" alt="Circuit_Schematic" src="https://github.com/user-attachments/assets/e72b4f9b-c4c1-4157-ac3e-3e9ecb43ef92" />

_Figure 2: Circuit schematic. Note: Arduino Motor Shield sits on top of Arduino to make pin connections. This figure was taken from the original project: https://github.com/TallesSantosCUBoulder/ECEN4638_Spring26_FinalProject_PID_Elevator_

## Hardware

### Materials List

- Arduino Uno
- DC motor
- Motor shield
- HC-SR04 ultrasonic sensor
- 3D printed parts: DC motor housing top and bottom, spoke wheel, cable arch guide
- Elevator shaft built by a previous class (three 2x4 wooden boards, plexiglass front panel, MDF top and base panel)
- Elevator carriage built by a previous class (laser cut birch plywood box)
- Cable or string
- Power supply
- Jumper wires

## Software

### System Overview

This project uses both an Arduino script and a MATALB script that work together to read the elevator's position, calculate the PID output, control the motor, and display the position and PWM data. The Arduino handles the real-time control of the system while the MATLAB runs on a laptop and displays the incoming data over Serial from the Arduino as 2 graphs. The Arduino cycles between moving the elevator to the bottom floor which is 38 cm. and the top floor at 11 cm, each of these values are relative to the ultrasonic sensor. The MATLAB script allows the user to observe the system as it changes in real time. 

### System Setup & Execution

To get the system running, first upload `PID_Elevator.ino` to the board using the Arduino IDE with the correct port and baud rate selected. Once the Arduino is running and the elevator is moving, open MATLAB and update the port name variable in the script `Final_Project_PID_Elevator.m` to match the Arduino's serial port on your computer. Close the Arduino Serial Monitor, then run the MATLAB script, and it will begin reading data and displaying live graphs of the error and PWM output. If the elevator is overshooting, oscillating, or responding too slowly, the PID gains Kp, Ki, and Kd can be adjusted in the Arduino code and re-uploaded to fix the response as needed.

### Arduino Code Explanation

The Arduino code uses the PID_v1 library to implement the PID controller that adjusts motor speed based on how far the carriage is from its target position. During each loop, the ultrasonic sensor is read, the distance error is calculated, and that error is passed into the PID library, which computes the appropriate PWM output. That PWM value is then written to the motor shield to set the motor speed, and this process repeats until the carriage reaches the target floor. The PWM output is limited between 70 and 255 so the motor always has enough power. When the target is reached, the motor is stopped and the brake is activated to prevent the carriage from moving.

### MATLAB Code Explanation

The Arduino sends three values to MATLAB over a serial connection: the current distance error, PWM motor output, and reference target value. The MATLAB script reads the incoming serial data and stores them efficiently in a matrix. Every 100 samples, MATLAB updates two live subplots showing the position error and motor PWM output over time, helping evaluate PID controller performance and tune the gains.

## Results

The elevator successfully moves between the two floors smoothly. The ultrasonic sensor provided consistent distance readings up to 50 cm, and the manually tuned PID controller responded well by reducing motor speed as the carriage approached each target. The PID values from the original project worked well for the first two weights applied and struggled with the final weight. Then the PID values were tweaked to try and get a better response for weight 3 and see if they still responded well to the lighter weights as well

![Image of the 3 different objects used to change the weight](PID_images/IMG_0603.jpg)

_Figure 3: Image of the 3 different objects used to change the weight of the elevator. From left to right weight 1 (blue cylinder), weight 2 (magnetic 20 sided shape), weight 3 (adds an addition magnetic 20 sided piece to weight 2)_

The MATLAB plots show a pretty consistent issue with the motor at each of the different weights in that the motor is either running full power or is off without a smooth transition between the 2 floors. However the Elevator was able to move all of the different weights with only slight undershoot occurring in the heaviest variation of the elevator.

To start the system is run using the best values in the previous iteration of this project (https://github.com/TallesSantosCUBoulder/ECEN4638_Spring26_FinalProject_PID_Elevator) this is to test the reliability of the optimal empty PID values against that of the weighted ones. These PID values are called "Test 1" inside of `PID_Elevator.ino`. For this test Kp = 15, Ki = 5, and Kd = 7.5, in this configuration the elevator is able to at least complete 2 full cycles in 200 steps, this is a decrease from the final result of the last project, however this is too be expected due to the increase in weight.

![Test 1 weight 1](PID_images/Control Systems Final Test 1 Weight 1.png)
When Kp=1, Ki=1 and Kd=1, the elevator completes its cycles but is much slower, only managing about 2.5 full cycles in 300 steps. The most notable difference is the PWM gradually ramping up from around 90 to 220 over each descent, showing the integral term slowly building rather than saturating immediately. However, the gains are too low overall, leaving the integral term to do most of the work and causing the output to keep climbing even near the target, making clean stops difficult. The MATLAB response for this tuning is shown in Figure 12.

<img width="500" alt="PID_1 0_1 0_1 0" src="https://github.com/user-attachments/assets/6bb9b1aa-fcfd-4412-aea5-69c5465c0ed9" />

_Figure 12: Image of MATLAB PID response (Kp=1, Ki=1, Kd=1)_

When Kp=1, Ki=5 and Kd=10 the elevator completes about 4 cycles in 400 steps but shows the most unstable behavior of all four tunings, as seen in Figure 13. The PWM graph rapidly oscillates between 70 and 255 on nearly every time step, a clear sign that Kd=10 is far too high and is overreacting to sensor noise from the ultrasonic sensor. The position graph reflects this with a visibly jagged, wobbly descent instead of a clean linear drop, and while the elevator still reaches both floors, the motor is being stressed unnecessarily throughout.

<img width="500" alt="PID_1 0_5 0_10 0" src="https://github.com/user-attachments/assets/e0ba15ed-1fd3-43d2-b786-371adedf28f4" />

_Figure 13: Image of MATLAB PID response (Kp=1, Ki=5, Kd=10)_

When Kp=1, Ki=10 and Kd=5, the elevator completes about 3 full cycles in just 200 steps, making it one of the fastest responses of the four tested, as shown in Figure 14. The output oscillates in a choppy pattern between 150 and 255 rather than the extreme rapid spiking of the previous tuning, making it comparatively more stable. The position descent is relatively smooth but shows some wobble near the bottom of each cycle. Swapping Ki and Kd compared to the previous tuning produces noticeably less erratic behavior, though the low Kp still prevents a clean, immediate response.

<img width="500" alt="PID_1 0_10 0_5 0" src="https://github.com/user-attachments/assets/8923a07e-9fc0-4c71-ae24-f1b98d4cd4c3" />

_Figure 14: Image of MATLAB PID response (Kp=1, Ki=10, Kd=5)_

When Kp=15, Ki=5 and Kd=7.5 the elevator completes about 3 full cycles in just 200 steps. In this case it successfully travels between both floors repeatedly but behaves more like an on/off controller than a true PID system, as shown in Figure 15. The motor runs at full power (PWM=255) for almost the entire journey, only briefly dipping in speed right before reaching the target floor. The high proportional gain combined with large distance errors simply overwhelms the output limits. The elevator stops at the correct floors each cycle, but there is no smooth deceleration; it runs full speed and cuts off abruptly.

<img width="500" alt="PID_15 0_5 0_7 5" src="https://github.com/user-attachments/assets/632b3842-33ff-487e-8d79-88f8e6f36d65" />

_Figure 15: Image of MATLAB PID response (Kp=15, Ki=5, Kd=7.5)_

## Conclusion

This project successfully demonstrated how a PID controller can be used to accurately control the position of a physical system like an elevator. The combination of an ultrasonic sensor for feedback and a DC motor for actuation gave the Arduino everything it needed to make real-time adjustments and consistently reach the correct floors. The MATLAB data monitoring script was useful for understanding what the controller was doing and helped the user make informed decisions about how to tune the gains. Overall, the project is a good example of how PID control, sensors, and real-time monitoring can be combined into a complete closed-loop control system.

## Equations

```math
controller(t) = u(t) = K_p e(t) + K_i\int e(t)\,\mathrm{d}t + K_d\frac{\mathrm{d}e(t)}{\mathrm{d}t}
```

<p align="right"><em>Equation 1: PID Control Law (Time Domain)</em></p>

```math
Controller(s) = U(s) = K_p + \frac{K_i}{s} + K_ds
```

<p align="right"><em>Equation 2: PID Control Law (Laplace Domain)</em></p>

## References

<table>
<tr>
<td valign="top">[1]</td>
<td>
T. Santos, <i>PingPongLevitator</i>, GitHub repository.<br>
Available: https://github.com/TallesSantosCUBoulder/PingPongLevitator
</td>
</tr>
</table>
