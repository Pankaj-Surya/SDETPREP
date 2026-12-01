# Week 1 – System Design & Networking Interview Notes

**Course:** 5-Week System Design Course  
**Week:** 1  
**Focus:** Networking, Communication Protocols and System Architecture

These notes cover the concepts from an interview perspective, focusing on:
- Understanding fundamental concepts.
- Understanding how things work internally.
- Real-world examples from E-commerce and Banking applications.
- Important differences and comparisons.
- Common interview questions.
- Simple explanations that can be used directly during interviews.

---

# 1. Client-Server Architecture and Networking Layers

## 1.1 What is Client-Server Architecture?

Client-server architecture is a communication model where two components interact with each other:

- **Client:** Requests services or resources.
- **Server:** Processes requests and sends responses.

Examples of clients:
- Web browser
- Mobile application
- Desktop application

Examples of servers:
- Application server
- Database server
- Authentication server

### Real-World Example: E-commerce Application

When a user opens an e-commerce application and searches for a mobile phone:

1. User enters a product name.
2. Browser sends an HTTP request to the server.
3. Server processes the request.
4. Server fetches product information from the database.
5. Server returns the response.
6. Browser displays the products.

### Real-World Example: Banking Application

When a customer checks their bank account balance:

1. Customer opens the banking application.
2. Application sends an authenticated API request.
3. Banking server validates the customer.
4. Server retrieves account information.
5. Server returns the available balance.
6. Mobile application displays the balance.

## 1.2 How does a request travel through the network?

Understanding networking layers helps us understand what happens between a client and a server.

### OSI Model – Seven Layers

| Layer | Name | Responsibility | Example |
|---|---|---|---|
| 7 | Application | Provides network services to applications | HTTP, DNS, FTP |
| 6 | Presentation | Data formatting, encryption and compression | Data encoding, encryption |
| 5 | Session | Manages communication sessions | Session management |
| 4 | Transport | End-to-end data delivery | TCP, UDP |
| 3 | Network | Routing packets between networks | IP |
| 2 | Data Link | Communication within a local network | Ethernet, MAC |
| 1 | Physical | Transfers raw bits | Cables, radio signals |

### TCP/IP Model – Four Layers

In practical networking, the TCP/IP model is more commonly used.

| TCP/IP Layer | Corresponding OSI Layers | Examples |
|---|---|---|
| Application | 5, 6, 7 | HTTP, DNS |
| Transport | 4 | TCP, UDP |
| Internet | 3 | IP |
| Network Access | 1, 2 | Ethernet, Wi-Fi |

## 1.3 What happens when we enter a URL?

Suppose we enter:

`https://www.amazon.com/products`

The following things happen:

1. **DNS Resolution:** Browser resolves the domain name into an IP address.
2. **Connection Establishment:** Browser establishes a connection using TCP or QUIC, depending on the HTTP version.
3. **TLS Handshake:** For HTTPS, a secure connection is established.
4. **HTTP Request:** Browser sends an HTTP request.
5. **Server Processing:** Server processes the request and interacts with databases or other services.
6. **HTTP Response:** Server sends the response.
7. **Rendering:** Browser processes the response and displays the webpage.

### Important Concepts

- IP Address: Identifies a device or network interface on a network.
- DNS: Converts domain names into IP addresses.
- Port: Identifies a particular application or service on a device.
- Packet: A unit of data transmitted across a network.
- Router: Forwards packets between networks.

Common ports:

| Port | Protocol | Purpose |
|---|---|---|
| 80 | HTTP | Web communication |
| 443 | HTTPS | Secure web communication |
| 53 | DNS | Domain name resolution |
| 22 | SSH | Secure remote access |
| 3306 | MySQL | MySQL database |
| 5432 | PostgreSQL | PostgreSQL database |

### Interview Questions

1. What is client-server architecture?
2. Explain the OSI model.
3. What is the difference between OSI and TCP/IP?
4. What happens when you enter a URL in a browser?
5. What is DNS?
6. What is the difference between an IP address and a port?

**Interview answer**

"Client-server architecture is a communication model where a client sends requests to a server, and the server processes those requests and returns responses. For example, when a customer checks their bank balance using a mobile application, the application sends an API request to the banking server. The server authenticates the customer, retrieves account information and returns the balance. Communication happens through networking protocols such as TCP/IP and HTTP."

---

# 2. TCP vs UDP

## 2.1 What is TCP?

TCP stands for Transmission Control Protocol.

It is a connection-oriented protocol that provides reliable communication between two devices.

### Characteristics

1. Connection-oriented.
2. Reliable data delivery.
3. Maintains packet order.
4. Uses acknowledgements.
5. Retransmits lost packets.
6. Performs flow and congestion control.

**Example:** Banking transactions require reliable communication. When a customer transfers money, the application must communicate reliably with the banking server.

## 2.2 How does TCP work?

TCP uses a three-way handshake to establish a connection.

### TCP Three-Way Handshake

