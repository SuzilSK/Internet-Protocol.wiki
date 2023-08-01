###  1. Understand PING and document it, then answer the following question:

* Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].    

![Screenshot 2023-07-30 200605](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/cd3e8c1c-718a-4f39-9254-782cf6e2e51b)   
 
Using ping command on google.com we got the 
> i. IP address IPv6: 2404:6800:4007:824::200e   
> ii. Time to live value: 58   
> iii. round-trip time: Average=104ms   

* By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.

![Screenshot 2023-07-30 202008](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1b95d77c-a811-4f0d-8729-7cc666bf731b)   

> Ans. from the command ping /n 8 google.com 8 packets can be sent instead of the default 4 is to gather more data points and get a more accurate connection of the network performance between the source computer and destination server. By increasing the number of packet calculation is more reliable, better assess and avoid any potential packet loss or fluctuations in latency.  

* Ping your local host. Explain the purpose of doing it.   

![Screenshot 2023-07-30 202531](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1e44b0ea-382e-480e-a421-3255e5124693)    

> Ans. Pinging local host (i.e localhost or 127.0.0.1) is done to test the connectivity of the network on your own computer. While pinging the localhost we are sending packets to our own machine and checking if it responds back. This can help you verify that the TCP/IP stack and network interface are working correctly. It is a simple way to ensure that the network communication within your own system is functioning as expected.

***

### 2. Read the Unix manual page for traceroute OR help for tracert. Experiment with the various options. Describe the three things that you found most useful in the result.   
Answer the following question:      
> a. Try tracert over google.com  

![Screenshot 2023-07-30 203823](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/372e83e9-524d-4e86-aa60-18cf066c7b3b)    

> b. Type tracert -d google.com   

![Screenshot 2023-07-30 204727](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ebde38ca-0909-422f-8a3d-e3901d579d49)   

>> i.How many hops is your machine away from google.com? (Attach the output in the lab report)       
Ans. The number of hops between the computer and google.com can vary depending on the geographic location and network topology. To determine the number of hops we should examine the output of the tracert command. by the observation it shows the last hop is 14. so the last number will indicate the number of hops taken to reach google.com.   
>> ii. Wait for a while and execute the same command again. Is the output the same as the
first time? Observe and compare the difference and explain the reason.   

![Screenshot 2023-07-30 205050](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/70666010-69a2-45d4-8441-5d58bf19b8cf)   

Ans. When you use tracert with the -d option, it disables the hostname resolution. This means that the output will display the IP addresses of each hop along the route to the destination, but it won't attempt to resolve those IP addresses to hostnames. the comparison between the first and second are the no of hops difference because on the second time the computer to the google server might take a different path so it comes with 15 hops.

***

### 3. You have to read about NETSTAT from the manual page or help, before answering the below questions:   
> a . Use netstat to display information about the routing table.  

![Screenshot 2023-07-30 210123](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ef0df837-ec03-4735-850c-2cb318d55487)   

Ans. The output will show the routing table which includes information about the destination networks, gateway addresses, and network interfaces used to route packets to different destinations.   
> b. Use netstat to display about ethernet statistics  

![Screenshot 2023-07-30 210406](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/61223424-828b-4d08-8213-cbe324d4e6c9)   

Ans. To display about the ethernet statistics we should use netstat -e command which also includes the Ethernet statistics such as the number of packets sent, received, errors, and more.   

***

### 4. What is the purpose of NSLOOKUP? Answer the following questions below:  
Ans. NSLOOKUP is used to obtain information about the DNS (domain name server) and ip address It allows users to retrieve DNS-related data, such as IP addresses associated with domain names, mail exchangers (MX records) for a domain, and the authoritative name servers responsible for a specific domain.    
> a. Use nslookup to find out the internet address of the domain amrita.edu.   

![Screenshot 2023-07-30 210851](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d70f51b4-59f1-448b-acdd-18af51dc7e7f)   

> b. What is the mail exchanger for the domain google.com. 
  
![Screenshot 2023-07-30 211132](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/92e27214-e6cb-4db2-b845-70c406da57bd)   

Ans.The output will show the mail exchanger records for google.com, which specify the mail servers responsible for handling email messages for the domain.    
c. What is the name server for amrita.edu.   

![Screenshot 2023-07-30 211349](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a1095181-b35f-40ec-b67f-335a19e3b1d7)   

Ans. the output will display the authoritative name server responsible for providing DNS information for the domain amrita.edu.

***

### 5. What is ARP and RARP? Answer the following questions below:   
**ARP** stands for Address Resolution Protocol. It is a network protocol used to map an IP address to the corresponding MAC address in a local network. ARP is essential for communication between devices on the same network since frames require MAC addresses to reach their destination.   
**RARP** stands for Reverse Address Resolution Protocol. It performs the reverse function of ARP. Instead of mapping an IP address to a MAC address, RARP maps a MAC address to an IP address. RARP is mainly used in diskless workstation scenarios, where the diskless system needs to obtain its IP address from a RARP server during boot-up.   
> a. Use arp command to find the gateway address and host systems hardware address.  
 
