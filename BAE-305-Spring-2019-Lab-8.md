# Lab 8 - Transistor and Transistor Switches

# By: Jordan Luciano and Abby Olaleye

# Summary
The purpose of this lab is to learn about the use of transistors as switches and current control devices. 

# Materials
* DC Power supply
* SparkFun Redboard
* Breadboard
* Transistor
* 1K Potentiometer
* Resistors (2.2, 270, 1K)
* Diodes
* LED 
* Button (Switch) 
* Motor (Fan)
* Wires

# Test Equipment 
* Digital Multimeter 
* Arduino 
* Laptop and USB cord to upload code to RedBoard

# Assembly Procedures

Build the circuits following the schematics below measure the voltages at each test point. Afterwards, using the acquired voltage values calculate the currents through the various components using Ohm's Law. Keeping in mind to measure all the voltage points with respect to ground. 

#### Circuit 1 - Normal Switch-LED 
Switching an LED directly connected to a switch

![Circuit 1](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/bae%20305%20lab%208%20circuit%201.JPG)

#### Circuit 2 - Transistor Switch-LED
Switching an LED connected through a transistor

![Circuit 2](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/bae%20305%20lab%208%20circuit%202.JPG)

#### Circuit 3 - Current through Transisitor-LED
Controlling LED current through a transistor

![Circuit 3](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/bae%20305%20lab%208%20circuit%203.JPG)

#### Circuit 4 - Transistor Switch-Motor
Turning motor on and off through a resistor

![Circuit 4](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/bae%20305%20lab%208%20circuit%204.JPG)

#### Circuit 5 - Current Control Transistor-LED
Controlling motor current and speed through a transistor

![Circuit 5](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/bae%20305%20lab%208%20circuit%205.JPG)
    
#### Control Fan Speed
Write an arduino program to control the fan speed using circuit 5 and replacing the potentiometer with the arduino to the following states
* Off: 10 seconds
* Ramp Up: 30 seconds
* Full Speed: 10 seconds
* Ramp Down: 30 seconds
* Repeat
.


    void setup() {
      // put your setup code here, to run once:
    pinMode (3, OUTPUT);
    Serial.begin(9600);
    }

    void loop() {
      // put your main code here, to run repeatedly:
    delay (10000);

    for (int i=0; i<=130; i++)
    {Serial.println(i);
    analogWrite (3, i+70);
    delay (3000/13);
    }
    delay (10000);
    for (int i=130; i<=0; i--)
    {Serial.println(i);
    analogWrite (3, i+70);
    delay (3000/13);
    }
    analogWrite (3, 0);
    }


# Results

# Discussion
**How  does  the  current through the button compare between circuits 1 and 2?**


**What  is  the  voltage  drop (VCE) across the transistor (Q1) when the LED is on? In this state, the  transistor  should  be  operating  in  the  saturation  region.  The datasheet  mentions  a  maximum  voltage  drop  (VCE)  of  1.2V.  We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How  does  your  measured  VCE    compare  to  the  ideal  or  the maximum listed in the datasheet?**


**What  is  the  voltage  drop  (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED?**


**How much current is going through the  motor?  How  does  this  compare  to  the  current  that  the  LED  circuit used?  If  the  switch  was  only  just  barely  able  to  meet  the  current requirements of the LED, could it support the motor directly or would the transistor switch be required?**


**How does the gain and saturation voltage vary between the circuit configurations?**

