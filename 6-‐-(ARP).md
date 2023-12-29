### 1. Answer the following questions based on the contents of the Ethernet frame containing the HTTP GET message.   

## a. What is the 48-bit Ethernet address of your computer?    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c636c114-763e-4981-85b4-474d72fe06e1)

## b. What is the 48-bit destination address in the Ethernet frame? Is this the Ethernet address of gaia.cs.umass.edu? What device has this as its Ethernet address?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/4ed7a0ab-4c03-47ea-a6b0-1861f03f0fc5)
The 48 bit destination address in the Ethernet frame is 00:06:25:da:af:73 which is also the address of the router/gateway.   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a368812d-4d6c-426b-809c-bdd0a69cecda)
No this is the address of the router/gateway to which the source computer is sending the request.From there it gets transferred to the destination computer.   

## c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1caba2e5-5ccf-45bc-b4da-820e7b84c666)
The upper layer corresponds to the network layer as per the type field.    

***

### 2. Answer the following questions based on the contents of the Ethernet frame containing the first byte of the HTTP response message.    

## a. What is the value of the Ethernet source address?
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/4688ec71-cdfe-4b8d-a388-8dc54c9d2213)   

## b. What is the destination address in the Ethernet frame? Is this the Ethernet address of your computer?
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a97ddcd6-dbdd-4f8e-b539-e9cd0a3b22cc)    
Yes it is the ethernet address of our computer.   

## c. Give the hexadecimal value for the two-byte Frame type field. What upper layer protocol does this correspond to?
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/6bbba620-e6a9-4569-ae18-bac820c63d66)

***

### 3.Answer the following questions based on the contents of the ARP Request packets.    

## a. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP request message?    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/048c58fd-b44b-4b93-95de-582345e75ebf)

## b. Give the hexadecimal value for the two-byte Ethernet Frame type field.    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c856e6dd-bed6-4141-840d-9988c53e9ddb)

## c. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/49a8b99d-59c1-4e9e-934e-30dbc772741e)
The ARP opcode field begins 20 bytes from the very beginning of the Ethernet frame. On clicking the OPCODE field, we see the hex values 20-21.   

## d. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP request is made?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d7b98281-b353-4499-8e37-7b55569588ca)

## e. Does the ARP message contain the IP address of the sender?    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/243edc22-c487-42d7-a35b-7516ae4b2872)

## f. Where in the ARP request does the “question” appear – the Ethernet address of the machine whose corresponding IP address is being queried?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/4cef5f2a-8cae-47ac-bc4f-409777caf023)

***

### 4. Answer the following questions based on the contents of the ARP Reply packets.    

## a. How many bytes from the very beginning of the Ethernet frame does the ARP opcode field begin?    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ddb27582-75e2-4030-a1e4-07c7e96cf2fe)
It begins at 20-21 st field.  

## b. What is the value of the opcode field within the ARP-payload part of the Ethernet frame in which an ARP response is made?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/70c04d21-555d-4bb7-bc07-076b7b1b56e3)
The value of the OPCODE field within the arp payload in response packet is 2     

## c. Where in the ARP message does the “answer” to the earlier ARP request appear – the IP address of the machine having the Ethernet address whose corresponding IP address is being queried?   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/3ed7359b-6327-4aa4-a98b-a73f524b0df2)
Yes because we can confirm that this packet contains the answer since it contains sender's IP field.    

## d. What are the hexadecimal values for the source and destination addresses in the Ethernet frame containing the ARP reply message?    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8bce219d-76cc-44e0-809b-2c614f89a9ab)
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/5e02665d-1d81-4dfc-8e02-9d049856bb52)

## e. There is yet another computer on this network, as indicated by packet 6 – another ARP request. Why is there no ARP reply (sent in response to the ARP request in packet 6) in the packet trace?    
There is no response for the second ARP request packet because ARP request packet is a broadcast message and the arp response is unicast . So the system which has the ip that is queried by the server will send a unicast response packet back to the router. So since the traffic is captured from this system which has the ip .105,we are not able to see the reply arp packet which is sent back.     
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/360deafa-68b4-4752-8ef9-78f0fc9fe991)
since our ip is .105 and the sender ip is .104 and .104 gets its reply only from .117.       

