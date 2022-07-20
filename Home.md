# Welcome to the Machinery-Safety-System wiki!

As a design technology teacher, the most important factor in any design technology workshop is keeping the children safe. In some cases, this means that certain tools and machinery are declared “teacher only” whilst other tools may be used with training and supervision. I firmly believe that children should be taught how to use various tools and pieces of machinery in a safe and competent fashion. 

How can we ensure that we can restrict access to the machinery so that only those students who have passed some sort of competency training and assessment can use them?

When pupils leave school and move on to the next phase, it might be nice for them to have a record of their competencies.

Another aspect of running the DT department relates to keeping all of the machines in working order so that they can be used as needed. Naturally, things will wear out, such as sanding discs or bandsaw blades, etc. The dust extraction system will need to be safely cleaned and filters will need to be replaced on a fairly regular basis. 

Typically, we would schedule maintenance operations on a regular basis, for example, for a couple of weeks. However, for a variety of simple reasons, it is possible that maintenance operations may be missed. 

Wouldn’t it be handy if, just as with your car, a service indicator could alert you to the fact that a machine needs some form of maintenance? If we knew how many hours a machine had been used or how many operations had been carried out using the machine, then we might have a better idea of when certain components will need to be replaced. 

Replacement parts and consumables could be ordered in advance so that there will be no significant interruptions.

# How does it work?

The basic principle is quite simple, but to help explain it I have divided it into the following steps:

1. Each pupil is issued with an RFID card or key tag. Many schools may already employ some form of RFID system for their attendance or lunch payment, so the pupils can use their existing tags if preferred.

2. Each machine has an RFID scanner and box of electronics attached to it. When the machine is powered up, a small  microcontroller carries out a quick power on self test (POST) routine to ensure that all is well. 

3. A message then appears on the screen inviting people to scan their card or tag.

4. When the pupil wants to use the machine, they scan their tag / card.

5. The box then checks with a central web-based database to ensure that the pupil is authorised to use the machinery. 

6. The box then activates the relay for the machine to operate. It also starts a count-down timer for a predetermined time. A message is displayed on the screen to remind the student to take care and use appropriate PPE.

7. When the pupil presses the green button on the machine, a current sensor detects this and activates the dust extraction system. The count-down timer is also reset at this point.

8. As the machine runs, the current sensor is checked to ensure that the machine relay is not turned off half way through an operation.

9. When the machine stop button is pressed, the current sensor detects this and the dust extraction is allowed to run for a few more seconds before turning off.

10. The count-down timer starts again and gives the pupil a short window to make another operation if needed.

11. If the green start button is pressed again, then the system goes back to step 7. If the green button is not pressed before the count-down timer reaches zero, then the system displays a friendly “Tidy up time” message.

12. After a short amount of time, the system reverts back to step 3.

Please see accompanying video demonstrations of Nextion and OLED versions:

