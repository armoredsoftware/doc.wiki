# Hardware Configuration

For information on the cabling of the hardware see [KU ITTC Armored Computing Development Environment/Hardware](KU-ITTC-Armored-Computing-Development-Environment#wiki-hardware)

# Software Initial Environment Configuration

## Router/Control Computer
### Operating System
The 'router' software can be setup before before the remainder of the development environment hardware and software. The 'router' must have the 2 extra Ethernet NICs installed before software setup.

Kickstart the router computer to an ITTC Fedora 20 install. See the ITTC sysadmins if you do not know how to do this. Here is a quick and dirty HOWTO:

1. Configure the BIOS of the 'router' computer to do a Network Boot as the first device to boot from. Press F12 during BIOS boot to get into the BIOS setup menu.
2. When the 'ITTC Network Boot Menu' screen appears during boot up select 'System Tools (restricted)'.
3. Enter the password (get it from the sysadmins).
4. Select 'Automatic destructive install'.
5. Select the Fedora 19 installation x86_64.

The installation will take a very long time (more than 45 minutes).

### Router Networking and PXE Boot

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

### Openstack
TBS

## Network Computer

### Operating System

TBS

### OpenStack

TBS

## Compute Note

The 'router' host must be setup before setting up any compute nodes.

TBS