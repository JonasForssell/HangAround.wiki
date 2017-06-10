To make the steppers work with the RAMPS board drivers, they need to be converted to BiPolar format.

This can be done by using a small needle or a knife to press the back side of each connector in order to be able to pull them out from the contact housing.

They should then be rearranged in the order: Pink, Orange, Yeallo, Blue and finally Red.

When connecting to the Ramps board, make sure to not connect the red line. This should be left unconnected.

[Connections to the Ramps Board](https://www.facebook.com/photo.php?fbid=855340264616243&set=gm.213220725854761&type=3&theater)

The steppers are connected as follows:

A, B and C motor to the X, Y and Z connections.

The D-motor (the one drivning the big spool) should be connected to E1 (Extruder 1)

Extruder 0 (E0) should be connected to the two steppers driving the extruder. These should be connected in parallell so you need to design and make a y-split connection or similar.
