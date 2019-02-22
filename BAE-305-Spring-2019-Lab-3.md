# Lab 3 - Circuit Analysis - KVL, KCL, Simulation

# By: Jordan Luciano and Abby Olaleye

# Summary
Get familiar with the inner-workings of PartSim, an online circuit simulator. Ideally simulate voltages and currents modelling a real circuit and compare them to the physical circuit built on a breadboard. Utilize TinknerCAD to simulate a blinking function with a digital model of an Arduino.

# Materials
### Resistors:
* R1=4.7kΩ
* R2=220Ω
* R3=6.8kΩ
* R4=10kΩ
* R5=2.2kΩ
* R6=470Ω
* R7=3.3kΩ
* R8=1kΩ

### Voltage Source:
* V1=20V

### Components:
* Black and red leads with alligator clamps and banana plugs
* Black and red leads with probes
* Proto board
 
# Assembly Procedures
## Part 1
* Build circuit below with simulation software (PartSim) and a proto board
* Measure the voltage drop across each resistor using resistor using voltage probes on the proto board and simulation
* Measure the current using the current probe in the simulation 
![](https://raw.githubusercontent.com/AbbyOlaleye/BAE305-Sp19-Labs/master/qwer.JPG)

## Part 2.1
* Build circuit below with simulation software (PartSim) and a proto board
* Measure and record the branch currents 
![](https://raw.githubusercontent.com/AbbyOlaleye/BAE305-Sp19-Labs/master/rdt.JPG)

## Part 2.2
Using the voltage probes (on proto board and simulation) measure and record the voltage drop across the resistors

## Part 3
Given a sensor that ranges from 0-19.650K Ohms and a 14.1V input voltage, determine the correct resistance (R?) to place in series with the sensor to yield a voltage output between 0-5V across the sensor 
![](https://raw.githubusercontent.com/AbbyOlaleye/BAE305-Sp19-Labs/master/iok.JPG)

## Part 4
* Login to TinkerCAD Circuits
* Start simulation
* Starters -> Arduino and Blink
* Follow instructions in the code
* Find and run starter analog

# Results
## Part 1 - Series Circuit

| Current | Simulated Currents (A) | 
| ------- | ---------------------- |
|   I1    |        1.2E-3          |

| Voltage |  Measured Voltage (V)  | Simulated Voltage (V) |
| ------- | ---------------------- | --------------------- |
|   VR1   |        1.189           |        1.2            |
|   VR2   |        2.626           |        2.66           |
|   VR3   |        6.072           |        6.14

## Part 2.1 - KCL

| Current |   Simulated Currents   |
| --------| ---------------------- |
|   I1    |        2.77E-3         |
|   I2    |        993.7E-6        |
|   I3    |        697E-6          |
|   I4    |        -1.08E-3        |
|   I5    |        9.789E-6        |
|   I6    |        1.07E-3         |

## Part 2.2 - KVL

| Voltage | Measured Voltages | Simulated Voltage| 
| --------| ----------------- | ---------------- |
|   VR1   |      12.27V       |     13.019V      |
|   VR2   |      0.297V       |     0.218V       |
|   VR3   |      6.413V       |     6.26V        |
|   VR4   |      6.62V        |     6.98V        |
|   VR5   |      2.245V       |     2.38V        |
|   VR6   |      4.368V       |     4.6V         |
|   VR7   |      3.364V       |     3.53V        |
|   VR8   |      1.003V       |     1.07V        | 


## Part 3 - Potentiometer

| Resistance |    Reading (Ω)   | 
| ---------- | ---------------- |
|     R?     |      35.7E3      |
|     R1     |      12.38E3     |
|     R2     |      919         |
|     R3     |      2.99E3      |

|  Current   |    Reading (mA)  |
| ---------- |----------------- |
|    Imax    |       0.395      |
					

# Discussion
### Q1: In your lab report show currents entering and leaving a node using equations:
* I2 = I1 - I3 
* I4 = I1 + I5

### Q2: Which branches have the same voltage? Which do not?
Branches in parallel have the same voltage running through them, while branches in series do not have the same voltage. Thus, the branch of R2 and R3 should have the same voltage as R4. The branch of R7 and R8 should have the same voltage as R6. The voltage across these are not the same because of the resistor R5 in series with the parallel voltages. 

### Q3: Why is there a difference in the voltage in some branches?
The voltage across the branches are not the same because of the resistor R5 in series with the parallel voltages.

### Q4:  What is the sensor resistance (R1) when the sensor reads 3.63V? 
12.38E3Ω

### Q5:  What is the sensor resistance (R2) when the sensor reads 0.354V?
919Ω

### Q6:  What is the sensor resistance (R3) when the sensor reads 1.09V?
2.99E3Ω

### Q7: If the maximum current for the sensor is 0.4mA, will the sensor work with this circuit? What is the maximum current for this circuit?
0.395mA