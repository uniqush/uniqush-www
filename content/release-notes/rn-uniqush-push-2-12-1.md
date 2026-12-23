---
title: "Release Note 2.12.1"
weight: -21201
params:
  author: "Misha Nasledov"
---
23-Dec-2026

This is a bugfix release. It keeps Web Push subscription endpoints out of logs
and API errors, removes ADM devices Amazon reports as `Unregistered`, and
retries FCM 5xx answers that have no JSON body.

Download:

- [GitHub Releases (rpm, deb, tar.gz)](https://github.com/uniqush/uniqush-push/releases/tag/2.12.1)
- Docker: `ghcr.io/uniqush/uniqush-push:2.12.1`

Health checks:

- Bugfix: The health probe uses IPv6 loopback when the server listens on the IPv6 wildcard address.

UnifiedPush / Web Push:

- Bugfix: A failed connection to a subscription's endpoint, or an endpoint that did not parse, no longer puts
  the endpoint in the log or the `/push` and `/subscribe` error. The endpoint lets anyone push to that browser.
  The error keeps the HTTP method and the cause, such as `connection refused`.

Configuration:

- Bugfix: Configuration files saved with a UTF-8 byte order mark now load.

ADM:

- Bugfix: A device ADM reported `Unregistered` was not removed, and not listed in `/removed`. It now is,
  with `vendorReason`.

Push delivery:

- Bugfix: Windows now retries connection refusals and resets reported by Winsock.

FCM:

- Bugfix: An FCM 5xx answer without a JSON body, such as an HTML 502, is now retried.
