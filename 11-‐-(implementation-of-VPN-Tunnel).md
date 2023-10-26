### note: all the pcapng files captured during this experiment is attached below and the code is also attached for any future reference please do refer the documents

# VPN Tunnelling

### Below are the machine-to-IP mappings used for this lab:

![Screenshot from 2023-10-26 16-15-13](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8ec9f657-0eb1-47e9-81db-aa0e60e3eedd)


***

# Task 1: Network Setup
We will first set up the network for the gateway, followed by Host V then Host U. After which, we will test that the network behaviour is in line with what is suggested for the lab.
For the Gateway, set up a additional network adapter. Before booting up the VM, navigate to the Network panel by selecting the right machine, followed by Settings and then Network . Navigate to Adapter 2 , check the box for “Enable Network Adapter”, and fill in the following fields as according to the image below:
1. Attached to
2. Name
3. Promiscuous Mode

![pic 1](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d73ee905-b3ae-47d0-b7b9-b214bffd6179)

## HOST U after configuring the ip address
![Screenshot from 2023-10-23 19-25-58](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d01a35fb-c905-44f7-8c6f-4120e960285a)

## Gateway after configuring the ipaddress
![Screenshot from 2023-10-23 19-26-26](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/87ecf354-de03-4817-a26a-e7ffe029213e)
![Screenshot from 2023-10-23 19-26-06](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9593c0e8-c4ce-479c-b8d1-7c194cdd0c33)

## HOST V after configuring ip address
![Screenshot from 2023-10-23 19-25-26](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/e6f1b921-bd35-4a46-973a-d3d2c96aed1f)

checked and configured according to the diagram and tested using ping command in all the system and was also working clean without any issue


***

# Task 2: Create and Configure TUN Interface
 
## Task 2.a: Name of the Interface

import fcntl
import struct
import os
import time
from scapy.all import *
TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack(’16sH’, b’tun%d’, IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode(’UTF-8’)[:16].strip("\x00")
print("Interface Name: {}".format(ifname))
while True:
time.sleep(10)
