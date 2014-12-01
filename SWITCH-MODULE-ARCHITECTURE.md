# **Description** #   
----   
The switch module addresses the need to configure the switches connected to the datacenter POD over which the cloud services are to be provisioned. It does so by analysing the topology information provided by the user in a very user friendly GUI and automates the further steps. Here we parse the information and generate the configuration needed for the device to provide basic network connectivity to the underlying POD. However, only those features of a switch are supported which are required for the current proposed solution. The topology information is taken in the form of interface mappings such as which interface is connected to which device and in what manner (trunk,access or port channel).   

# **Supported Features** #    
----
Following features of a switch are automated :     
*User access information : The hostname, username and password can be specified through the GUI.
*Vlan creation : The user can enter the vlans that are required to be present on the switch.   
*SVI creation : Apart from creating a vlan, the user can also give Ip address to the vlan interface making it an SVI.    
*Interface Configuration : All the interfaces of the device can be configured as trunk, access or port channel. The vlans allowed (in case of trunk) can also be defined in the GUI.
*Port channeling : Bundling of interfaces has also been automated in the solution. User needs to enter the interfaces which are to be a part of the port channel. Configuration of these port channels is also automated in the interface configuration feature.    

