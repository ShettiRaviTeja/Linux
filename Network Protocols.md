# SSH (Secure Shell)
- SSH is a network protocol that allows us to securely connect to and control another computer or server remotely.
- SSH allows you to access Server B's terminal from Server A and execute commands remotely.
- ssh ravi@192.168.1.100
  - ssh : Command to establish an SSH connection.
  - ravi : Username on the remote server.
  - 192.168.1.100 : IP address of the remote server.
- Remember:
  - Protocol: SSH
  - Transport protocol: TCP
  - Default port: 22
- Why TCP?
  - Because SSH requires a reliable connection between the client and server.
  - TCP helps ensure reliable, ordered delivery of data.
 
## How does SSH work?
- Imagine Server A wants to connect to Server B.
  Step 1: Server A sends a connection request to Server B on port 22.
  Step 2: Server B responds if its SSH service is running and accessible.
  Step 3: Both systems establish secure encryption parameters.
  Step 4: Server A authenticates itself using a password or SSH key.
  Step 5: Once authentication succeeds, Server A gets remote terminal access to Server B.
- systemctl status sshd : Used whether the ssh is running in our Linux server.

# FTP - File Transfer Protocol
- FTP is used to transfer files between two computers over a network.
- Similarly, you can download files from the remote server to your local machine.
- Before going further, remember these two terms:
  - Upload: Local machine → Remote server.
  - Download: Remote server → Local machine.
- FTP uses a client-server architecture.
- There are two components:
  1. FTP Client: The computer that requests file transfers.
  2. FTP Server: The computer that stores files and provides file-transfer services.
- FTP traditionally uses two TCP ports:
  - Port 21
  - Port 20
## Port 21 : Control Connection
- Used for sending commands between the FTP client and server.
- Examples:
  - Login
  - List files
  - Change directories
  - Request file transfers
## Port 20 : Data Connection
- Used for transferring actual file data in traditional active FTP mode.
- One important point: In passive FTP mode, the server uses a negotiated port for the data connection instead of always using port 20.

- Traditional FTP is insecure.
- Important interview point:
  SFTP and FTPS are different protocols.
  SFTP works over SSH, generally using port 22.
  FTPS is FTP secured using TLS.

# HTTP - Hypertext Transfer Protocol
- HTTP is a protocol used for communication between a client and a web server.
