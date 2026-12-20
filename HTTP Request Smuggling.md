# HTTP Request Smuggling

**What is HTTP request smuggling?**

A technique that exploits discrepancies in how front-end and back-end servers parse HTTP request boundaries, allowing an attacker to "smuggle" a hidden request that gets processed out of sequence by the back-end. It primarily affects HTTP/1.1 architectures, though HTTP/2 downgrade scenarios are increasingly relevant 

**WHY?**

HTTP Request Smuggling (also called HTTP Desync) happens when a chain of servers (like a load balancer, a reverse proxy, and a backend server) **disagree on where one HTTP request ends and the next one begins** .

Because HTTP/1.1 allows a connection to be reused for multiple requests, if a front-end and back-end parse the boundaries differently, an attacker can "smuggle" a hidden request. The front-end thinks it's one request, but the back-end sees two, and the second one gets prepended to the *next* user's request .

- **CL.TE**: Front-end uses `Content-Length`, back-end uses `Transfer-Encoding`. The front-end forwards the whole body, but the back-end stops early at the chunked terminator (`0`), leaving the remainder in its buffer to be prepended to the next user's request .
- [**TE.CL**](https://te.cl/): Front-end uses `Transfer-Encoding`, back-end uses `Content-Length`. The front-end processes the chunked body, but the back-end reads only up to the CL value, treating the rest as a new request .
- **TE.TE (Obfuscated)**: Both support TE, but header obfuscation (e.g., whitespace, duplicate headers) causes one server to ignore it and fall back to CL .
