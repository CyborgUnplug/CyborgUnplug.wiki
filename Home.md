# _Little Snipper_ functional overview

Not all the UI code is up here on GitHub yet, and so the screenshots look a little scratchier than they are on the actual RT5350f device shipped.

## Home screen / modes

The home screen is divided into modes, each of which are outlined below. The owner of _Little Snipper_ connects to the wirelessly, with their phone or laptop and browses to **10.10.10.1**. Only WPA2/PSK connections are possible, giving the owner of the device control over who has access to it, and how.

To make the following screenshots an Android smartphone was used.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/home.jpg)


## _detect_ 
### Detect and optionally disconnect wireless surveillance devices

The detection screens allow you to select the devices you'd like detect in your environment.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/detect1.jpg)

The detection part of _Little Snipper_ operates in modes. There are 3 to choose from. _Territorial_ protects specific networks (home, office), where as _All out_ mode disconnects suspect devices in any network context. _Alert_ mode simply sends you an email when it finds a device you've asked to not have around.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/detect2.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/detect3.jpg)

Due to changes in law in the course of development, firmware shipping on the US version does not have the disconnection feature.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/detect5.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/detect6.jpg)

## _encrypt_ 
### Virtual Private Networking

Load in an OpenVPN file (ends with _.ovpn_), provide authentication as required, and all wireless and wired clients of Little Snipper will be tunneled through that VPN. There is no need to install any programs/apps on laptops or phones. 

For example, a classroom of people, office or lab can all simultaneously enjoy the tunnel over the border and to the Internet, merely by wirelessly connecting to _Little Snipper_.

Alternatively, choose to use the Cyborg Unplug VPN server, which will route all traffic through Germany and provide OpenVPN 'sheathing' for extra stealth; an SSL tunnel layer on port 443 which hides the VPN traffic from Deep Packet Inspection. This may be useful in hostile or non _net neutral_ environments where VPN traffic is being blocked.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt1.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt2.jpg)

Once the VPN is up, _Little Snipper_ checks the route and reports it.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/encrypt3.jpg)

## _share_ 
### Share files wirelessly over the encrypted LAN

This feature does away with the need for using services like _DropBox_ in classroom situations, making it quick and easy to privately share files between people. 

Not only is it saner that sending files around the globe when you're all in the same room, it has a significantly lower carbon footprint. More so, it's offline - no Internet connection is required. Just plug in a USB stick and share the files wirelessly, over the LAN. 

No application/program install required.

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/share1.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/share2.jpg)

## _configure_ 
### Personalise and change settings

A few basic dialogues for configuring the WiFi, changing the email address _Little Snipper_ reports to, and so on

![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/configure1.jpg)
![](https://github.com/JulianOliver/CyborgUnplug/blob/master/images/ui/configure2.jpg)