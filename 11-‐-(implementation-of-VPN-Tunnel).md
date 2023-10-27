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

***

# Task 2: Create and Configure TUN Interface
 
## Task 2.a: Name of the Interface

```python
#!/usr/bin/python3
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
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

while True:
    time.sleep(10)


```
the above code create a new TUN interface suz0
ip address | grep suz0
![Screenshot from 2023-10-23 20-00-30](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a310ea32-b514-4c2a-9280-72e3757d9fe0)

***

## Task 2.b: Set up the TUN Interface


```python
#!/usr/bin/python3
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
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

while True:
    time.sleep(10)
    # Your packet processing logic can go here
```

![Screenshot from 2023-10-23 20-04-20](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1f5d3d23-4cb8-40fe-a321-792b8759f19b)

In the first line, UP, LOWER_UP indicates that the suz0 tunnel interface is enabled,and the device is connected to the network.    
The last line indicates that the IP address subnet 192.168.53.99/24 was assigned tothe tun interface.

***

## Task 2.c: Read from the TUN Interface

```python
#!/usr/bin/python3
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
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

while True:
    try:
        # Get a packet from the tun interface
        packet = os.read(tun, 2048)
        
        # Process the packet using Scapy
        ip = IP(packet)
        
        # Add your packet processing logic here
        print(ip.summary())
    
    except Exception as e:
        print(f"Error processing packet: {e}")
    
    time.sleep(1)  # Adjust the sleep time as needed
```

Please run the revised suz2c.py program on Host U, configure the TUN interface accordingly, and then conduct the following experiments. Please describe your
observations:    
=> On Host U, ping a host in the 192.168.53.0/24 network. What are printed out by the suz2c.py program? What has happened? Why?    

![Screenshot from 2023-10-24 12-56-21](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c2e70ed2-c0f0-4fe6-8314-16aa01968933)

At the same time, tun.py prints IP / ICMP 192.168.53.99 > 192.168.53.20 echo- request 0 / Raw as seen below.    

![Screenshot from 2023-10-24 12-58-51](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a8ba4075-e1ce-4c29-b5e6-dffd48831fdb)

This means that the tun interface ( 192.168.53.99 ) is sending ICMP packets to the host queried ( 192.168.53.20 ). This happens because when the host 192.168.53.20 is pinged, the ICMP packet would be sent through the tun interface as it is in the same subnet.

=> On Host U, ping a host in the internal network 192.168.60.0/24 , Does tun.py print out anything? Why?
![Screenshot from 2023-10-24 13-34-13](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9ed1c089-7d76-4d85-bbab-410c5b829683)

However, tun.py does not print anything. This is because the host would be within the internal network and thus the packets sent would not be passed to the tun interface. Therefore, as tun.py only prints when packets are received, tun.py would not print out anything.

![Screenshot from 2023-10-24 13-34-21](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8d38ce2f-e031-4629-9fd1-c580200e51eb)

***

## Task 2.d: Write to the TUN Interface

After getting a packet from the TUN interface, if this packet is an ICMP echo request packet, construct a corresponding echo reply packet and write it to the TUN interface. Please provide evidence to show that the code works as expected.    
the above process can be done by using this code

```python
#!/usr/bin/python3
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
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
    pkt_in = IP(bytes_in)
    ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
    pkt_out = ip_out / pkt_in.payload
    pkt_out[ICMP].type = 0
    return bytes(pkt_out)

while True:
    try:
        # Get a packet from the tun interface
        packet = os.read(tun, 2048)
        
        # Check if the packet is an ICMP echo request
        if check_icmp_req(packet):
            # Create an ICMP echo reply packet
            reply_bytes = create_icmp_reply(packet)
            
            # Write the reply to the tun interface
            os.write(tun, reply_bytes)
        else:
            # Process the packet using Scapy
            ip = IP(packet)
            print(ip.summary())
    
    except Exception as e:
        print(f"Error processing packet: {e}")
    
    time.sleep(1)  # Adjust the sleep time as needed
```


![Screenshot from 2023-10-24 13-34-13](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/facf1a50-8bb7-4b66-9c65-d0430f712fd0)


Instead of writing an IP packet to the interface, write some arbitrary data to
the interface, and report your observation.

## code

