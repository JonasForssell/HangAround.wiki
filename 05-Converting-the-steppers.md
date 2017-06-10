To make the steppers work with the RAMPS board drivers, they need to be converted to BiPolar format.

This can be done by using a small needle or a knife to press the back side of each connector in order to be able to pull them out from the contact housing.

They should then be rearranged in the order: Pink, Orange, Yellow, Blue and finally Red.

In case there is no color marking on the cables, measure the resistance between each two connections to figure out which ones are connected. The Pink and Orange should be connected. The yellow and Blue should be the second connection. The Red are connected to all of them.



[Here](http://www.jangeox.be/2013/10/change-unipolar-28byj-48-to-bipolar.html) is a good description on how to convert to bipolar stepper, but you do not need to open the back and cut the circuit board. It is enough to rearrange the connections because we will be running at full step mode on the drivers.

When connecting to the Ramps board, make sure to not connect the red line. This should be left unconnected.

[Connections to the Ramps Board](https://www.facebook.com/photo.php?fbid=855340264616243&set=gm.213220725854761&type=3&theater)

The steppers are connected as follows:

A, B and C motor to the X, Y and Z connections.

The D-motor (the one drivning the big spool) should be connected to E1 (Extruder 1)

Extruder 0 (E0) should be connected to the two steppers driving the extruder. These should be connected in parallell so you need to design and make a y-split connection or similar.
