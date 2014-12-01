## **Description**  
The switch module addresses the need to configure the switches connected to the datacenter POD over which the cloud services are to be provisioned. It does so by analysing the topology information provided by the user in a very user friendly GUI and automates the further steps. Here we parse the information and generate the configuration needed for the device to provide basic network connectivity to the underlying POD. However, only those features of a switch are supported which are required for the current proposed solution. The topology information is taken in the form of interface mappings such as which interface is connected to which device and in what manner (trunk,access or port channel).   

## **Supported Features**   
Following features of a switch are automated :     
* **User access information** : The hostname, username and password can be specified through the GUI.
* **Vlan creation** : The user can enter the vlans that are required to be present on the switch.   
* **SVI creation** : Apart from creating a vlan, the user can also give Ip address to the vlan interface making it an SVI.    
* **Interface Configuration** : All the interfaces of the device can be configured as trunk, access or port channel. The vlans allowed (in case of trunk) can also be defined in the GUI.
* **Port channeling** : Bundling of interfaces has also been automated in the solution. User needs to enter the interfaces which are to be a part of the port channel. Configuration of these port channels is also automated in the interface configuration feature.    
* **Devices supported** : Catalyst Switches and Nexus Switches. 

## **Detailed Architecture**
The automation script has been written in python, primarily using the Paramiko library to SSH into the device and deploy configuration. With this, the user need not have the detailed knowledge of the network devices. The hardware platform of the device has been abstracted from the user. The details of the network, fed into the GUI of the solution, are transferred into a database managed by the script. Those entries are then fetched from the database and parsed to generate the values. The config generator file reads those values and generates a text file which contains the CLI commands pertaining to the required features and topology. The configurator then performs and SSH operation into the device and sends those commands to it. It has been represented diagrammatically below: 

![Modules Integration] (http://i.imgur.com/VLVFdPg.jpg?1)    

## **Tested Environment**

* Cisco Catalyst 3750.
* Cisco Nexus 9396.
* A hybrid environment containing both Cat-3750 and N-9396.    

## **Future Enhancements**   

* Support of more devices such as Nexus 5K, 7K etc.   
* Support of more features such as VRFs, Filtering etc.
* Configuration of devices using NCS (YANG modelling + NETCONF).