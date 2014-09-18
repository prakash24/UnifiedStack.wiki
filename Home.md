# Welcome to the UnifiedStack wiki!

## Description

UnifiedStack is a one-touch Solution created for easy automated deployment of OpenStack over Cisco Hardware [Topology consisting of UCS (B-Class, C-Class),FI, Nexus and Catalyst Switches]. The aim is deliver a solution keeping in mind that the customer is new to Cisco hardware. This solution would help customer to get a Openstack Setup with minimum effort - Both for configuring Hardware and Openstack.

Currently, a configuration file contains the topology related information and machine details. The program reads this configuration file as input and installs the complete hardware and software on top of the hardware as specified. This configuration-file also supports a few advanced level configuration, however has default values configured for them. So these would be needed to be changed only if user only if he wants a advanced setup. In future this configuration file will also be populated via a self-service portal making it even easier of the user to redesign his topology.

Note : the current version is based on RHEL-7.0 . However, this is not coupled tightly and later Distros of choice could be used easily with slight modifications.

## UnifiedStack Support Matrix

## Deployer's Use-Case

**Current**
* Deployer (User) configures wiring on the hardware.
* Provides Management IP on the UCS, Switches, FI.
* Installs RHEL OS on one the UCS servers and Configures hostname/networking, Subscribes machine to RedHat.
* Downloads UnifiedStack
* Configures the UnifiedStack Configuration file manually - Describes the topology in the file (detailed list of params in the Config Section)
* Runs UnifiedStack Program. UnifiedStack configures Hardware and Openstack on top of it. User waits till his Openstack Setup gets up. :+1: 

**Future**
* Deployer (User) configures wiring on the hardware.
* Provides Management IP to **one** UCS-Server and **one terminal Server**
* Installs RHEL(or Other) OS on above UCS-Servers and Configures hostname/networking.Completes Subscriptions (if uses RHEL)  
* Downloads UnifiedStack
* Fills the info about his topology on Forms on a UI -> UI writes the UnifiedStackconfiguration file internally. Alternately he directly manually alters the configuration file.
* Runs UnifiedStack Program. UnifiedStack first configures the management IPs on the hardware, then configures them and then installs Openstack on top of it according to the topology defined. User waits till his Openstack gets ready.


## Architecture

### Deployment
**Current Topology**
This is the current Topology defined in the configuration file and how hardware is wired in the lab. This topology can be changed as required -- also the changes should be represented accordingly in the configuration file.

![Current Topology Diagram](http://i.imgur.com/7j8vYdH.jpg?1)

## Configuration file - UnifiedStack.conf

## Future Enhancements

## Implementation

### FI/CIMC Module

### Switch Module

### Cobbler Module

### Packstack Module

### Integrator Module

### Equipments Used

## Limitations