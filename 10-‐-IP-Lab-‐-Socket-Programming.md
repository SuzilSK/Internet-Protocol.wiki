# IP Lab Socket Programming

## 1-Client, 1-Server communication without Encryption

**Server.py**

```
import time, socket, sys

print("\nWelcome to Chat Room\n")
print("Initialising....\n")
time.sleep(1)

s = socket.socket()
shost = socket.gethostname()
ip = socket.gethostbyname(shost)
print(shost, "(", ip, ")\n")

host = input("Enter server address: ")
name = input("Enter your name: ")
port = 1234
print("\nTrying to connect to ", host, "(", port, ")\n")
time.sleep(1)

s.connect((host, port))
print("Connected...\n")
s.send(name.encode())

s_name = s.recv(1024)
s_name = s_name.decode()
print(s_name, "has joined the chat room\nEnter [e] to exit chat room\n")

while True:
    message = s.recv(1024)
    message = message.decode()
    print(s_name, ":", message)
    message = input("Me : ")
    
    if message == "[e]":
        message = "Left chat room!"
        s.send(message.encode())
        print("\n")
        break
    s.send(message.encode())
```

***

**Client.py**

```
import time, socket, sys

print("\nWelcome to Chat Room\n")
print("Initialising....\n")
time.sleep(1)

s = socket.socket()
host = socket.gethostname()
ip = socket.gethostbyname(host)
port = 1234
s.bind((host, port))
print(host, "(", ip, ")\n")

name = input("Enter your name: ")
s.listen(1)
print("\nWaiting for incoming connections...\n")
conn, addr = s.accept()
print("Received connection from ", addr[0], "(", addr[1], ")\n")

s_name = conn.recv(1024)
s_name = s_name.decode()
print(s_name, "has connected to the chat room\nEnter [e] to exit chat room\n")

conn.send(name.encode())

while True:
    message = input("Me : ")
    if message == "[e]":
        message = "Left chat room!"
        conn.send(message.encode())
        print("\n")
        break
    conn.send(message.encode())
    message = conn.recv(1024)
    message = message.decode()
    print(s_name, ":", message)
```

***

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/96e55e17-d9b5-4ff6-ab7e-f3e2aca68a09)

***

Capture output using Wireshark

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/443ebdfd-1157-45c7-acca-3bc90e595516)

***

## 1-Client, 1-Server communication using Encryption

**Server.py**

```
import socket
import rsa

# Load public and private keys from files
with open("public.pem", "rb") as f:
    public_key = rsa.PublicKey.load_pkcs1(f.read())
with open("private.pem", "rb") as f:
    private_key = rsa.PrivateKey.load_pkcs1(f.read())

server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = ('localhost', 54321)
server_socket.bind(server_address)
server_socket.listen(1)

print("Waiting for a connection...")

client_socket, client_address = server_socket.accept()
print(f"Connection from {client_address}")

while True:
    # Receiving message from client
    client_message = client_socket.recv(1024)
    print(client_message)
    client_message = rsa.decrypt(client_message, private_key)
    print("Client:", client_message.decode())

    # Sending message from server to client
    server_response = input("Server: ")
    client_socket.send(rsa.encrypt(server_response.encode(), public_key))

    if server_response.lower() == 'exit':
        break

client_socket.close()
server_socket.close()
```

***

**Client.py**

```
import socket
import rsa

client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server_address = ('localhost', 54321)
client_socket.connect(server_address)

# Load public and private keys from files
with open("public.pem", "rb") as f:
    public_key = rsa.PublicKey.load_pkcs1(f.read())
with open("private.pem", "rb") as f:
    private_key = rsa.PrivateKey.load_pkcs1(f.read())

while True:
    # Sending message from client to server
    client_message = input("Client: ")
    client_socket.send(rsa.encrypt(client_message.encode(), public_key))

    # Receiving message from server
    server_response = client_socket.recv(1024)
    print(server_response)
    server_response = rsa.decrypt(server_response, private_key)
    print("Server:", server_response.decode())

    if client_message.lower() == 'exit':
        break

client_socket.close()
```

***

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/23f4fab3-a4c8-45ca-949c-495e9c532f09)

***

Capture output on Wireshark

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/40efb3d4-8ea4-4db2-863e-5ff7630167e9)

***
## 1-Server, 2-Clients communication using Encryption (With Key-Generation)

**Server.py**

```
import socket
import threading
import rsa

# generating the public key and the private key

public_key, private_key = rsa.newkeys(1024)

with open("public.pem", "wb") as f:
    f.write(public_key.save_pkcs1("PEM"))

with open("private.pem", "wb") as f:
    f.write(private_key.save_pkcs1("PEM"))

# Define the server host and port
HOST = '0.0.0.0'  # Use '0.0.0.0' to accept connections from any IP address
PORT = 12345

# Create a socket
server_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Bind the socket to the host and port
server_socket.bind((HOST, PORT))

# Listen for incoming connections
server_socket.listen(2)  # Allow up to 2 clients to connect

# List to hold client connections
client_connections = []

def handle_client(client_socket):
    while True:
        try:
            message = client_socket.recv(1024)
            print(message)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            plain_text = plain_text.decode('utf-8')
            print(plain_text)
            if plain_text=='exit':
                    break
            if not message:
                break

            # Broadcast the message to all connected clients
            for connection in client_connections:
                if connection != client_socket:
                    with open("public.pem", "rb") as f:
                        public_key = rsa.PublicKey.load_pkcs1(f.read())
                    plain_text = rsa.encrypt(plain_text.encode(),public_key)
                    #print(plain_text)
                    connection.send(plain_text)
        except ConnectionResetError:
            break

    # Remove the disconnected client from the list
    client_connections.remove(client_socket)
    client_socket.close()

while True:
    print("Server is listening for incoming connections...")
    client_socket, client_address = server_socket.accept()
    print(f"Accepted connection from {client_address}")
    client_connections.append(client_socket)

    # Create a new thread to handle the client
    client_thread = threading.Thread(target=handle_client, args=(client_socket,))
    client_thread.start()
```

***

**Client.py**

```
import socket
import threading
import rsa
# Define the server host and port
HOST = '10.11.131.8'  # Change this to the server's address
PORT = 12345

def receive_messages(client_socket):
    while True:

        try:
            message = client_socket.recv(1024)
            with open("private.pem", "rb") as f:
                private_key = rsa.PrivateKey.load_pkcs1(f.read())
            plain_text = rsa.decrypt(message, private_key)
            if plain_text =='exit':
                break
            print("\n")
            print(f"Received: {plain_text.decode()}")
        except ConnectionResetError:
            print("Disconnected from the server.")
            break

# Create a socket for the client
client_socket = socket.socket(socket.AF_INET, socket.SOCK_STREAM)

# Connect to the server
client_socket.connect((HOST, PORT))

# Start a thread to receive and display messages
receive_thread = threading.Thread(target=receive_messages, args=(client_socket,))
receive_thread.start()

# Send messages to the server
while True:
    with open("public.pem", "rb") as f:
        public_key = rsa.PublicKey.load_pkcs1(f.read())
    message = input("Enter the message to send : ")
    msg = message
    if message == 'exit':
        break
    else:
        message = rsa.encrypt(message.encode(),public_key)
        client_socket.send(message)
        print(message)
```

***

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/a842d050-36c0-4d99-8f82-6dee06b1bc3c)

***

Capture output on Wireshark

![image](https://github.com/SuzilSK/Internet-Protocol/assets/129137449/b7714527-0e28-4118-a2ca-373b9f64e375)

***
***



