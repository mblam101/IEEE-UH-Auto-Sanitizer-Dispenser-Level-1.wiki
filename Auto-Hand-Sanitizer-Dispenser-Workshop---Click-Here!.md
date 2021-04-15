Justin Francisco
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
  
So now that we know the theory behind this concept, lets see some code. 

```
int trigPin = 9;
int echoPin = 10;

float duration, distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}

void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}
```
This code was written by Isaac100 at the Arduino website: https://create.arduino.cc/projecthub/Isaac100/getting-started-with-the-hc-sr04-ultrasonic-sensor-036380 (check out his link, his explanation is very good!).  
  
Isaac explains his code very well, but I will go ahead and give some additional explanation to those who maybe unfamiliar with the Arduino or coding in general. The first two lines,  
  
`int trigPin = 9;`  
`int echoPin = 10;`  
  
are declaring variables (trigPin and echoPin) of type integer and setting them equal to 9 and 10 respectively. We are doing this because we want to specify the pin-mode of digital pins 9 and 10 on our Arduino. All that means is that we want to know if D9 and D10 are inputs or outputs. D9 and D10 are located on the bottom right of the Arduino Nano picture below. A different Arduino version will work, the pins might be in a different spot.

![Arduino Nano](https://i.imgur.com/vrlAR8z.png)  
  
But we haven't specified our pin-mode just yet, we just gave the numbers 9 and 10 a name that means something to us as a programmer. Lets look at the next block of code.  
  
```
void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  Serial.begin(9600);
}
```  
  
The `setup()` is a function with no arguments that will run once when we execute our code. Here we are going to specify our pin-modes for our ultrasonic sensor. `pinMode(pin,mode)` is a built in function that takes in two arguments: the pin number x and the mode (must be OUTPUT or INPUT). It does not return a value, but it does setup our digital pins for use. You could replace `pinMode(trigPin, OUTPUT);` with `pinMode(9, OUTPUT);` and still get the same result, but this is bad practice as the number '9' is not a good descriptor for our pin. As a side not, using pins D9 and D10 were selected at random here. You can use any of the D2 - D12 pins on your Arduino! `Serial.begin(9600);` is another built in function, with the argument this time being 9600. At this time, just know that it sets the data rate in bits per second, and is needed to use the Serial Monitor.

```
void loop() {
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  duration = pulseIn(echoPin, HIGH);
  distance = (duration*.0343)/2;
  Serial.print("Distance: ");
  Serial.println(distance);
  delay(100);
}
```
The `void loop()` is going to be the main section of the program. Once loaded onto the Arduino, this segment will execute over and over until you power your Arduino off. For the explanation of how this code works, please look at the original creator at the link mentioned above. Earlier in the code, `float duration, distance;` was declared, but not assigned a variable. As you can see, they are assigned values in this segment of the code. A float (floating point number) is basically a number that can hold some spots after its decimal place (ex: 1.23), although there is technically more to it.  
  
`digitalWrite(pin,value)` is another built in function that specifies if you want to write a logic high or low to a pin (on or off). We use this to control our sensor.
# Motors
In general, there are three types of motors to choose from: the DC motor, the stepper motor, and the servo motor. The DC motor is the most simple design, as it is just some coils in a magnetic field that rotate when a current is applied to those coils (the right hand rule). The problem with DC motors is that they cannot make precise movements, so they will not be suited for this workshop.  
  
We still have two other options, both of which are great for the job. The servo motor is very similar to a DC motor, except it contains gearing within it to slow down the speed and increase torque. One of these gears has an encoder on it, which keeps track of the position of the gear (in degrees) to allow for precise movements.  
  
The last type of motor is called the stepper motor, which also allows for precise movements - but in a different way. The stepper motor has a series of poles surrounding the main rotor. The rotor has magnets on it, which can be rotated by alternating a current through the poles. This allows for precise movements, but draws a lot of current. Stepper motors often come with a driver board to control it.  
  
Here's some more information on the motors - it has some cool graphics:   
https://www.seeedstudio.com/blog/2019/04/01/choosing-the-right-motor-for-your-project-dc-vs-stepper-vs-servo-motors/  

Check and see which type of motor you have, and continue to the section that helps you the most.
# Servo Motor & Arduino
Now we know what makes these motors special, so we have to write our code in a way that interfaces correctly with them. Lets take a look at some example code for a servo motor from: https://www.arduino.cc/en/Tutorial/LibraryExamples/Sweep  
  
```
/* Sweep
 by BARRAGAN <http://barraganstudio.com>
 This example code is in the public domain.

 modified 8 Nov 2013
 by Scott Fitzgerald
 http://www.arduino.cc/en/Tutorial/Sweep
*/

#include <Servo.h>

Servo myservo;  // create servo object to control a servo
// twelve servo objects can be created on most boards

int pos = 0;    // variable to store the servo position

void setup() {
  myservo.attach(9);  // attaches the servo on pin 9 to the servo object
}

void loop() {
  for (pos = 0; pos <= 180; pos += 1) { // goes from 0 degrees to 180 degrees
    // in steps of 1 degree
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
  for (pos = 180; pos >= 0; pos -= 1) { // goes from 180 degrees to 0 degrees
    myservo.write(pos);              // tell servo to go to position in variable 'pos'
    delay(15);                       // waits 15ms for the servo to reach the position
  }
}

```  
  
This example code takes advantage of a built in library `Servo.h`, which is a series of functions created by the Arduino team to interface with a servo motor (creating these functions on our own would by a project in and of itself). The most confusing part of this code is probably the concept of a `for()` loop. A `for()` has three components to it, which can be seen in this segment from the code: `for (pos = 0; pos <= 180; pos += 1)`. The code   
`pos = 0;` is initializing the variable `pos` to the value 0. The code `pos <= 180;` means to continue executing the body of the for loop until the value of `pos` is less than or equal to 180. Lastly, `pos += 1` is shorthand for `pos = pos +1` (which means to add 1 to `pos`). If we put it all together, this means that the body of the for loop will execute 180 times in total. In this case, with each execution of the for loop the servo position is incremented by 1 degree (until 180 degrees). This is what moves the servo motor. Basically, for loops will continually execute their body of code over and over for a set number of iterations. Once it finishes its iterations, then the next section of the `void loop()` executes.   
# Stepper Motor & Arduino  
The stepper motor is going to implemented slightly different, but luckily Arduino has a `Stepper.h` library for us to use. We are going to borrow some code from: https://www.seeedstudio.com/blog/2019/03/04/driving-a-28byj-48-stepper-motor-with-a-uln2003-driver-board-and-arduino/  
  
The link above explains the example code for a stepper motor far better than I could, so definitely check it out. It has some great animations as well to really solidify the content.  
``` 
1.	#include <Stepper.h>
2.	
3.	#define STEPS 2038 // the number of steps in one revolution of your motor (28BYJ-48)
4.	
5.	Stepper stepper(STEPS, 8, 10, 9, 11);
6.	
7.	void setup() {
8.	// nothing to do
9.	}
10.	
11.	void loop() {
12.	stepper.setSpeed(1); // 1 rpm
13.	stepper.step(2038); // do 2038 steps -- corresponds to one revolution in one minute
14.	delay(1000); // wait for one second
15.	stepper.setSpeed(6); // 6 rpm
16.	stepper.step(-2038); // do 2038 steps in the other direction with faster speed -- corresponds to one revolution in 10 seconds
17.	}
```  
Here is the example code from the website that was just posted above. In the line of code that reads `Stepper stepper(STEPS, 8, 10, 9, 11);`, a Stepper object is being created that is controlled by the digital pins 8, 9, 10, and 11. The reason we need four digital pins is because this specific stepper motor (28BYJ-48) has four poles in it, which need to be controlled in succession in order to rotate the rotor. Now the details of how the `Stepper.h` functions work is kind of hidden behind a curtain, and it is okay to have only a surface level understanding. If you have a stepper motor, I suggest playing with the values and see how it changes!  
# Bring it Together (Plus Tips)  
At this point, you should be able to control a motor and an ultrasonic sensor with an Arduino. Now try and combine your knowledge to create the automatic hand sanitizer dispenser! Get creative in where you position your hardware, that is what makes it fun!  
  
Now you may need some logic to ensure that the motor only activates when you need it to. I recommend using an `if()` statement. Lets say we have the following:  
```
int distance = 3;  
void loop() {
  if(distance <= 4){
    //do something cool
  }
}
```  
Let's also assume that this code block is only a segment of the full code, and that the variable distance can change values elsewhere in the code. Here, the code will only 'do something cool' if the value of distance is less than or equal to the value 4. If that condition is not met, then the inside of that `if()` statement is skipped over.  
  
Similarly, `if(distance < 10 && initFlag == 1)` means that the body of the `if()` statement will only execute if the value of `distance` is less than 10 AND if the value of `initFlag` equals exactly 1.  
  
Now depending on which servo or stepper motor you use, you may find out that your Arduino's 5V power pin cannot supply enough current to both the motor and ultrasonic sensor (or to the motor alone). To get around this, we can use an external 9V battery to power our motor. WARNING: check and see what voltage rating your motor has. Most should be able to handle 9V no problem, but it does not hurt to check.
  
![9Vbatt](https://i.imgur.com/osJpPgl.jpg)  
  
My particular setup used a stepper motor, but the concept will be the same for a servo. Basically, the wiring for the ultrasonic sensor does not change. Also, the wiring for the signal wire(s) for the motor does not change. What does change is the wiring for the power wire for your motor. Lets take a closer look.  
  
![zoomin9vbatt](https://i.imgur.com/M2g9zF3.jpg)  
  
Notice how the bottom bus strip is receiving 5V from the Arduino, and that the Arduino's ground is also connected to that bus strip. Still focusing on that bottom bus strip, notice how we have three black wires connected to the Arduino's ground. These wires are the negative terminals for the motor, ultrasonic sensor, and the 9V battery. It is very important that all of your components have a common ground! Without it you will run into power supply issues (the voltages are not in reference to each other), and it will most likely not work. The red wire in that bottom bus strip is the positive terminal for the ultrasonic sensor (it is operating on 5V). Now we want to provide 9V to our motor, so we are going to use the top bus strip to be our 9V channel. The two wires on the top bus strip are the positive wire for the motor and the positive end of the 9V battery. With this setup, our ultrasonic sensor runs on 5V and our motor on 9V!