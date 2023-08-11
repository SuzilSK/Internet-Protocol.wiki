## 1. Open the pcap file “tcp” in Wireshark to answer the following questions.   
a. What is the IP address and TCP port number used by the client computer (source) that is transferring the file to gaia.cs.umass.edu?   
ANS: The ip address and TCP port no used by the client computer that is transferring the file to gaia.cs.umass.edu is according to the observation 192.168.1.102 source and port no is 1161
> ![Screenshot from 2023-08-11 20-44-14](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8e7165a5-d774-4545-bb41-93ef2a646962)
> ![Screenshot from 2023-08-11 20-48-36](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a5a05adb-ae29-47ea-a6c2-c839dbc2d158)    


b. What is the IP address of gaia.cs.umass.edu? On what port number is it sending and receiving TCP segments for this connection?   
ANS: according to the observation ip address of gaia.cs.umass.edu is 129.119.254.12 and port no is 80
> ![Screenshot from 2023-08-11 20-44-14](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/463a59e7-342d-4fcd-b242-54923970bb12)
> ![Screenshot from 2023-08-11 20-48-36](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/044c6946-567e-4b62-85f8-06ea84875dad)


Since this lab is about TCP rather than HTTP, let’s change Wireshark’s “listing of captured packets” window so that it shows information about the TCP segments containing the HTTP messages rather than about the HTTP messages. To have Wireshark do this, select Analyze->Enabled Protocols. Then uncheck the HTTP box and select OK.   

c. What is the sequence number of the TCP SYN segment that is used to initiate the TCP connection between the client computer and gaia.cs.umass.edu? What is it in the segment that identifies the segment as a SYN segment?    
ANS: 
> ![Screenshot from 2023-08-11 21-03-35](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/83e0d426-77d0-43e5-91d3-c73df72e01ae)

d. What is the sequence number of the SYN ACK segment sent by gaia.cs.umass.edu to the client computer in reply to the SYN? What is the value of the Acknowledgement field in the SYNACK segment? How did gaia.cs.umass.edu determine that value? What is it in the segment that identifies the segment as a SYNACK segment? 
ANS: SYN ACK segment sent by gaia.cs.umass.edu is 883061785 and value of the acknowledgement field is 232129013    
i. The sequence number of the TCP SYN segment is 0 since it is used to imitate the TCP connection between the client computer and gaia.cs.umass.edu.
ii. in the Flags section, the Syn flag is set to 1 which indicates that this segment is a SYN segment.
> ![Screenshot from 2023-08-11 21-08-18](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/e48c572f-ec70-4b76-b44f-bfd818ce19c6)

e. What is the sequence number of the TCP segment containing the HTTP POST command? Note that in order to find the POST command, you’ll need to dig into the packet content field at the bottom of the Wireshark window, looking for a segment with a “POST” within its DATA field.   
ANS: ![Screenshot from 2023-08-11 21-28-19](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a0284034-b942-4a17-bbab-14c1d3693865)

f. Plot the RTT graph using Wireshark.  
ANS: ![Screenshot from 2023-08-11 22-09-08](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/40f6d109-49cc-44a4-834e-f43ab25cd676)

g. What is the length of each of the first six TCP segments (HTTP POST)?
ANS: ![Screenshot from 2023-08-11 22-31-32](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/0740a77d-74e4-46ae-8303-fe6f17482a2c)

h. Are there any retransmitted segments in the trace file? What did you check for (in the trace) in order to answer this question?
ANS: ![Screenshot from 2023-08-11 22-49-43](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9481d3bd-046b-47af-b885-8f0f57d7576a)

i. What is the throughput (bytes transferred per unit time) for the TCP connection? Explain how you calculated this value.

