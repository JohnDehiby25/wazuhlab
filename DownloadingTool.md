# Downloading Tools for Making a Lab with Wazuh


**1. Screenshot about the view of Virtual Box downloaded** 

>This screenshot shows the Virtual Box tool panel to use it along other apps <br>

![VirtualBox interface](screenshots/image1.png) <br>

**2. Specifying the necessary hardware components to run wazuh**

>It shows the components required to run wazuh inside our virtual machine, we need 40 gb of disk because otherwise we would not be able to use it completely

![Our Virtual Machine Component](screenshots/image2.png) <br>

**3. Setting up the connection of the virtual machine**

>The main idea of this screenshot is about creating the way our virtual machine talks to the other devices inside our private network.

>We got to use a bridge to create a connection that makes possible the view of our vm with our devices so we can simulate the environment, with nat, our laptop acts as a router and the vm would connect to the internet but not with the devices inside the network

![VM connection](screenshots/image3.png)

**4. Network configuration**

The installer shows the VM's network interface (`enp0s3`) and the IP address
it received: `192.168.0.20/24`, assigned by my home router through DHCP.

Because the adapter is in bridged mode, the VM appears on the local network
as its own device, with its own MAC and IP. The interface type is shown as
`eth` because VirtualBox emulates an Ethernet NIC for the VM, even though the
host connects through Wi-Fi. 

![VM connection](screenshots/image4.png)




