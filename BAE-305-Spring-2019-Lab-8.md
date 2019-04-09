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
Off: 10 seconds.
Ramp Up: 30 seconds.
Full Speed: 10 seconds.
Ramp Down: 30 seconds.
Repeat.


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
#### Measured Resistor Values
| Resistor Value (nominal Ω) | Actual Value (Ω) |
|----------------------------|------------------|
| 270                        | 268.3            |
| 1k                         | 0.979k           |
| 2.2                        | 2.4              |

#### Circuit 1
| Test Point      | Voltage (Switch ON) (V) | Voltage (Switch OFF) (V) |
|-----------------|-------------------------|--------------------------|
| T1              | 5.022                   | 5.072                    |
| T2              | 2.006                   | 0.013                    |
| T3              | 2.004                   | 5.072                    |
| T4 (must be 0V) | 0.005                   | 0                        |

| Component       | Voltage Across (Switch ON) (V)      | Voltage Across (Switch OFF) (V) |
|-----------------|-------------------------------------|---------------------------------|
| R1              | 3.024                               | 0                               |
| LED1            | 2.007                               | 0.009                           |
| S1              | 0.001                               | 3.59                            |

| Component       | Current Through (Switch ON) (A)     | Current Through (Switch OFF) (A) |
|-----------------|-------------------------------------|----------------------------------|
| LED1            | 11.2m                               | 0                                |

#### Circuit 2
| Test Point        | Voltage (Switch ON) (V) | Voltage (Switch OFF) (V) |
|-------------------|-------------------------|--------------------------|
| T1 (should be 5V) | 5.004                   | 5.072                    |
| T2                | 2.036                   | 5.072                    |
| T3 (VCE)          | 2.027                   | 5.072                    |
| T4 (must be 0V)   | 0                       | 0                        |
| T5 (VBE)          | 0.700                   | 0                        |
| T6                | 5.069                   | 0.002                    |
| T7 (should be 5V) | 5.068                   | 5.072                    |

| Component | Voltage Across (Switch ON) (V) | Voltage Across (Switch OFF) (V) |
|-----------|--------------------------------|---------------------------------|
| R1        | 2.968                          | 0                               |
| LED1      | 0.009                          | 0                               |
| R2        | 4.369                          | 0.002                           |
| S1        | 0                              | 5.070                           |

| Component | Current Through (Switch ON) (A) | Current Through (Switch OFF) (A) |
|-----------|---------------------------------|----------------------------------|
| LED1 (IC) | 10.99m                          | 0                                |
| R2 (IB)   | 4.37m                           | 0                                |

#### Circuit 3
| Test Point        | Voltage (LED Dim) (V) | Voltage (LED Bright) (V) | Voltage Midpoint 1 (V) | VMP2  | VMP3  | VMP4  |
|-------------------|-----------------------|--------------------------|------------------------|-------|-------|-------|
| T1 (should be 5V) | 5.072                 | 5.063                    | 5                      | 5     | 5     | 5     |
| T2                | 4.934                 | 2.021                    | 4.809                  | 4.647 | 3.995 | 2.959 |
| T3 (VCE)          | 3.13                  | 0.019                    | 2.976                  | 2.795 | 2.08  | 0.993 |
| T4                | 0.001                 | 0.005                    | 0                      | 0     | 0     | 0     |
| T5 (VBE)          | 0.544                 | 0.700                    | 0.56                   | 0.572 | 0.597 | 0.615 |
| T6                | 0.550                 | 5.067                    | 0.572                  | 0.389 | 0.638 | 0.69  |

| Component | Voltage Across (Dim) (V) | Voltage Across (Bright) (V) | VA Midpoint 1 (V) | VAMP2 | VAMP3 | VAMP4 | 
|-----------|--------------------------|-----------------------------|-------------------|-------|-------|-------|
| R1        | 0.138                    | 3.042                       | 0.191             | 0.353 | 1.005 | 2.041 |
| LED1      | 1.804                    | 2.002                       | 1.833             | 1.852 | 1.915 | 1.966 |
| R2        | 0.006                    | 4.367                       | 0.012             | 0.017 | 0.041 | 0.075 |

| Component    | Current Through (Dim) (A) | Current Through (Bright) (A) | CTMP1 (A) | CTMP2  | CTMP3 | CTMP4 |
|--------------|---------------------------|------------------------------|-----------|--------|-------|-------|
| LED1 (IC)    | 0.51m                     | 0.0113                       | 0.707m    | 1.3m   | 3.72m | 7.56m |                      
| R2 (IB)      | 6µ                        | 0.00436                      | 12µ       | 17µ    | 4.1µ  | 75µ   |
|              |                           |                              |           |        |       |       |
| Gain (IC/IB) | 85                        | 2.58                         | 58.95     | 76.9   | 90.79 | 100.8 |

#### Circuit 4
| Test Point      | Voltage (Switch ON) (V) | Voltage (Switch OFF) (V) |
|-----------------|-------------------------|--------------------------|
| T1              | 4.965                   | 5.072                    |
| T2              | 4.817                   | 5.072                    |
| T3 (VCE)        | 0.084                   | 4.512                    |
| T4 (must be 0V) | 0                       | 0                        |
| T5 (VBE)        | 0.725                   | 0.003                    |
| T6              | 5.069                   | 0.006                    |
| T7 (5V)         | 5.070                   | 5.073                    |
              
