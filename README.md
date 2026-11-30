# Frozen-Bubble: network game with a new master server

[Frozen-Bubble](https://metacpan.org/release/Games-FrozenBubble) 2.212 can't
play over the Internet any more. Its master server `www.frozen-bubble.org` is
gone: the domain belongs to somebody else and redirects to a gambling site.
Game servers can't register, and the client gets no server list, so it shows
no Internet servers.

This repository has:

- **patches** to the game, which make the client and the game server
  `fb-server` use a configurable master server over HTTPS;
- the **description of the master server protocol**, so anybody can run
  another master server.

The whole story and the current status: <https://pkg.brajan.cz/doc/frozen-bubble/>.

The default master server is <https://fb.games.uurl.cz>. It shows a world map
of the game servers and their players. Information, data processing and the
long-term commitment are at <https://fb.games.uurl.cz/about>.

## Patches

They are in DEP-3 format, applied in the order of [`patches/series`](patches/series).

| Patch | What it does |
|---|---|
| [`fb-server-https-master-server.patch`](patches/fb-server-https-master-server.patch) | `fb-server` talks to the master server with libcurl over HTTPS, certificate verified. New option `-M <url>` (also `M <url>` in the configuration file). Fixes the blacklist prefix matching and the logging of master server errors. |
| [`client-https-master-server.patch`](patches/client-https-master-server.patch) | The client uses HTTP::Tiny over HTTPS for the server list and the geolocation (`api.hostip.info` is gone as well). New option `--master-server <url>`. Needs IO::Socket::SSL and Net::SSLeay. |
| [`fb-server-report-players.patch`](patches/fb-server-report-players.patch) | Optional. `fb-server` reports its players (nick, approximate location, state) to the master server, which shows them on its map. Option `-r` turns it off. |

Which patches to use:

| Source | Patches |
|---|---|
| Debian / Ubuntu package (after the Debian patches) | [`patches/`](patches/) |
| plain upstream tarball `Games-FrozenBubble-2.212` (CPAN), e.g. Fedora, openSUSE, Gentoo, Arch | [`patches/upstream-2.212/`](patches/upstream-2.212/) |
| upstream git (master, 2017) | [pull request #86](https://github.com/kthakore/frozen-bubble/pull/86) ([.patch](https://github.com/kthakore/frozen-bubble/pull/86.patch)) |

The default master server URL is set in two places:

- `DEFAULT_MASTER_SERVER` in `server/net.c_tmp`;
- `$default_masterserver` in `lib/Games/FrozenBubble/Net.pm`.

`fb-server` builds with `pkg-config glib-2.0 libcurl`.

## Where the changes are

- **Debian:** [bug #1155880](https://bugs.debian.org/1155880) and merge requests to the Debian Perl team
  (salsa). The `fb-server` program and a systemd service are also split into
  separate packages, so that a game server doesn't need the whole game.
- **Upstream:** [pull request #86](https://github.com/kthakore/frozen-bubble/pull/86) to
  [kthakore/frozen-bubble](https://github.com/kthakore/frozen-bubble).
- **Packages for Debian 13 (trixie):** <https://pkg.brajan.cz/debian>
  (`frozen-bubble`, `frozen-bubble-server`), version `2.212-13+brajanN`.

## Master server

[PROTOCOL.md](PROTOCOL.md) describes all requests and answers between the
game and the master server. It also describes the checks the master server
does: the connect-back test of a registering server, the blacklist, and
expiry. The paths and formats are those of the original
`www.frozen-bubble.org`; only HTTPS, the geolocation and the optional player
report are new.

The implementation behind <https://fb.games.uurl.cz> is not part of this
repository. To run your own master server, implement PROTOCOL.md and point
the game to it:

```sh
frozen-bubble --master-server https://master.example.org
/usr/lib/games/frozen-bubble/fb-server -M https://master.example.org ...
```

## Notes

- The connection between the game and a game server is not encrypted. This
  is the original game protocol. Only the traffic to the master server uses
  HTTPS. Don't consider the chat private.
- The patches are licensed like Frozen-Bubble: GNU GPL version 2 (see
  [COPYING](COPYING)).

Problems and suggestions by e-mail: Zdeněk Janiš <zdenek.janis.frozen-bubble@brajan.cz>
