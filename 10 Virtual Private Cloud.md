### **Ops 301 Class 10 - Virtual Private Cloud**

### **Reading**

#### [What is a virtual private cloud (VPC)?](https://www.cloudflare.com/learning/cloud/what-is-a-virtual-private-cloud/)

#### **Why topic matters**

- It is essential as future cybersecurity / IT professionals that we familiarize ourselves with AWS services adn the cloud.

#### **Reading Notes - What is a virtual private cloud (VPC)?**

- **How can one host within a VPC any services that need to be public?**
    - Network Address Translation (NAT) - matches private IPs to a public IP for connections with public Internet

- **What are examples of services that would live in the publicly-accessible part of the VPC? The privately-accessible part?**
    - **Public** - hosted website or application, pubically shared file server / database, DNS servers, web servers
    - **Private** - Network Attached Storage (NAS), database servers, VPN services

- **What are the trade-offs of using a VPC vs traditional infrastructure?**
    - VPCs are far less expensive and signifcantly more scalable than traditional infrastructure
    - VPCs can be difficult to configure and maintain, also data is in the cloud, so you must depend on providers security

#### **Things I want to know more about**

- Who are the other primary VPC vendors and how do their offerings compare with AWS?