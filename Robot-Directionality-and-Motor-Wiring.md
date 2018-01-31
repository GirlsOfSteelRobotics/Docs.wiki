# Robot Directionality

Girls of Steel most often builds robots based on a simple differential drive mechanism, meaning the left wheels are all attached to one gear box and the right wheels are attached to another. There are many factors that contribute to the direction that the robot drives or turns when commanded by programming or controlled by a joystick. That includes the polarity of the motor wiring, the number of gears in the gear box, all the way up to details in the programming. This variety of factors can make it difficult to determine what's wrong when the robot drives or turns in the unexpected direction and even more difficult to decide where to correct it.

This document captures all of the driving directionality factors and establishes conventions used by the team to get consistent results across all of our robots. The rules outlined will save a significant amount of troubleshooting time and ensure we get correct behavior for a new chassis the very first time we deploy code to it.

## Summary of our Solution

This is a long document, so I'll start with a summary of the problem and our solution.

*Problem*: The root cause of direction differences between robots is variances in motors and gear boxes. Applying positive polarity on a set of drive motors can result in the drive wheels turning either direction depending on such details as whether you have an even or odd number of gears in the drive train.

*Solution [proposed]*: Adjusting the wiring between drive motors and their motor controllers such that requesting a positive (forward) speed from the controller results in the wheels turning counter-clockwise when viewed from the outside of robot. In other words, driving the left wheels with a positive speed and the right side with a negative speed causes the robot to drive forward with respect to left and right.

This orientation is selected because it matches the model assumed by the [FRC WPIlib DifferentialDrive](http://first.wpi.edu/FRC/roborio/release/docs/java/edu/wpi/first/wpilibj/drive/DifferentialDrive.html) class. In particular, the document states:
> Motor outputs for the right side are negated, so motor direction inversion by the user is usually unnecessary.

Correcting the polarity at the motor/controller connection is preferred because:
* it is legal under FRC rules
* CIM motors have red/black captive wires instead of terminals, so reversing at the back of the motor is not possible
* the change is applied consistently across all drive motors, not just the left half or right half
* the Power Pole connectors we normally use make the job easy
* everything else "just works" under this convention

## Motor Direction Factors

This section has more details on all factors that influence the driving and turning direction of the robot. (Note: Many are just placeholders where additional information needs to be added. This section is a work in progress.)

### Motor Power Wires

Many small motors have terminals on the back where power wires are attached. Many, but not all, such motors have markers to indicate which is expected to be positive (red) versus negative (black) input. It's quite possible to attach them in the opposite way, either on purpose or by accident. Larger motors, such as the CIMs we use for the drive train, often have their inputs hardwired inside the motor casing with red and black wires coming out of the enclosure. These are obviously much more difficult to reverse.

We recommend leaving hardwired inputs alone, per FRC rules, and attaching wires to terminals following the indicated polarity. In case you have a motor with no polarity markings, motor manufacturers generally have positive inputs result in [RESEARCH AND FILL IN: clockwise/counter-clockwise] rotation when viewed from the end of the output shaft.

### Motor to Motor Controller Connection

Our favorite motor controller, the Talon SRX from Cross The Road Electronics, has green and white output wires to be attached to the motor. Other controllers have screw terminals where the motor wires can be secured. According to my understanding of the FRC rules, it is legal to attach the motor in either orientation (red wire to positive output or to negative output.) 

We use [Power Pole](http://www.andersonpower.com/us/en/products/powerpole/index.aspx) connectors from AndyMark on the motors and controllers. One feature of this system is that the connectors can be easily pulled apart and reassembled with the wire positions reversed.