1. **SYN:** Client requests a connection.
2. **SYN-ACK:** Server acknowledges and responds.
3. **ACK:** Client confirms the connection.

After these three steps, both sides can exchange data.

### TCP Reliability

Suppose the sender sends five packets:

- Packet 1
- Packet 2
- Packet 3
- Packet 4
- Packet 5

If packet 3 is lost, TCP detects the missing data and retransmits it.

TCP uses:
- Sequence numbers
- Acknowledgements
- Retransmission
- Error detection
- Flow control

These mechanisms help provide reliable, ordered delivery.

## 2.3 What is UDP?

UDP stands for User Datagram Protocol.

It is a connectionless protocol that sends data without establishing a connection first.

### Characteristics

1. Connectionless.
2. No guarantee of delivery.
3. No guarantee of packet ordering.
4. No built-in retransmission.
5. Lower communication overhead.

**Example:** Live sports streaming and online gaming.

If a video frame is lost, receiving a slightly outdated frame later may be less useful than continuing with the latest frame.

## 2.4 TCP vs UDP – Comparison

| Feature | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented | Connectionless |
| Reliability | Reliable | No delivery guarantee |
| Ordering | Maintains order | No ordering guarantee |
| Acknowledgement | Yes | No built-in ACK |
| Retransmission | Yes | No built-in retransmission |
| Overhead | Generally higher | Generally lower |
| Speed | More overhead | Lower overhead |
| Use cases | HTTP/1.1, HTTP/2, email | DNS commonly, gaming, live media |

**Important:** HTTP/3 uses QUIC over UDP. QUIC implements reliability, congestion control and independent streams on top of UDP.

### Real-World Examples

**Banking Application:**
- Account balance retrieval.
- Money transfers.
- Payment processing.

TCP is commonly used because reliable and ordered communication is important.

**E-commerce Application:**
- Product catalogue communication.
- Cart operations.
- Order creation.
- Payment processing.

These commonly use TCP-based HTTP communication.

**Live Streaming:**
- Live video.
- Online gaming.
- Real-time media.

UDP-based communication may be preferred when low latency is more important than retransmitting every lost packet.

### Interview Questions

1. What is TCP?
2. What is UDP?
3. Explain the TCP three-way handshake.
4. Why is TCP reliable?
5. Why is UDP faster in many use cases?
6. Does UDP guarantee packet delivery?
7. Does HTTP/3 use TCP or UDP?

**Interview answer**

"TCP and UDP are transport-layer protocols. TCP is connection-oriented and provides reliable, ordered data delivery using acknowledgements and retransmission. UDP is connectionless and does not guarantee delivery or ordering, but has lower communication overhead. TCP is commonly used for banking transactions and web communication, whereas UDP is useful in latency-sensitive applications such as gaming and live media. HTTP/3 uses QUIC over UDP, which adds reliability mechanisms."

---

# 3. HTTP Versions – 1.0, 1.1, 2 and 3

## 3.1 What is HTTP?

HTTP stands for Hypertext Transfer Protocol.

It is an application-layer protocol used for communication between clients and servers.

Example:

Client sends:

```http
GET /products HTTP/1.1
Host: example.com
```

Server responds:

```http
HTTP/1.1 200 OK
Content-Type: application/json

{
  "product": "iPhone",
  "price": 80000
}
```

HTTP follows a request-response communication model.

## 3.2 Evolution of HTTP

### HTTP/1.0

- Typically opened a new TCP connection for each request.
- Connection closed after the response by default.
- Multiple resources could require multiple connections.

**Problem:** Creating new connections repeatedly introduced overhead.

### HTTP/1.1

Introduced persistent connections.

Features:
- Reuses the same TCP connection.
- Supports keep-alive by default.
- Supports pipelining, although it was not widely used.
- Supports chunked transfer encoding.
- Supports the Host header.

**Improvement:** Multiple requests can reuse the same connection.

### HTTP/2

Introduced major performance improvements.

Important features:

1. **Multiplexing:** Multiple request-response streams can share one TCP connection.
2. **Binary framing:** Uses binary frames instead of textual HTTP/1.x message formatting.
3. **Header compression:** Uses HPACK.
4. **Stream prioritization:** Allows prioritization of streams, though prioritization is not universally used.

**Problem still present:** TCP-level packet loss can block all HTTP/2 streams on that connection. This is called TCP head-of-line blocking.

### HTTP/3

HTTP/3 uses QUIC instead of TCP.

Important features:
- Uses UDP underneath QUIC.
- Supports independent streams.
- Reduces transport-level head-of-line blocking between streams.
- Includes TLS 1.3 integration.
- Supports faster connection establishment in suitable scenarios.

## 3.3 Comparison Table

