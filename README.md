# 3a.CREATION FOR ECHO CLIENT AND ECHO SERVER USING TCP SOCKETS
NAME:SAKTHIVEL B

REG NO:212225230240

# AIM
To write a python program for creating Echo Client and Echo Server using TCP
Sockets Links.
## ALGORITHM:
1. Import the necessary modules in python
2. Create a socket connection to using the socket module.
3. Send message to the client and receive the message from the client using the Socket module in
 server .
4. Send and receive the message using the send function in socket.
## PROGRAM
CLIENT:
```
import socket

s = socket.socket()
s.connect(('localhost', 8000))

print("Connected to Echo Server")

while True:
    msg = input("Enter a message: ")

    if msg.lower() == "exit":
        break

    s.send(msg.encode())

    data = s.recv(1024).decode()

    print("Echo from server:", data)

s.close()
```

SERVER:
```
import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(5)

print("Echo Server waiting for client...")

c, addr = s.accept()
print("Client connected:", addr)

while True:
    data = c.recv(1024).decode()

    if not data:
        break

    print("Received from client:", data)

    c.send(data.encode())

c.close()
s.close()
```
## OUPUT
CLIENT:
<img width="1102" height="322" alt="Screenshot 2026-11-27 092028" src="https://github.com/user-attachments/assets/bb46d0dc-1719-4b61-8018-b45d76456b82" />

SERVER:
<img width="1092" height="277" alt="Screenshot 2026-11-27 092006" src="https://github.com/user-attachments/assets/5c8ddfe1-140a-4730-b611-989c528397a8" />


## RESULT
Thus, the python program for creating Echo Client and Echo Server using TCP Sockets Links 
was successfully created and executed.
