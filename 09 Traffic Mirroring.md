### **Ops 301 Class 09 - Traffic Mirroring**

### **Reading**

#### [How to capture network traffic ? SPAN vs TAP](https://accedian.com/blog/capture-network-traffic-span-vs-tap/)

### **Video**

#### [Logs and Monitoring](https://www.professormesser.com/network-plus/n10-008/n10-008-video/logs-and-monitoring-n10-008/)

#### **Why topic matters**

- Port mirroring is an essential task that supports many different aspects of network maintenance and security.

#### **Reading Notes - How to capture network traffic ? SPAN vs TAP**

- **What are the differences between SPAN and TAP?**
    - **SPAN (roving analysis)** - mirrors traffic by forwarding copy of specified packets from one or more ports to another port
        - Port that receives mirrored traffic is typically an analysis device
        - Can be managed locally or remotely
        - **Advantages of port mirroring**
            - Low cost (embedded in most switches)
            - Configured remotely through IP or Console port
            - Only way to capture intra-switch traffic
            - Dood way to capture traffic on several ports at once
        - **Disadvantages of port mirroring**
            - Not adequate for fully utilized full-duplex links (packets may be dropped)
            - Filters out physical errors
            - Impact on the switch’s CPU
            - Can alter the timing of the frame (with an impact on response time analysis)
            - SPAN has a lesser priority than port to port data transfer
    - **Network Terminal Access Point (TAP)** - hardware which can passively capture traffic on network, monitors traffic between two points
        - Likely the best way to capture traffic from a physical cable
        - Three ports: A, B, and Monitor port
        - Network cable between A and B is replaced with two cables, with monitor port connected to both A & B
        - **Advantages of TAP**
            - No risk of dropped packets
            - Monitoring of all packets
            - Provides full visibility, including congestion situations
        - **Disadvantages of TAP**
            - Device may require two listening interfaces on the analysis device
            - Costly
            - No visibility on intra-switch traffic
            - Not appropriate for the observation of a narrow traffic range

- **What types of network devices can support network traffic mirroring?**
    - Switches, routers, firewalls, network TAPs

- **How can network traffic mirroring be used for network security?**
    - Intrusion Detection (IDS), Intrusion Prevention (IPS), Network monitoring, Forensics

- **Are there any legal or ethical considerations when using network traffic mirroring?**
    - If personnel information or PII is mirrored this can be an ethical consideration
    - If used there should be a strict policy in place that restricts access to personal email, banking, or any non-work related personal websites

#### **Things I want to know more about**

- How often do attackers try to utilize port mirroring after establishing persistance?
- How do they avoid detection?