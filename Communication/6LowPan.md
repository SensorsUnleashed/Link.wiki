![6LowPan Principle](./img/Communication/6LowPan_mesh.jpg)

There is a lot of information on the internet for indept reading of how the 6LowPan network works.


Sensors Unleashed uses the [Contiki-ng OS](https://github.com/contiki-ng/contiki-ng/wiki). This is an operating system in active development, and have some very competent members of the development teams. Many of the members are assigned to universities and uses the OS as foundation for research into wireless technologies.

Sensors Unleashed uses the Contiki-ng IP6 stack, which has been designed and developed to cope with lossy and low power network.

Sensors Unleashed uses UDP, that by nature is unrealiable. To keep communication reliable we rely on the CoAP protocols ACK capability whenever needed. This lowers the memory footprint and the complexity of the code. If a sensor transmits temperatures once every 5 minute, it doesn't matter if a message is lost once in a while, but if we need to upgrade the firmware in a node, we need the ACK. By using the CoAP protocol layer to do the error handling, we are in full control.

Below the IP6 stack is a Routing Protocol Layer. Sensors Unleashed uses the [RPL Lite](https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-RPL) which is where all the mesh handling is done.
