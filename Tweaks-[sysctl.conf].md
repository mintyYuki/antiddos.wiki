## Welcome! 🌞 
### Here, I will attempt to explain everything about the various tweaks I have implemented, along with information on how you can customize them for your specific needs.

## Set custom Netfilter CT timeouts.
These adjustments enhance overall network performance and bolster resistance against TCP DDoS attacks by finely tuning timeout settings for packet states. You can find more in [Linux Kernel Documentation.](https://www.kernel.org/doc/html/v6.4/networking/nf_conntrack-sysctl.html).

## Enabling SYN-Cookies.
Here we enable SYN-Cookies. SYN-Cookies are a mechanism designed to mitigate the impact of SYN flood attacks. They allow a server to track and manage connection states without allocating resources for half-open connections. Instead of maintaining a traditional connection state table, which could be overwhelmed during an attack, the server generates SYN cookies to encode the connection state information into the SYN-ACK packet it sends to the client.
Why Choose Option 1 Over Option 2 for SYN Cookies?

The decision between using option 1 over option 2 for SYN cookies revolves around the trade-off between security and network performance. Option 2 keeps SYN cookies enabled at all times, which can impact both network speed and certain features of the network stack. However, the context matters: if you're frequently encountering TCP DDoS attacks, opting for option 2 might be justifiable.

- Option 1 - Enabled SYN Cookies Selectively:
In this configuration, SYN cookies are activated selectively, allowing your system to decide when to use them based on the situation. This approach aims to balance security with network performance. By employing SYN cookies only when faced with specific circumstances, you mitigate the potential performance impact on regular network operations.

- Option 2 - Always-On SYN Cookies:
Enabling SYN cookies consistently offers a high level of protection against SYN flood attacks. However, it's important to acknowledge that the continuous use of SYN cookies can affect network speed and even disrupt certain functionalities within the network stack. This can lead to suboptimal performance for legitimate traffic.

Balancing Security and Performance:
Your decision depends on your network's specific requirements and tolerance for performance trade-offs. If your network experiences frequent TCP DDoS attacks and security is paramount, option 2 might be appropriate. However, if you need to maintain a good balance between security and performance for regular network operations, option 1 is likely a better choice.

In conclusion, the choice between these options should be made with careful consideration of your network's characteristics and the potential impact on performance. Striking the right balance ensures that your network remains secure while delivering optimal performance for its intended tasks.

## Set custom SYN/SYN-ACK retries count.

The parameters related to SYN and SYN-ACK retries play a pivotal role in managing network connections and countering potential attacks. Understanding and customizing these values can significantly impact your network's behavior and resilience. Let's delve into the details:

- SYN and SYN-ACK Retries:
When a client initiates a TCP connection by sending a SYN packet, the server responds with a SYN-ACK packet. The client then replies with an ACK packet to complete the handshake. In some cases, network issues or congestion can lead to packet loss. The retry mechanism ensures that if an expected response isn't received, the initiating party makes additional attempts. [Read more](https://www.kernel.org/doc/Documentation/networking/ip-sysctl.rst).

- You may try 1/1 instead of 1/2 if you frequently dealing with TCP Attacks like HANDSHAKE.

## Set custom NIC Buffers size.
In this section, we focus on elevating the Network Interface Card (NIC) buffer sizes. It's important to note that the existing values are already optimized for efficient network performance. [Read more](https://docs.kernel.org/networking/ip-sysctl.html?highlight=net+core).

## Use TCP MTU Probing when the kernel detects ICMP BH.
Incorporating the use of TCP Maximum Transmission Unit (MTU) Probing when the kernel identifies Internet Control Message Protocol (ICMP) Black Hole (BH) scenarios enhances network resilience. We just setting it on default to making sure this option has optimal value.
Set it to "2" to always use it (TCP MTU Probing) instead of ICMP Probing (And, thats may increase upload TCP speed).

## Set a large route table size (for IPv4 & IPv6).
Increasing the route table size for both IPv4 and IPv6 addresses is a strategic enhancement to bolster network capacity and accommodate the growing demands of modern networking environments. We just set it to max possible value to make sure your server never will be down due to problems with that.

## Other tweaks soon :) 