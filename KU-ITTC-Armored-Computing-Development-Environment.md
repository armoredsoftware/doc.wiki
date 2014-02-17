The KU Armored Software development environment has a software component and a hardware component:
* [Hareware](#Hardware)
  * Computers
  * Networks
  * [Console](#Console)
  * [Power Distribution](#PowerDist)
* [Software](#Software)
  * Operating System
  * Zen
  * [Using the Development Environment](#UseOfDevEnv)
    * [Router](#RouterUse)
    * [Compute Nodes](#ComputeNodeUse)
  * [Initial Environment Setup](#InitEnvconfig)


## <a id="Hardware">Hardware</a>

The hardware in the Armored Computing Development Environment is composed of desktop computers, two 1Gbit independent communication networks, KVM switch with web interface to provide remote console for the desktop computers and a web controlled power distribution switch.

The Development Environment hardware is located in the old Cold Room in room 219 of Nichols Hall.

### Computers

There are a total of 10 desktop computers comprising the Armored Computing Development Environment.

1 Desktop computer is a dedicated router/control host. If routes network traffic between the external world (ITTC network) and the managed network of the Development Environment. When using OpenStack this host is also the host for the control service of OpenStack excluding the Networking service. The host name of the 'router' computer is tuna.ittc.ku.edu.

1 Desktop computer is dedicated for use as the OpenStack Neworking service.

8 Desktop computers are dedicated compute hosts. These computers are used for 'User' virtual machines.

Each desktop is a Dell T3500 with 16GB of memory and two 1Gb Ethernet network interfaces. The 'router' computer is an exception with 3 1Gb Ethernet network interfaces.

### Network

There are 2 internal Ethernet network and one external Ethernet network in the development environment. The external network is the ITTC network. It connects only to the 'router' host of the development environment.

There are two independent internal Ethernet networks. All desktop computers of the development environment are connected to both internal networks. Both networks are 1Gb and have a 16 port unmanned switch (Cisco SG100-16). One network is used for management traffic and traffic that is to/from the ITTC network (through the 'router' host). The other network is dedicated to data transfer between the compute notes.

### <a id="Console">Console</a>

All 10 cluster desktop computers have console management through a Dell PowerEdge 2161DS-2 KVM switch with the  web address of https://armoredconsole.ittc.ku.edu. The console of each desktop can used remotely through the web interface.

### <a id="PowerDist">Power Distribution</a>

All desktop computers, network switches, and console KVM switch are powered through the Power Distribution Unit switch. Each outlet of the PDU can be individually turned on and off through a web interface. The web address of the PDU is TBS.


## <a id="Software">Software</a>

#### Operating Systems

The 'router' and 'network' desktops run the Fedora 20 operating system.

All compute nodes run the CentOS_6.5 operating system. The CentOS_6.5 OS is used because:

1. ITTC is a Redhat based facility
2. Fedora 18-20 use Python 2.7 but xenserver_core that we are using (version Jan 2014) depends on Python 2.6.

#### Xen
Xen is used as the hypervisor on the compute nodes.

### <a id="UseOfDevEnv">Using the Development Environment</a>

#### <a id="RouterUse">Router</a>

Access the 'router' from your desktop computer (within ITTC) with the following using your regular username and password:

`> ssh tuna.ittc.ku.edu`

Since host 'tuna' is a normal ITTC computer you have access to your home directory just like your desktop Linux host.

#### <a id="ComputeNodeUse">Compute Nodes</a>

You access compute nodes by sshing to them from the 'router' host or another compute node using the 'armored' account and 'armored' password.

`> ssh -l armored compute<num>`

where you replace `<num>` with a number from 1 to 8.

On compute nodes you do NOT have access to your home directory.

##### Create full CentOS 6.5 Guest Virtual Machine

You can create a CentOS 6.5 Guest virtual Machine by doing the following:

```
> cd ~/code/INSTALL/smallDesktopCloud/compute/xen
> sudo ./buildlargecentos65pvm.sh 
```
This script creates a virtual disk file and then performs a guest virtual machine CentOS 6.5
kickstart (using the router host as the kickstart host), loading CentOS6.5 onto the virtual disk file.

The virtual disk file is located at /xenImages/CentOS_65_server_PVH.img. The configuration to use 
for the image is /xenImages/centos65x86_64_run.cfg

To run the VM use the following command:
```
> cd /xenImages
> sudo xl create centos65x86_64_run.cfg -c
```
A console will be connected to the guest VM (by using the -c option) so that you log into the guest
console. Use username=root and password=armored.

The keyboard key ~] will escape from the VM console.

### <a id="InitEnvconfig">Initial Environment Configuration</a>



#### Router/Control Computer
##### Operating System
The 'router' software can be setup before before the remainder of the development environment hardware and software. The 'router' must have the 2 extra Ethernet NICs installed before software setup.

Kickstart the router computer to an ITTC Fedora 20 install. See the ITTC sysadmins if you do not know how to do this. Here is a quick and dirty HOWTO:

1. Configure the BIOS of the 'router' computer to do a Network Boot as the first device to boot from. Press F12 during BIOS boot to get into the BIOS setup menu.
2. When the 'ITTC Network Boot Menu' screen appears during boot up select 'System Tools (restricted)'.
3. Enter the password (get it from the sysadmins).
4. Select 'Automatic destructive install'.
5. Select the Fedora 19 installation x86_64.

The installation will take a very long time (more than 45 minutes).

##### Router Networking and PXE Boot

The 'router' computer provides Network Address Translation and DNS for development environment so the nodes may easily reach the external network (ITTC). The 'router' uses the dnsmasq service for NAT and DNS. dnsmasq is also used to privide DHCP to aid in PXE booting. To setup the NAT, DNS and DHCP do the following:
Get a clone of the Armored Computing 'code' repository if you do not have it already.

1. cd to a directory where you want to place the clone
2. Execute the following shell commands:
```
> git clone https://github.com/armoredsoftware/code.git
> cd code/INSTALL/smallDesktopCloud/router
> sudo ./network.sh
```

Look back though the output to make sure that there were no errors.

Setup the PXE boot service that allows the compute nodes to be kickstarted with our xen software. 

1. use the same directory as for the dnsmasq setup above.
2. Perform the following shell commands:
```
> sudo ./pxe.h
```

Look back through the output to make sure there were no errors.

##### Openstack
TBS

#### Network Computer

##### Operating System

TBS

##### OpenStack

TBS

#### Compute Note

The 'router' host must be setup before setting up any compute nodes.

TBS