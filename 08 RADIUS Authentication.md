### **Ops 301 Class 08 - RADIUS Authentication**

### **Reading**

#### [Computer Network | AAA (Authentication, Authorization and Accounting)](https://www.geeksforgeeks.org/computer-network-aaa-authentication-authorization-and-accounting/)

#### [RADIUS Concepts)](https://wiki.freeradius.org/guide/Concepts)

### **Video**

#### [Authentication Methods](https://www.professormesser.com/network-plus/n10-008/n10-008-video/authentication-methods-n10-008/)

#### [Defense in Depth](https://www.professormesser.com/network-plus/n10-008/n10-008-video/defense-in-depth-n10-008/)

#### [RADIUS and TACACS](https://www.professormesser.com/security-plus/sy0-401/radius-and-tacacs-2/)

#### [Kerberos](https://www.professormesser.com/security-plus/sy0-401/kerberos-2/)

#### **Why topic matters**

- AAA framework is the foundation of access control and RADIUS is a valuable tool that supports AAA compatibility.

#### **Reading Notes - Computer Network | AAA (Authentication, Authorization and Accounting)**

- **Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story**
    - **Authentication** - Your welcome to visit my home, you are a friend I recognize.
    - **Authorization** - Your welcome to an adult beverage while your here, but only have one, you have to drive home!
    - **Accounting** - I'll join you for an adult beverage and will ensure you only have one, so your safe to drive home.

- **What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?**
    - Consider using local database of device as backup

- **What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram**
    - NAS sends auth requests to server, server determines if creds provided are authentic (accepted)

#### **Reading Notes - RADIUS Concepts**

- **What are the benefits of using RADIUS for authentication and authorization?**
    - Capable of identifying and executing multiple types of authentication and authorization

- **What is RADIUS and what does it stand for?**
    - **Remote Authentication Dial In User Service (RADIUS)** - protocol for carrying authentication, authorization, and configuration info
        - Used between a Network Access Server (NAS) and shared Authentication Server

- **Research: What encryption algorithms does RADIUS use?**
    - [RADIUS Server Encryption](https://docs.oracle.com/cd/E19957-01/805-6061/archi-19/index.html)
    - MD5 XORing with a shared secret

#### **Things I want to know more about**

- What other tools other than RADIUS are compatible with multiple AAA types?