### **Ops 301 Class 12 - Domain Controller**

### **Reading**

#### [What is a Windows Domain and How Does It Affect My PC?](https://www.howtogeek.com/194069/what-is-a-windows-domain-and-how-does-it-affect-my-pc/)

### **Skim**

#### [Top 10 Dangerous DNS Attacks Types and The Prevention Measures – 2023](https://cybersecuritynews.com/dns-attacks/)

### **Video**

#### [An Overview of DNS](https://www.professormesser.com/network-plus/n10-008/n10-008-video/an-overview-of-dns-n10-008/)

#### [DNS Record Types](https://www.professormesser.com/network-plus/n10-008/n10-008-video/dns-record-types-n10-008/)

#### **Why topic matters**

- The vast majority of enterprise networks rely on Domain Controllers to manage policies & permissions

#### **Reading Notes - What is a Windows Domain and How Does It Affect My PC?**

- **Explain the role of a Domain Controller?**
    - Enables network admins to manage an organizations workstations from one location
    - User account and passwords used for network authentication are stored on the Domain Controller
    - Group Policy settings can be modified on a Domain Controller (overrides local settings)
    - Only a computer running a Professional or Enterprise version of Windows can be joined to a domain

- **What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?**
    - While this is a very user friendly policy that can potentially increase productivity it will make non-repuditation a bit more difficult
    - This policy makes it more difficult to clearly identify the source of an issue if login creds are stolen and MFA is not used

- **Describe how group policies are used in domains?**
    - Group policies can be modified on a domain controller and enable network admins to manage user settings & permissions

- **In what other ways can you think of that domains could be used beyond what was presented in the reading?**
    - Domains are often used to create websites and sometimes email addresses

#### **Things I want to know more about**

- How to Create a Domain Controller on Linux for AD