The Online Design File describes your work in order that future engineers can build further developments based on what you have done. It is vital that you clearly describe what and how you did it. It is also especially important to discuss important challenges that must be considered when designing a system like yours. It will be posted online through Github’s Open Source Project Pages.

**From Chris:**

http://www.ti.com/lit/ds/symlink/lm35.pdf 

https://www.allaboutcircuits.com/projects/monitor-temperature-with-an-arduino/
Note the above site had mistakes in the first line of code and also in the circuit when connecting to the LCD.  The site below was used to fix the mistakes found in the site above.
https://www.arduino.cc/en/Tutorial/HelloWorld 
I did not use the same order on some pins and I just merged how the two were built.

That's basically all I used.  For the circuit diagram just make sure it makes sense.  Feel free to ask me if you need clarification like on the two switches

OUTLINE:

# Summary and Parameters: 
The goal of this project was to design a machine that could detect the temperature of a can of soda and cool it to at least 40 degrees Fahrenheit in 40 minutes from the initial detection time. Some desired features of this “Cooling Coozie” were the ability to plug it into not only a standard outlet, but also a car cigarette lighter, to be able to read and display the power pulled from the wall/car, monitor temperature and adjust cooling accordingly, and portability. Ideally, the Cooling Coozie would be battery powered to increase convenience and portability, but upon calculating the power needs for operation, the battery size and cost would have been extremely inefficient. Thus, the final design incorporates two plugs; one plug designed for an outlet and one plug designed for a carport, controlled by switches on the front of the apparatus. Another thing to note is the final displays for the power drawn, voltage, current, and temperature in Fahrenheit and Celcius were purchased and integrated into the existing circuit when initially, the hope was to be able to physically build two displays programmed to do these things. These extra tasks were attempted, but upon receiving permission from the instructor, it was determined that the meters purchased were sufficient for measurement and display of the variables of interest.

# Materials: 
* 1x Cooling fin apparatus with heat sinks
* 1x Metal coozie
* 1x Relay
* 1x Arduino Board
* 1x 12-volt wall outlet plug
* 1x Car jack outlet plug
* 3x switches
* 1x Programmable LED screen
* 1x Wooden box (assembly required)
* 1x Temperature Sensor
* Various Wires
* Various Wire nuts
* Electrical Tape
* 1x Can

# Assembly Procedure: 
What we did first, second, third, etc…. Should all be on Trello. See Backlogs and completed stuff.
1. Sketch project to determine the external design and brainstorm internal needs for the successful operation of the Cooling Coozie
2. Develop a parts list and design parts that cannot be purchased
3. Calculate the necessary battery capacity in milliamp hours (accounting for efficiency of thermoelectric coolers and the heat needed to dissipate)
4. Upon calculating the battery capacity, determine whether or not purchasing a battery capable of producing this kind of power output would be efficient for the purposes of constructing this project (size modifications and cost-effectiveness should be considered)
5. If a battery is not practical, purchase a cord with an outlet adaptor and a cord with a car cigarette lighter adaptor to power the Cooling Coozie
6. Implement switches for powering the device on and off, for utilizing a car charger to plug into a cigarette lighter port, and for a plug designed for a standard wall outlet
7. Incorporate LCD screens designed to monitor and display power used, amperage, and voltage
8. Convert voltage output to 12V from the transformer for the coolers and output high current needed
9. Purchase other necessary parts (ie. metal, insulated can holder)
10. Assemble temperature monitoring component
11. Assemble fan component
12. Connect temperature monitor and fan together
13. Purchase or design and assemble housing and handle
14. Attach thermoelectric coolers and heat sinks to the can holder
15. Assemble final product body
16. Design a circuit schematic and replicate within the housing of the Cooling Coozie
17. Program the Arduino referencing the code included
18. Test circuit and functionality

# Wiring Schematic:
## Hand-Drawn Circuit for Cooling Coozie

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Circuit.JPG)

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/internal%20organs.JPG)

*the final circuit included a relay and a different transistor than pictured

## Circuit used for the LCD Display

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/LCD%20circuit.JPG)

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/LCD%20Schematic.JPG)

# Code:
Code from Chris’s Computer


# Test Equipment:
* Multimeter
* Computer
* Arduino Program
* Pre-Programed Voltage and Current Screen

# Test Procedure: 
Describe the original idea. We had to make it bigger. Originally we tested just the coozie and heat sinks. The original design was with a battery but was impractical. Would've been a huge battery. We had to figure out how to turn it off and on based on temperature. Explain setbacks

# Test Results: 
Describe what we ended up with and what we did on Wednesday. We got it to cool a can in under 40 minutes and turn itself on and off. We got it to plug into a car instead of a battery

# Video: 
https://youtu.be/xO2Tj5rqaes

# Discussion: 
Conclusion of the product. Site the websites I forwarded to you from Chris. If you have any more questions. Let me know.