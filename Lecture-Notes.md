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