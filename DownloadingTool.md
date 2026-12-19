# Downloading Tools for Making a Lab with Wazuh


**1. Screenshot about the view of Virtual Box downloaded** 

This screenshot shows the Virtual Box tool panel to use it along other apps <br>

![VirtualBox interface](screenshots/image1.png) <br>

**2. Specifying the necessary hardware components to run wazuh**

It shows the components required to run wazuh inside our virtual machine, we need 40 gb of disk because otherwise we would not be able to use it completely

![Our Virtual Machine Component](screenshots/image2.png) <br>

**3. Setting up the connection of the virtual machine**

The main idea of this screenshot is about creating the way our virtual machine talks to the other devices inside our private network.

We got to use a bridge to create a connection that makes possible the view of our vm with our devices so we can simulate the environment, with nat, our laptop acts as a router and the vm would connect to the internet but not with the devices inside the network

![VM connection](screenshots/image3.png)

**4. Network configuration**

The installer shows the VM's network interface (`enp0s3`) and the IP address
it received: `192.168.0.20/24`, assigned by my home router through DHCP.

Because the adapter is in bridged mode, the VM appears on the local network
as its own device, with its own MAC and IP. The interface type is shown as
`eth` because VirtualBox emulates an Ethernet NIC for the VM, even though the
host connects through Wi-Fi. 

![Ubuntu distro connection](screenshots/image4.png)

**5. Wazuh SIEM tool configuration**

Once I configured and set up the Ubuntu distribution of linux on the vm, I started organizing the architecture of the SIEM tool called Wazuh which was pretty hard to do it, because the environment I would like to recreate is not that easy because of the hardware I current have, that is why I had to be patient from the beginning also struggling because of my internet connection

The architecture of the SIEM tool is basically 3 pilars of the Wazuh system such as: Wazuh Indexer, Wazuh Server, Wazuh Manager.

The dashboard is the one showed on the picture and shows all the ways you can use and see what is happening in a network connection.

![Wazuh configuration](screenshots/image5.png)

**6.Wireshark Configuration**

The picture below shows the dashboard of one specific tool that lets you track what is happenning thorough the real network seeing the ports,IP addresses and network protocols. It is not that powerful like wazuh, but it is important because you can see the network that are present and talking to each other.

![Wireshark Configuration](screenshots/image6.png)








