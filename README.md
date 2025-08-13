## Echoserver
Echo server and client using python socket

## Name : Infant Jesus S
## Register Number : 21224240058
## Date : 13-08-2025

## AIM:
To develop a simple webserver to serve html programming pages.

## DESIGN STEPS:

## Step 1:
HTML content creation is done

## Step 2:
Design of webserver workflow

## Step 3:
Implementation using Python code

## Step 4:
Serving the HTML pages.

## Step 5:
Testing the webserver

## PROGRAM (SERVER):
~~~
import socket
HOST = '127.0.0.1' 
PORT = 65432 
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.bind((HOST, PORT))
    s.listen()
    print(f"Server started. Listening on {HOST}:{PORT}...")
    conn, addr = s.accept()
    with conn:
        print(f"Connected by {addr}")
        while True:
            data = conn.recv(1024)
            if not data:
                break
            conn.sendall(data)
~~~

## PROGRAM (CLIENT):
~~~
import socket
HOST = '127.0.0.1' 
PORT = 65432
with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
    s.connect((HOST, PORT))
    while True:
        message = input("Enter message (or 'exit' to quit): ")
        if message.lower() == 'exit':
            break
        s.sendall(message.encode())
        data = s.recv(1024)
        print(f"Echo from server: {data.decode()}")
~~~
## Architecture Diagram
~~~
+--------------------------+
|  User's Web Browser      |
|  (Client: Chrome/Firefox)|
+-----------+--------------+
            |
            |  HTTP Request (GET /)
            v
+-----------+--------------+
|   Python Web Server      |
| (http.server + Handler)  |
| - Listens on Port 8000   |
| - Handles GET Requests   |
| - Sends HTML Response    |
+-----------+--------------+
            |
            |  HTML Response
            v
+--------------------------+
|  User Sees Rendered Page |
|  <h1>Hello Web Server</h1>|
+--------------------------+
~~~

##  OUTPUT
##  CLIENT OUTPUT:

<img width="1908" height="1102" alt="image" src="https://github.com/user-attachments/assets/11fd6ce7-9afc-4a0b-855f-5e27db8e48a7" />

## SERVER OUTPUT:

<img width="1918" height="1138" alt="image" src="https://github.com/user-attachments/assets/b3267b01-9de2-408d-9e8f-3f0d886609ee" />

## RESULT:

The program is executed succesfully
