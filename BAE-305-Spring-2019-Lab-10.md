# Lab 10 - Android App Creation
## By Jordan Luciano and Abby Olalaye
# Purpose
The purpose of this lab is to learn a simple method of creating a program or “apps” for Android devices by creating a new app and testing its function. The Android system encourages participation with its platform from all ages and abilities. This lab allowed for exploration in the Android system and experience troubleshooting with new programming software.

# Summary
The application is designed to ask the user three simple questions and return a spirit animal that aligns with the user's results. The idea was to have numerous questions and tie each combination of answers to a different result, but this programming would be full of branching and difficult to execute with beginner coding skills. Therefore, the app focuses on only one answer from the questionnaire, returning one of three spirit animal options (lion, dolphin, or koala) with respect to the food option chosen (burgers, tacos, or pancakes). This survey is designed to be fun and for relatively any age to participate.

# Materials
Android device emulator found on the MIT App Inventor software

# Application
file:///C:/Users/jorda/Downloads/BAESpring2019Lab9%20(2).aia 

# Programming Procedure
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Blocks.JPG)

1. Explore block functions to determine how to treat list picker options separately
    * "when (Color) .AfterPicking do:"

2. Explore controls to allow for multiple options to be treated the same way
    * "if... then... else if..."
    * add more branches by connecting more "then... else if..." pieces to the initial check "if..." statement

3. Explore block functions to discover a method for relating question answer choices to answer text displayed next to the question (this section took up the most time troubleshooting and trial and error in regards to what "Text" block should be used to relate the response chosen to the response displayed).
    * if "compare texts (Color Selection) = "Blue""
    * then "set (Color_displayed) Text to "Blue""
    * else if "compare texts (Color Selection) = "Green""
    * then "set (Color_displayed) Text to "Green""
    * etc

4. Explore block functions to result in action when the "Submit" button is clicked
    * "when (Submit) .Click

5. Explore block functions to discover a method for relating question answer choices to screen referenced upon clicking Submit
    * if "compare texts (Food Selection) = "Tacos""
    * then "open another screen screenName "Dolphin""
    * else if "compare texts (Food Selection) = "Burgers""
    * then "open another screen screenName "Lion""
    * etc

# Testing Procedure and Results
The app worked as follows:

When answer options were chosen from the List Picker, they were displayed in text form next to the List Picker as a Label. When a food option was chosen (Tacos, Burgers, or Pancakes) and the submit button was pressed, the app opened a new screen that displayed a spirit animal corresponding with the food chosen (Dolphin, Lion, or Koala). 

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Screen%201.JPG)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Lion%20Screen.JPG)

![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Dolphin%20Screen.JPG)
![](https://raw.githubusercontent.com/jordelano/BAE-305-Labs/master/Koala%20Screen.JPG)

# Discussion
If there was more time to work on this application, it would have more questions and ideally, each combination of results would return a different animal or each combination would fall into a category and return one of say 10 spirit animals, for example. The results are really arbitrary, as there was no real data to support why the food options went with the spirit animals. However, if it were to be developed more, research regarding answers chosen could go into a more precise and accurate pairing of the user to a spirit animal.