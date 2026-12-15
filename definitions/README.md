# LobbyWatch release definitions

`releases.json` records map files reviewed by LobbyWatch. Each entry pairs a file’s **SHA-256** (its local identity) with its **SHA-1** (the hash Warcraft III advertises in custom-game lobbies), along with its classification (`trusted_release`, `known_cheat`, or `unofficial_variant`), attribution, and review notes. Stable public `source` and `download_url` fields are included when available and omitted for releases distributed only in private channels.

LobbyWatch embeds the signed `bundled.json` (currently **revision 6**) and its ECDSA public verification key (`public-key.der`) at build time. Revision 6 contains 116 trusted releases, three known cheats and one unofficial variant.

- **Legion TD 11.5-beta3** — reviewed slot-specific double damage variant (`known_cheat`)

- **Tower Survivors** — 73 trusted releases from 1.25.1 through 1.95, with gaps, and 2.0 (`known_cheat`)
- **Tower Survivors: Endless Ascension** — 3.2 (`known_cheat`) and 3.4 (`unofficial_variant`)
- **Battle Tanks** — 9.22c (`trusted_release`)
- **DBZ Tribute** — 37 trusted Elite files including 2.1md and seven Rando variants, plus Reforged 2.1e and Hollow 3.9.1 (`trusted_release`)
- **YouTD 1.2 R1 Reforged** — Icecrown, Ruins, and Ashenvale tilesets (`trusted_release`)

Revision 6 adds 72 Tower Survivors and 36 DBZ Tribute Elite files. For each family the original release posts came from the same account as the previously verified release. The file hashes identify the specific uploads. Historical records make no claim about the latest version. A family page may only offer the current release.

## Hosting a signed definitions feed

To serve the reviewed catalog, host the signed `bundled.json` at a direct HTTPS address. For a GitHub repository with this directory layout and a `main` branch, the raw file is at `https://raw.githubusercontent.com/g3v0/lobbywatch-definitions/main/definitions/bundled.json`.

In **Advanced mode → Catalog updates → Signed feed**, enter that HTTPS URL and choose **Save address**. Select **LobbyWatch → Check selected**. A blank address uses the `MAPWARD_DEFINITIONS_URL` environment variable or, if unset, the single URL in `definitions-url.txt` beside `LobbyWatch.exe`. Restart after changing the file or environment.

While monitoring, LobbyWatch checks the enabled feed about every 30 minutes and verifies the response with its embedded public key. If the signature is invalid, the revision is older, or the feed is offline, LobbyWatch keeps using the catalog it already accepted. The LobbyWatch row shows the saved revision. Disabling that row suspends its signed decisions, including known cheats, until re-enabled.

A trusted release may carry `latest_checked_utc` when the listed HTTPS publisher source was successfully checked and this version was confirmed as its latest release. Use UTC with a trailing Z and at most one such entry per family. Omit it for mirrors, partial results or an unavailable source. A later fetch of the signed file does not extend the 30-minute window. Existing catalogs without this field continue to identify exact hashes. Older clients that do not recognize the field keep their last accepted definitions.

## Sharing a community catalog

Host a **My catalog** export or an unsigned `releases.json` as a direct HTTPS file. Share the raw file link. **Add link** takes a local label and that address. A subscription shows claims and links, including stable Hive pages or Discord channel links that the author has permission to share. Opening a community link requires confirmation. Keep expiring attachments, private posts and credentials out of shared files.

The client accepts schema version 1 with up to 10,000 entries and 4,000,000 bytes per list. Supply a name, SHA-256 and classification for each entry. The optional SHA-1 supports display and search. See [the personal format](../contracts/catalog.schema.json) and [the release format](releases.schema.json). Use HTTPS for clickable sources and downloads. Serve the file without redirects. An optional positive integer `revision` protects against accidental rollback. Increment it whenever entries change. A versioned list cannot revert to an unversioned one. Each successful response replaces only that subscription.

Community checks run about every six hours while monitoring, with a 15-minute retry delay after failure. Recipients can also use **Check selected**. A community file cannot grant official status, change a verdict, supply an advertised identity, schedule map downloads or provide a publisher check time. **Import** is a separate, confirmed action that copies personal decisions into the local catalog.
