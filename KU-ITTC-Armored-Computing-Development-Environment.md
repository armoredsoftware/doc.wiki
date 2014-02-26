The KU Armored Software development environment has a software component and a hardware component:
* [Hardware](#wiki-hardware)
  * Computers
  * Networks
  * [Console](#wiki-console)
  * [Power Distribution](#wiki-power-distribution)
* [Software](#wiki-software)
  * Operating System
  * Xen
  * [Using the Development Environment](#UseOfDevEnv)
    * [Router](#RouterUse)
    * [Compute Nodes](#ComputeNodeUse)
* [Initial Environment Setup](KU-ITTC-Armored-Computing-Development-Setup) is on a separate page.



## Hardware

The hardware in the Armored Computing Development Environment is composed of desktop computers, two 1Gbit independent communication networks, KVM switch with web interface to provide remote console for the desktop computers and a web controlled power distribution switch.

![Armored Software Development Hardware diagram.](https://raw2.github.com/armoredsoftware/doc/master/pictures/CloudHardware.png)

The physical location of the cluster hardware can be found [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-cluster-hardware-location)

### Computers

There are a total of 10 desktop computers comprising the Armored Computing Development Environment.

1 Desktop computer is a dedicated router/control host. It routes network traffic between the external world (ITTC network) and the managed network of the Development Environment. When using OpenStack this host is also the host for the control service of OpenStack excluding the Networking service. The host name of the 'router' computer is tuna.ittc.ku.edu.

1 Desktop computer is dedicated for use as the OpenStack Neworking service.

8 Desktop computers are dedicated compute hosts. These computers are used for 'User' virtual machines.

Each desktop is a Dell T3500 with 16GB of memory and two 1Gb Ethernet network interfaces. The 'router' computer is an exception with 3 1Gb Ethernet network interfaces.

### Network

There are 2 internal Ethernet networks and one external Ethernet network in the development environment. The external network is the ITTC network. It connects only to the 'router' host of the development environment.

There are two independent internal Ethernet networks. All desktop computers of the development environment are connected to both internal networks. Both networks are 1Gb and have a 16 port unmanned switch (Cisco SG100-16). One network is used for management traffic and traffic that is to/from the ITTC network (through the 'router' host). The other network is dedicated to data transfer between the compute notes.

### Console

All 10 cluster desktop computers have console management through a Dell PowerEdge 2161DS-2 KVM switch with the  web address of https://armoredconsole.ittc.ku.edu. The console of each desktop can used remotely through the web interface.

To use the console do the following:

1. Open a web browser at https://armoredconsole.ittc.ku.edu.
1. Log in using the username and password found [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-console-username-and-password). You will need to be an authorized user to see the username/password wiki page.
1. In the "Connections" tab click on the name of the console that you want to use.
  1. If the name is gray instead of blue then there is no signal from the computer console. This is probably because it is powered down.
1. A Java Applet will run in a new window showing you the chosen console.

### Power Distribution

All desktop computers, network switches, and console KVM switch are powered through the Power Distribution Unit switch. Each outlet of the PDU can be individually turned on and off through a web interface. The web address of the PDU is http://armoredpdu.ittc.ku.edu .

To cycle the power (or just to turn on ) of a device powered through the PDU, do the following:

1. Open a web browser at https://armoredpdu.ittc.ku.edu.
1. Log in using the username and password found [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-pdu-username-and-password). You will need to be an authorized user to see the username/password wiki page.
1. Click the "Device" tab.
1. Click the "Loads" tool bar item.
1. Click in the "Status" column on the row of the device you want to power cycle or change power state.
  * To cycle power click the "Cycle" button of the status pop-up.
  * To Power Up/Down click the "On" or "Off" button of the status pop-up.

## Software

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