Nextion HIM Video Demonstration: [Early demo of box and user interface.](https://photos.app.goo.gl/MLrm7PYxA9FNsKv16)

ESP32 OLED Video Demonstration: [Basic proof of concept using cheaper OLED screen.](https://photos.app.goo.gl/LhkMh6XkSVJw7ab58)




# What benefits can this system provide?

The main benefit of using this machine will be to prevent inexperienced pupils from turning on machinery that they shouldn’t. This should reduce the chance of certain accidents happening.

As the machine is being used, various pieces of data are passed to the RDBMS to record the following:

* Which machine?
* Who used it?
* For how long?

This information can then be interrogated and used to predict when maintenance operations are needed. Additionally, the system will record when maintenance has taken place and it would be possible to have a “technician dashboard” to highlight each day, what jobs may need to be completed.

Please refer to the following videos for an idea of how this aspect works:
[A rough demonstration showing how things look from the "technician's viewpoint" ]( https://photos.app.goo.gl/aBuzhqXeez2h8WQY7)





# Power On Self Test (POST)

When the box is turned on it checks the following:

* Does the RFID reader work properly?
* Does the WiFi connection work?
* Can we connect to the RDBMS?

The RFID scanner should work properly at all times unless some form of damage has occurred. If this happens, then it will have to be replaced, although it is not a common scenario. As a workaround, it may be useful to add a manual override via a simple physical key?

If the system cannot connect to WiFi or the RDBMS, then it will go into “Staff Only” mode. This means that it will only respond to a staff key card/tag. Hence it can read the special passcode from the card memory to ensure that the person is a member of staff. The passcode could be a simple password or a hashed value based on the staff member’s credentials. This second option may provide an extra layer of security.

Master Key

In the event of a communication failure, it is vital that a manual override exists.
To achieve this, the database will have two extra fields for each key. One to say the type of key - eg standard or master. The other to say if the master password has been written to the key.

When the key is scanned, the id is usually the only data being read. This is because it is quick.
However, as the server-side program checks, if the person may use the machine, it could also report if the key needs updating.

Then the user would see a key picture and a message to tell them to hold their tag on the scanner. The system could read the 1k memory of the tag. Write a new 1k with a password and then verify this has worked.
When complete, it can send a message to update the key record and tell the user to remove their tag.

As part of the power on self-test routine, the system will establish a connection with the server.

If the reader can not connect to the database, then it will go into master override and read the full 1k if tag data to confirm that this is a master key. Hence, it should display a suitable message and give full access to the machine.



# What’s in the box?

A number of prototypes have been made using a variety of microcontrollers and display boards. Initially, we used a Nextion HMI display, but as the number of boxes needed increases, this has become rather prohibitive. We made a more basic (text only) version using an ESP32 with built-in OLED screen. This works, but the display is very small.

The current version now has the following hardware:


Display: Simple 1.8" TFT LCD (Allows for Text, Graphics and Colour!)

Processor(s): The user interface, RFID interface and communications with the database are made using a NodeMCU (ESP 8266). Whilst this can also be used to measure the current draw of any machinery and switch Relays on and off, we have added a slave microcontroller. Originally an Arduino Nano, but more recently another ESP8266 (which is built into a commercially available relay board).

The two processes talk to each other using a simple two-wire link. When the main processor has determined that the user may operate the machinery, it drags the "Cycle Start" line LOW for a few milliseconds. This tells the second processor to turn on the machinery relay, start the count down and measure the current draw. If the machinery is turned on, then the second processor will power up the dust extraction relay as described previously. Once the operator has finished, the second processor will pull the "Cycle Complete" line LOW. This lets the main processor know that we are at the tidy-up stage, and then the start again point. A more complex solution may use a serial port, but as we need to have full duplex communication, there would not be any benefit in terms of reducing the number of cables. However, we may modify this at some later stage.

RFID Scanner: This particular model RC522 is very popular and there is lots of information concerning how to use it with Arduino, etc. It is available from a number of sources, but the very cheap versions can be temperamental.

Current Sensor: The current sensor is used to check that the machine is in operation. This allows the system to record when the machine has been turned on and turned off and thus work out the usage time. It also plays a part in activating the dust extractor. One option is to use an [ACS712 Current Sensor](https://components101.com/sensors/acs712-current-sensor-module). Alternatively, we are experimenting with a non-contact method.

Buzzer: As an additional feature, we have recently added a standard passive buzzer to the circuit. This beeps a happy tune when the POST is complete and then chirps when a card is red. It can also play a sad tone if there is something wrong.

Relays: The prototype uses 2 relays. One for the machine and one for the dust extractor. This may not be needed if the dust extractor is already taken care of. A single relay module is readily available. It should be noted that the relay can handle up to 10A. This may be a problem and may need to be swapped if the machinery has a higher inrush current.

Relay board: A neater solution is to employ a commercially available PCB which has both the relays and an ESP8266 soldered onto the board. There are many types available from the usual sources including both basic and high current relays.

Power Supply: The system runs on 5v and 3.3v. Currently, the prototype uses a 5v switch mode PSU for the microcontroller. The microcontroller has a built-in voltage regulator to drop this down to the 3.3v required.

