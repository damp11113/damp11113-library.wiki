# PyserSSH - Usage Guide

**Moved to https://github.com/damp11113/PyserSSH/**

PyserSSH is a simple SSH server allowing users to connect via SSH and perform various actions based on their permissions.

### Features
- [x] Authentication
- [x] Shell
- [x] SFTP
- [ ] Server Status

### Sample Usage
```python
import os
from damp11113.PyserSSH import SSHServer, AccountManager, wait_input
import damp11113

Account = AccountManager()
Account.add_account("admin", "", ["All"])
Account.add_account("damp11113", "12345", ["write"])
Account.set_prompt("damp11113", "#")

ssh = SSHServer(Account)

@ssh.on_user("connect")
def on_connect(channel, user):
    print(f"User connected: {user} from {channel.getpeername()}")

@ssh.on_user("command")
def on_command(channel, command, user):
    print(f"User command input: {command} from {user}")
    if command == "exit":
        channel.close()
    elif command == "stopserver":
        passcode = damp11113.rannum(1000, 9999)
        print(f"passcode for stop server: {passcode}")
        inpasscode = int(wait_input(channel, prompt="passcode for stop server: "))
        if inpasscode == passcode:
            ssh.stop_server()

print("Listening for connections...")
ssh.run(os.path.join(os.path.dirname(os.path.realpath(__file__)), 'private_key.pem'))
```
### Demo
https://github.com/damp11113/damp11113-library/assets/64675096/0dbec8c6-4050-41f2-8f44-2d3f7a9fe7fc


