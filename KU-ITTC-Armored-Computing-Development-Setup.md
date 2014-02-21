# Hardware Configuration

For information on the cabling of the hardware see [KU ITTC Armored Computing Development Environment/Hardware](KU-ITTC-Armored-Computing-Development-Environment#wiki-hardware).

The psychical location of the cluster hardware is described [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-cluster-hardware-location).

## Cluster Desktop BIOS Setup

The BIOS of each desktop in the cluster must be configured for ease of use in the environment.

1. The settings for the behaviour of the desktop after AC power has been applied must be set to power up the desktop so that the remove power switch can be utilized.
  1. This should be done at the hardware console to ensure success
  1. At the hardware console select the "Print Screen" key.
  1. A box will appear on the screen giving the user a list of SIPs to select. Use the mouse to select the SIP that is connected to the desktop you want to do BIOS setup on.
  1. Cycle power on the desktop to get it to start booting up into the BIOS.
  1. At the BIOS flash screen hit the F12 key.
  1. At the "Boot Device Menu" screen arrow down to "* System Setup".
  1. In the System Setup screen select "Settings->Power Management->AC Recovery".
    1. Select radio button "Power On".
    1. Click the "Apply" button.
  1. Click the "Exit" button.
1. Repeat for all of the desktops.

With the "AC Recovery->PowerOn" set we can use the web console, and if needed the web PDU, to finish configuring the cluster desktop BIOS's from your own desktop computer.

1. At your own desktop, open a web browser window to [armoredpdu](http://armoredpdu.ittc.ku.edu/). The username and password are found [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-pdu-username-and-password). You must have access to the 'admin' repository to see the username/password wiki page.
  1. Select the "Device" tab.
  1. Select the "Loads" display.
    1. From this display you can turn the power on and off for the various devices plugged into the PDU by pressing a green button in the "State" column. This will popup a dialog for turning the device on or off.
    1. NOTE: Turning the device OFF is a like pulling the power plug. This is NOT a unix 'shutdown' command. 
  1. If the computer you are to work on is not "On" then turn it on.
  1. Ensure that the following are also ON:
    * KVM01
    * External Network Ethernet Switch
1. At your own desktop, open a web browser window to [aramoredconsole](https://armoredconsole.ittc.ku.edu).
1. Log into the web console. The username and password are found [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-console-username-and-password). You will need to have access to the 'admin' repository to see the username/password wiki page.
  1. Select the computer from the "Server" column to see its console. You may have to go through a couple of steps to get the JavaApp running (this will be the console in a separate window). 
1. Either reboot the computer from the console or cycle power on the computer using the PDU.
1. At the console window (you will probably see a "No Signal" message) start hitting the "F12" key as fast as can an keep doing it until you see the console signal appear).
  1. On these Del T3500 the BIOS slash screen is just about finished at the same time that the console appears so you generally have less than 1 sec to get the console to see the "F12" key press.
  1. Set the BIOS to use Net Boot first: (This is so that we can use PXE boot to do the kickstart).
    1. In the System Setup screen select "Settings->General->Boot Sequence".
      1. Select "Onboard Network Controller" if it is not already selected.
      1. On the upper right hand corner select "Onboard Network Controller" and the click the up arrow button until "Onboard Network Controller" is the top most item in the list.
    1. Click the "Apply" button.
  1. Set the BIOS to use the TPM (we will want the TPM when we are working on the vTPM).
    1. In the System setup screen select "Settings->Security->TPM Security".
      1. Select "TPM Security".
      1. Select "Activate"
    1. Click the "Apply" button.
  1. Set the BIOS to enable Virtualization.
    1. In the System setup screen select "Settings->Virtualization_Support->Virtualization".
      1. Select "Enable Intel Virtualization Technology".
    1. Click the "Apply" button.
  1. Click the "Exit button.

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

The 'router' host must be setup before setting up any compute nodes. The compute node BIOS must be setup for Network Boot in order to utilize the PXE servier on the 'router' host. The information to setup the BIOS can be found [here](https://github.com/armoredsoftware/doc/wiki/KU-ITTC-Armored-Computing-Development-Setup#wiki-cluster-desktop-bios-setup).

Since we are going to kickstart a new OS onto the computer there is no need for a graceful shutdown of the computer. 

TBS