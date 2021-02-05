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
Go ahead install the Arduino IDE from https://www.arduino.cc/en/software/  
Once installed, navigate to   **File -> New**   in the top left corner. You just opened your first sketch! this is where you will write your code, but you first need to understand the different sections of your sketch. In your blank sketch you should see something like this:  
``` 
 void setup() {  
  // put your setup code here, to run once:

}

void loop() {  
  // put your main code here, to run repeatedly:

}
```  
The `void setup()` runs once, and it is where we will specify if an Arduino pin is an input or an output. The `void loop()` is where the main code is placed, and once uploaded on to the Arduino it will run that main code until you power off your Arduino or download something else to it. For this workshop, this is where you will write your code that waits for your hand to be present in front of the pump, and then depresses the pump.  
  
When you want to upload your code to your Arduino, connect your USB cable from you Arduino to your computer. Make sure you have the sketch you want open, then press the **upload** button in the top left.   
![Arduino Upload Button](https://i.imgur.com/MAfwbsE.png)  
  
In the top left, you can navigate to **Tools -> Serial Monitor** to pop out a helpful window that allows you to send and receive messages from the Arduino. This will be helpful for debugging our code! Note: The **Serial Monitor** window will only pop up if you are connected to the Arduino.  
  
If you are getting a _board at COM# is not available_  error when uploading your code, then go to **Tools -> Port** and select the other COM channel. Also check   
**Tools -> Board: "_board name_"** and make sure you have your version of Arduino selected.
# Ultrasonic Sensor
You just got an introduction to the Arduino IDE, and some things may still be confusing. That's ok, you will learn more through the introduction of the ultrasonic sensor. First we need to start small and just try and figure out how this sensor works before attempting to make the automatic dispenser. Your sensor should looks something like this:  
![Ultrasonic](https://i.imgur.com/jORJlun.jpg)  
Well how does this work? This sensor works on the principle of echolocation, where a sound wave is emitted from a source, bounces off of an object, and is picked back up by the source (This is how bats locate their prey!). If you take a look at the picture, you will see the two speaker looking objects on the sensor. One of those sends out the ultrasonic wave, and is called the **Trigger**. The wave that is sent out by the **Trigger** will bounce off of the object and return back to the sensor to be picked up by the other one, called the **Echo**. Looking back at the picture, you can see the two pins that will connect to the Arduino (trig and echo)!  
What does this allow us to calculate? Well, we know that the _speed_ of ultrasound through air is 340 [m/s]. This is a constant that does not change in our case. We also know that it takes _time_ for any wave to travel, bounce off an object, then return to its source. The further away an object is, the more time it takes for the wave to return to its source! now we know the _speed_ of the ultrasonic wave and the _time_ it takes to return to our sensor from an object.  
  
We can use the basic speed formula from physics to help us: **_speed_ = _distance_/_time_**.  
Just rearrange and solve for distance: **_distance_ = _speed_ * _time_**.  
  
However, there is important detail that we are missing. When the ultrasonic sensor emits a wave it has to travel to the object and _back_, which is actually twice the distance we are trying to measure.  
  
So our formula should be: **_distance_ = 0.5 * _speed_ * _time_** - remember this formula, we will need it in our code!  
  
So now that we know the theory behind this concept, lets write some code. 
