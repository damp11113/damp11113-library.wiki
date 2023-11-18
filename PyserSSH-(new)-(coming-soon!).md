## PyserSSH - Usage Guide

### Introduction
PyserSSH is a simple SSH server allowing users to connect via SSH and perform various actions based on their permissions.

### Getting Started
- The script initiates an SSH server allowing users to connect.
- It listens on a specific host and port.

### Features
- **Authentication**: Users can log in using defined accounts and their corresponding passwords.
- **Commands**: Users can execute commands once logged in.
- **Permissions**: Different users have different permissions (`All`, `write`, etc.) to execute commands.
- **SFTP Support**: Optional SFTP (Secure File Transfer Protocol) support for file management.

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

### FAQ
#### How to Add Users?
- To add users, modify the `AccountManager` section within the script.
- Use the `add_account` method to create new user accounts.

#### Can Users Execute Specific Commands?
- Yes, users have permissions defined in their accounts.
- Use the `set_permissions` method in `AccountManager` to set specific permissions for users.

#### How to Stop the Server?
- A specific command (`stopserver`) can stop the server.
- It requires a passcode that's generated when the command is requested.
