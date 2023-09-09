## 1.Use RIP protocol to enable the communications between all the systems    

![Screenshot from 2023-09-09 23-19-21](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/40dc56c4-7cb5-4fe2-910d-1ecf80e09759)
![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/32f05fac-2412-4339-bf92-f66220343007)

## 2.Use ACL to Block the traffic from one whole network (A) to an individual host (B1) in the other network(B). Except for the individual host(B1), other hosts (B2) from that network(B) should receive the traffic from the same source network(A).     

PC-PT PC2 will not communicate with network 1 but it will communicate to all other connected networks eg., Network 2 and 3
![ACL 1](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/f46d33c6-286c-407a-b2e1-f34c752a1909)
![ACL 2](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/2bab46f2-7d4b-4ab5-b4c1-be5c6920f43f)
![Screenshot from 2023-09-09 23-22-11](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/49c00806-6798-4bf4-9544-6040432b0449)

## 3.Configure telnet connection on any one of the routers. After this configuration, all systems should be able to take telnet of that router.    
![Telnet](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/1270c2c1-7e70-4cec-9950-793e62fd8ab6)

## 4.Create an ACL rule to block any one network from accessing only the telnet protocol of that router. But all other devices from other networks should be able to take telnet after this rule.    
![Screenshot from 2023-09-09 23-02-42](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/394431bf-fe15-4539-9dab-df39ecf1b203)
![Screenshot from 2023-09-09 23-29-29](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/db06f935-5a6b-47a5-92c8-aa87590e755d)

