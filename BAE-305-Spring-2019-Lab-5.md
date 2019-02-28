DON'T FORGET TO SOMEHOW INCLUDE CITATION FOR THE ARDUINO PIX (Hint: The Arduino documentation is licensed under Creative Commons Attribution ShareAlike 3.0. With proper citations, you can include the images from the website).
# Lab 5 - Brain

# By: Abby Olaleye and Jordan Luciano

# Summary
The purpose of this lab is to learn the basics of using microcontrollers. A microcontroller is a compact integrated circuit designed to "control" a specific operation in an embedded system. A typical microcontroller includes a processor, memory and input/output (I/O) peripherals on a single chip. One example of a microcontroller is the Arduino which is used in this lab to explore the abilities of microcontrollers.

# Materials
* Sparkfun RedBoard (equivalent to Arduino)
* LED
* Potentiometer - 1kΩ and 10kΩ
* Button
* Proto board
* Resistors: 10kΩ, 220Ω
* hook-up wires
* Arduino coding software
* Laptop and USB cord to upload code to RedBoard

# Assembly Procedures
1. Connect Redboard to computer and run the Arduino program.
2. Open the Blink program under: File>Examples>Basics and download it to the RedBoard.
3. Assemble a circuit including an LED and the 220Ω resistor to run the Blink program.
### Circuit
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Blink%20Circuit.png)
### Schematic
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Blink%20Schematic.png)
### Actual
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%202%20Actual%20Circuit.jpg)

4. Open the Analog Read Serial program under: File>Examples>Basics and download it to the RedBoard.
5. Assemble a circuit including a 10kΩ potentiometer.
### Circuit
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Analog%20Read%20Serial%20Circuit.png)
### Schematic
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Analog%20Read%20Serial%20Schematic.png)
### Actual
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%203%20Actual%20Circuit.jpg)
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%203.JPG)

6. Modify the Analog Read Serial program to display volts instead of A/D counts on the Serial Monitor. This enables the output values to be displayed as decimals rather than integers. As integers there would have been no display because the output ranges from  0-5V.  
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%204.JPG)

7. Change the Analog Read Serial program code to read A1 instead of A0 and move the potentiometer and download the code to the RedBoard. 
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%205%20pt1.JPG)

8. Change the Analog Read Serial to read A1 and A0 at the same time, including two potentiometers and download it to the RedBoard. This modification enables the two potentiometers to be simultaneously read.
### Actual
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%205%20Actual%20Circuit.jpg)
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%205%20pt2.JPG)


9. Open the Digital Read Serial program under: File>Examples>Basics and download it to the RedBoard.
10. Assemble a circuit including a button and 10kΩ resistor
### Circuit
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/DigitalReadSerial%20Circuit.JPG)
### Schematic
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Digital%20Read%20Serial%20Schematic.png)
### Actual
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%206%20Actual%20Circuit.jpg)
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%206%20code.JPG)

11. Modify the Digital Read Serial circuit to control the state of an LED, choosing whether the state of the button switches the LED on and off or if the LED state toggles with the press and release of the button, and download it to the RedBoard. This modification allowed the LED to be turned on or off with the pus of the button. This major change was the inclusion of an if-else statement which achieved the described task.
### Actual
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%207%20Actual%20Circuit.jpg)
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%207.JPG)

12. Open Analog In Out Serial program under: File>Examples>Analog and download it to the RedBoard.
13. Construct a circuit that includes a 10kΩ potentiometer, a 220Ω resistor, and an LED for the purpose of fluctuating the LED state  from bright to dim.
### Circuit
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Analog%20in%20out%20Serial%20Circuit.png)
### Schematic
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Analog%20in%20out%20Serial%20Schematic.png)
### Actual
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%208%20Actual%20Circuit.jpg)
### Code
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Step%208.JPG)

# Results
The results of this lab are integrated into the assembly procedures. Primarily, the results are based on the functionality of the written code. 

# Discussion
The major challenge from this lab came from trying to understand what code statement to use and when, specifically in the DigitalReadSerial example. Understanding, the different statements that went into setup and loop was a challenge. However, with the help of the TA (Robby) and the internet we were able figure it out.

**1. What are the major sections of the Arduino computer program and what does each section do?**

#### Declaration
The program begins with comments that give a simple description of the program's primary functions. These are important because they make it easier to identify the program's functions later on. This is also where variable functions are set. For example, int pushButton =2;

#### SetUp
This acts as the foundation of the program because it determines what happens later on in the program, and only runs once. For example, Serial.begin(9600); This section begins and ends with curly brackets "{}"

#### Loop
This is the section that runs forever until the program is connection is lost or the program is ended. This section is the core of the program because these is where the major actions of the program fall under. Similar to setup it must begin and end with a curly bracket "{}"


**2. Provide a short description of each example program's operation.**
#### Blink
This example shows the simplest thing that can be done with a RedBoard to see physical output: it blinks the on-board LED. 

#### AnalogReadSerial
This example shows how to read analog input from the physical world using a potentiometer.

#### DigitalReadSerial
This example shows how to monitor the state of a switch/button by establishing serial communication between the RedBoard and a computer through USB.

#### AnalogInOutSerial
This example shows how to read an analog input pin, map the result to a range from 0 to 255, use that result to set the pulse width modulation (PWM) of an output pin to dim or brighten an LED and print the values on the serial monitor of the RedBoard Software. This example allowed for varying values to be inputs. 

**3. What logic was used for the LED button press?**

In the Digital Read Serial program, to control the LED, when the button was held, the LED lit up. When the button was released, the LED turned off. The LED did not remain on when the button was let go because the code directed the LED to  only light up when the button state was "HIGH."

# Reference 
* https://www.arduino.cc/en/Tutorial/BuiltInExamples 