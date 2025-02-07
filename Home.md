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
Summary: 