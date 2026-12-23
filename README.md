# LobbyWatch map definitions

LobbyWatch checks Warcraft III maps against this signed catalog. It uses the SHA-256 of a local file to identify the exact copy. When a record also has a SHA-1, LobbyWatch can compare it with the hash advertised in a lobby before you download the map.

## Check for updates

LobbyWatch checks the [signed feed](https://raw.githubusercontent.com/g3v0/lobbywatch-definitions/main/definitions/bundled.json) automatically while monitoring. To check now, enable **Advanced mode**, open **Catalog updates**, select **LobbyWatch** and choose **Check selected**. The default address is already configured.

The app verifies each update with its built-in [public key](definitions/public-key.der). If a feed is older, unreadable or has an invalid signature, the app keeps the last accepted catalog. Clients that cannot read schema 4 keep their previous catalog until upgraded.

## Inspect a file

Search [the readable catalog](definitions/releases.json) for a full SHA-256. Renaming a file leaves its hash unchanged.

| Classification | Meaning |
| --- | --- |
| `trusted_release` | The file matches a reviewed publisher release. |
| `known_cheat` | The file matches a reviewed cheat map. A blank SHA-1 means the warning requires the SHA-256. |
| `unofficial_variant` | The file is a reviewed variant of a publisher release. |

A publisher match establishes the identity of a release. It cannot guarantee how its scripts behave.

See the [format guide](definitions/README.md) and [release schema](definitions/releases.schema.json) for details. This repository distributes metadata only. Please keep map files, private messages, access tokens and expiring links out of public reports.
