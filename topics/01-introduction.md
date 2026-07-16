# What Really Happens When You Make an HTTP Request?

![Image 1](../assets/01-introduction/image-1.png)

> Note: For simplicity, I'm using 127.0.0.1 as the source IP and 10.0.0.1 as the destination IP
This is a simplified example to introduce the networking concepts.
We'll cover IP addresses, routing, and related topics in depth later in the playlist

`const res = await fetch("https://api.example.com/profile")`

`api.example.com` -> DNS (Domain Name System) -> `10.0.0.1`

```
Source IP: 127.0.0.1
Source Port: 3000
Destination IP: 10.0.0.1
Destination Port: 443
```

![Image 2](../assets/01-introduction/image-2.png)
![Image 3](../assets/01-introduction/image-3.png)
![Image 4](../assets/01-introduction/image-4.png)

> Note: I'm intentionally using 127.0.0.1 and 10.0.0.1 to keep the focus on the networking concepts.
In the dedicated Routing video, we'll cover how source and destination IP addresses differ for
communication within a LAN vs over the Internet. One step at a time, we'll get there.

![Image 5](../assets/01-introduction/image-5.png)
![Image 6](../assets/01-introduction/image-6.png)

- MAC - Media Access Control
- ARP - Address Resolution Protocol

`IP Address as in input -> ARP -> MAC address of the device that is holding that IP`