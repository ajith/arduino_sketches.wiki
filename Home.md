# Using Arduino to power a Vesak Lantern
This repository started as a way to stash the sketches I wrote to power a large [Vesak lantern](https://www.timeout.com/sri-lanka/art-culture/how-to-make-a-vesak-lantern). The original project is not off the table yet (a really large and sophisticated lantern) but a group of us decided to do a smaller scale lantern at a whim and made that within a week. This page documents the electrical circuits and what we learned on the way.

The code and the designs are free and open for anyone willing to recreate this.

## Circuit setup
The circuit was set up with a single Arduino Nano and 3 DC-DC Buck converters. One converter fed the power to the Arduino while the other two split their supply to the strips. There were provisions for 6 LED strips.

Following is a shorthand diagram of this setup
![Circuit Diagram](https://user-images.githubusercontent.com/44736/58233728-af359e00-7cf1-11e9-872d-4b0ab5deb8b4.png)

## Running multiple strips
From the getgo, it was intended that a single controller will run multiple strips, the same pattern.

Sadly it was not very clear whether this was possible. Some literature suggested that you cannot use multiple PWM pins at once due to Arduinos hardware limitations. See [here](https://forum.arduino.cc/index.php?topic=289698.0) for such an example.

However, the Arduino library page [talks about being able to declare multi-pin PWM](https://learn.adafruit.com/adafruit-neopixel-uberguide?view=all#faq-36). After some trial and error, the following pattern was verified to work.

Something like

```
void multiColorWipe(uint32_t c, uint8_t wait) {
  for(uint16_t i=0; i < PIXELS; i++) {
    for (int count=0;count < STRIP_COUNT;count++) {
     strip[count].setPixelColor(i, c);
   }
   showEffect(wait);
  }
}

// shows effect on all knows strips
void showEffect(uint8_t wait){
   for (int count=0;count < STRIP_COUNT;count++) {
     strip[count].show();
   }
   delay(wait);
}
...
```
See [The full sketch](https://github.com/ajith/arduino_sketches/tree/master/multiple_strips_basic) for more details on how each standard pattern was modified to support the multiple strip use case.

## Power
3 DC-DC buck converters were used as a means of supporting the power requirements of the strips. This was obviously over-engineered (each strip was 15 LEDs and even at the theoretical maximum (60mA per LED), would not exceed 2.7A for 3 strips). The actual current demands were much less, mostly at the 1A range for the entire system (I assume the large discrepancy is caused by the system not activating all the LEDs at full brightness. The actual current demand seems to be around 10 to 15 mA per LED). 

As a result of the buck converters, the input voltage was flexible. We could either use a battery or a power supply of any DC voltage between ~7 to 40V that supplied the required current. The final product used an old laptop charger capable of outputting 3.5A at 19V.

## End Result
The final system was assembled on a wooden board with LED strip connectors
![Finished Board](https://user-images.githubusercontent.com/44736/58234976-b5794980-7cf4-11e9-813c-4d418a29ac15.png)

The final lantern looked great, even with a limited set of light patterns (This link leads to a Youtube video)

[![Finished Vesak Lantern](http://img.youtube.com/vi/1sHcO5bhqOM/0.jpg)](http://www.youtube.com/watch?v=1sHcO5bhqOM "Finished Vesak Lantern")

## Lessons Learned
1. The connectors ([Amazon link](https://smile.amazon.com/gp/product/B00NBSH4CA)) made it much easier to assemble and disassemble the lantern.
1. Having all outputs exactly the same made it much easier to wire. Since the cabling did not have to be plugged into specific outputs, the wiring process was quick and flexible. This also yielded a certain safety aspect since if a PWM pin malfunctioned, it could have been fed from an existing, working PWM pin (Several light strips can be run off the same PWM output).

