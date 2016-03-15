# How to operate the system 
To operate this system the first step that you need to do is reference my schematic design and wire up the circuit. Next, go to the code section of this github page and download the code provided. Upload it into the Arduino IDE and use a USB cable to upload the software.

Once the code is uploaded onto your Arduino and the circuit is wired up correctly, you are now ready to test your system. When the system is turned on: the green, yellow, and red lights will blink and the alarm will sound. After this initial setup mode is complete a green LED should be illuminated which signifies that the alarm is not active. To activate the alarm press the alarm push button. Once the alarm push button is pressed, the led should turn yellow signifying a "Standby" mode. After a two seconds, the yellow light will turn to green which signifies that the system alarm is active. If you were to wave your hand in front of the sensor, or flip the toggle switch, the alarm will sound. If either of these actions occur an alarming sound will be played. If you would like to disarm the system, enter the correct password. In the system that I developed, the passcode to disarm the system is to push the push button which is connected to digital input 13. Once the system is disarmed, the speaker will stop playing and a green light will be illuminated. If you want to proceed to test the rest of the system I would suggest you to reset the Arduino to ensure accuracy with what you are testing. 

# What was used
What follows are a list of things that I used in my project
- 1 Breadboard 
- 5 Pushbuttons 
- 1 Switch 
- 1 Wires
- 1 Arduino Uno Microcontroller
- PIR sensor (motion sensor)
- 9 1 Kohm resistors 
- Piezo speaker 
- 1 Green LED 
- 1 Yellow LED 
- 1 Red LED

I bought all of these items on Amazon and Sparkfun. They can be purchased through other venders as well. 

# Issues and Limitations 
Most of the issues and limitations of this project fell into a timing issue. For example, If I had more time I would have made the disarming part of this project more advanced. I could have added a feature that would prompt a user to enter in a disarming password. This password could have then been saved and it would have made the system a lot more customizable. Another issue that I had when I was testing was the constancy of results. I found that after I disarmed the system and tried to re-test, it would not always be as accurate. These issues forced me to reset the system every time that the system was disarmed. If the system was reset then no further issues came to be. These were the issues that I encountered while I designed and programmed my alarm system. 

#References
All of the code that is available on this website was originally designed and nothing was taken directly from outside resources. Of course, I did reference some material online and these resources can be seen in the "Sources" section of this wiki. I do recommend if one wants to take on this project, they should read the first few chapters of a textbook called "Make: AVR Programming - Learning to Write Software for Hardware - by Elliot Williams. I used this book as some initial research and it does a very good job of explaining a lot of different topics that were covered in my project. The first chapter goes over a basic introduction of what is a microcontroller, processor, memory, and I/O. The second chapter, which I found to be the most helpful covers "Programming AVR." This chapter covers how to setup an Arduino IDE and the key concepts of the "Software toolchain." Finally I referenced chapter 3 for any Digital I/O questions that I had.  

