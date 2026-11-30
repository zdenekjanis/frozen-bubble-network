# Frozen-Bubble master server protocol

The master server keeps the list of Internet game servers. Game servers
(`fb-server`) register themselves there and the game client downloads the
list. This document describes the protocol as implemented by the patches in
[`patches/`](patches/) and by the master server at
<https://fb.games.uurl.cz>. It is enough to write another master server: the
client and `fb-server` only need the base URL (`--master-server <url>`,
`-M <url>`).

The paths and the text formats are those of the original master server
`www.frozen-bubble.org`, which is gone. The differences are:

- HTTPS only, with certificate verification;
- `/servers/geolocate` replaces `api.hostip.info`;
- `/servers/players.php` is new (optional, patch `fb-server-report-players`).

The game protocol between the client and `fb-server` (plain TCP, port 1511
by default) is not changed and is not described here. The only part of it
used by the master server is the greeting line, see
[connect-back test](#connect-back-test).

## General

- Base URL: e.g. `https://fb.games.uurl.cz`; all paths are relative to it.
- `fb-server` uses libcurl. It sends HTTPS over IPv4 only, because it
  listens on IPv4 and the master server must see that address. It gives up
  after 30 s and sends the User-Agent
  `Frozen-Bubble server version <version> (protocol version <maj>.<min>) on <sys>/<machine>`.
- The client uses Perl HTTP::Tiny. It gives up after 5 s and sends the
  User-Agent
  `Frozen-Bubble client version <version> (protocol version <maj>.<min>) on <sys>/<machine>`.
- Responses are `text/plain; charset=utf-8`.
- `GET` (and `HEAD`) for everything except `/servers/players.php`, which is
  `POST`. Other methods get `405`.
- Unknown path: `404`. Temporary failure of the master server: `503`.

### Answer tags

The answers to `fb-server` are tags `FB_TAG_<NAME>` followed by a space and
a newline, e.g. `FB_TAG_SERVER_ADDED \n`. The HTTP status is `200` also for
errors. `fb-server` looks for the expected success tag in the body and logs
all `FB_TAG_*` tags it finds otherwise.

## Endpoints

### Register a game server

```
GET /servers/servers.php?server-add=<host>&server-add-port=<port>
```

`fb-server` sends this on start and every 60 minutes (option `-i`). It is
not sent with `-q` (quiet) or `-L` (LAN game hosted by a client). `<host>` is the value of `-H`
(URL-escaped), or `DISTANT_END` when `-H` is not given. `DISTANT_END` means
"the address this request comes from".

The master server checks, in this order:

| Check | Error tag |
|---|---|
| host and port present | `INVALID_PARAMETERS` |
| port is 1–65535 | `INVALID_PORT` |
| `DISTANT_END` and the request came over IPv6 | `IPV6_NOT_SUPPORTED_USE_IPV4` |
| host is an IPv4 address or a host name (RFC 1123, with a dot) | `INVALID_HOST` |
| the host name has IPv4 addresses (A records) | `CANNOT_RESOLVE_HOST` |
| one of them is the address of the request (optional policy) | `HOST_DOES_NOT_RESOLVE_TO_YOUR_IP` |
| the address is not blacklisted | `YOU_ARE_BLACKLISTED` |
| the address is public (not private, loopback, documentation…) | `PRIVATE_ADDRESS_NOT_REACHABLE_FROM_INTERNET` |
| at most N servers alive from one address (N = 10) | `TOO_MANY_SERVERS_FROM_YOUR_IP` |
| the connect-back test connects | `CANNOT_CONNECT_TO_YOUR_SERVER` |
| the connect-back test gets a Frozen-Bubble greeting | `NOT_A_FROZEN_BUBBLE_SERVER` |
| the protocol major version of the greeting is supported (1) | `INCOMPATIBLE_PROTOCOL_VERSION` |

On success the answer is `FB_TAG_SERVER_ADDED`. The server is then listed
with the published host: the host name as given, or the IPv4 address for
`DISTANT_END` and for IPv4 addresses. A later registration of the same host
and port refreshes it. A server that did not re-register for 7800 s
(2 h 10 min) disappears from the list.

#### Connect-back test

The master server opens a TCP connection to the tested address and port. The
address is the address of the request, or, if the optional policy above is
off, the first address of the host name. It reads one line, with a timeout
of 5 s. A Frozen-Bubble server greets each new connection with one of:

```
FB/<major>.<minor> PUSH: SERVER_READY <name> <language>
FB/<major>.<minor> PUSH: SERVER_IS_FULL
FB/<major>.<minor> PUSH: SERVER_IS_OVERLOADED
```

`<name>` and `<language>` are shown on the status page, and the
connection is closed. A full server is accepted too.

### Unregister a game server

```
GET /servers/servers.php?server-remove=<host>&server-remove-port=<port>
```

`fb-server` sends this on exit. The same host checks as for registration
apply, but no connect-back test is made. Only the address that registered a
server may remove it.

- Success: `FB_TAG_SERVER_REMOVED`.
- Otherwise: `FB_TAG_SERVER_NOT_REGISTERED`, or one of the host errors
  above.

### Server list

```
GET /servers/serverlist-<major>
```

The client sends this for its protocol major version (`serverlist-1`). The
answer is one line `<host> <port>` per alive server with that protocol major
version, ordered by first registration. The body is empty when there is no
server.

```
game.example.org 1511
203.0.113.7 1511
```

The client then connects to each server itself (ping, name, number of
players).

### IP blacklist

```
GET /servers/blacklisted_IPs
```

`fb-server` downloads this on start (not with `-q`). The answer is the
blacklisted IPv4 addresses, each followed by a comma, or an empty body:

```
192.0.2.1,198.51.100.23,
```

`fb-server` refuses connections from these addresses. It compares exact
addresses: the patch fixed a prefix match, where `1.2.3.45` also blocked
`1.2.3.4`. A blacklisted address cannot register a server.

### Geolocation of the client

```
GET /servers/geolocate
```

The client sends this before it joins the network game lounge, unless
`--private` is given, to show its position on the world map. The answer is
the position of the address of the request, in the format `api.hostip.info`
used:

```
Latitude: 50.08
Longitude: 14.42
```

- Unknown position: `Latitude: \nLongitude: \n`.
- Geolocation switched off on the master server: `404`.

The client reads at most 5 characters after an optional minus sign. It then
sends the position to the game server (`GEOLOC <lat>:<lon>`), which passes it
to the other players.

### Players of a game server (optional)

```
POST /servers/players.php
Content-Type: application/x-www-form-urlencoded

host=<host>&port=<port>&players=<lines>
```

`fb-server` with the patch `fb-server-report-players` sends this. It reports
after the players change, at most every 5 s, and every 4 minutes while
players are connected. It sends one empty list after the last player has
left. It sends nothing with `-q`, `-L` or `-r`.

- `host` and `port` are the same values as for the registration.
- `players` has one line per connected player:

  ```
  <state> <latitude>:<longitude> <nick>
  ```

  `<state>` is `free` (in the lounge), `waiting` (in an open game) or
  `playing`. The position is the one the client sent with `GEOLOC`, or `-`.
  The nick has 1–10 characters `[A-Za-z0-9_-]`. Invalid lines are skipped,
  and at most 255 players are kept.

The list replaces the previous one. It is accepted only for a registered
server whose registration has not expired, and only from the address the
server registered from. Each position is rounded to 2 decimals (about 1 km).
Players that were not reported again within 600 s disappear.

| Answer | Meaning |
|---|---|
| `FB_TAG_PLAYERS_UPDATED` | accepted |
| `FB_TAG_SERVER_NOT_REGISTERED` | no such alive server from this address |
| `FB_TAG_INVALID_PARAMETERS` | host or port missing / invalid |

## Not used by the game

The service at <https://fb.games.uurl.cz> also has:

- a status page with a world map at `/`,
- information, data processing and the long-term commitment at `/about`,
- a JSON API (`/api/v1/servers`, `/api/v1/status`, `/api/v1/geolocate`).

The JSON API is informative and may change.
