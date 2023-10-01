PyserSSH is a simple SSH server
# feature

This is **Testing Version** of PyserSSH may be a bug
- [x] User connect
- [x] Set Password
- [x] User OnType
- [x] Command history (Beta)


# Demo code
```py
from damp11113.PyserSSH import SSHServer
import os

CWD = os.path.dirname(os.path.realpath(__file__))

ssh = SSHServer("0.0.0.0", 2222, os.path.join(CWD, 'private_key.pem'))

@ssh.on_user("connect")
def on_connect(channel):
    print(f"User connected: {channel.getpeername()}")

@ssh.on_user("command")
def on_command(channel, command):
    print(f"User command input: {command}")
    if command == "exit":
        channel.close()
    # Handle the command logic here

@ssh.on_user("ontype")
def on_command(channel, key):
    print(f"User input: {key}")
    # Handle the command logic here

@ssh.on_user("disconnected")
def on_disconnect(peername):
    print(f"User disconnected: {peername}")


print("Listening for connections...")
ssh.run()# 
```
To use

default settings
- username: admin
- password: (enter)

To use `ssh admin@localhost -p 2222`