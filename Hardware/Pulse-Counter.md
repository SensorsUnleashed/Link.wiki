The pulse counting board consist only of a single devices - the counter module.

A casing has been made in freecad ready for 3d printing.

*Image of the pulse sensing board.*

![Image of pulse counting module](./img/Hardware/Pulsecounter-pcb-1.JPG)

The board has been made to fit the [Optical Utility Meter LED Pulse Sensor](https://shop.openenergymonitor.com/optical-utility-meter-led-pulse-sensor), but any sensor that pulses with 0-5V can be used.
The input is fed directly to a counter input on the MCU.

### Events:
Above event:
  - Counter value is greater than or equal to the setpoint.

Below event:
  - Counter value is less than or equal to the setpoint.

Change event:
  - When the counter has counted setpoint counts. If the setpoint is e.g. 200, it will emit the event for every 200 count.

### Actions
*For now the pulse sensor does not have any actions, but I consider addind a reset-start and reset-stop action.*

## Casing
*A couple of images of the module properly cased.*
![Image of pulse counting module](./img/Hardware/Pulsecounter-box_1.jpg)
![Image of pulse counting module](./img/Hardware/Pulsecounter-box_2.jpg)
