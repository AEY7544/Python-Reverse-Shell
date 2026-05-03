# Reverse Shell Project

This repository contains a simple reverse shell/backdoor proof-of-concept written in Python. It includes a server component for command-and-control and a client/backdoor that connects back to the server.

> WARNING: This code is for educational and authorized security testing only. Do not use it on systems you do not own or have explicit permission to test.

## Project Files

- `server.py`
  - Listens for incoming client connections.
  - Sends commands to the connected client.
  - Supports file download/upload, remote command execution, screenshots, and keylogger control.

- `reverse_shell.py`
  - Client/backdoor program that connects to the server.
  - Executes remote commands, transfers files, downloads files from URLs, takes screenshots, checks admin privileges, and starts a keylogger.
  - Attempts persistence by copying itself to `%appdata%\BackDoor.exe` and adding a registry autorun entry.

- `keylogger.py`
  - Keyboard logger using `pynput`.
  - Writes keystrokes to `%appdata%\keylogger.txt`.

- `reverse_shell.spec`
  - PyInstaller spec file for building the client into an executable.

- `build/` and `dist/`
  - Artifact directories created by PyInstaller.

## Requirements

- Python 3.8+
- `requests`
- `pynput`
- `mss`

## Setup and Usage

1. Install dependencies:

```powershell
pip install requests pynput mss
```

2. Run the server on the attacker machine:

```powershell
python server.py
```

3. Run the client/backdoor on the target machine:

```powershell
python reverse_shell.py
```

4. From the server shell, use supported commands:

- `cd <path>` - Change directory on the client.
- `download <path>` - Retrieve a file from the client.
- `upload <path>` - Send a file to the client.
- `get <url>` - Download a file to the client from the internet.
- `start <path>` - Start a program on the client.
- `screenshot` - Capture a screenshot on the client.
- `check` - Check whether the client is running with admin privileges.
- `keylog_start` - Start the keylogger on the client.
- `keylog_dump` - Retrieve logged keystrokes from the client.
- `q` - Exit the reverse shell.

## Notes

- The code is updated for Python 3.
- This repository contains malicious-like tooling; only use it in controlled environments.
- `reverse_shell.py` includes persistence logic that modifies the Windows registry.

## Ethical Use

Use this project only for:

- Personal learning
- Authorized penetration testing
- Security research in isolated labs

Unauthorized use is illegal and unethical.
