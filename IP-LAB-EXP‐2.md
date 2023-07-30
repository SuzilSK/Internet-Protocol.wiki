###  1. Understand PING and document it, then answer the following question:

* Use ping on google.com and document your results on the output you received. [Find the IP address, Time to live value, and round-trip time value from the results you got].

Using ping command on google.com we got the 
> IP address IPv6: 2404:6800:4007:824::200e   
> Time to live value: 58   
> round-trip time: Average=104ms   

* By default, ping will send 4 packets to check the details, here you must send 8 packets to check the output over google.com. Explain the purpose of doing it.

> from the command ping /n 8 google.com 8 packets can be sent instead of the default 4 is to gather more data points and get a more accurate connection of the network performance between the source computer and destination server. By increasing the number of packet calculation is more reliable, better assess and avoid any potential packet loss or fluctuations in latency.  

* Ping your local host. Explain the purpose of doing it.

> Pinging local host (i.e localhost or 127.0.0.1) is done to test the connectivity of the network on your own computer. While pinging the localhost we are sending packets to our own machine and checking if it responds back. This can help you verify that the TCP/IP stack and network interface are working correctly. It is a simple way to ensure that the network communication within your own system is functioning as expected.

