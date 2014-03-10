* [Hardware Configuration](#wiki-hardware-configuration)
  * [Cluster Desktop BIOS Setup](#wiki-cluster-desktop-bios-setup)
* [Software Initial Environment Configuration](#wiki-software-initial-environment-configuration)
  * [Router/Control Computer](#wiki-routercontrol-computer)
  * [Compute Node](#wiki-compute-node)

# Hardware Configuration

For information on the cabling of the hardware see [KU ITTC Armored Computing Development Environment/Hardware](KU-ITTC-Armored-Computing-Development-Environment#wiki-hardware).

The physical location of the cluster hardware is described [here](https://github.com/armoredsoftware/admin/wiki/KU-ITTC-Development-Environment-Private-Info#wiki-cluster-hardware-location).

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

With the "AC Recovery->PowerOn" set we can use the web console, and if needed the web PDU, to finish configuring the cluster desktop BIOS's from your own desktop computer. BUT the web console is slow to configure the USB devices (keyboard and mouse) on power up so in some instances it is not possible to get the "F12" key stroke through to the BIOS bootup before it has finished causing the boot process to continue. If you encounter this issue then you will have to use the physical console for all of the BIOS setup.

1. Use the web interface of the PDU to ensure the computer is turned on. See [here](https://github.com/armoredsoftware/doc/wiki/KU-ITTC-Armored-Computing-Development-Environment#wiki-power-distribution) for more information.
    1. NOTE: Turning the device OFF is a like pulling the power plug. This is NOT a unix 'shutdown' command. 
  1. If the computer you are to work on is not "On" then turn it on.
  1. Ensure that the following are also ON:
    * KVM01
    * External Network Ethernet Switch
1. Bring up a console to the computer. See [](https://github.com/armoredsoftware/doc/wiki/_preview#wiki-console) for information concerning web consoles.
1. Either reboot the computer from the console or cycle power on the computer using the PDU.
1. At the console window (you will probably see a "No Signal" message) start hitting the "F12" key as fast as you can and keep doing it until you see the console signal appear).
  1. On these Dell T3500 the BIOS splash screen is just about finished at the same time that the console appears so you generally have less than 1 sec to get the console to see the "F12" key press.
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
The 'router' software can be setup before the remainder of the development environment hardware and software. The 'router' must have the 2 extra Ethernet NICs installed before software setup.

Kickstart the router computer to an ITTC Fedora 20 install. See the ITTC sysadmins if you do not know how to do this. Here is a quick and dirty HOWTO:

1. Configure the BIOS of the 'router' computer to do a Network Boot as the first device to boot from. Press F12 during BIOS boot to get into the BIOS setup menu.
2. When the 'ITTC Network Boot Menu' screen appears during boot up select 'System Tools (restricted)'.
3. Enter the password (get it from the sysadmins).
4. Select 'Automatic destructive install'.
5. Select the Fedora 19 installation x86_64.

The installation will take a very long time (more than 45 minutes).

### Router Networking and PXE Boot

The 'router' computer provides Network Address Translation and DNS for the development environment so the nodes may easily reach the external network (ITTC). The 'router' uses the dnsmasq service for NAT and DNS. dnsmasq is also used to provide DHCP to aid in PXE booting. To setup the NAT, DNS and DHCP do the following:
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
> sudo ./pxe.sh
```

Look back through the output to make sure there were no errors.

### Openstack
TBS

## Network Computer

### Operating System

TBS

### OpenStack

TBS

## Compute Node

The 'router' host must be setup before setting up any compute nodes. The compute node BIOS must be setup for Network Boot in order to utilize the PXE servier on the 'router' host. The information to setup the BIOS can be found [here](https://github.com/armoredsoftware/doc/wiki/KU-ITTC-Armored-Computing-Development-Setup#wiki-cluster-desktop-bios-setup).

### Kickstart CentOS 6.5

Since we are going to kickstart a new OS onto the computer there is no need for a graceful shutdown of the computer.

Load a fresh CentOS6.5 OS onto a compute node:

1. Open up a console on the compute node to kickstart:
  1. See [here](https://github.com/armoredsoftware/doc/wiki/KU-ITTC-Armored-Computing-Development-Environment#wiki-console) for information concerning web console of cluster computers.
1. Cycle power on the computer using the PDU web interface.
  1. See [here](https://github.com/armoredsoftware/doc/wiki/KU-ITTC-Armored-Computing-Development-Environment#wiki-power-distribution) for information on how to cycle power on cluster devices.
1. Bring the compute node web console to the top of the desktop.
1. In the web console, when the bootup sequence reaches a screen title "Armored Boot Menu" hit the keyboard down arrow key until you reach the menu item "Cent0S 6.5x86_64 Compute Dom0 (NODEID=0, Tab to change)".
  1. You only have 10 seconds to press any key on the keyboard to stop the default boot sequence.
1. Press the \<Tab> key on the key board.
  1. The kickstart file must be given the compute node ID/Number in order to correctly set the compute node's IP address. This will be 10.100.0.\<ID>. 
  1. If you press \<Return> on this item instead of \<TAB> and the following instructions, the kickstart will begin but then terminate in a short time with the following text message
```
A NODEID=0 is not allowed. Change the NODEID from the PXE menu using <TAB> key.
```
1. You will be presented with the a kernel command line that ends with "NODEID=0". Replace the "0" with your node id then press your keyboard \<RETURN> key.
  1. If you fail to change the NODEID from a value of zero the kickstart will fail as described in the previous step.
  1. In our cluster we only have ID's 1 through 8.
1. You will see the kickstart messages and screens on the console.
  1. This kickstart process will take about 15 minutes.
  2. When the process is finished the computer will reboot.
1. When the computer reboots, let it proceed without interruption.
  1. In other words, you will see the "Armored Boot Menu" again but let it time out. It takes 10 seconds for the menu to time out.
1. When the boot is finished you will see the login prompt:
```
compute<num> login:
```

### Xen Setup

1. Use a Terminal window from your desktop computer to SSH into the router 'tuna.ittc.ku.edu' using your own
username and password.
1. ssh from 'tuna' into the compute node your are setting up:
```
ssh armored@compute<num>
```
where \<num> is the compute node number. Use the password 'armored'.
1. At the 'armored' home directory there is a script to make a clone of the 'code' Armored Software repository. Do the following to execute the script.
```
./git-armored-code.sh
```
1. cd from the 'armored' home directory to the compute/networking directory and execute the networking script that is for use with an Armored kickstarted compute node.
```
cd ~/code/INSTALL/smallDesktopCloud/compute/networking
sudo ./network-kickstart.sh
```
1. Install the XenServer Core software. Note that this was not done in the kickstart since the XenServer Core is very Alpha and prone to problems. Errors with installation are easier to deal with from the command line than from within kickstart. Do the following:
```
cd ~/code/INSTALL/smallDesktopCloud/compute/xen
sudo ./xencoreinstall.sh
sudo reboot
```

1. Configure the xen hypervisor, xen networking, and some other xen stuff. 
```
cd ~/code/INSTALL/smallDesktopCloud/compute/xen
sudo ./xencorepostinstall.sh
sudo reboot
```