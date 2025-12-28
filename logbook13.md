<h1>Packet Sniffing and Spoofing Lab<h1>

<h2>Set-Up</h2>
<figure>
<img src="images/t13_v1.png">
<figcaption><strong>Figure 1: docker-compose build e  docker-compose up ></figcaption>
</figure>


<h1>Task 1:  Using Scapy to Sniff and Spoof Packets</h1>

<h2>Task 1.1A: Sniffing Packets</h2>

<h3>Setup</h3>
<p>
The experiment was carried out in the SEED Lab environment using Docker containers:
</p>
<ul>
  <li><strong>hostA</strong> (10.9.0.5) – used to generate traffic</li>
  <li><strong>hostB</strong> (10.9.0.6) – target host</li>
  <li><strong>attacker / VM</strong> – runs the Scapy sniffing program</li>
</ul>

<p>
The sniffing interface corresponds to the bridge interface that connects the containers
<code>br-3041fe3be5db</code>, obtained using the <code>ifconfig</code> command.
</p>

<figure>
<img src="images/t14_ifconfig.png">
<figcaption><strong>Figure 1: Bridge interface used for sniffing</strong></figcaption>
</figure>

<h3>Sniffing Program</h3>

<p>
A simple Scapy-based sniffer was implemented to capture ICMP packets and print their
contents using the <code>show()</code> method.
</p>

<figure>
<img src="images/t14_1_1A_script.png">
<figcaption><strong>Figure 2: Scapy sniffing script</strong></figcaption>
</figure>

<h3>Running with Root Privileges</h3>

<p>
The program was made executable and run with root privileges:
</p>

<pre>
<img src="images/t14_1_1A_chmod.png">
</pre>

<p>
While the sniffer was running, ICMP traffic was generated from inside the containers, for example:
</p>

<pre>
<img src="images/t14_1_1A_ping.png">
</pre>

<p>
The sniffer successfully captured ICMP Echo Request and Echo Reply packets exchanged and ARP packets
between hostA and hostB.
</p>
<figure>
<img src="images/t14_1_1A_run.png">
<img src="images/t14_1_1A_run2.png">
<img src="images/t14_1_1A_run3.png">
<figcaption><strong>Figure 3: Sniffer running as root and capturing packets</strong></figcaption>
</figure>


<h3>Running without Root Privileges</h3>

<p>
After that, the program was executed as a normal user:
</p>

<pre>
su seed
./sniff_1_1A.py
</pre>

<figure>
<img src="images/t1_no_root.png">
<figcaption><strong>Figure 4: Sniffer running without root privileges</strong></figcaption>
</figure>

<h4>Observation</h4>
<ul>
  <li>
    When running without root privileges, the program failed to capture packets.
  </li>
  <li>
    An error was observed.
  </li>
</ul>

<p>
This happens because packet sniffing requires access to raw sockets, which is restricted
to privileged users. Therefore, root privileges are required to sniff packets.
</p>

<h3>Packet Analysis</h3>

<p>
Using the <code>pkt.show()</code> output, it was possible to observe the different protocol layers:
</p>
<ul>
  <li><strong>Ethernet</strong>: source and destination MAC addresses</li>
  <li><strong>IP</strong>: source IP (10.9.0.5), destination IP (10.9.0.6), TTL, protocol</li>
  <li><strong>ICMP</strong>: type (echo-request or echo-reply), id and sequence number</li>
  <li><strong>Raw</strong>: payload data carried inside ICMP packets</li>
  <li><strong>ARP</strong>: ARP request and reply packets used to resolve the MAC address associated with the destination IPv4 address</li>
  <li><strong>ICMPv6</strong>: router solicitation messages used for IPv6 neighbor discovery</li>
  <li><strong>UDP</strong>: transport layer protocol used for multicast DNS communication</li>
  <li><strong>DNS (mDNS)</strong>: multicast DNS queries for local service discovery (e.g., _ftp._tcp.local, _ipp._tcp.local)</li>
</ul>

<p>
This confirms that Scapy provides full access to packet headers at different layers.
</p>

<h2>Task 1.1B: Sniffing with BPF Filters</h2>

<p>
In this part, BPF (Berkeley Packet Filter) syntax was used to capture only specific types of packets.
Different filters were tested by modifying the <code>filter</code> argument of the <code>sniff()</code> function.
</p>

<h3>1. Capture Only ICMP Packets</h3>
<img src="images/t14_1_1B_icmp.png">


<p>
ICMP traffic was generated using:
</p>

<pre>
ping 10.9.0.6
</pre>

<figure>
<img src="images/t14_1_1B_run.png">
<figcaption><strong>Figure 5: Capturing only ICMP packets</strong></figcaption>
</figure>

<p>
Only ICMP Echo Request and Echo Reply packets were captured, while other traffic was ignored.
</p>

<h3>2. Capture TCP Packets from a Specific IP to Port 23</h3>
<img src="images/t14_1_1B_tcp.png">


<p>
To generate traffic matching this filter:
</p>

<pre>
<img src="images/t14_1_1B_tcp_ping.png">
</pre>

