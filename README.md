# 3c.CREATION FOR FILE TRANSFER USING TCP SOCKETS
## AIM
To write a python program for creating File Transfer using TCP Sockets Links
## ALGORITHM:
1. Import the necessary python modules.
2. Create a socket connection using socket module.
3. Send the message to write into the file to the client file.
4. Open the file and then send it to the client in byte format.
5. In the client side receive the file from server and then write the content into it.
## PROGRAM
developed by:Shanmuga priya K
Register no: 212225040401
# server.py
```
import socket

s = socket.socket()
s.bind(('localhost', 12345))
s.listen(1)

print("Waiting for client...")
c, addr = s.accept()
print("Client connected")

filename = "sample.txt"

with open(filename, "rb") as f:
    data = f.read()

c.send(data)
print("File sent successfully")

c.close()
s.close()
```
# client.py
```
import socket

s = socket.socket()
s.connect(('localhost', 12345))

data = s.recv(1024)

with open("received.txt", "wb") as f:
    f.write(data)

print("File received successfully")

s.close()
```
## OUPUT
<img width="1917" height="1078" alt="image" src="https://github.com/user-attachments/assets/fdb6d791-6a9f-405c-b8ec-3cefdc277862" />

## RESULT
Thus, the Python program for simulating the File transfer using TCP was successfully executed.
Thus, the python program for creating File Transfer using TCP Sockets Links was 
successfully created and executed.
