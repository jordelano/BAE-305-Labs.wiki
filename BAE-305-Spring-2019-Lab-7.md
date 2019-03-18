# Lab 7 - Sensors and Feedback Control

# By: Abby Olaleye and Jordan Luciano

# Summary
The purpose of this lab is to learn how to use light sensors to follow a path marked out with black electrical tape on a cream colored tile surface through coding in Arduino. "The sensors work by detecting reflected light coming from its own infrared LED. By measuring the amount of reflected infrared light, it can detect transitions from light to dark (lines) or even objects directly in front of it" (Skye, 2013). This can be done by using a threshold for the line follower to differentiate between the black tape and the tile. The goal of this technique is to have the car centered on the tape with one line follower on each side. The car should also be programmed to turn around at the end of the U-shaped tape course and follow the line back to its starting position, three times through.

# Materials
* Sparkfun Car Robot (with RedBoard set up, equivalent to Arduino)
* Black electrical tape in the shape of a U on cream tile floor
* Arduino coding software
* Laptop and USB cord to upload code to RedBoard

# Assembly Procedures
1. Connect Redboard to computer and run the Arduino program.
2. Troubleshoot code to achieve desired characteristics by running the program variations to check:
    * efficiency for speeds of tires in turning the car
    * line follower voltage threshold accuracy for detecting the tape
    * pin values for making the car turn 180 degrees

# Results
The results are based on the functionality of the written code. Below are action shots of the robot car, a video link of the final product, and the code that produced desired functionality.

## I. Using the data gathered in your previous sensors lab using the line sensor, write a program that will allow the Redbot to follow a black line.

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8877.jpg)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8878.jpg)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8879.jpg)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8880.jpg)

## II. Write code to detect the end of the line.

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8881.jpg)

## III. Write code to make the Redbot travel to the end of the line turn around and return to its starting location.

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8882.jpg)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8883.jpg)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/IMG_8884.jpg)

## Video: https://drive.google.com/file/d/1MwN8Zf0mYG6GlaTGerxAShb1FXgG0fKy/view?usp=sharing

## Final Code
    const int PWMA = 5;
    const int PWMB = 6;
    const int STBY = 3;
    const int AIN1 = 2;
    const int AIN2 = 4;
    const int BIN1 = 7;
    const int BIN2 = 8;
    void setup() {
      // put your setup code here, to run once:
      Serial.begin(9600);
    }
    void loop() {
      // put your main code here, to run repeatedly:
      float lineFollowerPassenger = analogRead (A1) * 5.0 / 1024.0;
      float lineFollowerDriver = analogRead (A0) * 5.0 / 1024.0;
      Serial.print(lineFollowerDriver);
      Serial.print(lineFollowerPassenger);
      Serial.println("V\t");
      digitalWrite(STBY, HIGH);
      analogWrite(PWMA, 90);
      analogWrite(PWMB, 85);
      digitalWrite(AIN1, HIGH);
      digitalWrite(AIN2, LOW);
      digitalWrite(BIN1, LOW);
      digitalWrite(BIN2, HIGH);
      // for bot to follow tape
       if (lineFollowerPassenger > 4.0) {
          // turn right
        analogWrite(PWMA, 50);
        analogWrite(PWMB, 250);
        digitalWrite(AIN1, HIGH);
        digitalWrite(AIN2, LOW);
        digitalWrite(BIN1, LOW);
        digitalWrite(BIN2, HIGH);}
        else {
          digitalWrite(STBY, HIGH);
        }
       if (lineFollowerDriver > 4.0){
          // turn left
        analogWrite(PWMA, 245);
        analogWrite(PWMB, 45);
        digitalWrite(AIN1, HIGH);
        digitalWrite(AIN2, LOW);
        digitalWrite(BIN1, LOW);
        digitalWrite(BIN2, HIGH);}
        else {
          digitalWrite(STBY, HIGH);
      }
      if (lineFollowerPassenger > 4.0 && lineFollowerDriver > 4.0 ){ 
      digitalWrite(STBY, HIGH);
      analogWrite(PWMA, 255);
      analogWrite(PWMB, 255);
      digitalWrite(AIN1, HIGH);
      digitalWrite(AIN2, LOW);
      digitalWrite(BIN1, HIGH);
      digitalWrite(BIN2, LOW);
      
      delay(650);
      }
        else {
          digitalWrite(STBY, HIGH);
      }}

# Discussion
The major challenge from this lab came from choosing what code statement to use and when. However, with experience from Lab 6, the desired results were not too difficult to produce.
 
The previous lab lent the ability to code the Arduino so that the motors on the car would turn the wheels and turn the car different directions with speed alterations, and to code the line followers so that they would recognize the difference between the black tape and white tile with voltage changes detected by the line follower sensors.
 
From there, trial and error with correction of turning radius due to wheel speed, and voltage range for the line followers to respond with that turning correction in order to follow the black tape is what took up the majority of the lab time.

# References
Skye. “SparkFun RedBot Sensor - Line Follower.” SEN-11769 - SparkFun Electronics, 8 Aug. 2013, n www.sparkfun.com/products/11769.