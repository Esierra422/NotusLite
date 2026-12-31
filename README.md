# NotusLite
Notusapp.com but little.

# What is it? 
No installations, no accounts, no subscriptions. 
NotusLite provides text chats, notetaking, voice, and video calls in seconds. It is perfect for study sessions, group projects, or team planning when you need instant brainstorming - for free.

# Why a demo version?
NotusLite is a smaller version of Notusapp.com that lets you use *most* features we want to show without need to create or manage user accounts. Everything is anonymous! I actually prefer this version because of how simple it is to get up and running.

# High Level Overview
NotusLite uses WebRTC and servers to make connections between peers possible. This service is provided by the CloudFlare API. The collaborative notebook is provided by QuillJS. Powered by Node.js.

# Technology Overview

### WebRTC & CloudFlare
**WebRTC** mainly does 2 things: (1) Identify devices to collect/send data (microphones, cameras, text) and (2) lets users establish Peer-to-Peer connections (assuming we provide all the servers).

NotusLite uses webRTC which traditionally uses P2P connections via TURN servers. TURN servers are often needed to bypass firewall restrictions when connecting to other peers. However, P2P connections are not scalable solutions. Instead, we can use SFU servers to handle multiple peer connections and use TURN servers as a fallback to bypass firewalls!

Cloudflare provides servers for us, so this will be the API of choice to make connections possible. 

### QuillJS

### Text Channels

# Low Level Overview (How does it all work)? 

When you want to connect to a website (Youtube.com, for example), such things exist on a public network where anyone can access its resources. Private networks are restricted to certain users and are things like home networks which are only meant for devices the owner gives access to. Private networks also employ security features like firewalls, which block unauthorized sources from connecting to this network.

Every device also has private IP addresses we use to identify them. Private IP addresses help identify the actual, literal device (like a name) while public IP addresses are the medium we use to identify where a request is coming from/where to send it to. We don't want to share or expose private IP addresses. Instead we use public IP addresses as a medium to transmit data. 

Your router is the device responsible for packaging that request and sending/receiving data across networks. Your router will take the request and identify the private IP address (the device) that this request is coming from. It will then mask the private IP address with a public IP address to protect the devices identity. The response to the request will be sent to that public IP address. The router will read the public IP address and "unmask" it to identify which device it should send this data to. This process is called Network Address Translation **(NAT)**.

The interesting part is that the router uses ONE public IP address to represent all devices on your private network. It is the private IP addresses that need to be unique (so that the router knows where to send the data). The public IP address is just something networks need to know where to send data.

### Example (private networks connecting to public networks)
You are on a private network (your home wifi) and want to send a request to a public network (YouTube.com). You send a request and your router intercepts this request. The router identifies the private IP address and knows that it should send data to your phone. The router will mask the private IP address with a public IP address. Once data is ready to be sent back to your router, the router will unmask the public IP address to recall the private IP address. The data will be sent to your phone. 

## private networks connecting to private networks
What if you wanted to connect to a private network? Naturally, private networks cannot be found on the internet because they do not have public networks by default to welcome anyone. As of right now, we have talked about a system that is transactional: I only send public IP addresses to request data from public networks. Otherwise, I have no reason to send my public IP address anywhere. I wouldn't even know where to send the public IP address to!

What if I wanted to talk to my friend via a video call app and we are both on private home networks? We need to find each other's public IP addresses. We can do this by using a **STUN** server. The only job of the **STUN** server is to discover public addresses to each other. However, we are not done yet: just because we have our friends public IP address does not mean that we are able to begin transmitting data directly to each other. The good thing is that this operation is lightweight on the **STUN** server.

Recall that routers employ firewalls which restrict unrecognized sources from connecting to a network! SOME routers that use **NAT** employ **Symmetric NAT** which means that the router will only accept connections from people you've previously connected to.

To bypass this restriction, we can use **TURN** servers. This allows peers to send data to and from a server as a middleman. Now data is being sent to a server and received from a server instead of directly receiving data from peers. 

With that we have it! A peer to peer connection! But how do we know what kind of data to send once we have identified each other with **STUN** and connected to **TURN**? For this we can use **WebRTC**.

# ROADMAP

### bare bones
- webcam toggle
- voice toggle
- text channel on streams

### features
- screen sharing
- collaborative notebook
- collaborative whiteboard
- groupchats

### future
- style black and yellow color scheme

# SOURCES
NAT, STUN, TURN, WebRTC knowledge: 
https://developer.mozilla.org/en-US/docs/Web/API/WebRTC_API/Protocols

How does NAT work:
https://www.cisco.com/site/us/en/learn/topics/networking/what-is-network-address-translation-nat.html

WebRTC examples:
https://webrtc.github.io/samples/