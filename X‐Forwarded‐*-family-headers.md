The X-Forwarded-* family is a set of de-facto standard HTTP headers used by proxies and load balancers to communicate a client's original request details to a backend server. Because these headers are controlled by the client until they reach your infrastructure, they are inherently untrusted and can be easily forged by attackers.
## The X-Forwarded-* Family

* X-Forwarded-For (XFF): Contains the client's original IP address. As the request passes through multiple proxies, each proxy appends the IP it received the request from, creating a comma-separated list: <client>, <proxy1>, <proxy2>.
* X-Forwarded-Host (XFH): Identifies the original host name requested by the client (e.g., example.com), which may differ from the internal server's hostname.
* X-Forwarded-Proto (XFP): Indicates the original protocol used (HTTP or HTTPS), which is essential for ensuring the backend server generates secure links.

**In the scenario, where a.com (the client/caller) makes an API request to b.com (the server),** the X-Forwarded-* headers describe the request from a.com's perspective as it hits b.com's infrastructure.
Here is how those headers look when the request arrives at b.com's backend server:
## 1. X-Forwarded-Host: "a.com" or "b.com"?
It will be b.com.

* Why: This header tracks the destination the client intended to reach. Since a.com is calling b.com, the "Host" is b.com.
* The Use Case: If b.com uses a load balancer, the balancer might change the internal Host header to something like api-internal-v1. It uses X-Forwarded-Host: b.com to tell the backend, "The client actually asked for b.com."

## 2. X-Forwarded-For: The IP of a.com
This header identifies the originator of the request.

* The Value: It will contain the Public IP address of a.com's server.
* The Use Case: If b.com wants to rate-limit a.com or check its geographic location, it looks at this header. If the request passed through a CDN (like Cloudflare), the header might look like: [IP of a.com], [IP of CDN].

## 3. X-Forwarded-Proto: "https"
This identifies the security of the original connection.

* The Value: Usually https.
* The Use Case: If b.com's load balancer "offloads" SSL (meaning it talks to the internal backend over plain HTTP to save speed), it sends X-Forwarded-Proto: https so the backend knows the external connection was actually secure.

## Summary Table for a.com calling b.com

| Header | Value | Context |
|---|---|---|
| Host | api-internal-server | The internal name b.com uses for itself. |
| X-Forwarded-Host | b.com | The public domain a.com actually dialed. |
| X-Forwarded-For | 1.2.3.4 | The public IP address belonging to a.com. |
| X-Forwarded-Proto | https | Whether a.com used an encrypted connection. |
****

****