```python
#!/usr/bin/python3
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
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

while True:
    try:
        # Get a packet from the tun interface
        packet = os.read(tun, 2048)
        
        # Check if the packet is an ICMP echo request
        if check_icmp_req(packet):
            # Write arbitrary data to the tun interface
            os.write(tun, bytes("arbitrary data", encoding="utf-8"))
        else:
            # Process the packet using Scapy
            ip = IP(packet)
            print(ip.summary())
    
    except Exception as e:
        print(f"Error processing packet: {e}")
    
    time.sleep(1)  # Adjust the sleep time as needed
```

![Screenshot from 2023-10-24 13-34-21](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/206ba386-28a6-48c5-bca5-06434fc2f692)

When sudo ./suz2d_2.py is run, WireShark can be used to capture the packets in lin0 interface. After ping 192.168.53.20 is executed in a new terminal, WireShark logs the following packets:
![Screenshot from 2023-10-26 19-59-15](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/852caddd-4989-496a-890b-e557be48ffa5)

Based on the above, it can be observed that because arbitrary data instead of IP packets were written to the interface, the bytes written to the tunnel were not valid and the request pings do not receive responses.


***

# Task 3: Send the IP Packet to VPN Server Through a Tunnel    

On Host U, a host in 192.168.53.0/24 , 192.168.53.20 was pinged as seen below.    
![Screenshot from 2023-10-26 20-05-53](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/540bec44-42a1-42db-8bc3-753072a01f70)

As seen, the packets are transmitted but there were no ICMP echo reply packets.
At the same time, Inside: 192.168.53.99 --> 192.168.53.20 statements are printed on the VPN Server as seen below.

![Screenshot from 2023-10-24 18-11-05](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f0d61b6f-53be-46ec-8f31-24391120f4fa)

Our ultimate goal is to access the hosts inside the private network 192.168.60.0/24 using the tunnel. Let us ping Host V, and see whether the ICMP packet is sent to VPN Server through the tunnel. If not, what are the problems?

On Host U, a host in 192.168.60.0/24 , 192.168.60.20 , is pinged as shown below. Note that suz_client.py should still be running in a separate terminal.

![Screenshot from 2023-10-24 18-23-47](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ab77e370-4981-4480-ba5c-be4bc2c2929d)

However, the VPN Server does not receive the packets and thus the suz_server.py script does not output anything as seen below.

![Screenshot from 2023-10-24 18-14-46](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/425a264c-0775-4a7e-bf57-2655e4f0643d)

we need to solve this problem, so the ping packet can be sent through the tunnel. This is done through routing, i.e., packets going to the 192.168.60.0/24 network should be routed to the TUN interface and be given to the suz_client.py program.

In tun_client.py , the following line can be added to route packets meant for 192.168.60.0/24 through the lin0 tunnel.

os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

since i incorporated this command in the code itself i omitted this 
On Host U, after the routing is done, 192.168.60.20 is pinged again as shown below.
 
![Screenshot from 2023-10-26 14-24-03](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c25d09a3-351b-4785-bcfd-e362a3ef5c58)

On the VPN Server, we can now see that the ICMP packets are received as shown below.

![Screenshot from 2023-10-24 18-24-15](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/27e17004-e06e-4822-b0ec-a6962da8fe6b)

## this code is used before the transferring of ICMP to the internal network

```python
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Configuration for the VPN Server
SERVER_IP = "10.0.2.4"  # Replace with the actual server IP address
SERVER_PORT = 9090 # Replace with the actual server port number

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Create a UDP socket for sending data
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

# Function to create an ICMP echo reply
def create_icmp_reply(bytes_in):
    pkt_in = IP(bytes_in)
    ip_out = IP(src=pkt_in.dst, dst=pkt_in.src)
    pkt_out = ip_out / pkt_in.payload
    pkt_out[ICMP].type = 0
    return bytes(pkt_out)

try:
    while True:
        # Get a packet from the tun interface
        packet = os.read(tun, 2048)
        
        # Check if the packet is an ICMP echo request
        if check_icmp_req(packet):
            # Create an ICMP echo reply packet
            reply_bytes = create_icmp_reply(packet)
            
            # Write the reply to the tun interface
            os.write(tun, reply_bytes)
        else:
            # Send the packet via the tunnel using UDP
            sock.sendto(packet, (SERVER_IP, SERVER_PORT))
    
        time.sleep(1)  # Adjust the sleep time as needed

except Exception as e:
    print(f"Error processing packet: {e}")

finally:
    # Close the resources when done
    os.close(tun)
    sock.close()
```

## after this we will use the other client.py code to send ICMP packet to the internal network 192.168.60.1

