<h1>IP Address</h1> 
<h2>Definition of an IP Address (Internet Protocol Address)</h2>
<p1>An IP address (Internet Protocol address) is a unique numerical label assigned to each device connected to a computer network that uses the Internet Protocol for communication. It serves two main functions: identifying the host or network interface, and providing the location of the device in the network (similar to a return address for data).</p1>
<h3>Real life</h3>
<ul>
  <li>Just as a postal address allows the post office to deliver letters and packages to a specific home, an IP address allows the internet to deliver data (like emails, web pages, or videos) to a specific device.</li>
<li>If a postal address is not unique (e.g., two houses share the same address), mail gets lost. Similarly, if two devices on the same network shared an IP address, data would go to the wrong device.
</li>
</ul>
<h2>Uses of an IP Address</h2>
<ol>
 <li><h4> Device Identification:</h4> Each device on a network (computer, printer, smartphone) receives a unique IP address. This ensures data is sent to the correct destination, much like a driver’s license number identifies one specific person.</li>
<li><h4>Location Addressing:</h4>The IP address indicates where a device is located on the network. It helps routers determine the best path to forward data packets, similar to how a postal code directs mail to the right city and neighborhood.</li>
<li><h4>Network-to-Network Communication:</h4> IP addresses enable different networks (e.g., a home Wi‑Fi and the internet) to exchange information. Routers use IP addresses to forward traffic beyond the local network, allowing global connectivity.</li>
<li><h4>Service and Host Access</h4>Servers (web, email, game) are identified by their IP addresses. Clients connect to these services by knowing the server’s IP address (or domain name resolved to an IP), enabling activities like browsing websites or sending emails.></li>
</ol>

<h2>Characteristics and Importance of an IP Address</h2>

<table>
    <thead>
        <tr>
            <th>Category</th>
            <th>Feature</th>
            <th>Description</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="3"><strong>Characteristics</strong></td>
            <td>Uniqueness</td>
            <td>Each device on a network has a distinct address to prevent communication conflicts.</td>
        </tr>
        <tr>
            <td>Hierarchical Structure</td>
            <td>Addresses are organized into network and host portions, allowing for efficient routing.</td>
        </tr>
        <tr>
            <td>Format (IPv4/IPv6)</td>
            <td>IPv4 uses 32-bit decimal format (e.g., 192.168.1.1); IPv6 uses 128-bit hexadecimal.</td>
        </tr>
        <tr>
            <td rowspan="3"><strong>Importance</strong></td>
            <td>Identification</td>
            <td>Acts as a digital ID for devices, distinguishing a computer from a printer or smartphone.</td>
        </tr>
        <tr>
            <td>Location Routing</td>
            <td>Provides the necessary "destination" for data packets to travel across the internet.</td>
        </tr>
        <tr>
            <td>Connectivity</td>
            <td>Essential for establishing a handshake between a client (you) and a server (a website).</td>
        </tr>
    </tbody>
</table>
<h2>Classification of an IP Addresse</h2>
<ul>
<h3>a) Based on Version</h3>
        <li><strong>IPv4:</strong> Uses a 32-bit address format. <br><em>Example: 192.168.1.1</em></li>
        <li><strong>IPv6:</strong> Uses a 128-bit address format to provide a much larger pool of addresses. <br><em>Example: 2001:0db8:85a3:0000:0000:8a2e:0370:7334</em></li>

  <h3>b) base on Assignment method</h3>
<li><strong>Static IP:</strong> Manually assigned to a device and does not change over time. <br><em>Example: An IP assigned to a permanent web server.</em></li>
        <li><strong>Dynamic IP:</strong> Automatically assigned by a network (DHCP server) and can change periodically. <br><em>Example: The address your laptop gets when connecting to home Wi-Fi.</em></li>

<h3>c) Base on Accessibility</h3>
   <li><strong>Public IP:</strong> Accessible directly over the internet. <br><em>Example: 8.8.8.8 (Google’s Public DNS)</em></li>
        <li><strong>Private IP:</strong> Used within a local network and not reachable from the outside internet. <br><em>Example: 10.0.0.1</em></li>

<h3>Base on Communication mode</h3>
  <li><strong>Unicast:</strong> One-to-one communication between a single sender and receiver. <br><em>Example: Loading a specific website in your browser.</em></li>
        <li><strong>Multicast:</strong> One-to-many communication where data is sent to a specific group of devices. <br><em>Example: A subscription-based video stream.</em></li>
        <li><strong>Broadcast:</strong> One-to-all communication where data is sent to every device on the network segment. <br><em>Example: An ARP request to find a MAC address.</em></li>

<h2>How an IP Addresse is shared in a network</h2>
<p>Multiple devices in a home or school can share one public IP address to access the internet using two key technologies: DHCP (Dynamic Host Configuration Protocol) and NAT (Network Address Translation).</p>
<ul>
  <li>1) DHCP assigns private IP addresses to each device inside the local network. The router runs the DHCP server, so when your phone, laptop, or printer connects, it automatically gets a unique private IP. </li>
<li>2) NAT runs on the router and translates between private IPs and the single public IP given by your internet provider.
   · When a device sends a request to the internet, the router replaces the private source IP with its public IP and remembers which device made the request using port numbers.
   · When the reply comes back to the public IP, NAT checks its table and forwards the data to the correct private IP.  </li> 
</ul>

<h2>Why two IP Address cannot communicate</h2>
<p>1. They are on different subnets with no router: Two devices on the same physical network but different IP subnets cannot talk unless a router connects the subnets.</p>
<p>2. Incorrect subnet mask: Even if IPs look similar, a wrong subnet mask can place them in different logical networks.</p>