| Component       | Voltage Across (Switch ON) (V)      | Voltage Across (Switch OFF) (V) |
|-----------------|-------------------------------------|---------------------------------|
| R1              | 0.155                               | 0                               |
| M1              | 4.733                               | 0.56                            |
| R2              | 4.344                               | 0.003                           |
| S1              | 0.001                               | 5.067                           |

| Component       | Current Through (Switch ON) (A)     | Current Through (Switch OFF) (A) |
|-----------------|-------------------------------------|----------------------------------|
| M1 (IC)         | 0.574m                              | 0                                |
| R2 (IB)         | 4.344m                              | 3µ                               |

#### Circuit 5
| Test Point        | Voltage (LED Dim) (V) | Voltage (LED Bright) (V) | Voltage Midpoint 1 (V) | VMP2  | VMP3  | VMP4  |
|-------------------|-----------------------|--------------------------|------------------------|-------|-------|-------|
| T1 (should be 5V) | 5.022                 | 4.958                    | 5                      | 5     | 5     | 5     |
| T2                | 4.956                 | 4.814                    | 4.925                  | 4.839 | 4.831 | 4.816 |
| T3 (VCE)          | 1.921                 | 0.128                    | 1.573                  | 0.308 | 0.162 | 0.144 |
| T4 (Must be 0V)   | 0.005                 | 0.010                    | 0                      | 0     | 0     | 0     |
| T5 (VBE)          | 0.650                 | 0.693                    | 0.662                  | 0.685 | 0.691 | 0.692 |
| T6                | 0.894                 | 1.793                    | 0.978                  | 1.233 | 1.464 | 1.570 |

| Component | Voltage Across (Dim) (V) | Voltage Across (Bright) (V) | VA Midpoint 1 (V) | VAMP2 | VAMP3 | VAMP4 | 
|-----------|--------------------------|-----------------------------|-------------------|-------|-------|-------|
| R1        | 0.066                    | 0.144                       | 0.075             | 0.161 | 0.169 | 0.184 |
| M1        | 3.035                    | 4.686                       | 3.352             | 4.531 | 4.669 | 4.672 |
| R2        | 0.244                    | 1.1                         | 0.316             | 0.548 | 0.773 | 0.878 |

| Component    | Current Through (Dim) (A) | Current Through (Bright) (A) | CTMP1 (A) | CTMP2  | CTMP3  | CTMP4  |
|--------------|---------------------------|------------------------------|-----------|--------|--------|--------|
| M1 (IC)      | 0.244m                    | 0.533m                       | 0.278m    | 0.596m | 0.626m | 0.682m |                      
| R2 (IB)      | 0.244m                    | 1.1m                         | 0.316m    | 0.548m | 0.773m | 0.878m |
|              |                           |                              |           |        |        |        |
| Gain (IC/IB) | 1                         | 0.485                        | 0.879     | 1.088  | 0.8097 | 0.776  |

# Discussion
The major problem encountered during this lab occurred with the RedBoard. For an unknown reason, the code did not upload onto the board. This made it impossible to  identify whether the written code would yield the projected results. However, with confirmation from the TA the code had no recognizable defects and should have worked as expected.

**How  does  the  current through the button compare between circuits 1 and 2?**

The current through the button between circuits 1 and 2 is almost the same. There is a slight decrease in current going from the configuration of circuit 1 (11.2 A) to the configuration of circuit 2 (10.99 A).

**What  is  the  voltage  drop (VCE) across the transistor (Q1) when the LED is on? In this state, the  transistor  should  be  operating  in  the  saturation  region.  The datasheet  mentions  a  maximum  voltage  drop  (VCE)  of  1.2V.  We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How  does  your  measured  VCE    compare  to  the  ideal  or  the maximum listed in the datasheet?**

The voltage drop across the transistor (VCE) when the LED is switched on is 2.027 V. This is greater than the maximum voltage drop and much greater than a fraction of a volt. This could be due to a measurement error or calibration error, but either way, the voltage recorded demonstrates that the transistor is operating in the saturation region when the LED is on. This surge of voltage across the transistor could have to do with the transistor's amplification of current abilities.

**What  is  the  voltage  drop  (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED?**

In comparison to circuit 2 where there is no motor present, the main pull of current is the LED, and the voltage drop across the transistor was high, circuit 4 incorporates a motor and the voltage drop across its transistor is a fraction of a volt as desired (0.084 V). 

**How much current is going through the  motor?  How  does  this  compare  to  the  current  that  the  LED  circuit used?  If  the  switch  was  only  just  barely  able  to  meet  the  current requirements of the LED, could it support the motor directly or would the transistor switch be required?**

The current through the motor varies between 0.574 mA and 0.244 mA from circuit 4 to circuit 5. In comparison, the current through the LED in circuit 3 when the brightness varies from bright to dim respectively was 11.3 mA to 0.51 mA. The current on the dim side of the LED configuration has a current that is almost identical to the higher end of the current through the motor. If the LED was set to a brighter function, it would be able to power the motor on its own without the need of the transistor switch.

**How does the gain and saturation voltage vary between the circuit configurations?**

The gain between circuit 3 and circuit 5 vary by a large factor. For example, the gain for the dim LED configuration in circuit 5 was 1 while the gain for the dim LED configuration in circuit 3 was 85. The saturation voltage (VCE) is largest in circuit 3 (LED and transistor) with 3.13 V, and there is significantly larger when compared to the circuit 4 (motor) of 0.084 V.