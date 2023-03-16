### **Ops 301 Class 04 - Routing**

### **Reading**

#### [VirtualBox Network Settings: Complete Guide](https://www.nakivo.com/blog/virtualbox-network-setting-guide/)

### **Video**

#### [Network Topologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-topologies-5/)

#### [Routing Technologies](https://www.professormesser.com/network-plus/n10-008/n10-008-video/routing-technologies-n10-008/)

#### [Dynamic Routing](https://www.professormesser.com/network-plus/n10-008/n10-008-video/n10-008-dynamic-routing/)

#### [Network Switching Overview](https://www.professormesser.com/network-plus/n10-008/n10-008-video/network-switching-overview-n10-008/)

#### **Why topic matters**

- Greater understanding of virtual box functionality will be required for future labs in the program.

#### **Reading Notes - VirtualBox Network Settings: Complete Guide**

- **Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?**
    - Not Attached mode - or by unticking the Cable Connected check box

- **Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?**
    - Bridged Adapter Mode -  can access host, hosts of physical network and external networks, including internet from VM

- **What are the three options of promiscuous mode and what does each do?**
    - **Deny** - traffic not intended for virtual network adapter of VM is hidden from VM, set by default
    - **Allow VMs** - all traffic hidden from VM network adapter except traffic transmitted to and from other VMs
    - **Allow All** - no restrictions, VM network adapter can see all incoming and outgoing traffic

- **What is Port Forwarding?**
    - Port forwarding is capturing traffic destined to a port prior to its arrival and auto-redirecting the data to a different specified port.
    - Can be used to enable client workstations to hidden access services from outside the network.

#### **Things I want to know more about**

- Building accessible Network Atttached Storage and VPN Server VMs in virtual box to emulate an enterprise IT environment.