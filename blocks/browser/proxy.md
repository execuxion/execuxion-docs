---
title: "Proxy Block"
description: "Route browser traffic through an HTTP, HTTPS, SOCKS4, or SOCKS5 proxy with an optional bypass list."
---

# Proxy Block

- **Scheme**: The scheme (protocol) of the proxy server, defaults to https.
- **Port**: The port of the proxy server. If no port is defined, the port is derived from the scheme.

## Scheme Port

- http: 80
- https: 443
- socks4: 1080
- socks5: 1080

- **Host**: The hostname or IP address of the proxy server.
- **Bypass List**: Excluded websites from being proxied. Use a comma to separate the URL or the URL pattern. For example, google.com, *.google.com. You can see all the valid URLs or patterns on the [Chrome page](https://developer.chrome.com/docs/extensions/reference/proxy/#bypass-list).
