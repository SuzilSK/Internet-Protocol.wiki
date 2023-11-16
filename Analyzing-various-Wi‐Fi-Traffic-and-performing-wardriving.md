# 1.Capture various Wi-Fi traffic as per the below instructions:   
## Open Wi-Fi (No Password) -Personal      
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c7113404-6662-471f-8a31-9caf2e1eedb2)     

Secuity reason was we where able to moniter all the users that connect to open source network.     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f8ff3cd2-a16f-4bc3-9b09-e41e8ab8609e)     

## Wi-Fi with WPA2 – Personal (As an insider)      
a. Analyse the Wi-Fi header parameters for each of the traffic files captured.      
Probe Request     
  
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/95ede3b6-7b22-40ec-810f-0e54ecc29b17)     

Probe Response

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8309318d-9722-4fe9-a2ae-005c997bf7d5)

Authentication Request    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f5dd095b-eb36-4616-9f25-f1bb23bf47f7)   

Authentication Response     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c4b474cc-5814-48f0-bba5-791062958c95)     

Association Request    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/68eb4c44-ab3e-42bc-8177-5d5d2f5256dc)      
   
Association Response     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8c7ac4de-c76b-437b-8522-b2be2b79d05b)      

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process. The below screenshot will give the information of 4 way handshake which has EAPOL protocol.     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/2578e20a-fa97-425a-b108-8dfdf57db65e)      

## Wi-Fi with WPA2 – Personal (As an outsider)      

b. Capture the 4-way handshake of wpa2 and analyze the various keys transmitted during the process. As we are an outsider we will not be able to capture the handshake process.      

c. After capturing the traffic as an outsider, with the available information, try to identify the Wi-Fi header details.     

Beacon Frame      

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/c68c0a21-8eb5-4b54-ac2a-dcf929612f25)      

Probe Request     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f306e72c-5b30-4b80-8701-b3b5fa02a469)      

Probe Response     
 
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/3335d2f8-2d09-4859-b665-f9b23844e031)      

Acknowledgement       

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/9938f834-e863-4515-a982-b0bd3c6d34f3)      

Client making HTTPS request using Web Browser     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/68a3e8b4-1739-402c-9c72-47bed8ecf65d)     

## Wi-Fi with WPA2 – Enterprise      

a. Analyse the Wi-Fi header parameters for each of the traffic files captured.     

Beacon Frame    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/51b054f0-29ad-408e-b364-aa8981aac6f3)     

Probe Response     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/542dc3b4-2304-46cc-9e26-1a4d0b66592a)     

Acknowledgement    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/8bc144e3-7ae6-44e1-afbd-39689a0ea202)     

Authentication    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/e3f5813c-4cfa-44a0-8236-83037d8b03ef)     

Request Identity      

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/4f45e860-c6c6-4fcf-aa8f-62ab389db99d)     

Response Identity      

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/0ba0a3af-36b5-447f-a0ca-01af24a16369)     

4 Way handshake     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/fc4ec721-56e3-4299-9329-95bba3ffd8db)      

Start    

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/b792a4c4-a87a-4491-8af4-c28c7257441d)    

f. Mark your observations on the difference between wpa2 personal and wpa2 enterprise on the protocol level using the traffic captured.      

The main difference between WPA2-Personal and WPA2-Enterprise is the credentials that are used.     
 
WPA2-Personal    
 
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/bfde5f54-b94b-4371-a469-6d4c7e830a23)      

WPA2-Enterprise     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/59f3386d-3116-4f9f-963e-5f038834ee22)     

## Perform wardriving using Wigile (Mobile application) and record your observations on various technical and sensitive details related to Wi-Fi which are available public.    

[ WigleWifi.csv](https://github.com/SuzilSK/Internet-Protocol/files/13381177/WigleWifi.csv)    

We are able to see the latitude and longitude location of the Access Point.     

We are also able to see the Channel in which the Access Point is broadcasting the beacons.    

We are able to see the AuthMode and MAC address of the Access Point.    

The KML file was imported to Google Earth and the location of the different access points were seen in the map.     

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f7b5b805-4e89-4b61-94c7-bcc683078906)    

