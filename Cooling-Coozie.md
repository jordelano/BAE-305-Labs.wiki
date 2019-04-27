## By Chris Sanders, Brad Ballard, Katelyn Rice, and Jordan Luciano
# Summary and Parameters: 
The goal of this project was to design a machine that could detect the temperature of a can of soda and cool it to at least 40 degrees Fahrenheit in 40 minutes from the initial detection time. Some desired features of this “Cooling Coozie” were the ability to plug it into not only a standard outlet, but also a car cigarette lighter, to be able to read and display the power pulled from the wall/car, monitor temperature and adjust cooling accordingly, and portability. Ideally, the Cooling Coozie would be battery powered to increase convenience and portability, but upon calculating the power needs for operation, it was discovered that the battery size and cost would have been extremely inefficient. Thus, the final design incorporates two plugs; one plug designed for an outlet and one plug designed for a carport, controlled by switches on the front of the apparatus. Another thing to note is that the final displays for the power drawn, voltage, current, and temperature in Fahrenheit and Celcius were purchased and integrated into the existing circuit when initially, the hope was to be able to physically build two displays programmed to do these things. These extra tasks were attempted, but upon receiving permission from the instructor, it was determined that the meters purchased were sufficient for measurement and display of the variables of interest.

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

*the final circuit included a relay and a different transistor than pictured

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/internal%20organs.JPG)

## Circuit used for the LCD Display

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/LCD%20circuit.JPG)

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/LCD%20Schematic.JPG)

# Code:

    #include <LiquidCrystal.h>

    LiquidCrystal lcd(8,9,4,5,6,7); //defining lcd pins

    int value=0; //initializing variables
    int in1 = 11;
    float volts=0.0;      
    float temp=0.0;      
    float tempF=0.0;

    void setup()
    {
      pinMode(3, INPUT); //setting arduino pin3 as input
      pinMode(in1, OUTPUT);
  
    Serial.begin(9600); // opens serial port, sets data rate to 9600 bps
      lcd.begin(16,2); // set up the LCD's number of columns and rows
  
    }

    void loop()
    {
      value=analogRead(A0); //read from A0
      Serial.print(value);
      temp= value*.48828125-55; //conversion to temp Celsius ADD HERE IF TEMP GETS TOO LOW TOO FAST (IN OTHER READINGS AS WELL)
      tempF=temp*9/5+32; //conversion to temp Fahrenheit

    if (tempF > 34) {
            digitalWrite(in1, LOW);
         
    }
            else {
            while (tempF < 37){
                digitalWrite(in1, HIGH);
            value=analogRead(A0); //read from A0
      volts=(value/1024.0)*5.0; //conversion to volts
      temp= volts*100.0-55; //conversion to temp Celsius
      tempF=temp*9/5+32; //conversion to temp Fahrenheit

      Serial.print("temperature= "); //display temp to LCD
      Serial.println(temp);
      lcd.setCursor(0,0);
      lcd.print("TEMP= ");
      lcd.print(temp);
      lcd.print(" C");
      lcd.setCursor(0,1);
      lcd.print("TEMP= ");
      lcd.print(tempF);
      lcd.print(" F");

      delay(500);
  
            }   

# Test Equipment:
* Multimeter
* Computer
* Arduino Program
* Pre-Programed Voltage and Current Screen

# Test Procedure: 
Initially, the goal was to have a small handheld coozie that was battery powered to cool cans on the go. Originally we tested just the coozie and heat sinks. The original design with a battery was unfortunately impractical according to calculations. The power necessary to operate the coozie would have required a huge battery, which would take up too much space and be too expensive. Once it was decided to make the coozie dependent on external power sources, we added another component to replace this initial feature. The goal was to enable the coozie to read the temperature and be able to shut the system on and off to maintain a cool beverage, yet not freeze it. This proved to be one of the more difficult tasks, it took input from Dr. Dvorak, browsing the internet for a code for similar products, as well as consulting other groups in the class to incorporate other circuit components that would allow this to happen. 

# Test Results: 
During the results stage of monitoring the product, it performed great. The cooling coozie was able to successfully cool the can down to a desirable temperature in under 40 minutes, and then maintain that temperature by turning the system on and off when it reached the selected temperature ranges. Also, two power supply options were added to this product, either a wall outlet or a car outlet, bot options successfully cooled the can in the same time frame as was expected. This incorporation allows the product to be portable.

# Video: 
https://youtu.be/xO2Tj5rqaes

# Discussion: 
During the presentation of the final product, the Cooling Coozie was able to detect the temperature of a can of seltzer water, cool it down to 32 degrees Fahrenheit in under 40 minutes, shut off the machine until the seltzer can reached 37 degrees Fahrenheit, and then turned on the machine again to cool the can back to 32 degrees. The Cooling Coozie also responded well to the simulation of a car outlet and performed the same way as when plugged into a standard outlet. While this product is very inefficient, it is functional and a feat of the engineering principles learned over the last three years. To further develop this product, it would be ideal to reduce its size, power it wirelessly, and be flexible to can/bottle/cup size.

# Sources:
http://www.ti.com/lit/ds/symlink/lm35.pdf 

https://www.allaboutcircuits.com/projects/monitor-temperature-with-an-arduino/

*the above site had mistakes in the first line of code and also in the circuit when connecting to the LCD  

*the site below was used to fix the mistakes found in the site above

https://www.arduino.cc/en/Tutorial/HelloWorld 

*the pin order on some of the pins was not the same in the final product as in the guidelines
*the two designs above were merged to create the final displays