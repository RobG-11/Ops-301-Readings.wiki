### **Ops 301 Class 02 - Network scanning with NMAP**

### **Reading**

#### [What is a Port Scanner and How Does it Work?](https://www.varonis.com/blog/port-scanning-techniques)

#### [Common Ports](https://www.professormesser.com/network-plus/n10-008/n10-008-video/common-ports-n10-008/)

#### **Why topic matters**

- Port scanners are an essential tool for cybersecurity, and understanding the port numbers for specific services help with issue identification.

#### **Reading Notes - What is a Port Scanner and How Does it Work?**

- **What is a port?** - virtual location where networking communication starts and ends
    - Two network port types (TCP & UDP) on a computer (65,536 ports x 2 = 131,,082)
        - Destination port number is stored in packet
        - Services listen on specific ports
    - First 1023 TCP ports are "well-known" ports reserved for specific apps (IANA issues)
        - TCP ports 1024-49151 are available and can be registered with IANA
        - Ports 49152 and higher require no registration

- **What does a port scanner send to a port to check the current status?**
    - TCP or UDP packet

- **When a port scanner sends a request to connect, what are the three possible responses? Describe them.**
    - **Open, Accepted** - connection established, computer prepared for instructions response
    - **Closed, Not Listening** - not available response
    - **Filtered, Dropped, Blocked** - no response

- **What is the difference between TCP and UDP?**
    - TCP is a connection-oriented protocol that uses a 3-way handshake to establish a connection, and includes verification of receipt of data
    - UDP is connection-less protocol that does not use verification of receipt of data, faster but less reliable then TCP

#### **Reading Notes - Common Ports**

- **List and describe the ports used for the following:**
    - **Telnet (tcp/23)** - Telecommunication Network
        - Enables remote login & console access but does NOT encrypt traffic
    - **SSH (tcp/22)** - Secure Shell - Encrypted comms link 
        - Works the same as Telnet but encrypts traffic, often used with switch, router, or firewall remote configuration
    - **DNS (udp/53)** - Domain Name System - converts domain names (espn.com) into IP addresses
        - tcp/53 can be used for larger transfers
    - **SMTP (tcp/25) PT (tcp/587) TLS** - Simple Mail Transfer Protocol - server to server outbound email communications
        - Inbound email comms typically uses IMAP or POP3
    - **POP3 (tcp/110) PT (tcp/995) TLS** - Post Office Protocol v3 - basic mail functionality, limited flexibility
    - **IMAP4 (tcp/143) PT (tcp/993) TLS** - Internet Message Access Protocol v4 - manage email from multiple devices
    - **TFTP (udp/69)** - Trivial FTP - simple PT file transfer app, no authentication, read & write files
    - **FTP (tcp/20) active mode data (tcp/21) control** - PT file transfer, user & pass, full file system functionality
    - **SFTP (tcp/22)** - Secure FTP - uses SSH for FTP, provides remote file system functionatilty
    - **DHCP (udp/67, udp/68)** - Dynamic Host Configuration Protocol - requires DHCP server, used to auto-assign IP configurations
        - IPs assigned is real time from designated pool
        - IPs set to expire (often released after 24h) so must be renewed
        - DHCP server can also assigned MAC's to IPs
    - **HTTP (tcp/80)** - Hypertext Transfer Protocol - browser and app comms, PT
    - **HTTPS (tcp/443)** - HTTP secure - historically used Secure Sockets Layer (SSL), now uses Transport Layer Security (TLS)
    - **SNMP (udp/161)** - Simple Network Management Protocol - provides network stats (v1 & v2 PT, v3 standard/encrypted/auth)
        - **SNMP Trap (udp/162)** - provides alerts & notifications from network devices
    - **syslog (udp/514)** - consolidated system log, integrated into SIEM, requires a lot of storage space
    - **RDP (tcp/3389)** - Remote Desktop Protocol (windows) - remote share desktop, RDP services for access
    - **NTP (udp/123)** - Network Time Protocol - syncs time for network devices & their logs, auto-updates, accurate
    - **SIP (tcp/5060, tcp/5061)** - Session Initiation Protocol - signaling protocol, set up, tear-down, and set parmaters for phone call (VOIP)
    - **SMB (tcp/445) NetBIOS-less** - Server Message Block (windows) - file & printer sharing, direct comms, also called CIFS
    - **LDAP (tcp/389)** - Lightweight Directory Access Protocol - store & retrieve network info from directory
        - **LDAPS (tcp/636)** - LDAP secure - non-standard LDAP over SSL
    - **MS-SQL (tcp/1433)** - MS Strcutured Query Language - Database Manament System (DBMS)
        - **Oracle SQL *Net (tcp/1521)** - also called Oracle Net of Net8
        - **MySQL (tcp/3306)** - open source database acquired by Oracle
    - **Ping** - uses ICMP so no port is used, uses types and codes instead (echo request & echo reply)

#### **Things I want to know more about**

- Which ports are most commonly exploited?
- How to configure network devices to filter these ports