| Feature | HTTP/1.0 | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|---|
| Transport | TCP | TCP | TCP | QUIC over UDP |
| Persistent connection | Default no | Yes | Yes | Yes |
| Multiplexing | No | No | Yes | Yes |
| Binary framing | No | No | Yes | Yes |
| Header compression | No | No | HPACK | QPACK |
| TCP head-of-line blocking | N/A | Possible | Possible | Avoided at transport stream level |

## 3.4 What is Multiplexing?

Multiplexing allows multiple request-response streams to share one connection.

**Example: E-commerce Application**

When a user opens a product page, the browser may request:
- Product details.
- Product images.
- Product reviews.
- Product recommendations.

With HTTP/2, these requests can be handled concurrently over a single TCP connection.

With HTTP/3, QUIC allows independent streams, avoiding TCP-level head-of-line blocking between them.

### Interview Questions

1. What is HTTP?
2. What is the difference between HTTP/1.0 and HTTP/1.1?
3. What is multiplexing?
4. What is the major improvement in HTTP/2?
5. Why was HTTP/3 introduced?
6. What is head-of-line blocking?
7. Does HTTP/3 use TCP?

**Interview answer**

"HTTP is an application-layer protocol used for client-server communication. HTTP/1.0 generally created a new connection for each request, while HTTP/1.1 introduced persistent connections. HTTP/2 introduced multiplexing and header compression, allowing multiple streams to share one TCP connection. HTTP/3 uses QUIC over UDP, reducing transport-level head-of-line blocking and improving connection performance."

---

# 4. HTTP Methods, Idempotency and Status Codes

## 4.1 What are HTTP Methods?

HTTP methods define what action the client wants the server to perform on a resource.

| Method | Purpose | Example |
|---|---|---|
| GET | Retrieve data | Get account details |
| POST | Create a resource or trigger processing | Transfer money |
| PUT | Replace a resource | Replace customer profile |
| PATCH | Partially update a resource | Update customer email |
| DELETE | Delete a resource | Delete a saved address |
| HEAD | Retrieve headers without response body | Check resource availability |
| OPTIONS | Discover supported communication options | Check allowed HTTP methods |

### GET Example

```http
GET /accounts/101
```

Response:

```json
{
  "accountId": 101,
  "balance": 50000
}
```

### POST Example

```http
POST /orders
Content-Type: application/json
```

```json
{
  "productId": 101,
  "quantity": 1
}
```

### PUT Example

```http
PUT /users/10
```

```json
{
  "name": "Rahul",
  "email": "rahul@example.com"
}
```

### PATCH Example

```http
PATCH /users/10
```

```json
{
  "email": "new@example.com"
}
```

## 4.2 What is Idempotency?

Idempotency means performing the same operation multiple times produces the same intended result as performing it once.

### Example

Suppose a user sends a request to update their delivery address.

The same request is sent five times.

The final address should remain the same.

This operation is idempotent.

### HTTP Method Idempotency

| Method | Idempotent? | Explanation |
|---|---|---|
| GET | Yes | Does not change server state |
| HEAD | Yes | Does not change resource state |
| OPTIONS | Yes | Does not change resource state |
| PUT | Yes | Replaces resource with the same representation |
| DELETE | Yes | Repeated deletion has the same intended final effect |
| POST | No, generally | May create multiple resources |
| PATCH | Depends | Depends on the patch operation |

**Important:** Idempotency is about the intended server-side effect, not necessarily identical responses.

For example, the first DELETE might return 204 and the second might return 404. The final resource state is still the same.

## 4.3 Idempotency in Banking Payment APIs

Imagine a customer transfers ₹10,000 to another account.

The request reaches the banking server, but the response is lost due to a network failure.

The customer retries the transfer.

Without proper handling, the customer might transfer ₹10,000 twice.

Solution: Idempotency key.

```http
POST /payments
Idempotency-Key: payment-12345
```

If the same request is retried using the same key, the payment service should return the existing result instead of creating another payment.

### Important Points

- Same key and same request: Return the existing result.
- New key: Treat as a new operation.
- Same key with different payload: Reject or handle according to the API contract.
- Keys should have a defined retention period.

## 4.4 HTTP Status Codes

HTTP status codes tell the client the result of a request.

There are five categories.

| Category | Meaning |
|---|---|
| 1xx | Informational |
| 2xx | Success |
| 3xx | Redirection |
| 4xx | Client error |
| 5xx | Server error |

### Important Status Codes

| Code | Meaning | Example |
|---|---|---|
| 200 | OK | Successful GET request |
| 201 | Created | Order successfully created |
| 202 | Accepted | Request accepted for asynchronous processing |
| 204 | No Content | Successful DELETE |
| 301 | Moved Permanently | Permanent URL redirect |
| 302 | Found | Temporary redirect |
| 304 | Not Modified | Cached resource can be reused |
| 400 | Bad Request | Invalid request payload |
| 401 | Unauthorized | Missing or invalid authentication |
| 403 | Forbidden | User lacks permission |
| 404 | Not Found | Account does not exist |
| 405 | Method Not Allowed | Unsupported HTTP method |
| 409 | Conflict | Duplicate or conflicting operation |
| 415 | Unsupported Media Type | Unsupported content type |
| 422 | Unprocessable Content | Semantically invalid request |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Unexpected server failure |
| 502 | Bad Gateway | Invalid response from upstream |
| 503 | Service Unavailable | Service temporarily unavailable |
| 504 | Gateway Timeout | Upstream service timed out |

