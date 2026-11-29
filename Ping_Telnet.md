# Ping Command
- ping stands for Packet Internet Groper.
- It is a network troubleshooting utility used to check whether another device is reachable over an IP network.
- It uses ICMP (Internet Control Message Protocol).

## How does ping work?
- Suppose you have two systems
- The communication happens in two steps:
  1. Machine A sends an ICMP Echo Request to Machine B.
  2. Machine B responds with an ICMP Echo Reply, if it is configured to respond.
- If Machine A receives the reply, it indicates that Machine B is reachable through that network path.

##Basic Ping Commands
1. Ping using an IP address
 - ping 192.168.1.20
 - This checks connectivity to the destination IP address.
2. Ping using a domain name
  - ping google.com
  - This checks connectivity using a domain name.
  - Here, DNS resolution happens first to obtain the destination IP address.
3. Send a specific number of packets
  - ping -c 4 google.com
  - -c specifies the number of packets to send.
  - Here, Linux sends four ICMP Echo Requests and stops.
4. Set the packet size
  - ping -s 100 google.com
  - -s specifies the number of data bytes in each ICMP Echo Request.
5. Set the time interval
  - ping -i 2 google.com
  - This sends a packet every two seconds.

## What is TTL in Ping
- TTL stands for Time To Live
- It determines how many router hops an IP packet can pass through before being discarded.
- Example : 64 bytes from 192.168.1.20: icmp_seq=1 ttl=64 time=0.45 ms
- Here, TTL is 64
- Each router that forwards an IP packet normally decreases its TTL by one.
- If TTL reaches zero, the packet is discarded.

## Important Ping commands 
- ping IP : Check IP connectivity
- ping google.com : Check connectivity using a domain name
- ping -c 4 IP : Send four packets
- ping -i 2 IP : Send packets every two seconds
- ping -s 100 IP : Set packet data size
- Ctrl + C : Stop ping

# Telnet Command
- Telnet is a network protocol used to establish a remote connection to another computer over a TCP/IP network.
- It is also commonly used as a troubleshooting tool to check whether a particular TCP port is reachable.
- For example:
  - Suppose you have a Linux server:
    - Server IP: 192.168.1.100
    - SSH Port: 22
    - HTTP Port: 80
- You want to check whether SSH port 22 is accessible.
- You can execute: telnet 192.168.1.100 22
- If the TCP connection succeeds, the port is reachable.

## How does Telnet work?
- Suppose you have two machines:
- Telnet attempts to establish a TCP connection with the specified destination IP and port.
- If the connection is successful, you know that something is accepting TCP connections on that port.
- Important: A successful Telnet connection doesn't necessarily mean the application is working correctly. It only confirms that the TCP connection was established.

## Important Security Note
- Telnet is an outdated and insecure protocol for remote administration because it transmits data, including login credentials, without encryption.
- For secure remote administration, use SSH instead.
- However, Telnet can still be useful as a simple TCP connectivity testing tool.

# Netcat (nc) Command
## What is Netcat
- Netcat (nc) is a networking utility used to read and write data over TCP and UDP connections.
- It is commonly used for:
  - Checking whether a port is open.
  - Testing TCP connectivity.
  - Testing UDP connectivity.
  - Sending and receiving data between systems.
  - Troubleshooting network connections.
### Basic Syntax
- nc [options] (IP-address) (port)
- Example: nc -zv 192.168.1.100 22
#### Options:
- -z : Scan for listening ports without sending application data
- -v : Verbose output; displays detailed information
- -u : Use UDP instead of TCP
- -l : Listen for incoming connections
- -n : Do not perform DNS resolution
- -w : Set connection timeout

# Netstat Command
- Netstat (Network Statistics) is a Linux networking utility used to display network connections, listening ports, routing tables and network statistics.
## Important Netstat Commands
- A. Display all connections
  - netstat -a
- B. Display listening ports
  - netstat -l
- C. Display TCP connections
  - netstat -t
- D. Display UDP connections
  - netstat -u
- E. Display listening TCP ports
  - netstat -lt
- F. Display listening UDP ports
  - netstat -lu
- G. Display process information
  - netstat -tulnp
- H. Display the kernel routing table
  - netstat -r
