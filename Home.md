Welcome to the Sensors Unleashed Link wiki!

This entire wiki is not at all finished, but if there is anything in particular that needs to be specified, please don't hesitate asking me directly.

# The basics

The Sensors Unleashed project work with two concept types: Nodes and devices.

A node is a physically hardware devices where as a device is always part of a node. This means that a node can contain any number of devices like a timer module, counter module, a relay module etc.

## Events

*Events are  emitted from a device when it senses a change that fits its criteria.*

A device can post 3 types of events:
  * Above
  * Below
  * Change

An event can be disabled, in which case the event doesn't get posted.

Its the designer of the device that decides what trigger any of these events. A temperature sensor e.g. could be made to post an Above event when temperature is rising above a setpoint and a Below event when temperature is falling below another setpoint. The Change event could be set to be posted when changes in temperature is more than its setpoint.

Example setup:
  Above event = 16C
  Below event = 10C
  Change event = 1C

The temperature device will emit Above event when temperature is rising and crosses the 16C line. The Below event when temperature is falling and crosses the 10C line. The change event when temperature changes 1C.

## Actions

*An action is something that makes the device perform a task*

Every device can have as many actions as the designer wants it to have. A relay device could e.g. have a Toggle, On and Off action. The Toggle action would change its state. The On action will close the relay and the Off action release it again.

## Virtual devices

*A virtual device is a device that will live only in software*

Some times it would be nice to add more complexity to a pairing setup. It could be Timers, Counters, Gates etc. A Timer for instance will post its above event when it run for to its Above setpoint time. It has actions to stop, start and reset-stop, reset-start.

The next chapter will show how it could be used.

## Pairing
*Pairing is the process of linking a device event to a device action*

Two devices that needs pairing does not have to be in separate nodes. It could be another device in the same node, it self or a device in another node in the network.

Pairing devices together is done from the setup Tool.
From the previous example we had a temperature sensor, a timer and a relay. These could be paired as:

Pairing 1: Temperature below event (10C) -> Relay On action  
Pairing 2: Relay above event (On) -> Timer Start action  
Pairing 3: Timer above event (2h) -> Relay off action  
Pairing 4: Relay below event (off) -> Timer reset-off action  
Pairing 5: Temperature above event (16C) -> Relay off action  


This simple setup will enable us to turn on a heating element in our shed when temperature goes below 10C, of again when it is above 16C or when the heater has been running for more than 2 hours. The setup can be further expanded to whatever is needed, only limiting factor is your imagination and the devices available.

The kind of devices inside a node and its capabilities are all published to the setup Tool when requested. From here the limits for when to emit events and testing the setup can be done.