### 401 vs 403

- 401: Authentication is missing or invalid.
- 403: User is authenticated but does not have permission.

Example:

A normal banking customer tries to access an admin API.

- Without valid login: 401.
- Logged in as a normal customer: 403.

### 400 vs 404 vs 500

- 400: Invalid request.
- 404: Requested resource not found.
- 500: Unexpected server-side failure.

### Interview Questions

1. What are HTTP methods?
2. What is the difference between PUT and PATCH?
3. What is idempotency?
4. Which HTTP methods are idempotent?
5. What is an idempotency key?
6. Why is idempotency important in banking transactions?
7. What is the difference between 401 and 403?
8. Explain 502, 503 and 504.

**Interview answer**

"HTTP methods define the operation a client wants to perform on a resource. GET retrieves data, POST generally creates resources or triggers operations, PUT replaces a resource, PATCH partially updates it, and DELETE removes it. Idempotency means repeating the same operation produces the same intended result as performing it once. It is especially important in banking and payment systems to prevent duplicate transactions when requests are retried. HTTP status codes indicate whether a request succeeded, was redirected or failed."

---

# 5. HTTPS and TLS

## 5.1 What is HTTPS?

HTTPS stands for Hypertext Transfer Protocol Secure.

It is HTTP communication protected by TLS (Transport Layer Security).

The main purpose is to protect communication between the client and server.

HTTPS provides three major security properties:

1. **Confidentiality:** Data is encrypted so unauthorized parties cannot easily read it.
2. **Integrity:** Data tampering can be detected.
3. **Authentication:** The client can verify the server's identity using its certificate.

**Example: Banking Application**

When a customer enters login credentials or transfers money, HTTPS helps protect the information while it travels across the network.

## 5.2 What is TLS?

TLS stands for Transport Layer Security.

It is a cryptographic protocol that secures communication over a network.

TLS replaced the older SSL protocol.

**Important:** SSL is deprecated. Modern systems should use TLS.

## 5.3 How does TLS Handshake work?

Simplified TLS 1.3 handshake:

1. Client sends ClientHello with supported TLS versions and cryptographic options.
2. Server responds with ServerHello.
3. Server provides its certificate and key exchange information.
4. Client verifies the certificate.
5. Both sides derive shared session keys.
6. Encrypted communication begins.

TLS 1.3 generally completes the initial handshake in one round trip.

## 5.4 Symmetric vs Asymmetric Encryption

| Symmetric Encryption | Asymmetric Encryption |
|---|---|
| Same secret key is used for encryption and decryption | Uses public and private key pairs |
| Generally faster | More computationally expensive |
| Used for bulk data encryption | Used for authentication and key establishment |
| Example: AES | Example: RSA, ECDSA |

In modern TLS, asymmetric cryptography is used for authentication and key agreement, while symmetric encryption protects application data.

## 5.5 What is an SSL/TLS Certificate?

A digital certificate helps verify the identity of a server.

It generally contains:
- Domain name.
- Public key.
- Issuer information.
- Validity period.
- Digital signature of the certificate authority.

### Interview Questions

1. What is HTTPS?
2. What is TLS?
3. What is the difference between HTTP and HTTPS?
4. Explain the TLS handshake.
5. What is an SSL/TLS certificate?
6. What is the difference between symmetric and asymmetric encryption?
7. Why is HTTPS important for banking applications?

**Interview answer**

"HTTPS is the secure version of HTTP. It uses TLS to protect communication between the client and server. TLS provides confidentiality through encryption, integrity through cryptographic protection and authentication through digital certificates. During the TLS handshake, the client and server negotiate security parameters, authenticate the server and establish shared session keys. This is particularly important in banking applications where sensitive information and financial transactions are exchanged."

---

# 6. Real-Time Communication

Suppose an e-commerce user places an order.

The user wants to see the latest order status without manually refreshing the page.

There are four common communication approaches:

1. Polling
2. Long Polling
3. WebSockets
4. Server-Sent Events (SSE)

## 6.1 Polling

Polling means the client repeatedly sends requests to the server at fixed intervals.

Example:

Every 5 seconds, the browser asks:

"Has my order status changed?"

**Advantages:**
- Simple to implement.
- Uses normal HTTP requests.
- Easy to understand.

**Disadvantages:**
- Unnecessary requests when there is no new data.
- Increased server load.
- Updates may be delayed until the next polling interval.

## 6.2 Long Polling

In long polling, the client sends a request and the server holds it open until new data becomes available or a timeout occurs.

After receiving a response, the client immediately sends another request.

