# 2/26/24

IPs cannot be all 0s or all 1s
all 0s is the network itself
all 1s is the broadcast

IP 10.24.36.2 / 12
11111111.11110000.00000000.00000000

IP 10.24.36.2 /23
11111111.11111111.11111110.00000000

255.255.255.192 has /26

255.255.255.252 has /30 - network with only space for 2 devices, perfect for connecting routers

network.subnet.host


# 3/4/24

Mid term review notes

the exam will ask to use the console and use packet tracer

layer 5 is session

remember to go over layer notes

The OUI of a mac address is the first six numbers when looking at hexadecimal

ARP is a broadcast

Remember to check what IP addresses are and are not valid

remember the private address ranges 

127.0.0.0 - local/loopback

192.168.0.o

172.16-31.0.

10.0.0.0

/16 means the first 16 bits are the network ID

netmask to / is important to know

/16 -> 255.255.0.0

given an address like 129.170.34.0 /23 

 - first 23 bits cannot change

 - to change one network into two equal parts, go UP by 1 slash /23 -> /24

To translate from one ip to another it is Network Address Translation 

Last question will be giving a scenario

# 3/18/24

Routers

Routers transfer packets between networks

No routers would be like having no post offices

networks between routers need to have their own subnetwork

routers only know about the directly connected systems

when they get a ping that the router doesn't know about, it tells the asking system that it doesn't know anything about the destination

computers cannot ping systems on a different router

Routing is layer three

to tell a router that new networks exists, router 2 needs to tell router 1 that router 2 has holds those new networks - it tells router 1, send pings to network 4 and 5 to router 2

routing tables needs
* Network address
* Subnet mask
* Next hop - IP address of a neighboring router it can send the packet to (Where do I send it next)
* The interface - which port is it on
* (not needed) Hops 
backbone switch is meant for routers - usually uses fiber optic

Static route - any packets for net 3 and 4, send over net 5

routing table at least needs to know about each network

# 3/21/24

Cisco IOS

Cisco Internetworking Operating System

not Apple

Now used in most Cisco Switches and Routers

Some Cisco security appliances use a Linux-derived OS

CIOS config is basically a big text file

entering a config command is just editing that file

there are two versions of the file

* Startup-config - last version that was saved
* Running-config - current version running in memory

REMEMBER TO COPY RUN START

Command modes have different "levels" of command

* User EXEC Mode - Router> - Basic monitoring and status commands
* Privileged EXEC Mode - Router# - Administrative Access
* Global Config Mode - Router(config)# - Device-wide config settings
* Interface Config Mode - Router(config-if)#

Cisco IOS can autofill if there is no other similar commands that share the beginning letters

USEFUL TIPS

Up arrow Displays the last entered commands

? will show all of the options that can be typed at the current command

TAB will autocomplete

while in config mode, to run a privileged mode command write 'do' in front of the command

if one makes a mistake, to get something out of a config file they need to write 'no' (thing)

* for example while in interface config mode, write "no ip address 10.10.10.10 255.255.255.255"

ip route 192.168.10.0 255.255.255.0 10.10.10.2
If I see a route for 192.168.10.0, send it to 10.10.10.2

do show ip route

# 4/1/24

Physically setting up a network vs virtually

VLANs - Virtual Local Area Networks

building with 3 stories

workers from teams are spread out from floor to floor

for security, they need to have their own subnet

traditional switches are on the same layer 2 network (same broadcast domain)

We make a switch be turned into 3 virtual switches

a VLAN is a group of one or more devices act 

virtualization works across switches

each switch is divided into three VLANs that span across switches

broadcast domains are **NOT** limited to a single piece of hardware

broadcast domains _are_ limited by router

switches are often configured for VLAN

A cord that connects two switches to each other is called a trunk cable.

trunk cords allow us to specify what VLANs to include when talking between switches.

traffic **CANNOT** travel between VLANs unless there is a router connecting them

Trunk ports tag the packets with the VLAN id

4/4/24

In class today, we are building the Packet Tracer lab 11-1 in physical form  

setting up the first floor switch
 - go into VLAN config and add engeneering, marketing and accounting
 - designate ports to the VLANS
    - interface range Gigabit 2/0/6-10
    - switchport mode access
    - switchport access vlan 20
 - add trunk port
    - switchport trunk encapulation type dotiq
    - switchport mode trunk
 - save to the startup config

by using subinterfaces we can use one trunk line to connect our three networks to a router


 - interface fasteather 0/0.20
 - encapsulation dotiq 20
 - ip address 192.168.20.1

4/11/24
Wireless Networking

A typical computer network uses twisted pair and fiber optic cable to interconnect the LANs. Another media competing for use in higher data-rate LANs is wireless, based on the IEEE 802.11 wireless standared

advantage of wireless
* increased mobility
* easier expansion
* instillation speed and simplicity
* cost effective

Historically, it is slower
possible security risk

IEEE 802.11 is the standard that defines how the 0s and 1s goes through the air along with layer 2 collision processing
There are for common physical layer technologies used in 802.11
* DSS - Direct Sequence Spread Spectrum
    * 802.11 b
