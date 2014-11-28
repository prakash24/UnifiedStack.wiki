

## **Description**

Fabric Interconnect(FI) module in UnifiedStack aims to automate all the features of Cisco UCS Manager which are used to setup a cloud environment. Configuring Fabric Interconnects are tedious tasks which takes around a day or two by a cloud administrator. It takes much longer time if the person is new to the technology. It aims to reduce the setup time as well helps a customer who is new to the technology. The module is able to identify a B series Blade servers as well as C series Rack mounted server and configure them accordingly. Only a managment IP is needed on FI through which the script can connect to it. Once the script is able to connect, it one by one configures all the required features as per the input taken from the customer though a user interface. It can also interact with CIMC of a UCS - C series environment and configure them.

## **FI Properties Support** 

The modules automates the following features in UCSM

* **Port Configuration**: Configures server and uplink ports as per the data taken from user.
* **Pool Configuration**: Configures MAC pool, UUID pool, IP pool and the addresses it takes from user.
* **VLAN Creation**: Creates required VLANs in the system, takes input from user.
* **Service Profile Creation**: Creates a service profile and associates all the pools in it.It creates VNICs as per user wish and associates VLANs in VNICs.
* **Service Profile Clone**: It clones the created profile into multiple. As for all the servers the environment is same, one service profile can be used multiple times.
* **Service Profile Association**: Associates service profiles to respective servers.
* **Power Cycle Servers**: It can power cycle a server when needed.
* **Starts KVM Console session**: Starts KVM session at the time of PXE booting.

## **Detailed Architecture**

The FI module is written using the UCSM Python SDK (0.8.2) bindings. The entire module is designed in a complete modular fashion. There are different classes for each and every properties and all these classes are called in a final wrapper module. The script requires to login to FI and for that a simple base module is created. In each and every class, the base module is inherited which provides login to the FI. The code is written in such a way that even if the code is run multiple times it provides the same configuration. Even if the system is pre configured and the user re runs the code, it doesn't affect the previous configuration.

Below diagram shows the interaction of the classes.

![Modules Integration] (http://i.imgur.com/gkyiLPa.jpg?1)

## **Tested Environment**

The code is tested on following deployment

* UCS-C 220M3 - CIMC based solution
* UCS-C 240M3 - CIMC based solution
* UCS-C 220M3 - FI based solution
* UCS-C 240M3 - FI based solution

## **Limitations**

Currently, the solution is not supporting storage configuration in UCSM. Since the deployments we have tested used only local storage, storage related propeties are not automated. This is a task which would be attended in future.


