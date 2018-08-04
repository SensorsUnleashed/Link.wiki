The radio network is IEEE 802.15.4 based. A lot of vendors create chips with the conforming to IEEE 802.15.4, including Texas Instruments which for now, is the preferred choice. The chips are decent priced, and can be setup to consume a lot less power that if we had chosen regular wifi.

One of the demand for Sensors Unleashed, was to use open standards. The most famous use of the 802.15.4 radios is by the Zigbee network, but because this is not free and open it was ruled out. Google has made another competitor named Thread, which is free to use but requires a payed membership and this does not favour cooperation in open source communities. Fortunatly Contiki-ng comes to our rescue.

The [Contiki-ng OS](https://github.com/contiki-ng/contiki-ng/wiki) is an operating system in active development and have some very competent members of the development teams. Many of the members are assigned to universities and uses the OS as foundation for research in wireless technologies.

![6LowPan Principle](./img/Communication/6LowPan_mesh.jpg)

Sensors Unleashed uses IPv6 over Low-Power Wireless Personal Area Networks or [6LowPan](https://en.wikipedia.org/wiki/6LoWPAN) as its basic communication form.
There is a lot of information on the internet for indept reading of how the 6LowPan network works, but

# Contiki-ng

Sensors Unleashed uses the Contiki-ng IP6 stack, which has been designed and developed to cope with lossy and low power network.

Contiki can be setup in a viarity of setups.

## UDP
UDP is by nature unrealiable, but its dead simple. You send a message and hope for the best - there is no native acknowledge on a package. This saves power, because the receiver does not need to send back that it received the message.
Instead to keep it reliable we rely on the CoAP protocols which has its own way of ACK'ing a message whenever needed.
UDP also uses a lot less code space and therefore lowers the memory footprint and the complexity of the source.

If a sensor transmits temperatures once every 5 minute, it doesn't matter if a message is lost once in a while, but if we need to upgrade the firmware in a node, we need to know that a message was received in which case we demand the ACK. By using the CoAP protocol layer to do the error handling, we are in full control.

## RPL Lite
Below the IP6 stack is a Routing Protocol Layer. Contiki uses the [RPL Lite](https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-RPL) which is where all the mesh handling is done. It uses a non-stoarge form of routing, which means that a node only knows about its parent. When a message is send from one node to another, it will send the message to its parent, which will forward the message all the way to the intented receiver. If it does not reach the intented reciever it will at some point meet the root node. The root is the node that builds, maintains and know all about the network. It will add the route to the header of the message and forward the message through the right nodes. Its as simple as that :-)