```python
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

# Define the server's IP address and port
SERVER_IP = "10.0.2.4"  # Replace with the actual server IP address
SERVER_PORT = 9090  # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

while True:
    try:
        # Get a packet from the tun interface
        packet = os.read(tun, 2048)
        
        # Check if the packet is an ICMP echo request
        if check_icmp_req(packet):
            # Write arbitrary data to the tun interface
            os.write(tun, bytes("arbitrary data", encoding="utf-8"))
        else:
            # Process the packet using Scapy
            ip = IP(packet)
            print(ip.summary())
        
        # Send the packet via the tunnel
        sock.sendto(packet, (SERVER_IP, SERVER_PORT))

    except Exception as e:
        print(f"Error processing packet: {e}")
    
    time.sleep(1)  # Adjust the sleep time as needed

```

now the server program

## server program for task 3

```python
#!/usr/bin/python3
import socket
from scapy.all import *

IP_A = "0.0.0.0"
PORT = 9090

sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((IP_A, PORT))

while True:
    data, (ip, port) = sock.recvfrom(2048)
    print("{}:{} --> {}:{}".format(ip, port, IP_A, PORT))
    pkt = IP(data)
    print("Inside: {} --> {}".format(pkt.src, pkt.dst))
```

***

# Task 4: Set Up the VPN Server

After tun server.py gets a packet from the tunnel, it needs to feed the packet to the kernel, so the kernel can route the packet towards its final destination. This needs to be done through a TUN interface, just like what we did in Task 2. Please modify tun server.py, so it can do the following:
• Create a TUN interface and configure it.
• Get the data from the socket interface; treat the received data as an IP packet.
• Write the packet to the TUN interface.
Before running the modified tun server.py, we need to enable the IP forwarding. Unless specifi-cally configured, a computer will only act as a host, not as a gateway. VPN Server needs to forward packetsbetween the private network and the tunnel, so it needs to function as a gateway. We need to enable the IP forwarding for a computer to behave like a gateway. IP forwarding can be enabled using the following command:

**$ sudo sysctl net.ipv4.ip_forward=1**

since i have already incorporated this command in the program itself we can skip this command

now Testing. If everything is set up properly, we can ping Host V from Host U. The ICMP echo requestpackets should eventually arrive at Host V through the tunnel. Please show your proof. It should be noted that although Host V will respond to the ICMP packets, the reply will not get back to Host U, because we have not set up everything yet. Therefore, for this task, it is sufficient to show (using Wireshark) that the ICMP packets have arrived at Host V.

## code for the client

```python
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

# Define the server's IP address and port
SERVER_IP = "10.0.2.4"  # Replace with the actual server IP address
SERVER_PORT = 9090  # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

while True:
    try:
        # Get a packet from the tun interface
        packet = os.read(tun, 2048)
        
        # Check if the packet is an ICMP echo request
        if check_icmp_req(packet):
            # Write arbitrary data to the tun interface
            os.write(tun, bytes("arbitrary data", encoding="utf-8"))
        else:
            # Process the packet using Scapy
            ip = IP(packet)
            print(ip.summary())
        
        # Send the packet via the tunnel
        sock.sendto(packet, (SERVER_IP, SERVER_PORT))

    except Exception as e:
        print(f"Error processing packet: {e}")
    
    time.sleep(1)  # Adjust the sleep time as needed
```

## the code for server

```python
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
from scapy.all import *

# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98"  # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4"  # VPN Server's IP on NAT Network
PORT = 9090

# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))

# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))

# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))

while True:
    try:
        data, (ip, port) = sock.recvfrom(2048)
        print("{}:{} --> {}:{}".format(ip, port, SERVER_IP, PORT))
        pkt = IP(data)
        print("Inside: {} --> {}".format(pkt.src, pkt.dst))

        # Write the packet to the TUN interface
        os.write(tun, bytes(pkt))

    except Exception as e:
        print(f"Error processing packet: {e}")
```

wireshark output is 

![Screenshot from 2023-10-27 15-26-30](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/0a126fe8-9f70-4124-ba85-a9596154c9a1)

As seen, Host V receives the echo request packets from the Host U / VPN Client, meaning that the task was performed successfully.

***

# Task 5: Handling Traffic in Both Directions

On Host V, the default gateway has to be set as the Gateway with the following command:

