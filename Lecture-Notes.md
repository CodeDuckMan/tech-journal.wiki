2/26/24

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


3/4/24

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

Last question will be giving a scenerio
