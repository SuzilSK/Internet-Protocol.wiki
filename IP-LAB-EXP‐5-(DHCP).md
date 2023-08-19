## 1. Perform the following steps to capture the DHCP traffic.  
  ### Steps
> a) Begin by opening the Windows Command Prompt application. Type “ipconfig /release” or sudo dhclient -r.   

> b) Start up the Wireshark packet sniffer.    

> c) Now go back to the Windows Command Prompt and enter “ipconfig /renew”.    

> d) Wait until the “ipconfig /renew” has terminated. Then enter the same command “ipconfig /renew” again.     

> e) When the second “ipconfig /renew” terminates, enter the command “ipconfig/release” to release the previously-allocated IP address to your computer.     

> f) Finally, enter “ipconfig /renew” to again be allocated an IP address for your computer.    

> g) Stop Wireshark packet capture.    



***

## Open the captured traffic file and given pcap file “dhcp” in Wireshark to answer the following questions.    

> a) Are DHCP messages sent over UDP or TCP?     
ANS: DHCP messages are sent over UDP.   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/24f9abb4-c7de-47f7-a55c-62f3a4937c15)
 
> b) Draw a timing datagram illustrating the sequence of the first four-packet Discover/Offer/Request/ACK DHCP exchange between the client and server. For each packet, indicated the source and destination port numbers.    
ANS:    
>> 1) Src – 68, Dst – 67    

>> 2) Dst – 67, Src – 68    

>> 3) Src – 68, Dst – 67    

>> 4) Dst – 67, Src – 68    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9b84078d-3683-49c8-a718-0e3a403a8e67)

> c) What is the link-layer (e.g., Ethernet) address of your host?    
ANS: 
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/35a939f0-a9b0-419c-bb53-8718d0039ce4)

> d) What values in the DHCP discover message differentiate this message from the DHCP request message?     
ANS: The message type value differentiates from the discover and request message. 1 is for discover and 3 is for request.    

> e) What is the value of the Transaction-ID in each of the first four (Discover/Offer/Request/ACK) DHCP messages? What are the values of the Transaction-ID in the second set (Request/ACK) set of DHCP messages? What is the purpose of the Transaction-ID field?      
ANS: The purpose is to differentiate between the groups of messages.    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/2ae03fcf-59ae-452c-8547-1d782979522b)

f) A host uses DHCP to obtain an IP address, among other things. But a host’s IP address is not confirmed until the end of the four-message exchange! If the IP address is not set until the end of the four-message exchange, then what values are used in the IP datagrams in the four-message exchange? For each of the four DHCP messages (Discover/Offer/Request/ACK DHCP), indicate the source and destination IP addresses that are carried in the encapsulating IP datagram.        
ANS:   
>> Discover Src – 0.0.0.0, Dst – 255.255.255.255   
 
>> Offer Src – 172.17.18.4, Dst – 255.255.255.255    

>> Request Src – 0.0.0.0, Dst – 55.255.255.255    

>> ACK DHCP – 172.17.18.4, Dst – 255.255.255.255   

> g) What is the IP address of your DHCP server?   
ANS: 
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/167619f8-c46f-4a0b-b269-be9e343b37e8)

> h) What IP address is the DHCP server offering to your host in the DHCP Offer message? Indicate which DHCP message contains the offered DHCP address.    
ANS: 10.11.129.124 is the offered ip address by the DHCP server.

> i) In the example screenshot in this assignment, there is no relay agent between the host and the DHCP server. What values in the trace indicate the absence of a relay agent? Is there a relay agent in your experiment? If so what is the IP address of the agent?     
ANS: Since the IP is 0.0.0.0 it is telling us that there is no relay agent. If there were an IP there then we could give values in the trace. so we dont have the IP address of the agent. 

> j) Explain the purpose of the router and subnet mask lines in the DHCP offer message.   
ANS: To show us the default gateway.

> k) In the DHCP trace file, the DHCP server offers a specific IP address to the client. In the client’s response to the first server OFFER message, does the client accept this IP address? Where in the client’s RESPONSE is the client’s requested address?     
ANS: 
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/3dc519c2-a7ff-47cd-bf04-de8860fa633b)


> l) Explain the purpose of the lease time. How long is the lease time in your experiment?    
ANS: It is the amount of time the user is allowed to use the IP address which is given from the DHCP server. after the lease time the connection will be disconnected and a new DORA process will go through to get a new IP address to the computer.    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/126be78d-9dfa-4653-b24f-bf5fe97a4ab5)
 

> m) What is the purpose of the DHCP release message? Does the DHCP server issue an acknowledgment of receipt of the client’s DHCP request? What would happen if the client’s DHCP release message is lost?     
ANS: The DHCP release message ends the users lease. Yes it does issue an achknowledgment of receipt and if its lost it will just continue to run until the lease expires.     

> n) Clear the DHCP filter from your Wireshark window. Were any ARP packets sent or received during the DHCP packet-exchange period? If so, explain the purpose of those ARP packets.    
ANS: Yes ARP packets are captured during the DHCP process and They are used to show up the order to help sort out the MAC and IP addresses.      