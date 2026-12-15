# LobbyWatch map definitions

LobbyWatch uses this catalog to recognize Warcraft III map files. Each record pairs the SHA-1 advertised in lobbies with a SHA-256 measured on a complete file. A match identifies the file. It does not guarantee how a map behaves.

## Connect LobbyWatch

```text
https://raw.githubusercontent.com/g3v0/lobbywatch-definitions/main/definitions/bundled.json
```

1. Copy the [direct signed feed URL](https://raw.githubusercontent.com/g3v0/lobbywatch-definitions/main/definitions/bundled.json).
2. In LobbyWatch, open **Advanced mode → Catalog updates**. Paste the direct HTTPS URL into **Signed feed** and choose **Save address**.
3. Enable **LobbyWatch**, select its row, and choose **Check selected**. Compare the revision with [the readable catalog](definitions/releases.json).

LobbyWatch verifies the signature with the key built into the app. It keeps the last accepted revision when the feed is unreachable or the signature is invalid. The Team OZE source can also check GitHub releases independently.

## Inspect a release

- Search [releases.json](definitions/releases.json) for the full SHA-256 to identify a local file. Names can change.
- A `trusted_release` matches a reviewed publisher release. A `known_cheat` identifies a specific reviewed file. An `unofficial_variant` differs from a publisher release and has its own review notes.
- [The format guide](definitions/README.md) describes update behavior, publisher check times and community catalogs. [The release schema](definitions/releases.schema.json) documents the record fields.
- [public-key.der](definitions/public-key.der) is the public verification key. A valid signature covers the decoded payload in `bundled.json`.

This repository distributes metadata only. Publisher links, where available, lead to the release page or download. Please keep private messages, access tokens and expiring attachment links out of public reports.
