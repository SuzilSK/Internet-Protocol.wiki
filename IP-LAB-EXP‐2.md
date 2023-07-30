###  1. Understand PING and document it, then answer the following question:

* Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].    
img   
Using ping command on google.com we got the 
> i. IP address IPv6: 2404:6800:4007:824::200e   
> ii. Time to live value: 58   
> iii. round-trip time: Average=104ms   

* By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.
img   
> Ans. from the command ping /n 8 google.com 8 packets can be sent instead of the default 4 is to gather more data points and get a more accurate connection of the network performance between the source computer and destination server. By increasing the number of packet calculation is more reliable, better assess and avoid any potential packet loss or fluctuations in latency.  

* Ping your local host. Explain the purpose of doing it.
img   
> Ans. Pinging local host (i.e localhost or 127.0.0.1) is done to test the connectivity of the network on your own computer. While pinging the localhost we are sending packets to our own machine and checking if it responds back. This can help you verify that the TCP/IP stack and network interface are working correctly. It is a simple way to ensure that the network communication within your own system is functioning as expected.

***

### 2. Read the Unix manual page for traceroute OR help for tracert. Experiment with the various options. Describe the three things that you found most useful in the result.   
Answer the following question:      
> a. Try tracert over google.com  
img    
> b. Type tracert -d google.com   
img   
>> i.How many hops is your machine away from google.com? (Attach the output in the lab
report)   
Ans. The number of hops between the computer and google.com can vary depending on the geographic location and network topology. To determine the number of hops we should examine the output of the tracert command. by the observation it shows the last hop is 14. so the last number will indicate the number of hops taken to reach google.com.   
>> ii. Wait for a while and execute the same command again. Is the output the same as the
first time? Observe and compare the difference and explain the reason.   
img   
Ans. When you use tracert with the -d option, it disables the hostname resolution. This means that the output will display the IP addresses of each hop along the route to the destination, but it won't attempt to resolve those IP addresses to hostnames. the comparison between the first and second are the no of hops difference because on the second time the computer to the google server might take a different path so it comes with 15 hops.

***

### 3. You have to read about NETSTAT from the manual page or help, before answering the below questions:   
> a . Use netstat to display information about the routing table.  
img      
Ans. The output will show the routing table which includes information about the destination networks, gateway addresses, and network interfaces used to route packets to different destinations.   
> b. Use netstat to display about ethernet statistics  
img     
Ans. To display about the ethernet statistics we should use netstat -e command which also includes the Ethernet statistics such as the number of packets sent, received, errors, and more.   

***

### 4. What is the purpose of NSLOOKUP? Answer the following questions below:  
Ans. NSLOOKUP is used to obtain information about the DNS (domain name server) and ip address It allows users to retrieve DNS-related data, such as IP addresses associated with domain names, mail exchangers (MX records) for a domain, and the authoritative name servers responsible for a specific domain.    
> a. Use nslookup to find out the internet address of the domain amrita.edu.   
img   
> b. What is the mail exchanger for the domain google.com.   
img   
Ans.The output will show the mail exchanger records for google.com, which specify the mail servers responsible for handling email messages for the domain.    
c. What is the name server for amrita.edu.   
img   
Ans. the output will display the authoritative name server responsible for providing DNS information for the domain amrita.edu.

***

### 5. What is ARP and RARP? Answer the following questions below:   
**ARP** stands for Address Resolution Protocol. It is a network protocol used to map an IP address to the corresponding MAC address in a local network. ARP is essential for communication between devices on the same network since frames require MAC addresses to reach their destination.   
**RARP** stands for Reverse Address Resolution Protocol. It performs the reverse function of ARP. Instead of mapping an IP address to a MAC address, RARP maps a MAC address to an IP address. RARP is mainly used in diskless workstation scenarios, where the diskless system needs to obtain its IP address from a RARP server during boot-up.   
> a. Use arp command to find the gateway address and host systems hardware address.  
img    
Ans. The output will display the ARP table, which includes the IP addresses, corresponding MAC addresses, and interface information for all the devices.   
> b. How do you find the arp entries for a particular interface?  
img   
> c. How do delete an arp entry?   
img   
> d. How do you add and arp entry in arpcache?   
img   

***

### 6. Read about TCPDUMP tool [use manual page]. Answer the questions below:   

> a. Using tcpdump, get the information about the general incoming network traffic with domain names.
img   
> b. Using tcpdump, get the information about the general incoming network traffic with ip
address on specific interface.   
img   

***

### 7. Use Wireshark (Latest version) to solve the below scenarios, Use Evidence.pcapng as evidence file to answer the below questions.

> a. You, as a SOC analyst noted that someone tried to send information (PING) to
unknown IP address, and you are suspecting some malicious information might
transferred in it. Analyze the traffic file.
i. Find the data transferred.
ii. Find the source and destination IP of that log.
iii. Find the Data length (Bytes) and verify the checksum status on destination.

b. Now you have found that some kind of file has been downloaded by insider in
unencrypted web traffic. Your task is to
i. Find the name and type of file.
ii. Export that file from that web traffic, then analyze the file for any secret information.
iii. Find the hostname in which the file is stored.

c. Based upon their activities, auditing team has started investigation against them and
found that the insider passed some sensitive information via call to someone. The traffic
has been captured.
i. Analyze the traffic and find those conversations and extract the sensitive information in
it.
ii. Find the call-ID when the status of the call is ringing.

d. On further investigation, you have a suspect on some wireless device communications.
List out the Bluetooth devices communications from this traffic and find the details
about native Bluetooth adapter.
i. Analyze the captured WPA handshake from this traffic and report in detail about it
toyour administrator.
ii. Geo locate all the endpoint of wireless devices.
iii. Analyze the protocol level information transfer between wireless devices.
