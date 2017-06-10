By default, the stepper drivers are designed for much larger steppers.

You need to reduce the current from them so that your small steppers does not overheat.

You need a voltmeter to do this. Measure the voltage between the small potentiometer on the stepper driver and the ground on the arduino or ramps board. Make sure it is around 0.15Volt and not higher.

This apples for all the steppers apart from the extruder. These steppers are connected in parallell which means that the voltage on that driver can be double (0.30 Volt).

In general, run the printer for a little while and be sure to feel with your hand on all steppers to make sure they not overheat. They should be warm but not so hot that you cannot hold your hand there. If they are cold or body temperature they run the risk of losing steps which will ruin your print.

Experiment with a few prints and see. Here is a video to show the principle

[Setting the stepper current](https://www.pololu.com/blog/484/video-setting-the-current-limit-on-pololu-stepper-motor-driver-carriers)