**Advantages:**
- More responsive than traditional polling.
- Avoids repeated empty responses during the waiting period.

**Disadvantages:**
- Connections remain open longer.
- More complex server-side handling.
- Reconnection and timeout management are required.

## 6.3 WebSockets

WebSockets provide full-duplex communication between client and server over a persistent connection.

Full-duplex means both sides can send messages independently.

**Examples:**
- Chat applications.
- Multiplayer games.
- Live trading applications.
- Real-time notifications.

**Advantages:**
- Low-latency communication.
- Both client and server can send messages.
- Avoids repeated HTTP request overhead after connection establishment.

**Disadvantages:**
- Connection management is more complex.
- Requires handling reconnection.
- Scaling many persistent connections can be challenging.

## 6.4 Server-Sent Events (SSE)

SSE allows the server to continuously send updates to the client over an HTTP connection.

It is a one-way communication channel.

Server → Client.

**Examples:**
- Live stock price updates.
- News feeds.
- Order status notifications.
- Server-generated progress updates.

**Advantages:**
- Simple HTTP-based implementation.
- Supports automatic reconnection in browsers.
- Suitable for server-to-client updates.

**Disadvantages:**
- One-way communication.
- Not suitable when frequent client-to-server real-time messaging is required.

## 6.5 Comparison – Important for Interviews

| Feature | Polling | Long Polling | WebSockets | SSE |
|---|---|---|---|---|
| Communication | Request/response | Request/response | Bidirectional | Server to client |
| Connection | Repeated requests | Held HTTP request | Persistent | Persistent HTTP |
| Real-time behavior | Depends on interval | Near real-time | Real-time | Real-time |
| Client sends messages | Yes | Yes | Yes | Not through SSE channel |
| Server pushes updates | Through next response | When available | Yes | Yes |
| Best use case | Simple status checks | Infrequent updates | Chat, gaming | Notifications, feeds |

### E-commerce Example

An order-tracking application can use:
- Polling for periodically checking delivery status.
- Long Polling for waiting until an update is available.
- WebSockets for continuous bidirectional communication.
- SSE for sending order status updates from the server to the browser.

### Banking Example

A banking dashboard may use SSE or WebSockets to display continuously updated market prices or transaction notifications.

### Interview Questions

1. What is polling?
2. What is long polling?
3. What is WebSocket?
4. What is SSE?
5. What is the difference between WebSocket and SSE?
6. When would you use polling instead of WebSockets?
7. Can SSE support bidirectional communication?

**Interview answer**

"Real-time communication allows applications to receive updates without requiring users to refresh the page. Polling repeatedly sends requests at fixed intervals, whereas long polling keeps a request open until new data is available. WebSockets provide persistent bidirectional communication, allowing both client and server to exchange messages. SSE provides persistent one-way communication from server to client. The choice depends on whether the application needs periodic updates, server notifications or bidirectional real-time messaging."

---

# 7. Monolith vs Microservices

## 7.1 What is Monolithic Architecture?

A monolithic application is an architecture where multiple business functionalities are developed and deployed as one application.

Example: An e-commerce application containing:

- User Management
- Product Management
- Cart
- Order Management
- Payment
- Inventory

All modules are part of one deployable application.

### Advantages

1. Easy to develop initially.
2. Simple deployment.
3. Easier local debugging.
4. Communication between modules can be direct method calls.
5. Simpler infrastructure.

### Disadvantages

1. Entire application may need deployment for small changes.
2. Scaling individual modules is difficult.
3. Large codebase becomes difficult to maintain.
4. Failure in one component can affect the entire application.
5. Different modules cannot easily use independent technology stacks.

## 7.2 What are Microservices?

Microservices architecture divides an application into smaller, independently deployable services.

Each service owns a specific business capability.

### E-commerce Example

An e-commerce application can have:

| Service | Responsibility |
|---|---|
| User Service | Registration and login |
| Product Service | Product catalogue |
| Cart Service | Shopping cart |
| Order Service | Order management |
| Payment Service | Payment processing |
| Inventory Service | Stock management |
| Notification Service | Emails and SMS |

Services communicate through APIs or messaging systems.

### Banking Example

A banking application can have:

| Service | Responsibility |
|---|---|
| Customer Service | Customer information |
| Account Service | Account management |
| Authentication Service | Login and identity |
| Transaction Service | Money transfers |
| Payment Service | Payment processing |
| Notification Service | SMS and email alerts |
| Statement Service | Account statements |

### Advantages

1. Independent deployment.
2. Independent scaling.
3. Better team ownership.
4. Technology flexibility.
5. Fault isolation can be improved.
6. Smaller, focused codebases.

### Disadvantages

1. Distributed system complexity.
2. Network failures.
3. Data consistency challenges.
4. More complex monitoring.
5. Deployment and infrastructure complexity.
6. Integration between services becomes more challenging.

## 7.3 Monolith vs Microservices

