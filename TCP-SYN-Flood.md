## What is SYN Flood attack?
"SYN flood is a form of [denial-of-service attack](https://en.wikipedia.org/wiki/Denial-of-service_attack) in which an attacker rapidly initiates a connection to a server without finalizing the connection. The server has to spend resources waiting for half-opened connections, which can consume enough resources to make the system unresponsive to legitimate traffic.[[1]](https://en.wikipedia.org/wiki/SYN_flood#cite_note-1)[[2]](https://en.wikipedia.org/wiki/SYN_flood#cite_note-2)"

"The server will wait for the acknowledgement for some time, as simple network congestion could also be the cause of the missing ACK. However, in an attack, the [half-open connections](https://en.wikipedia.org/wiki/Half-open_connection) created by the malicious client bind resources on the server and may eventually exceed the resources available on the server. At that point, the server cannot connect to any clients, whether legitimate or otherwise. This effectively denies service to legitimate clients. Some systems may also malfunction or crash when other operating system functions are starved of resources in this way."

## How we protect our users against SYN Flood attack:
- TCP SYN PPS Rate-limit
- Automatic TCP SYN Cookies