**Domain controller**

Gives you the ability to delegate user rights on your domain. This makes it much easier to control what user can access and what they can't. On top of that you can add GPO(Group Policy Objects) which gives a group of users special rules that you can delegate from the Windows server interface.

To install windows server use the custom install and add the one with interface as it is easier to use, then as soon as you can log in you need to change the name of the computer/server, restart and then change the IP address of the server.

if you are using Hyper-V choose to add a private switch, make the server a generation 2 virtual machine and give it 2GB of ram or more. For storage I would give it at least 32 gigabytes of harddrive space, rule of thumb is you need 2*RAM free space on top of your system files, this is because windows keep a temp file for fast access.

It is a good idea to plan out your network BEFORE you start installing and building a sever if you are working with an actual machine it is even more important to plan it out as every mistake can cost valuable time and resources for you or the company you work at. 

Installation of domain controller can be done in Windows server via the server interface, in essence you are going to need 2 domain controllers one primary and one auxiliary that acts a redundancy failsafe. The domain controller should also have DNS feature and of course domain feature. A work admin account should be created with the rights you need to work with the server and the system admin should be left(in case you log yourself out) 

It is possible to automate a lot of this with powershell writing your own powershell script templates is highly recommended and will vastly increase the speed that you can set up servers, if you are working with virtual machines set up 2 machines at the same time, to save time.

### ADDS

Next we are going to setup ADDS, you can do this through the interface under install features or you can run a powershell script like this: `Install-WindowsFeature AD-Domain-Services` (ADDS installation) 
 `Install-ADDSDomainController -InstallDns -Credential (Get-Credential "CORP\Administrator") -DomainName "corp.contoso.com"`

Please note that this is only an example and should be edited to your own needs.
Now we can set up DHCP which gives the user an IP without them having to do anything at all this is another server role that can be installed via the GUI.

### **Exclusion range**

In your DHCP scope you can choose a range which is not given to the users or anyone, this can be useful in insuring things like printers always keep their static IP address, or locking users from using those IP's you have specified.

File server should be set up separate without all the permissions of the domain controllers, here we can share folders to users and ensure that every user has their own drive. We should set up mirrored drive at least for redundancy and insuring that data does not get deleted easily. backing up data is a whole science in itself and is something we can keep working on. It depends on what level of security we need but as a bare minimum a mirrored drive and a backup is enough.

Access based enumeration should be on which makes it so the users can only see the folders they are given access to.

OU = organizational unit, used to organize things like users, groups and computers and can be used to assign group policies. useful for when you need to make sure of the best practice rules.

