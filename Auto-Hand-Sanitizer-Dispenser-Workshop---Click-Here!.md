# Overview
This workshop will have you build a touchless automatic hand sanitizer dispenser using an Arduino, a stepper motor, and an ultrasonic sensor. The project will be powered by a 9V battery. The purpose of this workshop is to strengthen your overall Arduino skills in the areas of setting up input/output, utilizing built in code libraries, and writing your own conditionals. You will also get a chance to wire up a breadboard.
# Supplies & Software
**Software:**
* Arduino IDE (Free at https://www.arduino.cc/en/software/)  

**Supplies:**  
* HC-SR04 Ultrasonic Sensor  
* 28BYJ-48 Stepper Motor with ULN2003 Driver Board  
* Arduino Nano (Any Arduino will be fine) with computer cable
* Jumper wires (male-to-male and male-to-female)  
* Small breadboard  
* Fishing wire or string  
* Tape (preferably double sided)  
* 9V battery with battery clip
* Small cardboard box  
* Hand sanitizer bottle with the pump  
# Approach
Remember, when attempting this lab it is ok to deviate from the this wiki! The purpose is to learn about the Arduino and electronics, not to just copy everything here blindly. With that being said, we know what task we want to accomplish: we want to place our hand under the sanitizer pump and have the Arduino react and dispense gel into our hand without us touching the pump. We have two sensors that can help us accomplish this task: the ultrasonic sensor and the stepper motor. The ultrasonic sensor can detect objects a certain distance away from it - like a hand! We can then use the stepper motor to depress the pump. Before we can continue, you must understand how the Arduino IDE works.
# Arduino IDE
