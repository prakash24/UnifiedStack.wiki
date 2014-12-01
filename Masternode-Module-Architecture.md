
## **Description**

This module aims to automate the complete lifecycle management system. In a cloud environment, there may be many systems ranging from 10 to 1000. It is very important to have a mechanism which can install operating Systems on them and configure them as per needed. There are mechanism that does these kind of jobs but we need to do  it manually. This module addresses this problem and automates the settings for these lifecycle management systems. It starts with the installation of those systems and then configures them for PXE boot.In addition to it, this module configures basic properties on a system like IP configuraton, DNS configuration, Proxy settings, etc. Currently, Cobbler and Foreman properties are merged in this module in a complete modular fashion. Later on we aim to include a few more lifecycle management system.

## **Masternode Properties Support**

This module addresses the following properties

* **Installation of Lifecycle management systems**: Installs Cobbler or Foreman as per the inputs taken from user.
* **Creating installation media**: It keeps images of the operating systems which is to be installed.
* **Creating Profiles and Systems**: It creates a profile and systems for PXE booting. It binds MAC addresses and provide them OS at the time of PXE booting.
* **Initiate PXE booting**: As soon as it gets a DHCP discover message, it acknowledges it and provide OS image.
* **Post Installation configuration**: It configures basic properties like IP address configuration, nameserver configuration, etc.

## **Detailed Architecture**

This module is written in Python. It is using python bindings for cobbler and foreman. 

1. **Cobbler**

