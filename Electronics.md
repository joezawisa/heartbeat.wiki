# Circuit Diagram
(Image)
<br>
This diagram depicts the electrical connections that make up the machine's circuit.

## Arduino
![Arduino Uno](https://store-cdn.arduino.cc/usa/catalog/product/cache/1/image/520x330/604a3538c15e081937dbfbd20aa60aad/a/0/a000066_featured_4.jpg)
<br>
The brain of this machine is an [Arduino Uno](https://www.arduino.cc/en/Guide/ArduinoUno). The easiest way to use it is with the [Arduino IDE](https://www.arduino.cc/en/main/software).

## Motor
![Stepper Motor](https://www.linengineering.com/wp-content/uploads/2015/07/E5718_High_Accuracy_Stepper_Motor-Copy.jpg)
<br>
The code in this project is written to control a bipolar stepper motor. Motor [5718M-05E-04](http://www.alltronics.com/mas_assets/acrobat/28M008.pdf) by [Lin Engineering](https://www.linengineering.com/) can be wired in a bipolar configuration.

### Stepper Motors
What's a stepper motor, you ask? Essentially, it's a magnet in the middle with a bunch of electromagnets surrounding it.

![Inside of a stepper motor](https://homemade-circuits.com/wp-content/uploads/2016/12/676_The2Binside2Bof2Ba2Bbipolar2Bstepper2Bmotor.jpg)
<br>
When these electromagnets are energized in the right sequence, it makes the motor spin!

### Bipolar Configuration
Why do we use a bipolar configuration? Being able to reverse the direction of current through the coils means that we can use all the coils all the time. This means the machine is more powerful and more likely to work.