| Feature | Monolith | Microservices |
|---|---|---|
| Architecture | Single application | Multiple services |
| Deployment | Usually together | Independently |
| Scaling | Whole application | Individual services |
| Communication | Mostly in-process | Network-based |
| Database | Often shared | Service-owned data |
| Complexity | Lower initially | Higher operational complexity |
| Technology | Often common stack | Different stacks possible |
| Failure impact | Can affect entire application | Can be isolated depending on design |

**Important:** Microservices are not automatically better than monoliths. A modular monolith can be a better choice for smaller applications.

### Interview Questions

1. What is monolithic architecture?
2. What are microservices?
3. What are the advantages of microservices?
4. What are the disadvantages of microservices?
5. How do microservices communicate?
6. Does each microservice need its own database?
7. Are microservices always better than monoliths?

**Interview answer**

"Monolithic architecture is an approach where multiple business modules are developed and deployed as one application. Microservices architecture divides the application into smaller, independently deployable services, each responsible for a specific business capability. For example, an e-commerce application can have separate Product, Order, Payment and Inventory services. Microservices provide independent scaling and deployment, but introduce additional complexity around network communication, data consistency, monitoring and failure handling."

---

# 8. Monolith-to-Microservices Migration

## 8.1 Why do companies migrate?

As applications grow, a monolithic architecture may become difficult to maintain and scale.

Example:

An e-commerce application has millions of users, and the Product Catalogue receives much more traffic than the Payment module.

With a monolith, scaling the entire application may be expensive.

With microservices, the Product Service can be scaled independently.

## 8.2 How does migration happen?

One common approach is the **Strangler Fig Pattern**.

The idea is to gradually extract functionality from the monolith into independent services rather than rewriting everything at once.

### Migration Steps

1. Identify business modules inside the monolith.
2. Identify a suitable module for extraction.
3. Create a separate microservice.
4. Move the selected functionality into the new service.
5. Route relevant requests to the new service.
6. Validate data consistency.
7. Gradually migrate more modules.
8. Remove the old functionality when it is no longer needed.

### Example

Initially:

```text
Client
  |
  v
Monolithic Application
  |
  +-- User
  +-- Product
  +-- Order
  +-- Payment
```

After extracting Product Service:

```text
Client
  |
  v
API Gateway
  |
  +---- Product Service
  |
  +---- Monolith
          |
          +-- User
          +-- Order
          +-- Payment
```

Eventually, more modules can be extracted.

## 8.3 What is the Strangler Fig Pattern?

It is a migration strategy where new functionality is gradually built outside the legacy application.

Traffic is progressively redirected to the new services until the old functionality can be retired.

### Banking Example

Suppose a bank has a monolithic banking application.

The bank wants to extract its Notification module.

Initially, notifications are handled by the monolith.

The bank creates a separate Notification Service and gradually redirects notification requests to it.

Other banking functionalities continue running in the monolith until they are migrated.

### Important Migration Challenges

1. Data migration and consistency.
2. API compatibility.
3. Service communication.
4. Distributed transactions.
5. Rollback strategy.
6. Monitoring and observability.
7. Performance and latency.
8. Maintaining old and new systems during transition.

### Interview Questions

1. Why do companies migrate from monolith to microservices?
2. What is the Strangler Fig Pattern?
3. What are the different migration approaches?
4. What challenges occur during migration?
5. How can we maintain data consistency during migration?
6. How can we roll back a migration?

**Interview answer**

"Monolith-to-microservices migration is the process of gradually breaking a large application into independently deployable services. One common approach is the Strangler Fig Pattern, where we extract one business capability at a time, create a separate service and gradually redirect traffic to it. For example, an e-commerce company may first extract its Product Service while keeping User, Order and Payment functionalities in the monolith. This reduces the risk compared with rewriting the entire application at once."

---

# 9. RPC and gRPC

## 9.1 What is RPC?

RPC stands for Remote Procedure Call.

It allows one application or service to call a function or procedure on another application over a network as if it were a local function call.

### Example

An Order Service needs to check inventory.

It calls:

```javascript
inventoryService.checkStock(productId);
```

Conceptually, this looks like a normal function call, but the request travels over the network to another service.

### How RPC Works

1. Client calls a remote procedure.
2. Request is serialized.
3. Request travels over the network.
4. Server executes the procedure.
5. Server sends the response.
6. Client receives the result.

## 9.2 What is gRPC?

gRPC is a high-performance RPC framework developed by Google.

It is commonly used for communication between backend services.

### Important Features

1. Uses HTTP/2 for transport.
2. Uses Protocol Buffers by default for serialization.
3. Supports strongly typed service contracts.
4. Supports streaming.
5. Supports multiple programming languages.
6. Supports deadlines, metadata and authentication mechanisms.

## 9.3 What is Protocol Buffers?

Protocol Buffers (Protobuf) is a language-neutral, platform-neutral mechanism for serializing structured data.

It converts structured information into a compact binary format.

Example:

