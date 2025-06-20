🔹 Interview Questions (25 Q&A)
Q: What is client-server architecture?
A: A model where the client requests services and the server provides them. Common in web, app, and DB systems.

Q: How is this different from peer-to-peer?
A: In peer-to-peer, all nodes act as both client and server. Client-server has defined roles.

Q: What are the three tiers of client-server architecture?
A: Presentation (UI), Application (logic), and Data (database).

Q: Give a real-world example of client-server interaction.
A: A user sends login request via browser (client), which hits the backend (server), which queries the DB and returns results.

Q: What are stateless and stateful servers?
A: Stateless servers don’t retain session info (e.g., REST APIs); stateful ones do (e.g., traditional web sessions).

Q: What protocols are commonly used?
A: HTTP/HTTPS, FTP, SMTP, TCP/IP.

Q: Explain how DNS fits into client-server architecture.
A: DNS resolves domain names to IPs so the client can reach the server.

Q: Scenario: Your app is slow. Would you suspect client or server? How would you debug?
A: Use monitoring/logging to isolate; use curl, browser dev tools, server logs, traceroute.

Q: What is socket programming?
A: It allows direct client-server communication using TCP/UDP sockets.

Q: Explain load balancing in a client-server setup.
A: Distributes client traffic across multiple backend servers to ensure scalability and high availability.

Q: What is reverse proxy?
A: Acts as an intermediary for servers. Used for caching, SSL offloading, load balancing.

Q: What is an API gateway?
A: A server that acts as an entry point to microservices, handling routing, rate limiting, and auth.

Q: What’s the role of session cookies in client-server?
A: Maintain user state between client requests.

Q: How do firewalls affect client-server architecture?
A: They restrict incoming/outgoing traffic to protect servers from malicious access.

Q: Explain horizontal vs vertical scaling in client-server systems.
A: Horizontal: add more machines; Vertical: add more resources (RAM/CPU) to a single machine.

Q: How would you design a scalable client-server application?
A: Decouple layers, use caching (CDN, Redis), autoscaling groups, stateless services, message queues.

Q: What is a 3-way TCP handshake?
A: SYN (client) → SYN-ACK (server) → ACK (client). Establishes connection.

Q: What is latency in client-server interaction?
A: Delay between request and response. Can be due to distance, load, or server processing.

Q: Can a server act as a client?
A: Yes. For example, a backend server can make HTTP requests to external APIs.

Q: What are some common bottlenecks?
A: DB latency, high CPU usage, limited threads, network congestion.

Q: How do you implement secure communication between client and server?
A: Use HTTPS, TLS certificates, and proper encryption.

Q: What is a CDN and how does it help?
A: Content Delivery Network caches content near clients to reduce latency.

Q: How does REST differ from traditional client-server models?
A: REST uses HTTP and stateless operations, enabling more scalable and flexible systems.

Q: Describe a client-server failure scenario and recovery strategy.
A: DB crash → Use backup DB; API timeout → Add retry logic and monitoring.

Q: What tools do you use to monitor client-server traffic?
A: Wireshark, tcpdump, netstat, curl, browser DevTools, ELK stack.