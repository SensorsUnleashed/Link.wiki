# Description
The relay board consist of two devices. A mains detector and a relay output.

Two kind of casings has been made in freecad ready for 3d printing. A box for placing it on a surface, and one that can be ceiling mounted.

Below: Images of the relay board mounted on my ceiling. (It needs the hat of course).

![Image of relayboard mounted on the ceiling 1](./img/Hardware/Relayboard-ceiling1.jpg)

![Image of relayboard mounted on the ceiling 2](./img/Hardware/Relayboard-ceiling2.jpg)


## Mainsdetector
The mainsdetector input can input mains and detect if its on or off.

The mainsdetector uses a counter input and a timer. When mains is applied the counter will count every 10ms (60Hz) or 20ms(50Hz). For every count event the timer will be restarted. If the timer reaches 105ms it times out, and signals that the mains power is lost.

### Events:
Above event:
  - Mains is detected

Below event:
  - Mains is lost

Change event:
  - Mains has changed


### Actions
*For now the mains detector has no actions.*

## Relay output
The relay output is for anything that needs to be switched. The relay is a "Single Pole Dual Throw" (SPDT) kind of relay.

The relay uses a simple digital output pin to toggle the relay on and off. In the future we will use the mainsdetect input to detect zero crossing to help prevent tear and wear on the relay terminals.

### Events
Above event:
  - Relay coil is ON

Below event:
  - Relay coil is OFF

Change event:
  - Relay coil has changed

### Actions
Set On:
Energize the relay coil.

Set Off:
De-energize the relay coil.

Toggle:
Change the energization state of the relay coil.
