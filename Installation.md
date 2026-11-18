# Installation

Supported servers: **Paper 26.2/26.3 and Spigot 26.2/26.3**, with Java 25.

1. Download the latest `LandWard-<version>.jar` from [GitHub Releases](https://github.com/DEVKruidenier/LandWard/releases/latest) or Modrinth.
2. Stop the Paper or Spigot server.
3. Put the JAR in `plugins/`.
4. Start the server once. LandWard creates its configuration and, by default, an SQLite database.
5. If needed, change the language or claim limits and run `/claimadmin reload`.
   To change the database backend, follow [Storage](Storage).

At startup, the LandWard banner shows the active storage type and the number of loaded claims. If the database cannot be reached, check the server log before changing any data files.

## Folia and CraftBukkit development builds

**From 1.0.5.0-beta1 (development build, not a stable release):** the universal
JAR includes Folia 26.3 scheduling support. Install on a separate test server
with Java 25. The stable 1.0.4.1 release does not support Folia. Scheduling is
selected automatically; no extra scheduler configuration or runtime libraries
are needed. Optional map, economy and other plugins need their own compatible
Folia/Minecraft builds. Use `/claimadmin reload` for configuration changes.

**From 1.0.5.0-beta2 (development build):** the same JAR also supports CraftBukkit
26.3, including clickable chat links and actionbar notifications. No separate chat
plugin is required. Install only matching third-party plugin builds; a Paper-only
map plugin does not become CraftBukkit-compatible when LandWard is updated.

## Velocity proxy

Tested combination: **Velocity 4.3.1 build 45**, **Paper 26.2 backend**, modern
player-information forwarding. A player test confirmed this setup works.
Install LandWard only on the Paper backend, not in the proxy's `plugins/` folder.
Configure matching modern forwarding on Velocity and Paper; see the
[Velocity forwarding guide](https://docs.papermc.io/velocity/player-information-forwarding/).
This confirms the tested combination, not every Velocity or backend version.

## Choosing a download

Since 1.0.2.1, GitHub, Modrinth and Hangar distribute the same compact universal
JAR. LandWard uses the SQLite and MySQL drivers supplied by supported Paper and
Spigot servers; no extra libraries or plugins need to be installed. Older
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

Next: [Configuration](Configuration) · [Claim Management](Claim-Management)
