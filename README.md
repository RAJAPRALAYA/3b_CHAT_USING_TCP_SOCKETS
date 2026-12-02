# 3b.CREATION FOR CHAT USING TCP SOCKETS
## AIM
To write a python program for creating Chat using TCP Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server
4. Send and receive the message using the send function in socket.
## PROGRAM
# Server
```

import socket

s = socket.socket()
s.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)

s.bind(('localhost', 8080))
s.listen(5)

print("Server is waiting for client...")

c, addr = s.accept()
print("Client connected:", addr)

while True:
    ClientMessage = c.recv(1024).decode()

    if not ClientMessage:
        break

    print("Client>", ClientMessage)

    msg = input("Server> ")
    c.send(msg.encode())

    if msg.lower() == 'exit':
        break

c.close()
s.close()

```
# Client
```
import socket

s = socket.socket()
s.connect(('localhost', 8080))

while True:
    msg = input("Client> ")
    s.send(msg.encode())

    if msg.lower() == 'exit':
        break

    print("Server>", s.recv(1024).decode())

s.close()
```
## OUPUT
# Server
<img width="1420" height="190" alt="image" src="https://github.com/user-attachments/assets/56dec75f-d10e-4b8c-be89-ba5cb5bceeca" />

# Client
<img width="1423" height="198" alt="image" src="https://github.com/user-attachments/assets/9f58009d-35a1-414a-b63a-2558d2f8c777" />

## RESULT
Thus, the python program for creating Chat using TCP Sockets Links was successfully 
created and executed.