A Protobuf definition:

```protobuf
syntax = "proto3";

service ProductService {
  rpc GetProduct (ProductRequest)
      returns (ProductResponse);
}

message ProductRequest {
  int32 product_id = 1;
}

message ProductResponse {
  int32 product_id = 1;
  string name = 2;
  double price = 3;
}
```

Here:

- `ProductService` defines the service.
- `GetProduct` defines the remote method.
- `ProductRequest` defines request data.
- `ProductResponse` defines response data.

The `.proto` file acts as a contract between services.

## 9.4 Types of gRPC Communication

| Type | Explanation |
|---|---|
| Unary RPC | One request and one response |
| Server Streaming | One request and multiple responses |
| Client Streaming | Multiple requests and one response |
| Bidirectional Streaming | Both client and server stream messages |

### E-commerce Example

- Unary: Get product details.
- Server Streaming: Stream multiple product updates.
- Client Streaming: Send multiple telemetry or data messages.
- Bidirectional Streaming: Continuous communication between two services.

## 9.5 REST vs RPC vs gRPC

| Feature | REST | RPC | gRPC |
|---|---|---|---|
| Concept | Resource-oriented architectural style | Remote procedure calling model | RPC framework |
| Communication | Usually HTTP | Various protocols | HTTP/2 |
| Data format | Commonly JSON | Depends on implementation | Protobuf by default |
| Contract | OpenAPI commonly | Depends on implementation | `.proto` |
| Performance | Depends on implementation | Depends on implementation | Often efficient |
| Streaming | Supported through suitable technologies | Depends on implementation | Built-in streaming patterns |
| Common usage | Public APIs | Service communication | Internal service communication |

**Important distinction:** RPC is a communication model. gRPC is a specific framework implementing RPC. REST is an architectural style, not a protocol competing directly with RPC.

### Interview Questions

1. What is RPC?
2. What is gRPC?
3. How is gRPC different from REST?
4. What is Protocol Buffers?
5. Why does gRPC use HTTP/2?
6. What are the four types of gRPC communication?
7. Can REST and gRPC coexist in the same application?

**Interview answer**

"RPC stands for Remote Procedure Call. It allows one service to invoke a method on another service over a network as if it were a local function call. gRPC is a high-performance RPC framework developed by Google. It uses HTTP/2 for transport and Protocol Buffers for efficient binary serialization. It supports unary and streaming communication patterns and is commonly used for communication between backend microservices."

---

# 10. Webhooks

## 10.1 What is a Webhook?

A webhook is a mechanism where one application automatically sends an HTTP request to another application when a specific event occurs.

It is also commonly described as event-driven HTTP communication.

### Example: Payment Gateway

Suppose a customer makes a payment using a payment gateway such as Razorpay.

1. Customer initiates payment.
2. Payment gateway processes the payment.
3. Payment succeeds.
4. Payment gateway sends an HTTP POST request to the e-commerce application's webhook endpoint.
5. E-commerce application receives the event.
6. Application updates the order status.

## 10.2 How does a Webhook work?

1. Application registers a webhook URL with an external service.
2. An event occurs in the external service.
3. External service sends an HTTP request to the registered URL.
4. Application receives the event.
5. Application validates the event.
6. Application processes the event.
7. Application updates its business data.

Example:

```http
POST /webhooks/payment
Content-Type: application/json
```

```json
{
  "event": "payment.success",
  "orderId": "ORD123",
  "paymentId": "PAY456",
  "amount": 5000,
  "status": "SUCCESS"
}
```

The application processes the event and updates the order.

## 10.3 Important Webhook Concepts

### 1. Webhook Signature

The receiving application should verify that the webhook came from a trusted sender.

This is commonly done using an HMAC signature.

### 2. Retry Mechanism

If the receiving application is unavailable, the sender may retry delivery.

### 3. Duplicate Events

The same webhook can be delivered more than once.

The receiver should implement idempotent processing.

### 4. Event Ordering

Events might arrive out of order.

For example:
- Payment initiated.
- Payment success.
- Payment pending event delivered late.

The application should handle event ordering safely using event IDs, timestamps or state-transition rules.

### 5. Acknowledgement

The receiver should return an appropriate successful HTTP response after accepting the event.

### 6. Security

- Validate signatures.
- Use HTTPS.
- Prevent replay attacks.
- Validate payloads.
- Avoid trusting incoming data without verification.

## 10.4 Webhook vs Polling

| Feature | Polling | Webhook |
|---|---|---|
| Communication | Client requests updates | External system sends event |
| Initiator | Client | Event-producing server |
| Requests | Repeated | Event-triggered |
| Real-time | Depends on interval | Near real-time |
| Server load | Can be high | Avoids repeated checks |
| Setup | Relatively simple | Requires a reachable endpoint and registration |

### Banking Example

Suppose a bank integrates with an external payment gateway.

Instead of repeatedly checking whether a payment is completed, the payment gateway sends a webhook notification when the payment succeeds or fails.

