# SPRINT 1
# Week 1
## Task:
### accomplishments: 
* Had kick off meeting
### Started: 
* Reading documentation 
* Reviewing software updates
### Completed:
* Updating GNS3 
* confirmed accurate nature of existing docs 
## Skills Used:
* Understating of technical documentation 
## Planning:
* See about getting access to use school ESXI resources 

# Week 2
## Task:
### Started:
* Stared Email chain with Devin Paden over getting access to resources 
### Completed:
* Relayed the necessities of GNS3 for ESXI use to Devin via E-Mail
## Issues:
* Access will be denied to production resources do to access control issues 
## Skills Used:
* Professional communication
* Understating of technical documentation
* Relaying of technical information in a digestible format 
## Planning:
* Discussing alternative solutions for GNS3 ESXI (independent ESXI on personal or school resources)  
* Will use local resources to attempt creation of labs till an ESXI server is usable.

# Week 3
## Task:
### accomplishments:
* Confirmed that resources will be given to set up a standalone ESXI instance separate from the production environment
* Had sprint 1 meeting with Adam Goldstein
### Started:
* gathering resources to effectively and quickly start up the GNS3 and ESXI instances 
### Completed:
* basic instillation guide for quick setup of the environment when access to resources is given
* collected all installation media for setup
## Skills Used:
* Professional communication
* Understating of technical documentation
## Planning:
* next week should see the creation of: ESXI host, Port groups, GNS3 ESXI VM, and proof of remote connection 

# Week 4
## Task:
### accomplishments:
* ESXI obtained & accessible
### Started:
* GNS3 VM configuration 
* GNS3 Port group configuration 
### Completed:
* GNS3 VM & Port group made  
## Issues:
* ESXI is not accessible as of 2/21/2021
## Skills:
* ESXI/vCenter configuration 
## Planning:
* repair ESXI 
* start creation of labs (on desk top if necessary) 
* start sprint 2

# SPRINT 2
# Week 5
## Task:
### Started:
* Discussions with Devin to get my ESXI back in working order
### Completed:
* Set up the sprint 2 goals and objectives 
## Issues:
* ESXI is still unable to access
## Skills:
* Project planning 
## Planning:
* Gather the old lab files and start making changes
* Continue to work on Getting back access to the ESXI box

# Week 6
## Task:
### accomplishments: 
* Connected GNS3 local to GNS3 VM
* Connected to web interface for GNS3 VM
### Started:
* Assessing VMs and use case 
### Completed:
* Gained access to ESXI
* Confirmed remote access to GNS3 VM
* Network setup GNS3 on ESXI
* Proof of concept networking on GNS3 with VPCs 
## Issues:
* Appears that GNS3 can not directly access ESXI resources 
## Skills:
* GNS3 configuration 
* Comprehension of technical documentation 
* Networking
* ESXI configuration 
## Planning:
* Prelesional set up documentation
* Testing for how to best add VMs to the environment
* Testing of starter files  

# Week 7
## Task:
### accomplishments:
* Tested comparison between Web vs App gui and functionality (planning to move forward with web UI for students) 
### Started:
* Assess Starter File Usability 
### Completed:
* Network testing and reliability on small scale 
* Sent a email to Devan asking for details on the average virtual resources per student in a sec250 class
## Issues:
* Still working on how to best integrated VM and appliance creation remotely
## Skills:
* Technical trouble shooting 
* GNS3 configuration 
* Comprehension of technical documentation 
* Networking
* Professional communication 
## Planning:
* Finish documentation of set up and basic use for GNS3 on ESXI and the GNS3 web gui
* Further testing on VM implementation
* Look into networking VPCs to outside networks 

# SPRINT 3

# Week 8
## Task:
### Started:
* Documentation on adding appliances (for faculty)
* Documentation for GNS3 web gui use
* Virtual appliance testing 
### Completed:
* Instillation/Setup documentation 
## Skills:
* Professional documentation 
* GNS3 use
* ESXI use
## Planning:
* Work on adding and testing virtual appliances
* Work on documentation 

# Week 9
## Task:
### Started:
* making custom appliance files
* documenting appliance files
### Completed:
* student web gui documentation 
## Issues:
* file upload/upload speed to the GNS3 VM is slower than expected from my current device 
## Skills:
* Trouble shooting  
* Professional documentation 
* GNS3 use
* ESXI use
## Planning:
* May attempt file uploads from a VM on the GNS3 VM network to se if speeds improve 
* Work on adding and testing virtual appliances
* Work on documentation 

