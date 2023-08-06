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
![Screenshot (10)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/5ac5b4b0-3df6-400f-9cd8-c5af03deae96)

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
![Screenshot (11)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/278b5cba-9be3-4287-abd8-80ab2ec416de)


***

## **TASK 2**
# **2. Before performing the steps below, ensure your browser’s cache is empty.**
• Start up your web browser, and make sure your browser’s cache is cleared, as discussed above.
• Start up the Wireshark packet sniffer
• Enter the following URL into your browser
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file2.html
Your browser should display a very simple five-line HTML file.
Quickly enter the same URL into your browser again (or simply select the refresh button on your
browser)
• Stop Wireshark packet capture and enter “http” in the display-filter-specification window, so that
only captured HTTP messages will be displayed later in the packet-listing window.

**Answer the following questions:**
* 8. Inspect the contents of the first HTTP GET request from your browser to the server. Do you see an
“IF-MODIFIED-SINCE” line in the HTTP GET?
ANS. no such IF-MODIFIED-SINCE content to see as per the observation   
![Screenshot (12)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/474f3441-129e-4997-a8f2-dc62fa72147c)

* 9. Inspect the contents of the server response. Did the server explicitly return the contents of the
file? How can you tell?
![Screenshot (13)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/7cf90101-05b5-4171-91ca-9c8078a067cc)

* 10. Now inspect the contents of the second HTTP GET request from your browser to the server. Do you see an “IF-MODIFIED-SINCE:” line in the HTTP GET? What information follows the “IF-MODIFIEDSINCE:” header?   

modified content is available 



* 11. What is the HTTP status code and phrase returned from the server in response to this second
HTTP GET? Did the server explicitly return the file’s contents? Explain.

![Screenshot (14)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/0df05f46-a105-4fc3-9b91-8be8a9a00b8d)


***

## **TASK 3**
# **3. Start up your web browser, and make sure your browser’s cache is cleared, as discussed above.**
• Start up the Wireshark packet sniffer
• Enter the following URL into your browser
http://gaia.cs.umass.edu/wireshark-labs/HTTP-wireshark-file3.html
Your browser should display the rather lengthy US Bill of Rights.
• Stop Wireshark packet capture and enter “http” in the display-filter-specification window, so that
only captured HTTP messages will be displayed.

**Answer the following questions:**
* 12. How many HTTP GET request messages did your browser send? Which packet number in the
trace contains the GET message for the Bill or Rights?
![Screenshot (16)](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ca04e3b3-920e-41f1-8290-6ed8fe2607cd)

* 13. Which packet number in the trace contains the status code and phrase associated with the
response to the HTTP GET request?
<img width="960" alt="Screenshot (17)" src="https://github.com/SuzilSK/Internet-Protocol/assets/129137449/ba1d1c47-7ac4-45a6-8481-bdb6b3792662">

* 14. What is the status code and phrase in the response?
<img width="960" alt="Screenshot (18)" src="https://github.com/SuzilSK/Internet-Protocol/assets/129137449/d0fff5e2-6b83-42d8-80cb-097dc820dae0">

* 15. How many data-containing TCP segments were needed to carry the single HTTP response and the text of the Bill of Rights?


***

## **TASK 4**
* # 4. Finally, let’s try visiting a website that is password-protected and examining the sequence of HTTP messages exchanged for such a site. The URL http://gaia.cs.umass.edu/wiresharklabs/protected_pages/HTTP-wireshark-file5.html is password protected. The username is “Wireshark-students” (without the quotes), and the password is “network” (again, without the quotes). So, let’s access this “secure” password-protected site. Go Through this link before answering this question: HTTP Authentication Schemes (userland.com)
Do the following:
• Make sure your browser’s cache is cleared, as discussed above, and close your browser. Then, start
up your browser
• Start up the Wireshark packet sniffer
• Enter the following URL into your browser http://gaia.cs.umass.edu/wiresharklabs/protected_pages/HTTP-wiresharkfile5.html Type the requested username and password into
the pop-up box.
• Stop Wireshark packet capture and enter “http” in the display-filter-specification window, so that
only captured HTTP messages will be displayed later in the packet-listing window.

**Answer the following questions:**
* 16. What is the server’s response (status code and phrase) in response to the initial HTTP GET message from your browser?
<img width="960" alt="Screenshot (19)" src="https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a8b412e5-5505-4d0c-aeda-907beb97277f">

* 17. When your browser sends the HTTP GET message for the second time, what new field is included in the HTTP GET message?
<img width="960" alt="Screenshot (20)" src="https://github.com/SuzilSK/Internet-Protocol/assets/129137449/3b4d5b23-3b39-48b6-8211-948f24765ad7">
