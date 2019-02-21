# Lab 4 - Op Amps

# By: Abby Olaleye and Jordan Luciano

# Summary
The purpose of this lab is to learn how to use op amps. Operational Amplifiers (Op Amps) are used in signal conditioning, filtering or to perform mathematical operations such as add, subtract, integration and differentiation. Another important part of this lab is to practice constructing basic amplifier and signal conditioning circuits and discover performance limitations of the devices.

# Materials
* 8 pin DIP op amp chip
* 10k potentiometer
* Resistors: 68kΩ, 150kΩ, 8.2kΩ, 330kΩ, 270kΩ, 1kΩ, and 1.5MΩ
* Model 1301A Power Supply - DC Power Supply
* Fluke 115 True-RMS Multimeter - Digital Multimeter
* Black and red leads with probes
* Black and red leads with alligator clamps and banana plugs
* Proto board

# Assembly Procedures
1. Construct unity gain inverting op amp circuit shown in schematic 1
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Schem%201.JPG)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/circuit%20and%20power%20supply%20set%20up.JPG)
2. Wire the power supply such that a negative potential difference occurs on one side of the proto board and a positive potential difference is sent to the other side of the proto board.
![](https://github.com/jordelano/BAE-305-Labs/blob/master/wiring%20for%20opposing%20voltages.jpg)
3. Set up two DMM to record Vo and Vi simultaneously.
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/how%20to%20read%20voltage%20in%20and%20voltage%20out.JPG)
4. Adjust the potentiometer to change the input voltage coming into the circuit and collect Vo vs. Vi data for at least 8 points on each side of the spectrum for saturation.
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/rotating%20the%20potentiometer.JPG)
5. Construct the moderate gain inverting op amp circuit shown in schematic 2
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Schem%202.JPG)
6. Collect data as for schematic 1.
7. Construct the high gain inverting op amp circuit shown in schematic 3
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Schem%203.JPG)
8. Collect data as for schematics 1 and 2.
9. Observe the following:
* Voltage follower that produces the same input and output voltages at several different DC inputs. Connect the function generator to the input and find the frequency limit for the 741 op amp.
* Integrating op amp sing a 0.1 micro Farad capacitor and a 4.7kΩ resistor. Observe and sketch the input and output waveforms for 100Hz sine, square, and triangle waves.
* Differentiating op amp configuration with similar tests.
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/differential%20and%20integrating%20op%20amps.JPG)
10. Place the power supply stick and the TB6612h-bridge on the half bread board
![]()
11. Connect components through pins on the half bread board and Arduino as instructed by the Robot Wiring Chart
![]()
![]()
12. Solder new pin connections to the "+/-" on the power supply stick so that power can be connected from the Arduino to the bread board

# Test Procedures
* Connect Arduino to car as directed (Car Assembly 11)
* Connect unit to computer and run code to ensure vehicle runs
* Video of running car:

# Discussion
Before beginning this lab, a good general knowledge of circuits is beneficial to have. Extra caution should be taken when attaching the nub casters and side struts so that the connecting latches do not break off when assembling the robot. Additionally, use caution when connecting pins from the various electrical components to ensure that the pins connected correctly. 
