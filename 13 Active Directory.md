### **Ops 301 Class 13 - Active Directory**

### **Reading**

#### [Active Directory](https://www.cyberark.com/what-is/active-directory/)

### **Video**

#### [DHCP Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dhcp-overview-n10-008/)

#### [Configuring DHCP](https://www.professormesser.com/network-plus/n10-008/n10-008-video/configuring-dhcp-n10-008/)

#### **Why topic matters**

- Active Directory is the foundation of Windows network administration.

#### **Reading Notes - Active Directory**

- **What exactly is “Active Directory” and what are the key services it provides?**
    - Microsoft’s directory and identity management service for Windows domain networks
    - **Active Directory Domain Services (AD DS)** – primary core service used to manage users and resources
        - Server running AD DS is a Domain Controller
    - **Active Directory Lightweight Directory Services (AD LDS)** – low-overhead version for directory-enabled apps
    - **Active Directory Certificate Services (AD CS)** – issuing & managing digital security certs
    - **Active Directory Federation Services (AD FS)** – sharing IAM info across orgs and enterprises
    - **Active Directory Rights Management Services (AD RMS)** – info rights management (access permissions)

- **What are the differences between a domain, forest, and tree in Active Directory?**
    - **Domain** - group of devices that share an AD database (codefellows.org)
    - **Tree** - group of domains that have common DNS root name (admin.codefellows.org, sales.codefellows.org)
    - **Forest** - group of Trees that share common schema, global catalog, and directory config
        - DO NOT have common DNS root name (often used as security boundary)

- **How can objects (e.g. users, devices) within a domain be grouped?**
    - **Organizational Units** - breaks organization into departments or units for ease of administration and delegation of resources

- **Explain the benefits of Active Directory, as you would to a family member.**
    - Active Directory enables parents to set limitations on what a child can and can't do, or when they can do something
    - Enables establishing a set of rules to be followed, and the ability to monitor those rules and note if and when they're being followed

#### **Things I want to know more about**

- All the wonderful ways to exploit AD