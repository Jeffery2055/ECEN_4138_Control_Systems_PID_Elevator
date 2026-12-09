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

_Figure 2: Circuit schematic. Note: Arduino Motor Shield sits on top of Arduino to make pin connections. This figure was taken from the original project [2]_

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

_Figure 3: Image of the 3 different objects used to change the weight of the elevator. From left to right weight 1 (blue cylinder), weight 2 (magnetic 20 sided shape), weight 3 (adds an additional magnetic 20 sided piece to weight 2)_

The MATLAB plots show a pretty consistent issue with the motor at each of the different weights in that the motor is either running full power or is off without a smooth transition between the 2 floors. However the Elevator was able to move all of the different weights with only slight undershoot occurring in the heaviest variation of the elevator.

To start the system is run using the best values in the previous iteration of this project [2], this is to test the reliability of the optimal empty PID values against that of the weighted ones. These PID values are called "Test 1" inside of `PID_Elevator.ino`. For this test Kp = 15, Ki = 5, and Kd = 7.5, in this configuration the elevator is able to at least complete 2 full cycles in 200 steps, this is a decrease from the final result of the last project, however this is too be expected due to the increase in weight. However when running with the heaviest configuration the elevator begins to undershoot the top floor and overshoot the bottom floor.

![Test 1 weight 1](PID_images/ControlSystems_Final_Test_1_Weight_1.png)

_Figure 4: Image of MATLAB PID response for weight 1 (Kp = 15, Ki = 5, Kd = 7.5)_

![Test 1 weight 2](PID_images/ControlSystems_Final_Test_1_Weight_2.png)

_Figure 5: Image of MATLAB PID response for weight 2 (Kp = 15, Ki = 5, Kd = 7.5)_

![Test 1 weight 2](PID_images/ControlSystems_Final_Test_1_Weight_3.png)

_Figure 6: Image of MATLAB PID response for weight 3 (Kp = 15, Ki = 5, Kd = 7.5)_

To attempt at fixing the undershooting and overshooting issues at the heaviest configuration the integral value was increased to try and keep the steady state error minimized, the derivative values was also adjusted try and reduce any unnecessary overshoot, the proportional control was kept the same as Test 1. The gains for this "Test 2" are: Kp = 15, Ki = 10, Kd = 5. These values allowed the system to return to the 3 cycles in 200 steps that was achieved in the previous project, but did not remedy the issue of overshoot and undershoot.

![Test 2 weight 1](PID_images/ControlSystems_Final_Test_2_Weight_1.png)

_Figure 7: Image of MATLAB PID response for weight 1 (Kp = 15, Ki = 10, Kd = 5)_

![Test 2 weight 2](PID_images/ControlSystems_Final_Test_2_Weight_2.png)

_Figure 8: Image of MATLAB PID response for weight 2 (Kp = 15, Ki = 10, Kd = 5)_

![Test 2 weight 2](PID_images/ControlSystems_Final_Test_2_Weight_3.png)

_Figure 9: Image of MATLAB PID response for weight 3 (Kp = 15, Ki = 10, Kd = 5)_

The last test conducted was once again to remove the error at the heaviest configuration, this time the proportional control was adjusted to try and provide an overall adjustment to the system and improve performance in all areas. Then the derivative control was readjusted higher to try dampen the system if the overshoot was caused by oscillation. For this "Test 3" the gain values were Kp = 20, Ki = 10, Kd = 10.

![Test 3 weight 1](PID_images/ControlSystems_Final_Test_3_Weight_1.png)

_Figure 10: Image of MATLAB PID response for weight 1 (Kp = 20, Ki = 10, Kd = 10)_

![Test 3 weight 2](PID_images/ControlSystems_Final_Test_3_Weight_2.png)

_Figure 11: Image of MATLAB PID response for weight 2 (Kp = 20, Ki = 10, Kd = 10)_

![Test 3 weight 2](PID_images/ControlSystems_Final_Test_3_Weight_3.png)

_Figure 12: Image of MATLAB PID response for weight 3 (Kp = 20, Ki = 10, Kd = 10)_

After all test were conducted, none of the proposed PID values were enough to fix the issue, However when looking at the PWM signal that is being produced by the Arduino it shows that the motor is running at full power almost the entire time. In order to fix this a better motor is needed for the system to be able to handle these weights so a TETRIX MAX TorqueNADO motor was installed. Which is able to run at 12V which is over double the original DC motor form the previous project was capable of handling. This motor has a similar enough connection point for the existing spoke wheel provided from the last project to be used, however before the project could return to its unloaded working state the spoke wheel gave way and the motor is unable to turn the wheel in a way that won't introduce error. For future implementation an improved spoke wheel based on the STL files in the previous project [2] is needed in order for the system to return to its previously working condition.

## Conclusion

This project successfully demonstrated how a PID controller can be changed due to the presence of addition weight. The combination of an ultrasonic sensor for feedback and a DC motor for actuation gave the Arduino everything it needed to make real-time adjustments and successfully reach the desired floors with weights 1 and 2, and has slight errors appear when presented with weight 3. The MATLAB data monitoring script was useful for understanding what the controller was doing and helped the user make informed decisions about how to tune the gains. Overall, the project is a good example of how PID control can be influenced by changes to the system and like weight.

## References

<table>
<tr>
<td valign="top">[1]</td>
<td>
T. Santos, <i>PingPongLevitator</i>, GitHub repository.<br>
Available: https://github.com/TallesSantosCUBoulder/PingPongLevitator
<tr>
<td valign="top">[2]</td>
<td>
Joshua Thomas <i>PIDElevator</i>, Github repository.<br>
Available: https://github.com/TallesSantosCUBoulder/ECEN4638_Spring26_FinalProject_PID_Elevator
</td>
</tr>
</table>

