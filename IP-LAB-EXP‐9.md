# For each of the following steps, describe your results, give the syntax of the command you used, and, where appropriate, the output produced. Include screen captures as needed in your output. Be sure to label your results carefully, organize your results in the order of steps as given here, and answer each question in your report.     


### 1.Download the BitTorrent software from the given link https://www.bittorrent.com/.      
Ans. Since i am using Ubuntu machine i am using the transmission torrent client.

### 2.Then download any one Torrent file and then save it on your device.
Ans. downloaded one torrent file and saved on the device named as 500mb

### 3.Open Wireshark in the background by choosing the appropriate interface.
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d8ef995d-b22e-4611-96ae-5a1c26b06eac)

Ans. did as Per the instruction       

**Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the following questions:**  
       
### a. Give a detailed study about the working of BitTorrent in your downloading scenario.    
   
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/760a5ef9-a135-46a8-97d4-6b03391f6cb4)

Ans. BitTorrent operates by fragmenting files into smaller units and distributing them across numerous users (peers). These peers engage in parallel downloading and uploading of these fragments, streamlining data transfer. The torrent file encases essential metadata and tracker details, facilitating peer discovery. Utilizing choking algorithms, the system efficiently handles peer connections to optimize download efficiency. Seeders, possessing complete files, actively contribute by uploading to leechers, amplifying download rates. This decentralized framework guarantees swift, dependable, and scalable file sharing.

### b. Working of BitTorrent.      
Ans. 
> BitTorrent breaks a file into smaller pieces and distributes them among multiple peers.         
> Peers download and upload these pieces simultaneously, optimizing data transfer.       

### c. Protocol Level Analysis.      

> Analyze the packet headers (TCP, UDP) and the BitTorrent-specific protocol data.
> Observe handshake messages, piece requests, and acknowledgements.      
Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to specific peers.     

Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has.     

Have: Sent when a peer has downloaded a specific piece.      
 
Bitfield: Indicates which pieces a peer has.     

Request: Sent to request a specific piece from another peer.     

Piece: Contains a piece of the file requested by another peer.     

Cancel: Sent to cancel a request previously made.      

Port: Sent by a peer to inform about its listening port for incoming connections.     

### d. Tracker’s status.     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d9f7edf7-dba4-4d1c-82e6-c025e1ed54c6)

### e. DHT status

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/7df81641-f2f3-44bb-9d52-3d0dfd6a84f5)
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/cd67d7d2-4006-4ae9-aee8-140b1b09045f)


### f. Identify other peers involved in the communication.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/e95cc5bd-b08a-47bf-a542-0b73dc0a4c84)


### g. Try to identify the name of the file downloaded.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/190a2e12-16fb-49c6-83f8-8cac57abc320)
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c602a7b4-5641-4de8-9eb7-e8af42444fd9)


### 5. Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/960154c7-97ca-4d62-8a49-c6c2f1de36b6)


### 6. After the Download completes and when it starts seeding, open the Wireshark and analyze
the information being transferred in that traffic. Document the difference in Network traffic.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/cdb516dc-7fce-44d1-91a1-2085b94959f5)
