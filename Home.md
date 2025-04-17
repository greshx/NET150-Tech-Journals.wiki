Millers Net150 Tech Journals
-
*Lab 1-1: Network Connectivity Testing
-
Summary: I learned some new useful commands used in the command line for testing network connectivity.

Useful Commands:
(Windows terminal)
ping <ip> - pings an ip
ipconfig - shows you your windows ip configuration
ipconfig /all - shows more information
tracert <ip> - reports each router between your workstation and the chosen ip
nslookup - queries the DNS (Domain Name System) for information about domain names and ips.

Problems/Troubleshooting: I did not have any problems completing this lab it was very straightforward.

Lab Questions: 
None that I could find that were not answered in my lab submission, and were only for the tech journal.

*Lab 2-1: Intro to Packet Tracer
-
Summary: I set up a network in a virtual environment and pinged a computer from another computer I had set up.

Useful commands: The only command I used was ping, which I was already familiar with.

Problems/Troubleshooting: I did not run into any problems with this lab, the biggest problem was getting into packet tracer since I didn't know it was already downloaded on my computer. Then I checked to see if I already had it installed and felt very dumb when I saw it was.

Lab Questions:
How do you deploy workstations and switches in Packet Tracer? The tab in the bottom left lets you deploy devices.
How do connect these devices with cables? In the bottom left there is a lightning bolt. Select that and then select the kind of cable you need, then click on a device to connect it with a cable, select what kind of connection you want, and then click on another device to connect them.
How do you access the command-line terminal on a Packet Tracer PC? Click on the PC, go to desktop, then open command prompt.

*Lab 2-2: Observing LAN Activity
-
Summary: I learned how to ping different ip addresses and find their MAC addresses using Wireshark.

Useful commands: The only commands I used were ipconfig /all and ping which I have covered before.

Problems/Troubleshooting: I did not run into any problems with this lab it was all very straightforward.

Lab Questions:
What is a MAC address and what are its components? A MAC address is a 12 digit hexadecimal number associated with a device on a network. The first six digits represent the manufacturer of the device. The last six digits are a unique identifier for the device on the network.
How to get a MAC address? Open the command prompt and type ipconfig /all.
What is Wireshark? Wireshark is a tool that analyzes network traffic.
How to find a protocol in Wireshark? Use the display toolbar to type the name of the protocol you need to find.

*Lab 3-1 ARP Observation
-
Summary: I learned how to ping another computer on my LAN for it's MAC address and find it using Wireshark.

Useful Commands:
(Linux Terminal)
sudo <command> - Forces the computer to execute the command as a superuser, making some commands work that would not work otherwise.
ip -s -s neigh flush all - Clears the computers ARP cache.
arp -d - Supposed to also clear the ARP cache but did not work for me.

Problems/Troubleshooting: To find the info of captured packets in Wireshark (containing the MAC address) press the blue arrow on the apply display filter box. To apply a display filter, click on the apply a display filter box and write the name of the protocol you want to filter, then hit the arrow.

Lab Questions: 
How do you dump your ARP cache? To dump your ARP cache in Linux type the command ip -s -s neigh flush all.

*Lab 3-2 Exploring Broadcast Domains
-
Summary: In this lab I tried to use a real computer and not a VM to ping real IP addresses. I ran into some difficulty with this because the computers I was trying to ping had firewalls installed that blocked my ping request.

Useful Commands: I did not learn any new commands for this lab, I only used ping and ipconfig.

Problems/Troubleshooting: The lab asked me to ping a partners computer and capture their MAC address. I was unable to do this due to the firewalls installed on their computer. There was no way for me to fix this because I do not have the admin credentials needed to turn off the firewall.

Lab Questions: 
What is ARP? ARP stands for "address resolution protocol". It is a layer 2 protocol used for connecting a host IP address to a specific fixed physical machines mac address in the LAN (Local Area Network).

*Lab 4-1 Observing ARP in Packet Tracer
-
Summary: I used packet tracer to configure 4 pcs with ip addresses and connect them to a switch. I made sure everything worked by pinging each pc from each other and making the switch show me each ip address connected to it and their ports.

Useful Commands: To assign an IP to a pc in packet tracer click on the pc>config>FastEthernet0>IPv4 address. 

Problems/Troubleshooting: I did not run into any problems during this lab it was very straightforward.

Lab Questions: None that I could find in the lab instructions.

*Lab 4-2 Simple Routing Lab
-
Summary: In this lab I configured a network in packet tracer and made several end devices ping each other.

Useful Commands: To assign a default gateway to a pc in packet tracer click on the pc>config>settings>default gateway

Problems/Troubleshooting: I did not run into any problems during this lab everything worked the first time.

Lab Questions: 
How do you set the gateway address on a workstation in Packet Tracer? pc>config>settings>default gateway.
How do you set the IP and subnet mask on different interfaces of a multilayer switch? Click on the switch>config>(desired interface)>IPv4 address. To set different IPs, click on different interfaces.
How do you set which types of packets you want to see in Simulation Mode? simulation>show all/none>edit filters>check desired box

*Lab 4-3 Simple 2 Network Packet Tracer Lab
-
Summary: In this lab I set up two networks in packet tracer connected by a router and made them ping each other.