# Week 10
## Task:
### accomplishments:
* made or obtained all gns3a files and components for appliances needed in the sec350 class (windows, windows server, CentOS and linux) 
* uploaded all gns3a files to the repo (some files subject to change).
### Started:
* uploading the needed files to the GNS3 server on esxi
* creating gns3a files
* creating a sec350 environment 
### Completed:
* made windows 10 gns3a file
* made windows server gns3a file
* made CentOS gns3a file
* made linux os gns3a file
* Got the gns3a file for VyOS from the market place
* made CentOS vmdk
* made windows server 2019 vmdk
* made windows 10 vmdk
* downloaded files needed for VyOS 
* emailed Devin / Ali about the resources needed in a standard sec350 class 
* got a response on the resources per student email. This semester the overall usage per student as of now is - CPUs: 11 - RAM: 20GB - HDD: 384GB
* got a list of the VM resource break down as well
* uploaded files for Windows server to the server
* uploaded files for VyOS to the server
* tested and confirmed VyOS functionality 
* created the sprit demo video
## Issues:
* Dealing with the max upload speed to the VM
## Skills:
* GNS3 usage
* Virtualization 
* Networking
* Professional communication
## Planning:
* Create a sec 350 environment with a GNS3 VM using similar if not less rescores 

# SPRINT 4

# Week 11
## Task:
### accomplishments:
* got 10 VMs running in GNS3 vm simultaneously matching the current class room environment
* Made proof that GNS3 can run the class network on equal or less resources when compared to current class model 
### Started:
* making edits to the gns3a templates
* looking into qemu and its operations (QEMU is the vitalizer on the GNS3 server)
* Recording resource usage of the GNS3 VM during network operation 
### Completed:
* made and uploaded final gns3a files for: Windows 10, Windows server 2019, Ubuntu, and VyOS
* tested the new VM templates in GNS3 with
* cleaned up old / broken templates from GNS3 vm
* Configured the 2 VyOS so that pings and DNS work from the MGNT network to the WAN
## Issues:
* The CentOS 8 vm dose not want to run correctly in gns3 currently looking into how to fix or remake correctly 
## Skills:
* Instillation and use of CentOS8, Windows 10, Windows Server 2019, VyOS, and Ubuntu
* GNS3 template configuration and use
* Use of QEMU on desk top
* Interpretation of technical documentation 
* Basic networking 
## Planning:
* Fix the issue with CentOS 
* Create classroom environment 
* Test ability to clone the environment/GNS3 server
* Update my documentation 

# Week 12
## Task:
### accomplishments:
* Finalized all GNS3A files
* Made an exact replica of the Class environment 
* Generated data showing  GNS3 comparative resource consumption is lower than the the 1 to 1 base classroom environment 
### Started:
* Testing the ability to clone the GNS3 vm and maintain the environment 
### Completed:
* Revised the gns3a file of CentOS8 
* Had a successful test of CentOS8 VM deployment 
* Had a successful network power down and power on in under 30sec
* Had a successful network power down and power on with no errors 
* Scheduled my Demo presentation 
## Issues:
* Using OVF to clone is taking longer than expected. May try to install vCenter to see if it would make cloning faster 
## Skills:
* gns3a file configuration
* general troubleshooting 
* Use of QEMU on desk top
* Environment Virtualization and setup 
* ESXi statistics Monitoring 
## Planning:
* Test methods for cloning 
* Start finalizing my documentation 
* Present the environment to get 3rd party perspective on quality and accuracy 

# Week 13
## Task:
### accomplishments:
* Finished documentation
* confirmed gns3p files can be used as starter files if cloning proves impractical 
### Completed:
* Documentation file
* Adding gns3 use documentation to the wiki 
* tested snapshots
* tested gns3p files 
* Edited labs that needed changes
* Uploaded all files to the Git
## Skills:
* Networking
* Virtualization 
* Documentation 
## Planning:
* Make a demo and presentation for class

# week 14
## Task:
### accomplishments:
### Started:
### Completed:
## Issues:
## Skills:
## Planning:

# Week 15
## Task:
### accomplishments:
### Started:
### Completed:
## Issues:
## Skills:

