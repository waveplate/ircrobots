# ircrobots fork

Upstream: <https://github.com/jesopo/ircrobots>.

Imported from commit `9b03155b7d132b79f436d3eef3fac9c60c6d7e3a`
(`v0.7.2 release`, 2024-10-01). The upstream MIT license is retained in
`LICENSE`. Local package version: `0.7.2+pybot.1`.

## Local changes

- Require Python 3.11 and use standard-library `asyncio.TaskGroup`.
- Handle disconnect exceptions raised through native task groups and cancel
  the other connection worker cleanly.
- Serialize complete WHOIS exchanges per server, queuing the command only
  after acquiring the lock. This prevents simultaneous WHOIS callers from
  consuming each other's replies. Different network connections retain
  independent query locks.
- Add `send_whois(target, remote=False, timeout=20)`: the timeout bounds the
  complete operation, including queue time. A missing nickname returns `None`;
  a timeout raises `TimeoutError`. Generic `wait_for` also raises on expiry
  instead of silently restarting an expired read.
- Populate WHOIS server, server description, operator status, TLS status, away
  text, and host information, alongside the existing identity/account/channel
  data. Accept idle replies with or without the optional signon timestamp.
- Abort SCRAM authentication and raise `SASLError` when server signature
  verification fails. Compare signatures with `hmac.compare_digest`.
- Await cancellation of temporary socket-reader tasks before handing reading
  to a query, and avoid leaving readers behind when the connection worker is
  cancelled. A cancelled send future no longer crashes the send worker.
- Preserve FIFO order within each send priority, including multi-line art.
- Answer PING immediately while a query is collecting replies, without sending
  a duplicate PONG when the parsed event is later dispatched.
- Treat transport OS errors/timeouts as disconnects and cancel queued send
  futures on disconnect so a reconnect does not leave callers awaiting an
  obsolete connection's queue.

## Query coordination

Perform connection I/O on its asyncio event loop. WHOIS calls are serialized
against other WHOIS calls. Coordinate other reply-reading operations, such as
an awaited JOIN, before using them against the same connection. A timed-out or
cancelled query can still receive a late reply.
