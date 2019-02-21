# Lab 4 - Op Amps

# By: Abby Olaleye and Jordan Luciano

# Summary
The purpose of this lab is to learn how to use op amps. Operational Amplifiers (Op Amps) are used in signal conditioning, filtering or to perform mathematical operations such as add, subtract, integration and differentiation. Another important part of this lab is to practice constructing basic amplifier and signal conditioning circuits and discover performance limitations of the devices. It was discovered that the LM741 could not produce an output voltage equal to its supply voltage when saturated. These saturation points are known as positive and negative and are the upper and lower limits of an op-amp’s output voltage swing.

# Materials
* LM741 8 pin DIP op amp chip
* 10k potentiometer
* Resistors: 68kΩ, 150kΩ, 8.2kΩ, 330kΩ, 270kΩ, 1kΩ, and 1.5MΩ
* Model 1301A Power Supply - DC Power Supply
* Fluke 115 True-RMS Multimeter - Digital Multimeter
* Black and red leads with probes
* Black and red leads with alligator clamps and banana plugs
* Proto board

# Assembly Procedures
1. Construct unity gain inverting op amp circuit shown in schematic 1
## Schematic 1
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Schem%201.JPG)
## Circuit 1
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/circuit%20and%20power%20supply%20set%20up.JPG)
2. Wire the power supply such that a negative potential difference occurs on one side of the proto board and a positive potential difference is sent to the other side of the proto board.
![](https://github.com/jordelano/BAE-305-Labs/blob/master/wiring%20for%20opposing%20voltages.jpg)
3. Set up two DMM to record Vo and Vi simultaneously.
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/how%20to%20read%20voltage%20in%20and%20voltage%20out.JPG)
4. Adjust the potentiometer to change the input voltage coming into the circuit and collect Vo vs. Vi data for at least 8 points on each side of the spectrum for saturation.
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/rotating%20the%20potentiometer.JPG)## 
5. Construct the moderate gain inverting op amp circuit shown in schematic 2

## Schematic 2
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Schem%202.JPG)

6. Collect data as for schematic 1.

7. Construct the high gain inverting op amp circuit shown in schematic 3
## Schematic 3
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Schem%203.JPG)

8. Collect data as for schematics 1 and 2.
9. Observe the following:
* Voltage follower that produces the same input and output voltages at several different DC inputs. Connect the function generator to the input and find the frequency limit for the 741 op amp.
* Integrating op amp sing a 0.1 micro Farad capacitor and a 4.7kΩ resistor. Observe and sketch the input and output waveforms for 100Hz sine, square, and triangle waves.
* Differentiating op amp configuration with similar tests.

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/differential%20and%20integrating%20op%20amps.JPG)

# Results
Highlighted cells are saturation points (positive and negative) on either side of the spectrum.
## Circuit 1
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Circuit%201.JPG)
## Circuit 2
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Circuit%202.JPG)
## Circuit 3
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Circuit%203.JPG)

# Discussion
**1.  Compare the performance of each amplifier circuit to its expected theoretical performance with regard to gain.**

The expected performance of each circuit is gotten by taking then ratio of Vout to Vin. However, the actual performance of the circuits is the slope of the curve when the points.
 
|   Circuit  | Expected Theoretical Gain | Actual Gain| 
| ---------- | ------------------------- | ---------- |
|   Part 1   |             -1            |   -0.974  |
|   Part 2   |           -40.24          |    -37.43  |
|   Part 3   |            -1500          |  -1506.75  |

**2.  Comment on the limits of op amp circuits with respect to maximum constructable closed loop gain.**

The limits of op amp circuits with respect to maximum constructable closed loop gain changed depending on the circuit. The higher the performance with respect to gain,  the higher the limit. Ideally, the limit is infinite in a closed loop but practically the limit varies depending on the circuit.

**3.  Are the LM741 op amps symmetric i.e. does the positive voltage performance equal the negative voltage performance?**

The LM741 Op Amps appears to be symmetric in voltage. The values for frequency for the positive and negative voltage are approximately close to one.  This is true until the frequency limit (satiation point) is reached. 

**4.  Did the integrating and differentiating circuits perform the mathematical operations expected?  Explain.**

Yes, the integrating and differentiating circuits perform the mathematical operations as expected. When integrating the sine waves became negative cosine waves, as expected. Additionally, the square waves integrated to triangle waves, the triangle wave into sine waves. Inversely, the differentiating circuit differentiates the sine waves into triangle waves and triangle waves into square waves. 