Useful Commands: I did not learn any new useful commands for this lab.

Problems/Troubleshooting: I had trouble pinging the server from the laptop. To fix this problem I realized that I had not turned the router on so I turned it on and then it worked.

Lab Questions: 
To use simulation mode make sure that you have selected "show all/none" or edit your desired filters because if you don't when you press play it will not capture anything.

*Lab 5-1 Routing Class Lab
-
Summary: In this lab I configured a network in Packet Tracer. Then I used a sniffer to detect packets going from one PC on the network to a different PC with a different default gateway.

Useful commands: I did not learn any new commands for this lab, the only command I used was ping to test connectivity between different PCs.

Problems/Troubleshooting: I did not run into any problems during this lab it felt very straight forward probably due to the fact that we have set up several networks like this in Packet Tracer before.

Lab Questions:
How did you connect to a router? In the physical tab I dragged the module I wanted from the modules tab and plugged it into an available black rectangle on the interface. This opened up a new ethernet slot where I could connect a device. 

*Lab 6-3 Classful Subnetting
-
Summary: In this lab I set up and configured 3 networks to be able to connect and talk to one another. I learned how to add serial connections to routers and connect them to each other.

Useful commands: To ping a device (send a PDU) quickly and easily from another device in Packet Tracer, simply click on the closed envelope in the top toolbar and then click on the two devices you want to ping. If the PDU is successful it will say so in the bottom right corner of the screen.

Problems/Troubleshooting: I did not initially have my routers set up correctly because I didn't configure their RIP. I figured out what was wrong and then configured them correctly so they all had the same RIP network address. I also made sure each routers serial connections were correct and had IP addresses in the correct range.

Lab Questions:
To attach a serial connection to a router, go to physical, turn router off, drag and drop bottom left icon into its slot on the interface, turn router back on. Go to the serial connection in config, set clock rate to 64000.

*Lab 10-1 Rip Lab
-
Summary: In this lab I configured routers with several networks to enable RIPv2 and advertise their networks. Then I made sure it was working by observing and inspecting the RIPv2 packets.

Useful Commands: To get to config mode on a router, go to config>rip. To configure the router to advertise its networks using RIPv2, type "router rip", then type "version 2", then specify the networks directly connected to that router, formatting is (example): "network 192.168.30.0", and/or "network 10.10.20.0"

Problems/Troubleshooting: I did not run into any problems during this lab everything went smoothly and I did not have any questions.

Lab Questions:
To inspect RIP activity, filter for RIP in "edit filters" in simulation mode, then run the simulation.

*Lab 10-2 More RIP routes
-
Summary: In this lab I Assigned IP and gateway addresses to each router and PC in the file, then I configured RIP routes on routers 1, 2, 3, and 4. I pinged each PC to each other to make sure everything was working. Then I created 2 VLANs on switch 0.

Useful Commands: To easily configure RIP routes on routers, make sure IP addresses and default gateways are correct for each network, then open the router>config>RIP and add each network directly connected to the router to the RIP table.

Problems/Troubleshooting: I ran into trouble configuring my RIP routes because I tried to set them up manually and it was not working. Instead I found a much easier fix which was to use the RIP tab on each router under config.

Lab Questions: There were no lab questions for this lab, and I do not have any questions myself.

*Lab 11-1 VLANs in Packet Tracer pt. 1
-
Summary: In this lab I configured 3 switches with 3 different VLANs and showed that PCs connected to each VLAN could ping another PC on the VLAN, but not a PC on a different VLAN, even if they were connected to the same switch.

Useful Commands: 
Creating VLANs on a switch: Config>VLAN database>write VLAN number and name, then click add. To add the VLANs to interfaces, select config>interface>in the dropdown menu by VLAN, select chosen VLAN.
Configuring an interface as an access port: Interfaces will be access ports by default.
Configuring an interface as a trunk port: To configure an interface as a trunk port, go to config>interface>and choose trunk from the dropdown menu (It will say access initially).

Problems/Troubleshooting: I did not run into any problems during this lab. Everything was straightforward and went smoothly.

Lab Questions: There were no lab questions for this lab, and I do not have any questions myself.

*Lab 11-2 VLANs in Packet Tracer pt.2
-
Summary: In this lab I implemented router-on-a-stick in packet tracer to configure inter-VLAN routing.

Useful Commands: I did not learn any new useful commands for this lab.

ProblemsTroubleshooting: I did not run into any problems during this lab.

Lab Questions: There were no lab questions for this lab, and I do not have any questions myself.

*Lab 12-1 Building a WLAN in packet tracer
-
Summary: In this lab I built a simple and secure Wireless LAN in packet tracer that uses WPA2 for authentication and encryption.

Useful Commands: To configure a wireless router, go to the gui>give it an ip and default gateway. Select the Authentication. To configure a wireless access point. Go to wireless access on the device>select new network>select network on router>advanced settings>WPA2 encryption>click save then click connect to network.

Problems/Troubleshooting: For some reason things did not work the first time I tried to connect the laptops to the router. I restarted the lab and did everything again and that time it worked so I must have messed up a number in an IP somewhere or something.

Lab Questions: There were no lab questions for this lab, and I do not have any questions myself.
