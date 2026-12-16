# Installation

**Supported servers:**

- Paper 26.2 / 26.3 / 26.4
- Purpur 26.2 / 26.3 / 26.4
- Bukkit (CraftBukkit) 26.2 / 26.3 / 26.4
- Folia 26.2 / 26.3
- Spigot 26.2 / 26.3 / 26.4

Java 25 required.

**Velocity compatibility:** LandWard runs on a supported backend server behind Velocity. Install LandWard in the backend server's `plugins/` folder.

1. Download the latest `LandWard-<version>.jar` from [GitHub Releases](https://github.com/DEVKruidenier/LandWard/releases/latest), [Hangar](https://hangar.papermc.io/Kruidenier/LandWard) or [Modrinth](https://modrinth.com/plugin/landward).
2. Stop your server.
3. Put the JAR in `plugins/`.
4. Start the server once. LandWard creates its configuration and, by default, an SQLite database.
5. If needed, change the language or claim limits and run `/claimadmin reload`.
   To change the database backend, follow [Storage](Storage).

At startup, the LandWard banner shows the active storage type and the number of loaded claims. If the database cannot be reached, check the server log before changing any data files.

## Minecraft 26.4

LandWard 1.1.0.0 was tested on these Minecraft 26.4 server builds with Java 25.

- Paper 26.4 alpha build 58
- Purpur 26.4 build 2663
- Spigot and CraftBukkit 26.4 built with BuildTools #4671

Folia support currently covers Minecraft 26.2 and 26.3. Check that each optional integration also supports your server build before upgrading.

## Folia and CraftBukkit

**Since 1.0.5.0**, the universal JAR supports Folia 26.3 and CraftBukkit 26.3.
Scheduling and rich chat delivery are selected automatically; no extra scheduler
setting or chat library is needed. Optional plugins require their own compatible
server/Minecraft builds. Use `/claimadmin reload` for configuration changes.

When switching server software, back up the worlds and LandWard data and preserve
world UUIDs so existing claims stay associated with their worlds. Plugin support
does not automatically convert a different world-storage layout.

## Choosing a download

Since 1.0.2.1, GitHub, Modrinth and Hangar distribute compact universal builds
with matching release versions. LandWard uses the SQLite and MySQL drivers
supplied by the supported server software. No separate JDBC installation is
needed. Older
1.0.2.0 downloads retain their original packaging. Install only one LandWard JAR
at a time.

## Updating

Since 1.0.2.2: console and login notices explain that `/landward update`
requires `landward.admin` and downloads into `plugins/LandWard/updates/` without
replacing the active plugin. Verified downloads retain the original GitHub asset
filename. An identical verified existing download can be reused; a different
existing file is preserved and the download reports a failure.

Stop the server, back up `plugins/LandWard/`, then replace only the plugin JAR. Never delete the database during an update unless you intentionally want to remove every land.

When `/claim info` or `/landward info` shows **Outdated**, an administrator can click it or run `/claim update` or `/landward update`. LandWard downloads the verified JAR into `plugins/LandWard/updates/`; it does not replace the running plugin. Stop the server, replace the JAR with the downloaded file, then start the server normally.

**From 1.0.2.0:** info and update commands work even in worlds where claiming is disabled. They
check the latest official GitHub release instead of relying on the server's
startup result. The update click targets LandWard directly, so another plugin's
`/claim` command cannot intercept it. Downloads use the universal JAR and verify
its GitHub checksum; drafts and beta releases are not selected automatically.

From 1.0.2.0, when an update is available, the console shows the installed version, latest
version and download link. Operators and players with `landward.pladmin` receive
the same information when joining, unless login notices are disabled in
[Configuration](Configuration). `landward.admin` is still required to download
an update through a command.

---

Next: [Configuration](Configuration) · [Claim Management](Claim-Management) · [FAQ: Installation and startup](FAQ-and-Troubleshooting#installation-and-startup)
