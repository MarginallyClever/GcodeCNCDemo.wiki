__NOTOC__
== About ==

A [http://en.wikipedia.org/wiki/Numerical_control CNC machine] is a computer controlled machine tool.  Common examples include 3D printers, lathes, routers, and [http://www.makelangelo.com/ plotters].  A common computer that people use for DIY CNC machines is the [https://www.marginallyclever.com/shop/control-boards/arduino-uno-r3 Arduino].  GcodeCNCDemo is a collection of Arduino ''sketches''.  Each sketch can teach an Arduino to speak [[Gcode]], the language of CNC machines.  Then you can talk to your CNC with gcode and tell it what you want instead of reprogramming it over and over.

Here are examples that use Marginally Clever code.

* [https://www.marginallyclever.com/blog/2014/06/a-working-2-axis-cnc-with-gcodecncdemo-and-gcodesender/ A working example]
* [https://www.marginallyclever.com/blog/2015/02/gcodedemocnc-plasma-cutter-prototype/ Another working example]
* [http://hackaday.com/2015/01/25/corexy-for-a-dry-erase-plotter/ Yet another]

== Download ==

To get the code please visit [http://www.github.com/MarginallyClever/GcodeCNCDemo]

== Which files should I use? ==

* GcodeCNCDemo2AxisV1 uses an [https://www.marginallyclever.com/product/arduino-uno-r3/ UNO R3] and the [https://www.marginallyclever.com/product/l293d-motor-driver-expansion-shield-for-arduino/ L293D Motor Shield].
* GcodeCNCDemo*AxisV2 uses an [https://www.marginallyclever.com/product/arduino-uno-r3/ UNO R3] and the Adafruit Motor Shield v2.
* GcodeCNCDemo6AxisRumba* uses an [https://www.marginallyclever.com/product/rumba-board-incl-6-a4988-driver-and-wire-pack/ RUMBA board].  A RUMBA board is compatible with an Arduino MEGA2560 board.

== GcodeCNCDemo6AxisRumbaTimerInterrupt ==

GcodeCNCDemo6AxisRumbaTimerInterrupt abuses the timer interrupt on the RUMBA to eliminate the brief pause between commands.  It can also "look ahead" and plan more efficient movement.  It does this by storing a few commands ahead in memory and then comparing them.  For example, if you have line commands A>B and B>C, every other gcodeCNCDmo would pause at B.  GcodeCNCDemo6AxisRumbaTimerInterrupt will go A>C without slowing down if it can.

== V2 ==

You can use any of of the *V2 with an Adafruit Motor Shield v2.
With all V2 code you will have to change the address of the board.  Look for

  Adafruit_MotorShield AFMS0 = Adafruit_MotorShield(0x61);

and change the 0x61 to the address of your shield.

== Installation ==

* Get [http://www.arduino.cc/en/Main/Software Arduino software] if you don't have it already.
* Get the [https://github.com/adafruit/Adafruit-Motor-Shield-library Adafruit motor shield library] and install it in Arduino.
* Use the Arduino software to open the '''ino''' file that interests you.  If you want to use GcodeCNCDemo2AxisV1 then open ''GcodeCNCDemo2AxisV1/GcodeCNCDemo2AxisV1.ino'.
* Choose Tools > Serial port and note the list of ports.
* Choose Tools > Board type and set either UNO R3 or MEGA 2560 (depending on which sketch you use).  
* Plug your Arduino into the computer with a USB cable.
* Choose Tools > Serial port and select the new port where your board is connected.
* Press the upload button.

== Test ==

* In Arduino, open the Serial monitor
* at the bottom of the window select "57600" and "newline" from the two dropdowns.  ''English text starting with "HELLO WORLD!" should appear in the monitor.''

{{caution|the following instructions might cause your machine to move.  Be very careful!}}

* type

  G00 X1 Y2

in the serial window and hit enter.  ''Your machine should move a short distance on the X axis and slightly further on the Y axis.''

You can now send any gcode commands that the arduino understands.

== Sending whole files ==

So you've used a demo to make a CNC machine, and now you want to deliver a whole file full of gcode.  

See our sister project, the [[GcodeSender]].

== See Also ==

If you get any errors try [http://www.marginallyclever.com/forum/ our forums] for help.

* [https://www.marginallyclever.com/blog/2014/03/how-to-improve-the-2-axis-cnc-gcode-interpreter-to-understand-arcs/ Understanding arcs]
* [https://www.marginallyclever.com/blog/2013/09/how-to-build-a-4-axis-cnc-gcode-interpreter-for-arduino/ Explaining 4-axis code]
* [https://www.marginallyclever.com/blog/2013/08/how-to-build-an-2-axis-arduino-cnc-gcode-interpreter/ Explaining 2-axis code]