![Screenshot 2023-07-30 213213](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ae431ba5-69a6-43b8-961b-eeb8b5c06737)   

Ans. The output will display the ARP table, which includes the IP addresses, corresponding MAC addresses, and interface information for all the devices.   
> b. How do you find the arp entries for a particular interface?  

![Screenshot 2023-07-30 213453](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9e4cebf3-4d02-4537-a588-e661b655eefa)   

> c. How do delete an arp entry?   

![Screenshot 2023-07-30 213546](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8ba77d03-fe33-44bd-a1aa-c98174a87449)   

> d. How do you add and arp entry in arpcache?   

![Screenshot 2023-07-30 213605](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/3b75548b-ce90-490e-811b-5a9b166e8c52)   


***

### 6. Read about TCPDUMP tool [use manual page]. Answer the questions below:   

> a. Using tcpdump, get the information about the general incoming network traffic with domain names.

![Screenshot from 2023-07-30 21-47-04](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a5146472-f9bd-4734-aace-967072189a42)   

> b. Using tcpdump, get the information about the general incoming network traffic with ip
address on specific interface.   

![Screenshot from 2023-07-30 21-47-18](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c193be1e-5baa-4c47-bd44-9fd9ec077dfe)   


***

### 7. Use Wireshark (Latest version) to solve the below scenarios, Use Evidence.pcapng as evidence file to answer the below questions.

> a. You, as a SOC analyst noted that someone tried to send information (PING) to
unknown IP address, and you are suspecting some malicious information might
transferred in it. Analyze the traffic file. 
 
>> i. Find the data transferred.      
![Screenshot from 2023-07-30 22-23-09](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/585a342f-4d6d-41a9-b960-ae76399252c9)   

=> From the observation we came to know the data has been transferred from the ip 192.168.31.89 to the ip 192.168.31.16    

>> ii. Find the source and destination IP of that log.   

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/972e3406-801d-468e-a765-95355844ad3b)   

=> data has been transferred from the source ip 192.168.31.89 to the destination ip 192.168.31.16   

>> iii. Find the Data length (Bytes) and verify the checksum status on destination.      

![Screenshot from 2023-07-31 22-11-10](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f3d72365-8270-4cc1-b4b6-190eaf28a046)  

=> Data length (8 Bytes) and the checksum status is 0xefc6 (correct).   

> b. Now you have found that some kind of file has been downloaded by insider in
unencrypted web traffic. Your task is to

>> i. Find the name and type of file.   

=> ![Screenshot from 2023-07-31 22-24-38](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d58f6615-7bf1-4302-bf1c-0d7d7820914b)
  
>> ii. Export that file from that web traffic, then analyze the file for any secret information.   

=> the exported file is a image file format jpg    
![Screenshot from 2023-07-31 22-37-40](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/4d282486-48e9-4fd7-9aae-cf1726e36309)   
![Screenshot from 2023-07-31 22-37-58](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/2f5ac3b3-13da-41ee-9859-fff9b4ce3591)

iii. Find the hostname in which the file is stored.   

=> ![Screenshot from 2023-07-31 22-41-03](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a22b5cb6-d4c0-4d7f-887d-9260721441cb)

> c. Based upon their activities, auditing team has started investigation against them and
found that the insider passed some sensitive information via call to someone. The traffic
has been captured.   

>> i. Analyze the traffic and find those conversations and extract the sensitive information in it.   

=> in this conversation a guy was sharing a sensitive password to someone   

![Screenshot from 2023-07-31 23-00-07](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f5dd706c-4c97-4597-9519-d76e8126612e)

ii. Find the call-ID when the status of the call is ringing.   

=> ![Screenshot from 2023-07-31 23-11-36](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1343e730-860d-4c33-8a99-67f456a07be4)

> d. On further investigation, you have a suspect on some wireless device communications.
List out the Bluetooth devices communications from this traffic and find the details
about native Bluetooth adapter.   

![Screenshot from 2023-07-31 23-15-26](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/6f38aaf1-36b7-43ef-8c9f-85b296ad98e4)

>> i. Analyze the captured WPA handshake from this traffic and report in detail about it
toyour administrator.   

=> ![Screenshot from 2023-07-31 23-17-45](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/df822fa3-ecb8-4463-924f-e4959bce0843)

>> ii. Geo locate all the endpoint of wireless devices.   

=> ![Screenshot from 2023-07-31 23-33-03](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9b3fad87-dd2a-44a7-8057-a72291c7b43c)

>> iii. Analyze the protocol level information transfer between wireless devices.   

=>  ![Screenshot from 2023-08-01 11-37-41](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/fd17ab8f-6395-4b02-892c-5d87ed7adfa8)

