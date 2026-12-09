
# Networking 101

At its core, networking is about connecting devices and enabling them to communicate.

## Networking Layers

there are three key layers that come up most often in system design interviews.

![[Pasted image 20261203004654.png]]

### Network Layer (Layer 3)

At this layer is IP, the protocol that handles routing and addressing. It's responsible for breaking the data into packets, handling packet forwarding between networks, and providing best-effort delivery to any destination IP address on the network.

### Transport Layer (Layer 4)

At this layer, we have [TCP](https://en.wikipedia.org/wiki/Transmission_Control_Protocol), [QUIC](https://en.wikipedia.org/wiki/QUIC), and [UDP](https://en.wikipedia.org/wiki/User_Datagram_Protocol), which provide end-to-end communication services. Think of them like a layer that provides features like reliability, ordering, and flow control on top of the network layer.

### Application Layer (Layer 7)

At the final layer are the application protocols like DNS, HTTP, ``Websockets``, WebRTC. These are common protocols that build on top of TCP (or UDP, in the case of WebRTC) to provide a layer of abstraction for different types of data typically associated with web applications


### Example: A Simple Web Request

First, we use [DNS](https://en.wikipedia.org/wiki/Domain_Name_System) to convert a human-readable domain name like ``hellointerview.com`` into an IP address like ``32.42.52.62``. Then, a series of carefully orchestrated steps begins. We set up a TCP connection over IP, send our HTTP request, get a response, and tear down the connection.

![[Pasted image 20261203005234.png]]

**HTTP Request Lifecycle over TCP**

1. **DNS resolution** — The client uses DNS (Domain Name System) to resolve the website’s domain name to an **IP address**.
2. **TCP handshake** — The client sends `SYN`, the server replies with `SYN-ACK`, and the client sends `ACK` to establish the connection.
3. **HTTP request** — The client sends an **HTTP `GET`** request for the web page.
4. **Server processing** — The server processes the request, retrieves the page, and prepares the response. This is the part of the total latency engineers typically focus on and can control.
5. **HTTP response** — The server sends the **requested page content** back to the client.
6. **TCP teardown** — The client sends `FIN` and the server replies with `ACK`. The server then sends its own `FIN`, and the client replies with the final `ACK`.


**Networking Takeaways for System Design**

- **Network abstractions** — TCP provides ==reliable, ordered delivery== and reports connection failures. DNS resolves names to IP addresses, and IP routes packets to their destination.
- **End-to-end latency** — One application request can involve ==multiple network exchanges==. Those exchanges and the processing at each layer add latency, which matters when designing load balancers.
- **Connection state** — Both endpoints maintain TCP connection state. ==Connection reuse== through HTTP keep-alive or HTTP/2 multiplexing avoids repeating the handshake for every request. This matters for systems that rely on persistent connections, such as [realtime updates](https://www.hellointerview.com/learn/courses/system-design/lesson/realtime-updates/realtime-updates).


# Network Layer Protocols

- **IP** handles ==**addressing and routing**==. Devices typically receive an IP address from a DHCP server when they start up.
- **Private IPs** identify devices within a private network. **Public IPs** are allocated through regional internet registries (RIRs) and can be ==**routed over the internet**==.
- **Internet routing** uses ==**IP prefixes**== to forward packets. For example, traffic destined for `17.0.0.0/8` is routed toward Apple’s network.

# Transport Layer Protocols

The **transport layer** enables ==**end-to-end communication between applications**==. TCP, UDP, and QUIC provide different guarantees and suit different use cases. In most system design interviews, the main decision is ==**TCP vs. UDP**==. QUIC offers similar guarantees to TCP with performance improvements, and its adoption is still growing.

## UDP: Fast but Unreliable

User Datagram Protocol (UDP) is the machinegun of protocols. It offers few features on top of IP but is very fast. **Spray and pray** is the right way to think about this. It provides a simpler, connectionless service with no guarantees of delivery, ordering, or duplicate protection.

If you write an application that receives UDP datagrams, you'll be able to see where they came from (i.e. the source IP address and port) and where they're going (i.e. the destination IP address and port). But that's it! The rest is a binary blob.

### Key characteristics of UDP include:

1. **Connectionless**: No handshake or connection setup
2. **No guarantee of delivery**: Packets may be lost without notification
3. **No ordering**: Packets may arrive in a different order than sent
4. **Lower latency**: Less overhead means faster transmission

UDP is perfect for applications where ==**speed is more important than reliability**==, such as live video streaming, online gaming, VoIP, and DNS lookups.


## TCP: Reliable but with Overhead
 
 Transmission Control Protocol (TCP) is the workhorse of the internet. It provides reliable, ordered, and error checked delivery of data. It establishes a connection through a three-way handshake (we saw this illustrated above with the HTTP example) and maintains that connection throughout the communication session.
 
 This connection is called a "stream" and is a **stateful connection** between the client and server — it also gives us a basis to talk about ordering: two messages sent in the same stream/connection will arrive in the same order. TCP will ensure that recipients of messages acknowledge their receipt and, if they don't, will retransmit the message until it is acknowledged.

#### Key Characteristics of TCP

1. **Connection-oriented**: Establishes a dedicated connection before data transfer
2. **Reliable delivery**: Guarantees that data arrives in order and without errors
3. **Flow control**: Prevents overwhelming receivers with too much data
4. **Congestion control**: Adapts to network congestion to prevent collapse

TCP is ideal for applications where data integrity is critical — that is, ==**basically everything where UDP is not a good fit**.==


## QUIC: Reliable, Secure, and Multiplexed

QUIC is a ==**connection-oriented transport protocol built on UDP**==. It provides reliable, ordered delivery within each stream and uses ==**TLS 1.3**== as part of its connection handshake. 

A single QUIC connection can carry ==**multiple independent streams**==. If a packet is lost, the streams carrying data in that packet wait for retransmission while the other streams can keep moving. This avoids **head-of-line blocking across streams**. 
#### Key Characteristics of QUIC

1. **Fast connection setup** — The client can send application data after one round trip (`1-RTT`). When reconnecting to a known server, it can sometimes send data immediately (`0-RTT`). 
2. **Loss recovery** — QUIC uses acknowledgments to detect packet loss and retransmits missing stream data.
3. **Flow and congestion control** — QUIC limits how much data it sends based on what the receiver and the network can handle. 
4. **Connection migration** — Connection IDs let a connection survive a change in IP address or port, such as when a phone switches from Wi-Fi to mobile data.
QUIC powers ==**HTTP/3**==, where each request-response pair uses its own stream so multiple requests can run in parallel over one connection.

## When to Choose Each Protocol

In system design interviews, most interviewers will expect you're using TCP by default — it often doesn't need to be directly mentioned. That's good because that's also our recommendation!

But you'll be able to earn extra points if you can make the case for a UDP application and not bungle the details. So the question **==you should be asking yourself is whether UDP is a better fit for your use-case.==**

You might choose **UDP** when:

- Low latency is critical (real-time applications, gaming)
- Some data loss is acceptable (media streaming)
- You're handling high-volume telemetry or logs where occasional loss is acceptable
- You don't need to support web browsers (or you have an alternative for that client)

| **Feature**        | **UDP**                 | **TCP**                | **QUIC**                                      |
| :----------------- | :---------------------- | :--------------------- | :-------------------------------------------- |
| Connection         | Connectionless          | Connection-oriented    | Connection-oriented over UDP                  |
| Reliability        | Best-effort delivery    | Guaranteed delivery    | Reliable delivery within each stream          |
| Ordering           | No ordering guarantees  | Maintains order        | Maintains order within each stream            |
| Flow Control       | No                      | Yes                    | Yes, per stream and per connection            |
| Congestion Control | No                      | Yes                    | Yes                                           |
| Header Size        | 8 bytes                 | 20–60 bytes            | Variable QUIC header + 8-byte UDP header      |
| Speed              | Faster                  | Slower due to overhead | Low setup latency (`1-RTT`, optional `0-RTT`) |
| Use Cases          | Streaming, gaming, VoIP | Everything else        | HTTP/3, mobile clients that switch networks   |
# Application Layer Protocols

The application layer is where most developers spend their time. These protocols define how applications communicate and are built on top of the transport layer protocols

## HTTP/HTTPS: The Web’s Foundation

HTTP is the web’s standard ==**request–response protocol**==. A client sends a request, and the server returns a response. HTTP is ==**stateless**==, so each request can be handled independently. In system design, keep request handlers stateless where possible to minimize the state your system needs to maintain.

![[Pasted image 20261203011552.png]]

1. **Request methods**: GET, POST, PUT, DELETE, etc.
2. **Status codes**: 200 OK, 404 Not Found, 500 Server Error, etc.
3. **Headers**: Metadata about the request or response
4. **Body**: The actual content being transferred

The headers are much more flexible (think of them like key/value pairs). This flexibility demonstrates the pragmatic design philosophy that underlies much of the HTTP spec.

HTTPS adds a security layer (TLS/SSL) to encrypt communications, protecting against eavesdropping and man-in-the-middle attacks. If you're building a public website you're going to be using HTTPS without exception. Generally speaking this means that the contents of your HTTP requests and responses are encrypted and safe in transit.

>  TLS/SSL  
> **TLS (Transport Layer Security)** is the protocol HTTPS uses to ==**encrypt traffic, detect tampering, and verify the server’s identity**==. **SSL (Secure Sockets Layer)** is the older protocol that TLS replaced.

## REST: Simple and Flexible

While HTTP can be used directly to build _websites_, oftentimes system designs are concerned with the communication between _services_ via APIs. For creating these APIs, we have three main paradigms: REST, GraphQL, and gRPC.

REST is the most common API paradigm you'll use in system design interviews. It's a simple and flexible way to create APIs that are easy to understand and use. The core principle behind REST is that clients are often performing simple operations against **resources** (think of them like database tables or files on a server).

RESTful API's take advantage of the HTTP methods or verbs together with some opinionated conventions about the paths and the body of the request. They often use JSON to represent the resources in both the request and response bodies — although it's not strictly required.

> Many engineers often think in terms of methods like `updateUser` or `startGame`. These are operations, not resources, so they're not RESTful. 
   In REST, we want to think in terms of resources and the operations you can perform on them. So our `updateUser` might be PUT /users/{id} and our `startGame` might be PATCH /games with { "status": "started" }

##### Where to Use It

Overall REST is very flexible for a wide variety of use-cases and applications.  REST is [not going to be the most performant solution](https://medium.com/@i.gorton/scaling-up-rest-versus-grpc-benchmark-tests-551f73ed88d4) for very high throughput services, and generally speaking JSON is a pretty inefficient format for serializing and deserializing data.

==**REST is where we'd suggest you default for your interviews**.==

## GraphQL: Flexible Data Fetching

**The Problem GraphQL Solves**

==**Under-fetching**== happens when an API response contains only part of the data a page needs. For example, the frontend might fetch a list of users and then make 10 more calls for their details. These extra ==**round trips**== slow down the page. The backend can also build a large aggregation API that’s hard to maintain or create a dedicated endpoint for each new page.

![[Pasted image 20261203013408.png]]

==**Over-fetching**== happens when an API returns more data than the page needs, often to cover possible future use cases. The extra data ==**increases response size**== and can slow down page loads.

![[Pasted image 20261203013428.png]]

```json
query GetUsersWithProfilesAndGroups($limit: Int = 10, $offset: Int = 0) {
  users(limit: $limit, offset: $offset) {
    id
    username
    //...
    
    profile {
      id
      fullName
      avatar
      // ...
    }
    
    groups {
      id
      name
      description
      // ...
      
      category {
        id
        name
        icon
      }
    }
    
    status {
      isActive
      lastActiveAt
    }
  }
  
  _metadata {
    totalCount
    hasNextPage
  }
}
```

#### Where to Use It


GraphQL works well when frontend teams iterate quickly or multiple clients need different pieces of the same data. Clients can request ==**exactly the fields they need**==. Executing those queries can add backend latency and complexity, especially when custom resolvers are needed.

In system design interviews, requirements are usually fixed, so focus on ==**optimizing specific query patterns**==. Bring up GraphQL when client requirements change frequently or the interviewer deliberately leaves them open-ended.

## gRPC: Efficient Service Communication

```grpc
message GetUserRequest {
  string id = 1;
}

message GetUserResponse {
  User user = 1;
}

service UserService {
  rpc GetUser (GetUserRequest) returns (GetUserResponse);
}
```


gRPC generates ==**typed client and server stubs**== from service definitions for multiple languages. In statically typed languages, these stubs help catch type mismatches at compile time. gRPC also supports streaming, deadlines, and client-side load balancing. Its ==**binary encoding**== can reduce payload size and serialization overhead compared with JSON.

**Where to Use It**

gRPC works well for ==**internal service-to-service communication**== in microservices. Use gRPC for internal APIs where efficiency matters and REST for public APIs to keep external integrations simple.

![[Pasted image 20261203014142.png]]


==**we recommend using REST for public-facing APIs and leaving gRPC for internal service-to-service communication**==

## Server-Sent Events (SSE): Real-Time Push Communication

many applications need to "push" data to clients in a more streaming fashion. Server-Sent Events (SSE) is a spec defined on top of HTTP that allows a server to push many messages to the client over a single HTTP connection.

Here's how to think of it: SSE is a nice hack on top of HTTP that ==**allows a server to stream many messages, over time, in a single response from the server**.==

```json
{
  "events": [
    { "id": 1, "timestamp": "2025-01-01T00:00:00Z", "description": "Event 1" },
    { "id": 2, "timestamp": "2025-01-01T00:00:01Z", "description": "Event 2" },
    ...
    { "id": 100, "timestamp": "2025-01-01T00:00:10Z", "description": "Event 100" }
  ]
}
```

Since we have to wait for the whole response to come in before we can process it, it's not much good for push notifications!

On the other hand, with SSE, the server can push many messages as "chunks" in a single response from the server:

```json
data: {"id": 1, "timestamp": "2025-01-01T00:00:00Z", "description": "Event 1"}
data: {"id": 2, "timestamp": "2025-01-01T00:00:01Z", "description": "Event 2"}
...
data: {"id": 100, "timestamp": "2025-01-01T00:00:10Z", "description": "Event 100"}
```

**Server-Sent Events (SSE)**

SSE lets a server push updates through ==**one long-lived HTTP response**==. The client processes each event as it arrives. A blank line marks the end of an event, which can span multiple lines

**Reconnection.** If a server, load balancer, or proxy closes the stream, `EventSource` automatically reconnects and sends `Last-Event-ID` when it has one. The server must retain recent events to ==**replay missed updates**== after that ID. 

**Production trade-off.** Some proxies ==**buffer events until the response closes**==, so updates arrive in a batch even when the server sends them promptly. Test delivery through the full network path. The article’s workaround checks for a client acknowledgment at startup and closes the stream on timeout, creating a ==**long-polling fallback**==.

##### Where to Use It

You'll find SSE useful in system design interviews in situations **==where you want clients to get notifications or events as soon as they happen.==** SSE is a great option for [keeping bidders up-to-date on the current price of an auction](https://www.hellointerview.com/learn/courses/system-design/lesson/contention/online-auction#3-how-can-we-ensure-that-the-system-displays-the-current-highest-bid-in-real-time), for example.

## WebSockets: Real-Time Bidirectional Communication

WebSockets provide a persistent, TCP-style connection between client and server, allowing for real-time, bidirectional communication with broad support (including browsers). Unlike HTTP's request-response model, WebSockets enable servers to **push** data to clients without being prompted by a new request. Similarly clients can push data back to the server without the same wait.

WebSockets are initiated via an HTTP "upgrade" protocol, which allows an existing TCP connection to change L7 protocols. This is super convenient because it means you can utilize some of the existing HTTP session information (e.g. cookies, headers, etc.) to your advantage.

> Just because clients can upgrade from HTTP to WebSocket doesn't mean that the infrastructure will support it. Every piece of infrastructure between the client and server will need to support WebSocket connections.


##### How it Works

1. Client initiates WebSocket handshake over HTTP (with a backing TCP connection)
2. Connection upgrades to WebSocket protocol, WebSocket takes over the TCP connection
3. Both client and server can send binary messages to each other over the connection
4. The connection stays open until explicitly closed

WebSockets don't dictate an application protocol, you effectively have a channel where you can send binary packets to the server from the client and vice versa. This means you'll need some way of defining what it is your client and server are exchanging. For many WebSocket applications, simple serialized JSON messages are a great option! This also gives you a chance to define the API of your service for your design:

##### Where to Use It

WebSockets come up in system design interviews when you need ==**high-frequency**, **persistent**, **bi-directional**== communication between client and server. Think real-time applications, games, and other use-cases where you need to send and receive messages as soon as they happen.

## WebRTC: Peer-to-Peer Communication

WebRTC enables direct peer-to-peer communication between browsers without requiring an intermediary server for the data exchange. WebRTC can be perfect for collaborative applications like document editors and is especially useful for video/audio calling and conferencing applications

**WebRTC: Signaling and NAT Traversal**

WebRTC peers find each other and exchange connection details through a ==**signaling server**==. They then try to connect directly, but NAT (Network Address Translation) and inbound traffic restrictions can make that difficult.

- **STUN (Session Traversal Utilities for NAT)** helps a peer discover the ==**public IP address and port mapped by its NAT**==. Peers share these details through signaling and can try hole punching to establish a direct connection.
- **TURN (Traversal Using Relays around NAT)** provides a fallback when a direct connection fails. A TURN server ==**relays traffic between the peers**==.

![[Pasted image 20261203110909.png]]

There's effectively 4 steps to a WebRTC connection:

1. Clients connect to a central signaling server to learn about their peers.
2. Clients reach out to a STUN server to get their public IP address and port.
3. Clients share this information with each other via the signaling server.
4. Clients establish a direct peer-to-peer connection and start sending data.

##### Where to Use It

WebRTC is ideal for **==audio/video calling and conferencing applications.==** It can also occasionally be appropriate for **==collaborative applications like document editors,==** especially if they need to scale to many clients.


# Load Balancing

For scaling, we have two options: bigger servers (vertical scaling) or more servers (horizontal scaling).

![[Pasted image 20261203111047.png]]

==**the most common pattern for scaling you'll see is horizontal scaling**==

## Types of Load Balancing

There's two ways to handle load balancing: on the client side or on the server side. Both have their pros and cons.

### Client-Side Load Balancing

With client-side load balancing, the client itself decides which server to talk to. Usually this involves the client making a request to a service registry or directory which contains the list of available servers. Then the client makes a request to one of those servers directly. The client will need to periodically poll or be pushed updates when things change.

Client-side load balancing can be very fast and efficient. Since the client is making the decision, it can choose the fastest server without any additional latency.

**Client-Side Routing Examples**

- **Redis Cluster** — Nodes use gossip to share cluster membership and status. The client fetches and caches the ==**hash slot → node mapping**== from any cluster node. For each read or write, it hashes the key to find its slot and sends the request to the node that owns it. If it contacts the wrong node, Redis returns `MOVED` with the correct destination. [Redis deep dive](https://www.hellointerview.com/learn/courses/system-design/lesson/scaling-reads/redis)
- **DNS** — A DNS server can return ==**multiple IP addresses in rotating order**== for the same domain. Clients may then connect to different servers, spreading traffic across them.

##### Where to Use It

Client-side load balancing can work great in two different scenarios: either (1) we have a small number of clients that we control, (e.g. the Redis Cluster client, or ``gRPC``'s client-side load balancing for internal services) or (2) we have a large number of clients but we can tolerate slow updates (e.g. DNS).

In an interview setting, client-side load balancing works remarkably well for internal microservices (it's actually built in to gRPC). Many interviewers actually aren't asking the details behind the lines between different services on your high-level design, but if you're asked more details about it you should definitely mention client-side load balancing!

#### Dedicated Load Balancers

We may not want our clients to have to refresh their list of servers or even know about the existence of multiple servers on the backend. Or we might have a large number of clients that we don't control but need to retrieve updates quickly. 

a dedicated load balancer: a server or hardware device that sits between the client and the backend servers and makes decisions about which server to send the request to.

These load balancers can operate at different layers of the protocol stack and which you choose will depend, in part, on what your application needs.

#### Layer 4 Load Balancers

Layer 4 load balancers **==operate at the transport layer (TCP/UDP).==** They make routing decisions based on network information like IP addresses and ports, ==**without looking at the actual content of the packets**==. The effect of a L4 load balancer is as-if you randomly selected a backend server and assumed that TCP connections were established directly between the client and that server.

![[Pasted image 20261203112229.png]]

Layer 4 load balancers have some key characteristics, they ...

- Maintain persistent TCP connections between client and server.
- Are fast and efficient due to minimal packet inspection.
- Cannot make routing decisions based on application data.
- Are typically used when raw performance is the priority.

###### Where to Use It

L4 load balancers are great for WebSocket connections and other protocols that **require persistent connections**. They're also great for high-performance applications that don't require much application-level processing.

#### Layer 7 Load Balancers

Layer 7 load balancers operate at the application layer, understanding protocols like HTTP. They ==can **examine the actual content of each request and make more intelligent routing decisions**.==

Unlike Layer 4 load balancers, the connection-level details are not that relevant. Layer 7 load balancers receive an application-layer request (like an HTTP GET) and forward _that request_ to the appropriate backend server.

![[Pasted image 20261203112603.png]]

Layer 7 load balancers have some key characteristics, they ...

- Terminate incoming connections and create new ones to backend servers.
- Can route based on request content (URL, headers, cookies, etc.).
- More CPU-intensive due to packet inspection.
- Provide more flexibility and features.
- Better suited for HTTP-based traffic.

###### Where to Use It

Layer 7 load balancers are great for HTTP-based traffic which is going to cover all of the protocols we've discussed so far except for ``Websockets``.

> The choice between L4 and L7 load balancers often comes up in system design interviews when discussing real-time features. There are some L7 load balancers which explicitly support connection-oriented protocols like WebSockets, **==but generally speaking L4 load balancers are better for WebSocket connections, while L7 load balancers offer more flexibility for HTTP-based solutions like long polling.**==


#### Health Checks and Fault Tolerance

While load balancers play a key role in distributing load and traffic, they are also responsible for monitoring the health of backend servers. If a server loses power or crashes, the load balancer stops routing traffic to it until it recovers.

This automatic failover capability is what makes load balancers essential for high availability. They can detect and route around failures without user intervention.

To do this, load balancers use **health checks**. Health checks are a way for the load balancer to determine if a server is healthy.

A common approach is to use a TCP health check, which is a simple and efficient way to check if a server is accepting new connections. A Layer 7 health check might make an HTTP request to the server and make sure the response is success (e.g. a 200 status code vs a 500 indicating internal failures or no response indicating a crash).

#### Load Balancing Algorithms


- **Round Robin** — Cycles through servers in order.
- **Random** — Picks a server at random.
- **Least Connections** — Picks the server with the fewest active connections.
- **Least Response Time** — Picks the server with the lowest measured response time.
- **IP Hash** — Uses the client’s IP to pick a server, supporting session affinity.

==**Round Robin or Random**== are good defaults for stateless services. New servers start receiving traffic as soon as they join the backend pool.

==**Least Connections**== is a good fit for long-lived SSE or WebSocket connections. It uses the number of connections still open to decide where each new one goes.

# Common Deep Dives and Challenges

## Regionalization and Latency

For global services, you're typically going to have servers distributed across the world. A common pattern is to have multiple data centers in a single region (Amazon calls these "availability zones") so that e.g. a pipe breakage in one building doesn't take down your whole service, and then replicate this model across multiple cities spread across the world.

But while this global deployment is a great victory for humanity, it does introduce new networking challenges. The physical distance between clients and servers significantly impacts network latency. Speed of light limitations mean that a request from New York to London will always have higher latency than a request to a nearby server

What do we do about this?

In order to address this problem, we need to return to **data locality**. Across all of computing, we're going to have highest performance when the data is as close as possible to the computations we need to do.

For a regional application, we want to try to keep all of the data we need to satisfy a query (a) as close together, and (b) as close to the user as possible. If our user data is in Los Angeles, but our web servers are in New York, every database query will have tens of milliseconds of network-induced latency. And that's before we even consider the processing time of the results!

### Content Delivery Networks (CDNs)

The most common strategy for reducing latency is to use a **Content Delivery Network (CDN)**. CDNs are networks of servers that are strategically located around the world. CDNs frequently boast hundreds or even thousands of different cities where they have servers.

This is only possible because of _caching_. If our data doesn't change a lot, or doesn't need to be updated frequently, we can cache it at the edge server and return it from there. This is especially effective for static content like images, videos, and other assets.

### Regional Partitioning

Another strategy common when we need to deal with regionalization is **regional partitioning**. If we have a lot of users in a single region, we can partition our data by region so that each region only has data relevant to it.

## Handling Failures and Fault Modes

Beyond regionalization, another deep dive question that comes up frequently is how we handle failures in our system.

> **==The fallacy of "the network is reliable" is one of the most dangerous assumptions in distributed systems. Always design with the expectation that network calls will fail, be delayed, or return unexpected results.==**

### Timeouts and Retries with Backoff

The most elementary hygiene for handling failures is to use timeouts and retries. If we expect a request to take a certain amount of time, we can set a timeout and if the request takes too long we can give up and try again.

Retrying requests is a great strategy for dealing with transient failures. If a server is temporarily slow, we can retry the request and it will likely succeed. Having ==**idempotent APIs**== is key here because we can retry the same request multiple times without causing issues.

> An ==**idempotency key**== is a unique value the client sends with a request and reuses on every retry of the same operation. If the server has already processed that key, it returns the saved result, so retrying a payment after a timeout creates only one charge.


#### Backoff

Retries can be a double-edged sword, though. If we have a lot of retries, we may be retrying requests that are going to fail over and over again. This can actually make the problem worse!

This is why most retry strategies also include a **backoff** strategy. **==Instead of retrying immediately, we wait a short amount of time before retrying. If the request still fails, we wait a little longer.==** This gives the system time to recover and reduces the load on the system.

In system design interviews, **interviewers are often looking for the magic phrase "retry with exponential backoff"**. In more senior interviews, you may be asked to elaborate about adding jitter.

#### Idempotency

Idempotent APIs are APIs that can be called multiple times and they produce the same result every time. HTTP GET requests are common examples of idempotent APIs. While the content returned by a GET request may change, the act of fetching the content does not change the state of the system.

But reading data is easy, how about writing data? For these cases, it's common for us to introduce an **idempotency key** to our API. The idempotency key is a unique identifier for a request that we can use to make sure the same request is idempotent.

### Circuit Breakers

how to handle **cascading failures** in a system.

> The key for your preparation is to familiarize yourself with scenarios where one failure might create new failures: a cascade of failures. Being able to identify these patterns and how to mitigate them is a great way to stand out in an interview.


circuit breakers: a crucial pattern for robust system design that directly impacts network communication. Circuit breakers protect your system when network calls to dependencies fail repeatedly. Here's how they work:

1. The circuit breaker monitors for failures when calling external services
2. When failures exceed a threshold, the circuit "trips" to an open state
3. While open, requests immediately fail without attempting the actual call
4. After a timeout period, the circuit transitions to a "half-open" state
5. A test request determines whether to close the circuit or keep it open


Circuit breakers provide numerous advantages:

- Fail Fast: Quickly reject requests to failing services instead of waiting for timeouts
- Reduce Load: Prevent overwhelming already struggling services with more requests
- Self-Healing: Automatically test recovery without full traffic load
- Improved User Experience: Provide fast fallbacks instead of hanging UI
- System Stability: Prevent failures in one service from affecting the entire system

##### Where to Use It

- External API calls to third-party services
- Database connections and queries
- Service-to-service communication in microservices
- Resource-intensive operations that might time out
- Any network call that could fail or become slow