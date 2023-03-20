### **Ops 301 Class 06 - Network Address Translation**

### **Reading**

#### [Network Address Translation (NAT)](https://www.geeksforgeeks.org/network-address-translation-nat/)

### **Video**

#### [Network Address Translation](https://www.professormesser.com/network-plus/n10-007/network-address-translation-3/)

#### [Common Network Types](https://www.professormesser.com/network-plus/n10-007/common-network-types/)

#### [IPv4 and IPv6 Addressing](https://www.professormesser.com/network-plus/n10-007/ipv4-and-ipv6-addressing/)

#### **Why topic matters**

- NAT is the foundation of modern networking and the reason we are able to still use the IPv4 address scheme.

#### **Reading Notes - Network Address Translation (NAT)**

- **What is the main purpose for implementing NAT on a network?**
    - Enable multiple devices to access Internet through single public IP by translating private IP to public IP
        - Also does translation of port numbers, masks port of host with another port in the packet
        - NAT is typically implemented by a router (border) or firewall
    - **Border Router** - one interface inside network and one interface outside network
- **At what layer of the OSI model does NAT happen?**
    - Network Layer (Layer 3)
- **What happens to packets when NAT runs out of addresses in the pool of available IPs?**
    - Packets are dropped and ICMP host unreachable packet is sent in response
- **What disadvantage does using NAT pose for routers?**
    - Process of translation can result in switching delays
    - Some apps won't work with NAT enabled
    - Complicated tunneling protocols (IPsec)
    - Router modifies port numbers at network layer (normally only done on transport layer)

#### **Things I want to know more about**

- Who came up with this brilliant concept?
- What is the way forward, will IPv6 need to be implemented in the near future?