## server code for task 5
```python
#!/usr/bin/python3
import fcntl
import struct
import os
import socket
import subprocess
import select
from scapy.all import *

# Enable IP forwarding
subprocess.run(["sudo", "sysctl", "net.ipv4.ip_forward=1"])

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_NO_PI = 0x1000
TUN_IP = "192.168.53.98"  # IP address of the TUN interface on the server
SERVER_IP = "10.0.2.4"  # VPN Server's IP on NAT Network
PORT = 9090

# Create the TUN interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'lin%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Set up the TUN interface with an IP address
os.system("ip addr add {}/24 dev {}".format(TUN_IP, ifname))

# Enable the TUN interface
os.system("ip link set dev {} up".format(ifname))

# Create a UDP socket to receive data from the VPN Client
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
sock.bind((SERVER_IP, PORT))

ip = "10.0.2.15"  # NAT Network IP for VPN Client

while True:
    # This will block until at least one interface is ready
    ready, _, _ = select.select([sock, tun], [], [])
    for fd in ready:
        if fd is sock:
            data, (ip, port) = sock.recvfrom(2048)
            pkt = IP(data)
            print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
            os.write(tun, data)
        if fd is tun:
            packet = os.read(tun, 2048)
            pkt = IP(packet)
            print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
            sock.sendto(packet, (ip, port))
```

## client code 

```python
#!/usr/bin/python3
import fcntl
import struct
import os
import time
import socket
import select
from scapy.all import *

TUNSETIFF = 0x400454ca
IFF_TUN = 0x0001
IFF_TAP = 0x0002
IFF_NO_PI = 0x1000

# Create the tun interface
tun = os.open("/dev/net/tun", os.O_RDWR)
ifr = struct.pack('16sH', b'suz%d', IFF_TUN | IFF_NO_PI)
ifname_bytes = fcntl.ioctl(tun, TUNSETIFF, ifr)

# Get the interface name
ifname = ifname_bytes.decode('UTF-8')[:16].strip("\x00")
print("Interface Name: {}".format(ifname))

# Configure the network interface
os.system("ip addr add 192.168.53.99/24 dev {}".format(ifname))
os.system("ip link set dev {} up".format(ifname))

# Add a route for the 192.168.60.0/24 network through the tun interface
os.system("ip route add 192.168.60.0/24 dev {}".format(ifname))

# Function to check if a packet is an ICMP echo request
def check_icmp_req(bytes_in):
    pkt_in = IP(bytes_in)
    if ICMP in pkt_in and pkt_in[ICMP].type == 8:
        return True
    return False

# Define the server's IP address and port
SERVER_IP = "10.0.2.4"  # Replace with the actual server IP address
SERVER_PORT = 9090  # Replace with the actual server port number

# Create a UDP socket
sock = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)

while True:
    try:
        # This will block until at least one interface is ready
        ready, _, _ = select.select([sock, tun], [], [])
        for fd in ready:
            if fd is sock:
                data, (ip, port) = sock.recvfrom(2048)
                pkt = IP(data)
                print("From socket <==: {} --> {}".format(pkt.src, pkt.dst))
                os.write(tun, bytes(pkt))
            if fd is tun:
                packet = os.read(tun, 2048)
                pkt = IP(packet)
                print("From tun ==>: {} --> {}".format(pkt.src, pkt.dst))
                sock.sendto(packet, (SERVER_IP, SERVER_PORT))
    
    except Exception as e:
        print(f"Error processing packet: {e}")

    time.sleep(1)  # Adjust the sleep time as needed

```

executing the server command in the gateway and do the same for the host U    
on host U    
![Screenshot from 2023-10-26 15-33-08](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/39d596f2-1099-4667-abc2-971e08d73c7e)

after that open a telnet connection on host U by typing the command telnet 192.168.60.101    
(note: in this scenario we are going to access host_V shell on host_U using telnet the ip address 192.168.60.101 is the internal gateway address of Host_V)    

![Screenshot from 2023-10-26 15-33-49](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/fbd1af7d-0ea8-4deb-b997-27b5ff3fa170)

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/b0ba47f5-c842-4181-9bb4-092ecb9437ac)

from the above we can access the host_v shell 

wireshark was captured on all the the devices host_u, gateway, host_v to check the packet flow on from host_u to host_v and return traffic from host_v to host_u via the gateway 

packet captured on host_u
![Screenshot from 2023-10-27 15-32-17](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/6d89eea0-db2a-411d-87f7-3a6f9799351b)

packet captured on gateway
![Screenshot from 2023-10-27 15-43-23](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/97d3a55a-8518-40f9-ba2c-bd296c5b9b68)

packet captured on host_v
![Screenshot from 2023-10-27 15-43-59](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/b5c671cf-ab23-4a81-b9e0-a05bc91e1832)

the communication is flawless and all the packets are flowing correctly as per the observations
 