* FHSS - Frequency Hopping spread spectrum
* OFDM - Orthogonal Frequency Division Multiplexing
    * 802.11a/g/n
* Infrared

standards differentiators are like cars - different proposes 

there are new naming connections where 802.11 n -> Wi-Fi 4 802.11 ax -> WI-FI 6

How does a wireless access point establish 
 * authentication 
 * association 
 * Data delivery

Access Point is the transceiver that connects the wireless network and connects it to the wired connection

SSID - WI-FI name - Service Set Identifier
 * ssids used to identify what wireless data is allowed on a network

SSID are like VLANs for Wireless LANS 

Wifi channels operate at the 2.4 GHz frequency of spectrum

although there are 11 channels, due to interference we only really use 1, 6, and 11.

5 GHz goes from 5170 MHz to 5815 MHz 

you can adjust the power of access points to change the size of the accessible area

WI-FI security - Wi-Fi Protected Access (WPA2)
 * Provide Authentication
 * Encryption

Any amount of password is encryption

WPA2 Authentication:

Pre-Shared Key (PSK): Password set for the SSID - Café style

Enterprise: Integrated with an organization directory

Fat AP - direct control 

Thin AP - Controller Based

Cluster - AP connect to  each other over the network

controller less

Dynamic Host Configuration Protocol

4/15/24

DHCP automatically gives an IP address to a connecting device

1. device attempts to find a DHCP server
2. Server offers an IP to the client
3. The client asks if it can use that IP
4. As long as the IP has not been talked that it is taken by another device, the server assigns it to the client

DHCP IP addresses are given out for a specific number of days which can be renewed

DHCP keeps track of what IPs are in use

VLANS are layer 2 - can be only done through switches

4/22/24
Troubleshooting Methodologies

stages
 1. recognize problem
 2. Gather information - hey this computer isn't turning on
 3. Analyze information - what does this mean?
 4. Eliminating possible causes - since this is working, it cannot be x
 5. Formulating a hypothesis - did the X break?
 6. Testing the hypothesis - testing the most likely fix
 7. Seeing if that worked - if not repeat

In those situations it is important to stop, tell the others to stop yelling and let me fix this, take a notepad, write down what is happening and how I might get through the process to get to the answer.


**Top down approach** - start at the highest OSI layer and go down from there - can it connect to other pages on the server

**Bottom up approach** - start at the bottom of the OSI layer and go up from there - cable good? can I ping the router? can I connect to the proper port?

**Divide and Conquer** - can the web server ping the router, can the client ping the router

**Follow the Path** - a variation on D&C, can I ping router 1, router 2, router 3, 

**Spot the Differences** - look at the configs of software, hardware, etc. - compare working system configurations with the not working one

**Move the problem approach** - swap components and observe, does the problem stay or move? - try a different cable, port, connecter, connecting to server through a different ISP

NO ONE APPROACH WILL WORK IN EVERY SITUATION

if you state it doesn't work, YOU WILL BE TOLD what have you done to troubleshoot it

4/25/24

Network Defense and Intrusion Prevention

Three phases of a cyber attack

 1. Research / recon - what are the ips, networks, who does what, who is on the network, what services are on the network, etc

 2. Identify vulnerabilities - authentication that's password only, third-parties used to host, physical access  

 3. exploit vulnerabilities - not always necessary when threatening, should be done when pointing out risks

 4. hide tracks / share work

penetration tests are now required by law 

Now thinking from a network perspective

 1. Recon - using simple methods we can
    * look at ICANN domain regestrations using tools such as https://net.educause.edu/whois.htm?cra=1
    * Open Source Intelligence {OSIN} 
    * IANA 
    * Access Control, Firewalls, Intrusion Detection, Intrusion Prevention
    * Network Defense techniques - use routers and
    * If you want an invulnerable network, use only wired without connecting to the internet
    * Border Router - create rules to control which networks can communicate
    * drop private addresses and incoming local networks - if they are local then they cannot be incoming from outside the network
    * using private addresses can have be beneficial due to how the router translates the outgoing ips
    * Establish outbound rules

Basic firewalls are a Layer 4 Firewall - using ports and ips

Newer firewalls are Layer 7 and do full packet assessment
 * IDS - Intrusion Detection System - Monitor network traffic for patters that look like a cyber attack, generate alerts
 * IPS - Intrusion Prevention System - IDS + Layer 7 Firewall

Signature-based IPS - 
Reputation-based IPS - maintains a list of bad ips and domain names
Anomaly-based IPS - Inspects "traffic flows" - can detect anomalous activity - STELTH WATCH pelo alto 

D-DOS methods

 * Resource Exhaustion
 * Bandwidth Exhaustion

 * Spoofing attacks - if you spoof the source of a packet
 * Amplification - asking a small question that generates a large answer

NTP - Network time protocol - used to check into the networks atomic clock

AMP Attack Prevention
 - cloud fare and other companies are doing D-DOS upstream

network adapters read the MAC addresses of inbound packets