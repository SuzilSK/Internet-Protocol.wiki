###  HTTP packet capturing and analyse   

***

## **TASK 1 STEPS**   
# **1. Let’s begin our exploration of HTTP by downloading a very simple HTML file - one that is very**   
short and contains no embedded objects. Do the following:    
* i. Start up your web browser.   
* ii. Start the Wireshark packet sniffer, as described in the Introductory lab (but don’t yet begin packet
capture). Enter “http” (just the letters, not the quotation marks) in the display-filter-specification
window, so that only captured HTTP messages will be displayed later in the packet-listing window.
(We’re only interested in the HTTP protocol here, and don’t want to see the clutter of all captured
packets).    
* iii. Wait more than one minute (we’ll see why shortly), and then begin Wireshark packet capture.    
* iv. Enter the following into your browser    
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file1.html   
Your browser should display a very simple, one-line HTML file.   
* v. Stop Wireshark packet capture.   
  
**By looking at the information in the HTTP GET and response messages, answer the following**  
**questions**.   
* 1. Is your browser running HTTP version 1.0 or 1.1? What version of HTTP is the server running?   
** ![Screenshot (4)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/11ce8b76-028a-4074-b82b-2a7495a4ba43)     
 Ans: HTTP version 1.1 same as the server version   

* 2. What languages (if any) do your browser indicate that it can accept to the server?   
** ![Screenshot (5)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/df1caff8-bd17-410a-8a80-aea3bf36cf7f)   
 Ans: the type of language used is en-us,en
* 3. What is the IP address of your computer? Of the gaia.cs.umass.edu server?   
* 4. What is the status code returned from the server to your browser?  
** ![Screenshot (6)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/aded494d-682b-455b-81d7-e49fa6094337)
Ans: HTTP/1.1 200 OK\r\n

* 5. When was the HTML file that you are retrieving last modified at the server?  
** ![Screenshot (7)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9f56ce3d-cfaa-42d0-bba6-38b483ffb104)   
Ans: Tue, 20 Apr 2004 13:17:00 GMT\r\n

* 6. How many bytes of content are being returned to your browser?   
** ![Screenshot (8)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/30e8b196-654f-4cdb-adb4-f9526f363e7c)    
Ans:1272\r\n

* 7. By inspecting the raw data in the packet content window, do you see any headers within the data that are not displayed in the packet-listing window? If so, name one.
** 