<figure>
<img src="images/t14_1_1B_tcp_run.png">
<figcaption><strong>Figure 6: Capturing TCP packets to destination port 23</strong></figcaption>
</figure>

<p>
The sniffer captured only TCP packets coming from 10.9.0.5 with destination port 23,
demonstrating correct use of the BPF filter.
</p>

<h3>3. Capture Packets From or To a Particular Subnet</h3>
<img src="images/t14_1_1B_net.png">

<p>
This filter captures packets whose source or destination belongs to the subnet 128.230.0.0/16.
Since this subnet is not the local LAN, only packets routed to/from the Internet matching this
subnet would be captured.
</p>

<figure>
<img src="images/t14_1_1B_net_run.png">
<figcaption><strong>Figure 7: Capturing packets for subnet 128.230.0.0/16</strong></figcaption>
</figure>

<p>
During the experiment, only packets matching this subnet were displayed, while all other traffic
was ignored.
</p>






<h1>Task 1.2: Spoofing ICMP Packets</h1>

<h2>Setup</h2>
<ul>
  <li><strong>Attacker:</strong> runs the Scapy spoofing script and Wireshark</li>
  <li><strong>HostA:</strong> target VM on the same LAN (10.9.0.5)</li>
</ul>

<p>
Wireshark was started with root privileges to capture all packets on the bridge interface
<code>br-3041fe3be5db</code> connecting the attacker VM and the target.
</p>

<h2>Spoofing Script</h2>

<p>
A simple Python script using Scapy was implemented to create and send an ICMP echo request
with a spoofed source IP:
</p>


<figure>
<img src="images/t14_1_2_script.png">
<figcaption><strong>Figure 2: ICMP spoofing script</strong></figcaption>
</figure>

<h2>Execution</h2>

<pre>
<img src="images/t14_1_2_exec.png">
</pre>

<p>
The packet was sent from the attacker VM to HostA with a spoofed source IP address. Wireshark
was used to observe the traffic on the bridge interface.
</p>

<h2>Observations in Wireshark</h2>

<ul>
  <li>ICMP Echo Request packet was captured at HostA with source IP set to <code>1.2.3.4</code>.</li>
  <li>HostA sent an Echo Reply to the spoofed IP (<code>1.2.3.4</code>), which did not belong to the LAN, so it never reached the attacker.</li>
  <li>The Ethernet layer still showed the actual MAC addresses on the LAN, but the IP header contained the spoofed source.</li>
</ul>

<figure>
<img src="images/t14_1_2_wireshark.png">
<figcaption><strong>Figure 3: ICMP Echo Request with spoofed source IP captured in Wireshark</strong></figcaption>
</figure>








<h1>Task 1.3: Traceroute</h1>


<h2>Setup</h2>

<ul>
  <li><strong>Attacker VM:</strong> runs Scapy scripts and Wireshark</li>
  <li><strong>Destination:</strong> external IP address <code>8.8.8.8</code></li>
  <li><strong>Interface:</strong> Docker bridge interface (<code>enp0s3</code>)</li>
</ul>

<h2>Scapy Script</h2>

<p>
The following script was used to send an ICMP Echo Request with a manually defined TTL value:
</p>

<figure>
<img src="images/t14_1_3_script.png">
<figcaption><strong>Figure 1: Scapy script used to send ICMP with TTL = 1</strong></figcaption>
</figure>

<h2>Execution</h2>

<pre>
<img src="images/t14_1_3_exec.png">
</pre>

<p>
The script was executed several times while changing the TTL field manually.
At the same time, ICMP traffic was observed in Wireshark.
</p>

<h2>Observations</h2>

<p>
When sending a packet with <code>TTL = 1</code>, Wireshark showed:
</p>

<ul>
  <li>An ICMP Echo Request from the VM to <code>8.8.8.8</code> with TTL = 1.</li>
  <li>An ICMP Echo Reply coming from the local gateway (<code>10.0.2.15</code>), instead of from an external router.</li>
</ul>

<figure>
<img src="images/t14_1_3_wireshark.png">
<figcaption><strong>Figure 2: ICMP Echo Request with TTL = 1 captured in Wireshark</strong></figcaption>
</figure>

<p>
Even when increasing the TTL value, the replies observed were always coming from the local gateway
instead of revealing multiple external routers.
</p>

<h2>Explanation</h2>

<p>
In a typical traceroute, routers decrement the TTL field and, when it reaches zero, return an ICMP
<em>Time Exceeded</em> message. This allows discovering each hop along the path.
</p>

<p>
However, in this experiment, the VM is connected to the Internet through a NAT/Docker gateway.
The first hop (the gateway at <code>10.0.2.15</code>) handles the packets and replies locally, so the packets
do not actually traverse the external Internet with decreasing TTL values.
</p>

<p>
As a result, it was not possible to observe the real intermediate routers between the VM and 8.8.8.8.
Only the local gateway was visible.
</p>

<p>
Although the Scapy script correctly sent ICMP packets with a limited TTL, the network setup using
NAT/Docker prevented the observation of multiple hops. The traceroute behavior was therefore
limited to the local gateway.
</p>












<h1>Task 1.4: Sniffing and-then Spoofing</h1>

