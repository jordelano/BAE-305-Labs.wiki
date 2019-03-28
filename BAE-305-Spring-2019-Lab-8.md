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

# Assembly Procedures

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

# References
Skye. “SparkFun RedBot Sensor - Line Follower.” SEN-11769 - SparkFun Electronics, 8 Aug. 2013, n www.sparkfun.com/products/11769.