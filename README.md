# 4. Execution of Network Commands

## AIM  
Use of network commands in a real-time environment.

## Software  
- Command Prompt  
- Network Protocol Analyzer

## Procedure  
To do this experiment, follow these steps:

Students have to understand basic networking commands such as:

- `tcpdump`
- `netstat`
- `ifconfig`
- `nslookup`
- `traceroute`

Additionally, capture **ping** and **traceroute** PDUs using a **network protocol analyzer**.

This includes all commands related to **network configuration**, such as:

- Switching to **privileged mode** and **normal mode**
- Configuring **router interfaces**
- Saving the configuration to **flash memory** or **permanent memory**

### This includes the following commands:

- Configuring the router commands  
- General commands to configure network  
- Privileged mode commands of a router  
- Router processes & statistics  
- IP commands  
- Other IP commands (e.g., `show ip route`)

---

## Program

### `client.py`

```python

import socket

s = socket.socket()
s.connect(('localhost', 8000))

while True:
    hostname = input("Enter the website you want to ping (or type 'exit' to quit): ")

    s.send(hostname.encode())

    if hostname.lower() == 'exit':
        break

    print(hostname)

s.close()

```
### `server.py`
``` python

import socket

s = socket.socket()
s.bind(('localhost', 8000))
s.listen(1)

print("Server is waiting for connection...")

c, addr = s.accept()
print("Client connected")

while True:
    hostname = c.recv(1024).decode()

    if not hostname or hostname.lower() == 'exit':
        break

    print("Client:", hostname)

c.close()
s.close()

```

## Output

# client 
<img width="812" height="241" alt="image" src="https://github.com/user-attachments/assets/41f9222a-4a78-4f4f-8ba9-96fadcfc4e3a" />

# Server

<img width="545" height="202" alt="image" src="https://github.com/user-attachments/assets/06f42d60-8fea-4ac8-a793-556da1e410c0" />


## Result
Thus Execution of Network commands Performed 
