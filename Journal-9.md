**Networking Overview**
A network as it relates to computers is multiple devices that are capable of communicating with each other and sharing resources. Networks allow computer users to share files, communicate with emails, share a printer, modem or scanner, browse the Internet, and access applications and files. Networks can be divided into a few major categories, based on their size and the type of network.
* Personal area network (PAN) - Personal devices that can communicate in close proximity with a wired or wireless network.
* Local area network (LAN) - A group of devices that are able to share resources in the same area.
* Metropolitan area network (MAN) - As connectivity between sites that are at least in the same city, a MAN connects multiple LANs.
* Wide area network (WAN) - Connectivity between LANs on a larger geographic scale.
* Wireless LAN (WLAN) - A wireless network that consists of an access point and some wireless devices.
* Wireless WAN (WWAN) - Wireless connectivity for a larger geographic area, using a mix of technologies.
* Wireless mesh network (WMN) - Wireless connectivity that is especially good in emergency situations since WMNs do not require traditional access points and pass data between peer radio devices.

**Network Topologies**
Physical network topology is how a network is wired up. There are several network topologies:
![](https://www.dnsstuff.com/wp-content/uploads/2019/08/network-topology-types.png)
The most common type of LAN is Ethernet. Ethernet uses the star topology. Each network device connects to a central device, typically something like a hub or a switch. Both the hub and the switch contain multiple RJ-45 network jacks. The switch is more intelligent than the hub, as it takes a look at each data frame that comes through the switch. The hub cannot do that. When a hub is used, collisions may occur because two devices can place data on the network at once. Every device has to delay in sending data for a little time, so transmissions can reoccur. It’s an inefficient use of bandwidth for the hub, but the switch eliminates collisions and is a better network device to use.

Star topologies are easy to troubleshoot because if one network device goes down, then the problem is clearly in the device, cable, or port on the hub/switch. If several network devices go down, the device that connects them together, being the hub/switch, is likely the source of the problem.

**The OSI Model**
The OSI model is a model for network communications developed by the International Organization for Standardization. The model divides networking into different layers so that it is easier to understand and teach it. The layers of the OSI model (starting from the top and going down) are application, presentation, session, transport, network, data link, and physical. Each layer of the OSI model uses the layer below it, except for the physical layer which is at the bottom. Therefore, each layer provides functions for the layer above it. Each layer of the OSI adds information to the data being sent through the network. Sometimes, this information is known as a header. When the receiving computer receives that data, each layer removes the header information. Information at the physical layer is normally referred to as “bits,” information at the data link layer is normally referred to as “frames,” and information at the network later is normally referred to as “packets.”
* Application - Provides network services (file, print, and messaging) to any software application running on the network. Firewalls operate at this layer.
* Presentation - Translates data from one character set to another character set.
* Session - Manages communication and synchronization between network devices.
* Transport - Provides mechanisms for how data is sent, such as reliability and error correction.
* Provides the path selection between two networks. Routers reside at the network layer, sending data toward the destination network. Multilayer switches can operate at this layer.
* Data link - Changes bits into frames. Can provide error control. A MAC address is at this layer, as well as layer 2 switches.
* Physical - Defines how bits are transferred and received. Defines the network media, voltage levels, and connectors. Hubs, cables, and NICs operate at this level.

**The TCP/IP Model**
A protocol suite is a group of protocols that are designed to work together. TCP/IP is the protocol suite used in networks today, as the most common network protocol and also the one needed to access the Internet. The TCP/IP model has only four layers, in contrast to the OSI model which has seven, but the same rules of interdependence apply.
* Application - TCP/IP-based application layer protocols format data that is specific for the purpose. It’s equivalent to the application, presentation, and session layers of the OSI model.
* Transport - Transport layer protocols add port numbers in the header, so that the computer is able to identify which applications are sending in the data. Once data returns, this port number lets the computer determine which window on the screen it will place the data into.
* Internet - A.K.A. the internetwork later. IP is the most common internet layer protocol. IP adds a source and destination IP address to give the source and destination network devices a completely unique identifier. The IP addresses are unique 32-bit or 64-bit numbers assigned to a NIC.

**Network Addressing**
Network adapters normally have two types of addresses assigned to them: a MAC address and an IP address. A MAC address is a 48-bit unique number that is burned into a chip located on an NIC and represented in hexadecimal format. A MAC address is unique for each computer on the network. However, the MAC address has no scheme to it except that the first 24 bits represent the manufacturer. The MAC address is known as a Layer 2 address or a physical address.
IPv6 addresses are 128-bit addresses shown in hexadecimal format. They are used by corporate devices and some Internet service provider. Computers today have both an IPv4 address and an IPv6 one, and more conversions from IPv4 to IPv6 are coming soon.
One IPv6 address assigned to a NIC is a link-local address, which is used to communicate on a particular network. This address can’t be used to communicate with devices on other networks. It can be manually assigned or automatically assigned.

**More IPv4 Addressing**
An IP address is broken down into two main parts: the network number, and the host number. The network number is the part of an IP address that represents which network the computer is on, and it is shared by computers on the same network. The host address, however, represents the specific computer on the network, and all computers on the same network have unique host numbers.
IPv4 numbers are divided into one of three classes depending on their first octet. Class A uses 0 to 127, Class B uses 128 to 191, and Class C uses 192 to 223. The number of bits that represent the network number and the host number depends on the class of the IP address. With Class A, the first 8 bits represent the network portion, and the remaining 24 bits represent the host number. With Class B, the first 16 bits represent the network portion, and the last 16 bits represent the host number. Finally, with Class C, the first 24 bits represent the network portion and the last 8 bits represent the host number.

**Network Troubleshooting**
One of the first steps in troubleshooting a network is to determine how many of its devices are affected. For example, if just one computer can’t communicate across a network, it is to be handled differently than if multiple computers on a network can’t communicate. If a network port is suspect, you can try another cable or use a loopback plug to test that port. Checking the network’s response is one of the easiest ways to determine how many devices are having trouble. This can be done with the “ping” command. This command can be used to check the connectivity around the network if no connectivity or intermittent connectivity is suspected.
Local connectivity describes devices on the same network, including the default gateway. If a network device can ping other devices on the same network as well as the default gateway, the network device (and its components and basic settings) is configured correctly.

**Guiding Questions**
_How would you classify Champlain's network (for example, is it a PAN, LAN, or WAN)? Justify your answer._
I would call Champlain’s network a wireless MAN (metropolitan area network). For one thing, Champlain’s network of school-owned computers on campus are all in the same vicinity of the campus, but they are not all in the same buildings. The reading itself also suggests that college campuses can be examples of a MAN.

_Between the OSI and TCP/IP Model, which one seems more useful for describing networks? Justify your answer._
I think that the OSI model is simpler, because the main difference between the OSI model and the TCP/IP model is that the TCP/IP model’s application layer is basically a combination of OSI’s application, presentation, and session layers. Trying to explain everything the TCP/IP application layer is - without going through those top three layers of the OSI model first, like the reading did - would be much harder for others to understand.

_Suppose a colleague came to you and said that they could not connect to a website. How might you use some or all of the network tools from this chapter to diagnose the problem?_
For this, I might first try using the ping command in the console to see which systems in the network were experiencing difficulties. Then I might focus my efforts on fixing whichever systems are having problems according to the ping test. This may mean that some basic settings would have to be reconfigured.
