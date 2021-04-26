## Basics:
* Gns3 uses QEMU virtualization by default (this can be changed with other installations but is likely not worth it)
* One can import templates via gns3a file or make new templates from scratch in the gui
* Templates are what get used in the creation of new gns3 virtual appliances (VAs)
## .gns3a files:
* Gns3a files are in a json formant the following is an example of a template using a VMDK file
* VMDK Example: [winser.gns3a](https://github.com/James19995/CCC-410ITS-04-James-Frazer/blob/master/winser.gns3a)
* ISO install Example: [CentOS.gns3a](https://github.com/James19995/CCC-410ITS-04-James-Frazer/blob/master/Centos.gns3a)
* After the import from the GUI edit the template adding the iso you uploaded to the CD/DVD 
## Template Web GUI:
### Creation:
* Requirement: unlike the import template all files must exists on the GNS3 vm already
1. From project view click the gns3 logo > Go to preferences > QEMU > add QEMU VM template 
2. Run through the creation wizard
3. The VM template will now appear in the QEMU section
### Removeing:
1. From project view click the gns3 logo > Go to preferences > QEMU >  right 3 dots > Delete
### Editing: 
* Editing a templet will not effect already created VAs
1. From project view click the gns3 logo > Go to preferences  > QEMU 
2. Select the VA of choice 
3. Edit any aspect of the VA template the same as you would edit a VA in project view
4. Save
### Standard GNS3 Virtual Appliances:
* Cloud : acts as a bridged port to the network the GNS3 VM is currently running on
* NAT : acts as a simple 2 port router through the GNS3 VM
* Using a NAT cloud will cause Champlain's network security to block access to the gns3 VM because of STP use 
* Ethernet hub : is a simple hub using only layer 1 and broadcasting messages 
* Ethernet switch : is a simple switch using layer 2 
* ATM switch : is a simple ATM switch
* Frame Relay switch : is a simple Frame Relay switch
* VPCS : is a light wait computer using a costume Command line OS and can be very useful for network testing.

