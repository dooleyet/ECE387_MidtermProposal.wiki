# How system works
 I would like to begin this wiki page to talk about how my system works. 

# How to operate the system 
To operate this system the first step that you need to do is reference my schematic design and wire up the circuit. Next, go to the code section of this github page and download the code provided. Upload it into the Arduino IDE and use a USB cable to upload the software.

Once the code is uploaded onto your Arduino and the circuit is wired up correctly, you are now ready to test your system. When the system is turned on the green, yellow, and red lights will blink and the alarm will sound. After this initial setup mode is complete a green LED should be illuminated which signifies that the alarm is not active. To activate the alar press the alarm push button. Once the alarm push button is pressed, the led should turn yellow signifying a "Standby" mode. After a two seconds, the yellow light will turn to green which signifies that the system alarm is active. If you were to wave your hand in front of the sensor, or flip the toggle switch, the alarm will sound. If either of these actions occur an alarming sound will be played. If you would like to disarm the system, enter the correct password. In the system that I developed, the passcode to disarm the system is to push the push button which is connected to digital input 13. Once the system is disarmed, the speaker will stop playing and a green light will be illuminated. If you want to proceed to test the rest of the system I would suggest you to reset the Arduino to ensure accuracy with what you are testing. 

# What was used
What follows are a list of things that I used in my project 
	- 1 Breadboard 
	- 5 Pushbutton 
	- 1 Switch 
	- 1 Wires
        - 1 Arduino Uno Microcontroller
        - PIR sensor (motion sensor)
        - 8 1 Kohm resistors 
	- Piezo speaker 
1 K ohm resistors 

# Issues and Limitations 

