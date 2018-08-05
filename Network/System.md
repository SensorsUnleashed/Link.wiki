The radio network is IEEE 802.15.4 based. A lot of vendors create chips which is conforming to the IEEE 802.15.4 standard, including Texas Instruments which for now is the preferred choice. The chips are decently priced, and can be setup to consume a lot less power that if we have had chosen regular wifi.

One of the demand for Sensors Unleashed, was to use open standards. The most famous use of the 802.15.4 radios is from the Zigbee network but because this is not free and open it was ruled out. Google has made another competitor named Thread, which is free to use but requires a payed membership and this does not favour cooperation in open source communities.

Fortunatly [Contiki-ng](https://github.com/contiki-ng/contiki-ng/wiki) comes to our rescue.

The Contiki-ng OS is an operating system in active development and have some very competent members of the development teams. Some are Indie developers, but some are also assigned to universities and uses the OS as foundation for research in wireless technologies.

Contiki-ng together with the 802.15.4 radio gives us the very best in terms of performance, low power, well written code and bleeding edge technologies.

Contiki-ng can be setup in a viarity of ways. In the following chapters I will try to explain how Sensors Unleashed is setup to use it.

# Network
![6LowPan Principle](./img/Network/6LowPan_mesh.jpg)

Sensors Unleashed uses IPv6 over Low-Power Wireless Personal Area Networks or [6LowPan](https://en.wikipedia.org/wiki/6LoWPAN) as its basic communication form.
There is a lot of information on the internet for indept reading of how the 6LowPan network works, but the above illustration explains nicely how it is done.

## 6LowPan Network
Contiki-ng is setup to use the [RPL Lite](https://github.com/contiki-ng/contiki-ng/wiki/Documentation:-RPL#rpl-lite).

Each node has a link local IP6 address which is formed by using the device mac address. A link local address can be used to communicate directly between two nodes. When using the Link Local no routing will be done, in which case the two nodes need to be within reach.

The Link Local address will also be used by the RPL-lite during power up. Each node will together with the remaining nodes in the network determine the best route to the Root node (In this case the border router) and each node will at the end have exactly one parent. When the network is build each node will have a global IP6 address.

If a node want to communicate with another node using RPL-lite, it will send the message to its parent, which again will pass it on to its parent. This will continue until the right receiver has been reached, or when it hits the root node. The root node is the only node that knows everything about the network, and it will now add the routing information to the message and pass it on to the right node in tree. This node will read the route and pass it on through the network till the right receiver has been reached.

If a node sends a message to a node or computer outside the network, eventually the message will reach the root. In this case the root knows its not one of the nodes and passes it out on the regular internet through the border router.

## Border router
A cool thing about using IP6 and RPL is that now that each and every node has a global IP6 address, any computer can communicate directly with the nodes through the border router using standard tools already part of a modern operating system like Windows, Linux or MacOS. Because IP6 addresses are global, the computer can be all around the world. This also means that you can pair a button in your summerhouse with a light bulb in your living room without having to go through a 3.party cloud.