The bank's application receives the event and updates the transaction record.

### Interview Questions

1. What is a webhook?
2. How does a webhook work?
3. What is the difference between polling and webhooks?
4. What happens if a webhook is delivered twice?
5. What happens if the webhook endpoint is unavailable?
6. Why is webhook signature verification important?
7. How do we handle duplicate and out-of-order events?

**Interview answer**

"A webhook is an event-driven mechanism where one application sends an HTTP request to another application when a particular event occurs. For example, when a customer makes a payment through an external payment gateway, the gateway sends a webhook notification to the merchant's application indicating payment success or failure. The receiving application validates the event and updates the order or transaction status. Webhooks avoid continuously polling an external service for updates. They should also support signature verification, retries and idempotent event processing."

---

# 11. Most Important Interview Comparisons – Quick Revision

| No. | Comparison | Key Difference |
|---|---|---|
| 1 | OSI vs TCP/IP | 7 layers vs 4 layers |
| 2 | TCP vs UDP | Reliable connection-oriented vs connectionless datagrams |
| 3 | HTTP/1.1 vs HTTP/2 | Persistent connections vs multiplexing |
| 4 | HTTP/2 vs HTTP/3 | TCP vs QUIC over UDP |
| 5 | HTTP vs HTTPS | HTTP vs TLS-protected HTTP |
| 6 | PUT vs PATCH | Full replacement vs partial update |
| 7 | 401 vs 403 | Authentication vs authorization |
| 8 | 400 vs 500 | Client error vs server error |
| 9 | Idempotent vs Non-idempotent | Same intended result vs potentially different effects |
| 10 | Polling vs Long Polling | Periodic requests vs held requests |
| 11 | WebSocket vs SSE | Bidirectional vs server-to-client |
| 12 | Monolith vs Microservices | Single deployable application vs independently deployable services |
| 13 | REST vs gRPC | Resource-oriented API style vs RPC framework |
| 14 | RPC vs Webhooks | Request-response remote call vs event-triggered notification |
| 15 | Polling vs Webhook | Client checks vs server notifies |

---

# 12. Important Interview Practice Questions

## Level 1 – Fundamentals

1. Explain client-server architecture with a real-world example.
2. What happens when you enter a URL in the browser?
3. Explain the OSI model and its seven layers.
4. What is the difference between TCP and UDP?
5. Explain the TCP three-way handshake.
6. What is HTTP?
7. Explain the major differences between HTTP/1.1, HTTP/2 and HTTP/3.
8. What is the difference between HTTP and HTTPS?
9. Explain the TLS handshake.
10. What is the difference between symmetric and asymmetric encryption?

## Level 2 – Networking and Communication

11. What is idempotency?
12. Which HTTP methods are idempotent?
13. What is an idempotency key, and why is it important in payment APIs?
14. Explain the difference between PUT and PATCH.
15. What is the difference between 401 and 403?
16. What is the difference between 502, 503 and 504?
17. What is the difference between polling and long polling?
18. WebSocket vs SSE: When would you use each?
19. What happens when an API request times out?
20. How does HTTPS secure communication?

## Level 3 – Architecture and Scenario-Based

21. Explain monolithic and microservices architecture.
22. Why do companies migrate from monolith to microservices?
23. What is the Strangler Fig Pattern?
24. What are the challenges of migrating a monolithic application?
25. What is RPC?
26. What is gRPC, and how is it different from REST?
27. What is Protocol Buffers?
28. Explain the four types of gRPC communication.
29. What is a webhook?
30. How does a payment webhook work?
31. What is the difference between a webhook and WebSocket?
32. What happens when a payment request times out?
33. What happens when one microservice is unavailable?
34. How do microservices maintain data consistency?
35. How would you design communication between services in an e-commerce or banking application?

---

# 13. Final Revision Checklist

Use this checklist to evaluate whether you can explain all the topics without looking at the notes.

- [ ] Explain client-server architecture and the journey of an HTTP request.
- [ ] Explain OSI and TCP/IP networking layers.
- [ ] Explain TCP three-way handshake.
- [ ] Differentiate TCP and UDP.
- [ ] Explain HTTP/1.1, HTTP/2 and HTTP/3.
- [ ] Explain HTTP methods and idempotency with a banking example.
- [ ] Remember important HTTP status codes.
- [ ] Explain HTTPS and TLS handshake.
- [ ] Differentiate Polling, Long Polling, WebSockets and SSE.
- [ ] Differentiate Monolith and Microservices.
- [ ] Explain Strangler Fig migration.
- [ ] Explain RPC, gRPC and Protocol Buffers.
- [ ] Explain Webhooks and duplicate event handling.
- [ ] Explain how different services communicate in an e-commerce or banking application.

---

**End of Week 1 – System Design & Networking Notes**

**Preparation Goal:** Understand the fundamentals, confidently explain each topic during interviews, and connect concepts with real-world application architecture.
