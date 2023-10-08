# For each of the following steps, describe your results, give the syntax of the command you used, and, where appropriate, the output produced. Include screen captures as needed in your output. Be sure to label your results carefully, organize your results in the order of steps as given here, and answer each question in your report.     


### 1.Download the BitTorrent software from the given link https://www.bittorrent.com/.      
Ans. downloaded bit-torrent client as per the instructions.    
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/4c43dd1b-ea15-40ee-9649-9c11d2ca26d2)

   
### 2.Then download any one Torrent file and then save it on your device.
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9df38510-9c7c-487f-802b-6afa842f8448)


### 3.Open Wireshark in the background by choosing the appropriate interface.
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/6c47ac6e-0a29-40fb-923e-81418527abc8)
Ans. did as Per the instruction       


**Then open your torrent file and start the download at least 20%. Stop the capture and document the answers to the following questions:**  
       
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ddb921f8-43cb-4c3d-a9a8-29d77164b554)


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
*Choke/Unchoke: Used for flow control. Peers can stop sending or resume sending to specific peers.     
*Interested/Not Interested: Indicate whether a peer is interested in the pieces another peer has.     
*Have: Sent when a peer has downloaded a specific piece.      
*Bitfield: Indicates which pieces a peer has.     
*Request: Sent to request a specific piece from another peer.     
*Piece: Contains a piece of the file requested by another peer.     
*Cancel: Sent to cancel a request previously made.      
*Port: Sent by a peer to inform about its listening port for incoming connections.     

### d. Tracker’s status.     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/b44a4af3-d51e-4ceb-82ee-877569eac327)

### e. DHT status

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/faffd30f-59ff-431c-8428-c8a358f5fb57)

### f. Identify other peers involved in the communication.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/5f9b7b84-39bc-4834-b3d5-7b85cc0e9120)

### g. Try to identify the name of the file downloaded.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1e5e8a1e-9dba-4b89-bcb4-bb8e399f895c)

### 5. Try to export the 20% of data you have captured as traffic in Wireshark while downloading files in Torrent.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c19ae314-afa5-450f-bc5c-0e25f5674c80)

### 6. After the Download completes and when it starts seeding, open the Wireshark and analyze the information being transferred in that traffic. Document the difference in Network traffic.

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9d5e6169-3cab-43b1-9197-348a778ad8f7)

Downloading involves more varied requests for different pieces of the file. Seeding - Seeders mainly upload pieces of the file to other peers, and the uploading traffic is usually more consistent
