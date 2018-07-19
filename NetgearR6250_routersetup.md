## Netgear R6250 router setup

This is the router I have in my own personly setup, and in this section I will try to explain what I did for setting up the router for 6lowpan enabled nodes.

I wanted the sensors to genrate their ip-adress from
For now its just a screenshot :-)


interface br0
{
   AdvSendAdvert on;
   prefix fd81:3daa:fb4a:f7ae::/64
   {
                AdvOnLink on;
                AdvAutonomous on;
   };
};


I used [this](http://simpledns.com/private-ipv6.aspx) unique private IPv6 address range generator

![screenshot1](./img/IPv6_Netgear_R6250_setup/IP6_setup.png)
