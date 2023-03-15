### **Ops 301 Class 03 - Network Segmentation**

### **Reading**

#### [CIDR Block Notation Explained in 2 Minutes](https://medium.com/@ethicalentrepreneur/cidr-block-notation-explained-in-2-minutes-1010ec0dbc15)

#### [What Is Network Segmentation and Why It Matters?](https://www.comptia.org/blog/security-awareness-training-network-segmentation)

### **Video**

#### [Classful Subnetting](https://www.professormesser.com/network-plus/n10-008/n10-008-video/classful-subnetting-n10-008/)

#### [VLANs and Trunking](https://www.professormesser.com/network-plus/n10-008/n10-008-video/vlans-and-trunking-n10-008/)

#### **Why topic matters**

- Understanding & performing network segmentation is important for network administrators.

#### **Reading Notes - CIDR Block Notation Explained in 2 Minutes**

- **What is CIDR notation? a CIDR block?**
    - **CIDR notation** - format for representing a CIDR block
    - **CIDR block** - range of IP addresses

- **How many octets are found in an IPv4 address?**
    - Four octets in an IPv4 address

- **Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**
    - 0-255

- **What does the final digit after the “/” represent in an IPv4 address?**
    - How many bits make up the subnet mask, indicates IP total addresses available

- **How many IP addresses are in the CIDR block 10.0.0.0/24?**
    - 2^8 = 256

#### **Reading Notes - What Is Network Segmentation and Why It Matters?**

- **In your own words, describe network segmentation**
    - Network segementation is essentially breaking up network to create separate broadcast domains and decrease the chance of collisions.

- **Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?**
    - Segmentation is still important in terms of organizing and maintaining a network.

- **What is a screened subnet?**
    - [Screened Subnet](https://www.techtarget.com/searchsecurity/definition/screened-subnet)
    - **"triple-homed firewall** - one firewall is used for three network interfaces
        - Adds perimeter network to support Defense in Depth (DiD) by isolating internal network from internet

- **Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?**
    - Non-repudation

#### **Things I want to know more about**

- Firewall configuration