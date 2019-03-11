# Lab 6 - Simple Robot Sensing and Movement

# By: Jordan Luciano and Abby Olaleye

# Summary
The purpose of this lab is to familiarize ourselves with writing code in Arduino. This was done by using the previously built robot from lab 2, with the already established connections. The written code controls different functions of the robot such as the speed and direction of the robot. The first part focuses on learning the functions of the line sensors. This was achieved by making the line sensor detect the difference between black tape and white tiles. The second part determined the movement of the robot. With the written code we were able to control how fast, how far and the turning of the robot. Additionally, the code was able to detect the black tape and stop the robot. 

# Materials
* Sparkfun Car Robot (with RedBoard set up, equivalent to Arduino)
* Black electrical tape in a line on cream tile floor
* Arduino coding software
* Laptop and USB cord to upload code to RedBoard

# Test Equipment
* Fluke 115 True-RMS Multimeter - Digital Multimeter

# Assembly Procedures
**Part I**

1. Connect the RedBoard of the robot to the computer, then run the Arduino program
2. With the line sensor on the black table surface measure and record the voltage signal produced using the multimeter. Measure line sensor with as it is (ambient light) , over a flashlight and when it is completely covered
3. Place the robot on the ground and measure the voltage signal produced when over the black electrical tape and the white tiles, for both of the line followers

**IV** With the measured voltages create a program that reads both sensors and displays values in separate columns on the serial monitor. Let the program display an "X" when the sensor is over the tape and an "O" over the tiles.
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Code%20Part%20I%20Print%20Sensor%20Value.JPG)

**What is your cutoff value to distinguish between tape and no tape?**
The cutoff value to distinguish between tape and no tape is 0.6 V, the voltage signal with no tape


### Part 2
Using Arduino program to control the movement of the robot

**VI** Write code on the Arduino to control both robot motors, and move the robot at three different speeds (slow, medium, fast)

**What is the minimum output for the robot to move forward?**
The minimum output the move our robot forward was greater than 0, but was set between 75 to 80 when moving forward stopping after a short distance, and at a reasonable pace.

**IX** Write code to move the robot left, right and reverse, by making the robot go in a square

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Square.JPG)
					
**XI** Write code to make the robot travel 10 feet forward, then reverse 10 feet

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/10%20ft%20reverse%2010%20ft.JPG)

**XII** Write code to make the robot detect black electrical tape and stop after at least 5 feet of travel

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Stop%20over%20Black%20Tape.JPG)

# Discussion
The major difficulty with this lab occurred in the last part of the lab. The problem was not realizing that there was a delay in the code. As a result whenever the robot went over the black tape it did not stop as expected even though the code was accurate. However, with help of the TA (Robbie) we were able to detect the problem and the process worked as expected. Aside from this another primary problem was figuring out what pins should be set to HIGH or LOW to turn the robot. This was resolved by trying random possible combinations. Lastly, when set to the same speeds in the code the wheels turned at different speeds, this was resolved by setting the wheels to different speeds to counteract the manufacturing issues. 

Overall, this lab was a good learning experience. 


