---
title: Home
menu:
  main:
    name: Home
    weight: 1
---

**Uniqush** is free and open source software which provides a unified push
service for server-side notification to apps on mobile devices. By running
**uniqush-push** on your own server, you can send push notifications to any
supported platform through one API. [This story](/documentation/intro.html)
helps explain the basic idea.

The latest news about Uniqush is posted to our [blog](/blog/).

The latest release is
[2.12.1](/release-notes/rn-uniqush-push-2-12-1.html), a bugfix release that
keeps Web Push endpoints out of logs and errors and removes ADM devices Amazon
reports as gone. 2.12.0 reports the push service's own reason for each removed
device and retries transient connection failures. 2.11.1 was a
security update for Web Push. 2.11.0 added an optional bearer token for the
REST API and RFC 8030 headers for Web Push, and is built with a Go that
distrusts the compromised eMudhra CAs. 2.10.0 added `/metrics`.
2.9.0 made wildcard pushes fast on large databases and added `/stats`,
`/health` and a systemd unit — see the
[upgrade notes](/documentation/upgrading.html). 2.8.0 fixed
APNs and FCM for both services' shut-down APIs and added UnifiedPush/Web Push
support.

## Features

- A standalone server program dedicated to push notifications, which you run
  yourself.
- One HTTP API for every supported platform. You don't need to write
  platform-specific code; uniqush-push talks to each push service on your
  behalf.
- Automatic retries on recoverable errors, honouring the delay a push service
  asks for.
- Wildcard and native multicast, so you can push to a group of subscribers in
  one call.

## Supported Platforms

- [FCM](https://firebase.google.com/docs/cloud-messaging/) for Android (`gcm` is kept as an alias)
- [APNs](https://developer.apple.com/documentation/usernotifications) for iOS
- [ADM](https://developer.amazon.com/device-messaging) for Kindle tablets
- [UnifiedPush](https://unifiedpush.org/) and Web Push, for de-Googled Android, Linux desktops and browsers

## Source Code & Downloads

The source is on [GitHub](https://github.com/uniqush/uniqush-push). See
[Install](/documentation/install.html) for how to build and run it, and
[Downloads](/downloads.html) for released versions.

## Getting Help

Questions, bug reports and suggestions are all welcome on
[GitHub Issues](https://github.com/uniqush/uniqush-push/issues).

## License

- Uniqush's source code is [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
- This site's content is [Creative Commons Attribution 3.0](https://creativecommons.org/licenses/by/3.0/).