<h3>Setup</h3>
<p>
The experiment was performed using three containers in the SEED Lab environment:
</p>
<ul>
  <li><strong>hostA</strong> (10.9.0.5) → acts as the user machine sending ping requests</li>
  <li><strong>attacker</strong> → runs in host network mode and executes the sniff-and-spoof program</li>
</ul>

<p>
The attacker container runs a Python script using Scapy that:
</p>
<ul>
  <li>Sniffs ICMP Echo Requests on the bridge interface (<code>br-3041fe3be5db</code>)</li>
  <li>For each request, crafts and sends an ICMP Echo Reply with spoofed source IP</li>
</ul>

<figure>
<img src="images/t14_1_4_script.png">
<figcaption><strong>Figure 1: Sniff-and-spoof script running on the attacker</strong></figcaption>
</figure>

<h2>Execution</h2>

<pre>
<img src="images/t14_1_4_exec.png">
</pre>

<h3>Experiment</h3>
<p>
From <strong>hostA</strong>, three different destinations were pinged, as required:
</p>
<ul>
  <li><code>1.2.3.4</code> – non-existing host on the Internet</li>
  <li><code>10.9.0.99</code> – non-existing host on the local LAN</li>
  <li><code>8.8.8.8</code> – existing host on the Internet</li>
</ul>

<hr>

<h3>Case 1: ping 1.2.3.4 (Non-existing Internet host)</h3>

<figure>
<img src="images/t14_ping_1234.png">
<figcaption><strong>Figure 2: Ping to 1.2.3.4 from hostA</strong></figcaption>
</figure>

<figure>
<img src="images/t14_wireshark_1234.png">
<figcaption><strong>Figure 3: Wireshark capture showing spoofed reply from 1.2.3.4</strong></figcaption>
</figure>

<p>
Although 1.2.3.4 does not exist, the ping command on hostA received Echo Replies. Wireshark shows ICMP
Echo Requests sent from 10.9.0.5 to 1.2.3.4 and Echo Replies apparently coming from 1.2.3.4 back to hostA.
These replies were generated by the attacker.
</p>

<p>
This demonstrates that the sniff-and-spoof program successfully captured the Echo Requests and forged
Echo Replies, making a non-existing Internet host appear alive.
</p>

<hr>

<h3>Case 2: ping 10.9.0.99 (Non-existing LAN host)</h3>

<figure>
<img src="images/t14_ping_1099.png">
<figcaption><strong>Figure 4: Ping to 10.9.0.99 from hostA showing destination unreachable</strong></figcaption>
</figure>

<p>
When pinging 10.9.0.99, the command reported <em>Destination Host Unreachable</em>. This is because the
destination is in the same LAN, so hostA first tries to resolve its MAC address using ARP. Since no host
has the IP 10.9.0.99, no ARP reply is received.
</p>

<p>
As a result, the ICMP Echo Request is never sent, and therefore the attacker cannot sniff any ICMP packet
to spoof a reply. This explains why the attack fails in this case.
</p>

<hr>

<h3>Case 3: ping 8.8.8.8 (Existing Internet host)</h3>

<figure>
<img src="images/t14_ping_8888.png">
<figcaption><strong>Figure 5: Ping to 8.8.8.8 from hostA with duplicate replies</strong></figcaption>
</figure>

<figure>
<img src="images/t14_script_8888.png">
<figcaption><strong>Figure 6: Attacker capturing Echo Requests and sending spoofed replies</strong></figcaption>
</figure>

<figure>
<img src="images/t14_wireshark_8888.png">
<figcaption><strong>Figure 3: Wireshark capture showing spoofed reply from 8.8.8.8</strong></figcaption>
</figure>

<p>
When pinging 8.8.8.8, hostA received replies as expected, since 8.8.8.8 is a real Internet host.
However, the output shows <em>DUP!</em> messages, meaning duplicate replies were received.
</p>

<p>
This happens because the attacker immediately sends a spoofed Echo Reply pretending to be 8.8.8.8,
while the real reply from 8.8.8.8 also arrives later. Therefore, hostA receives two replies for each request:
one forged and one legitimate.
</p>

<p>
This confirms that the attacker is able to spoof replies even when the real host exists.
</p>

<hr>

<h3>Observations and Explanation</h3>

<ul>
  <li>
    For Internet destinations (1.2.3.4 and 8.8.8.8), ICMP Echo Requests are always sent to the router,
    allowing the attacker to sniff them and spoof replies.
  </li>
  <li>
    For a non-existing LAN host (10.9.0.99), ARP resolution fails, so no ICMP packet is sent and the
    attacker cannot perform the spoofing.
  </li>
  <li>
    The presence of duplicate replies when pinging 8.8.8.8 shows both spoofed and real responses.
  </li>
</ul>

<h3>Conclusion</h3>

<p>
This task demonstrates that by combining packet sniffing and spoofing, an attacker can make any
Internet host appear alive to a victim. However, the attack fails for non-existing hosts in the local
network due to the dependency on ARP for MAC address resolution. The experiment highlights the
importance of understanding both ARP and routing behavior in network security.
</p>
