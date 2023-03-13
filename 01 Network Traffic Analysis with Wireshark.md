### **Ops 301 Class 01 - Network Traffic Analysis with Wireshark**

### **Reading**

#### [Layers of OSI Model](https://www.geeksforgeeks.org/layers-of-osi-model/)

#### [What Is Wireshark and How Is It Used?](https://www.comptia.org/content/articles/what-is-wireshark-and-how-to-use-it)

### **Video**

#### [Understanding the OSI Model](https://www.professormesser.com/network-plus/n10-008/n10-008-video/understanding-the-osi-model-3/)

#### [Data Communication](https://www.professormesser.com/network-plus/n10-008/n10-008-video/data-communication/)

#### [Packet, routers, and reliability](https://www.youtube.com/watch?v=aD_yi5VjF78)

#### **Why topic matters**

- The OSI model is the foundation of modern networking and Wireshark is by far the most common network protocol analyzing tool used.

#### **Reading Notes - Layers of OSI Model**

- **What does “OSI” stand for?**
    - **Open Systems Interconnection** - Developed by the International Organization for Standardization (ISO) in 1984
        - Seven layers work together to move data across network
        - Network, Data Link, and Physical Layers also known as Lower Layers or Hardware Layers
        - Session, Presentation, and Application Layers also known as Upper Layers or Software Layers
        - Transport Layer connects Hardware layers with Software layers

- **List the 7 layers of the OSI model and what each one is responsible for**
    - **Physical Layer (1)** - physical connections, tx & rx bits, when receiving signal - converts to 1s and 0s for DLL (Layer 2)
        - Hub, Repeater, Modem, Cables are Physical Layer devices
        - **Layer 1 Functions**
            - **Bit synchronization** - provides clock that controls sender & receiver
            - **Bit rate control** - transmission rate (bps)
            - **Physical topologies** - bus, star, mesh, hybrid, etc.
            - **Transmission mode** - data flow direction (Simplex, Half-Duplex, Full-Duplex)
    - **Data Link Layer (DLL) (2)** - error free node-to-node delivery, transmits rx'd packet to host using MAC address
        - Switch & Bridge are Data Link Layer devices
        - Data Link layer is handled by NIC (Network Interface Card) and device drivers of host machines
        - **Two sublayers**
            - Logical Link Control (LLC)
            - Media Access Control (MAC)
        - **Layer 2 Functions**
            - **Framing** - transmits organized bits (frames), special bit patterns attached to beginning and end of frame
            - **Physical addressing** - MAC address of sender & receiver in frame header
            - **Error control** - detects and retransmits lost frames
            - **Flow Control** - establishes data flow parameters, amount of data that can be sent before receiving ACK
            - **Access control** - which device has control at given time
    - **Network Layer (3) :** - transmits data from one host to another on different network, routes packets through shortest path
        - Routers are primary networking devices used
        - Segment in Network layer referred to as Packet
        - **Layer 3 Functions**
            - **Routing** - identifies shortest most efficient route to host
            - **Logical Addressing** - defines addressing scheme, sender & receiver IPs placed in header by network layer
    - **Transport Layer (4)** - data = segments, end to end delivery of complete message, ACK of successful tranmission, retransmit capability
        - Transport Layer is **Heart** of OSI model, operated by OS, communicates with Application Layer by making system calls
        - **Sender's Side**
            - Transport layer rx's data from network layer, performs segmentation
            - Transport layer implements flow & error control, adds source & destination port numbers to header
        - **Recevier's Side**
            - Transport layer reads port number from header, forwards data, and reassembles segmented data
        - **Layer 4 Functions**
            - **Segmentation and Reassembly** - accepts data and breaks into smaller "segments" with headers and sequence numbers
            - **Service Point Addressing** - port address - special address required for delivery to correct process
        - **Services provided by transport layer**
            - **Connection-Oriented Service** - 3-phased process, MORE reliable & secure, uses ACKs to confirm receipt
                - Connection Establishment
                - Data Transfer
                - Termination / disconnection
            - **Connectionless service** - one-phase process
                - Includes Data Transfer, no ACK for receipt, faster, LESS reliable
    - **Session Layer (5)** - connection establishment, session maintenance, authentication, and security
        - **Layer 5 Functions**
            - **Session establishment, maintenance, and termination** - two processes establish, use, and terminate connection
            - **Synchronization** - add checkpoints (synchronization points) in data, helps identify errors
            - **Dialog Controller** - enables half or full duplex communications
    - **Presentation Layer (6)** - Translation Layer - app data extracted and manipulated into usable format
        - **Layer 6 Functions**
            - **Translation** - example, ASCII to EBCDIC
            - **Encryption/ Decryption** - tranforms data, CT & PT, key value used to encrypt & decrypt
            - **Compression** - reduces data size to be transmitted
    - **Application Layer (7)** - Desktop Layer - implemented by network apps, produce data to be transmitted, displays rx'd data
        - **Layer 7 Functions**
            - Network Virtual Terminal
            - FTAM-File transfer access and management
            - Mail Services
            - Directory Services

- **Which layers are the “hardware layers”? What does that mean?**
    - Hardware layers are lower layers 1-3. Primarily interact with hardware to perform operations.

- **Which layers are the “software layers”? What does that mean?**
    - Software layers are upper layers 5-7. Primarily interact with software to perform operations.

#### **Reading Notes - What Is Wireshark and How Is It Used?**

- **What is Wireshark?**
    - Wireshark is a network protocol analyzer that enables users to capture, filter, and display packets at a very detailed level for inspection
    - Very common tool used for network analysis and security

- **What is a packet?**
    - Smaller segment of a larger message, typically has a sequence number used to reassmeble packet in correct order with other packets on delivery

- **What 3 high-level things does Wireshark accomplish?**
    - **Packet Capture** - listens for & captures packets in real-time
    - **Filtering** - parse through packet captures to find specific info
    - **Visualization** - visualizes conversations & network streams

#### **Things I want to know more about**

- What are the other mainstream protocol analyzers available?
- How can an adversary use wireshark to collect information on or exploit a network?