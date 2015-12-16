# Cyborg Unplug _Little Snipper_ code and UI overview

This page will grow, for now just some screenshots

## Home screen / modes

The home screen is divided into modes, each of which are outlined below

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/home.jpg)

### _encrypt_ - Virtual Private Networking

Load in an OpenVPN file (ends with _.ovpn_), provide authentication as required, and all clients of Little Snipper will be tunneled through 
that VPN. No need for installing apps on laptops, phones.

Alternatively, choose to use the Cyborg Unplug VPN server, which will route all traffic through Germany and provide OpenVPN 'sheathing' for extra stealth; an SSL tunnel layer on port 443 which hides the VPN traffic from Deep Packet Inspection. This may be useful in hostile or non _net neutral_ environments where VPN traffic is being blocked.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt1.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt2.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt3.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt4.jpg)