# SSRF

What is SSRF?

SSRF is a vulnerability that allows an attacker to make a server-side application send requests to unintended destinations.

- An attacker manipulates an application into making requests that the application was not intended to make.
- Requests may target:
    - Internal services: Services accessible within the organization's infrastructure.
    - External systems: Arbitrary external systems reachable by the server.
- SSRF can exploit trust relationships between the vulnerable application, its server, and other backend systems.

**SSRF attacks against the server**

Server-side SSRF occurs when an attacker manipulates an application into sending requests to its own server, potentially accessing administrative functionality protected by location-based trust.

- The attacker supplies a URL to an application that makes server-side HTTP requests.
- The application can be tricked into requesting its own server through the loopback interface.
- Common loopback references in the source:
    - `127.0.0.1`
    - `localhost`
- Internal administrative endpoints may trust requests originating from the local machine, allowing access controls to be bypassed.

**FLOW**

> User-controlled URL → server-side fetch → loopback destination → trusted internal endpoint.
> 

**SSRF attacks against other back-end systems**

SSRF can allow an attacker to make a vulnerable application access internal backend systems that are not directly reachable from the internet.

- Backend systems may use private, non-routable IP addresses and be inaccessible to external users.
- The application server may still be able to communicate with these systems.
- Internal services may have weaker security controls because they rely on network isolation.
- Some internal functionality may be accessible without authentication to requests originating from a reachable internal network.

**FLOW**

> User-controlled URL → server-side request → private IP → internal service.
> 

**Circumventing Blacklist-Based Defenses**

Blacklist-based SSRF defenses block known hostnames, IP addresses, or URL patterns, but alternative representations and redirect behavior may bypass these filters.

Applications may block inputs containing:

- Loopback addresses such as `127.0.0.1`.
- Hostnames such as `localhost`.
- Sensitive paths such as `/admin`.

These defenses can be bypassed when validation checks only specific strings instead of validating the final destination of the server-side request.

**Bypass techniques**

![image.png](SSRF/image.png)

**Bypassing SSRF filters via open redirection**

An attacker can bypass an SSRF URL allowlist by using an open redirect on an allowed domain to redirect the server-side request to an internal target.

If the backend HTTP client follows redirects, the attacker can chain the two vulnerabilities:

- SSRF: Makes the server issue a request to a supplied URL.
- Open redirect: Redirects a request from an allowed URL to another destination.

**FLOW**

> Allowed domain → open redirect → backend follows redirect → internal destination.
>
