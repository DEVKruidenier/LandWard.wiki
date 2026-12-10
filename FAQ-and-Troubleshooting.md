# FAQ & Troubleshooting

Start with the message you see in Minecraft or in the server log. Players can use the in-game checks below. Steps marked **Administrator** require access to server settings, logs or admin commands.

- [Installation and startup](#installation-and-startup)
- [Claims and land management](#claims-and-land-management)
- [Members and permissions](#members-and-permissions)
- [GUI problems](#gui-problems)
- [Worlds and protection](#worlds-and-protection)
- [Database and persistence](#database-and-persistence)
- [Integrations](#integrations)
- [Updates](#updates)
- [Personal Block Protection](#personal-block-protection)

## Installation and startup

### Why is LandWard missing after startup?

**Administrator:** Put the universal `LandWard-<version>.jar` in the Minecraft backend's `plugins/` folder and keep only one LandWard JAR there. Start the server and look for the LandWard startup banner in `logs/latest.log`. If you use Velocity, install the JAR on the backend connected to the proxy. The [Installation guide](Installation) lists supported platforms and the correct download.

### What do unsupported server version and Java errors mean?

**Administrator:** Compare your exact server software and Minecraft version against [Installation](Installation) and the release notes for the JAR you installed. An `Unsupported API version` error means you should check the server and plugin versions. A Java class-version error usually means the startup process uses an older Java runtime. LandWard's supported installation requires Java 25. Check the Java version reported in the startup log, or run `java -version` with the executable used by your startup script or hosting panel.

### What should I collect when startup prints an exception?

**Administrator:** In `logs/latest.log`, find the first LandWard load error and its `Caused by` lines. A warning further down may be a consequence. Record the LandWard version, server software and build, Java version, storage type, relevant plugin versions and steps to reproduce. For YAML errors, check the indicated line and indentation against [Configuration](Configuration). For JDBC or connection errors, use [Database and persistence](#database-and-persistence). Remove credentials and connection secrets before including an excerpt in an [issue report](https://github.com/DEVKruidenier/LandWard/issues).

## Claims and land management

### Why can't I create a land here?

Open `/claim`, choose **Create land**, enter a unique name of 3–24 characters and click the anvil output. The starting chunk must be available in an enabled world. Check the message for an existing land, a duplicate name, a Safe Zone, spawn or WorldGuard protection, or a payment failure. If you already own a land, open its map to expand it. See [Claim Management](Claim-Management) and [Worlds and protection](#worlds-and-protection).

### Why can't I claim a grey chunk?

Grey means unclaimed. It may still overlap server protection, exceed your limit, require a payment or be separated from your land. By default a new chunk must share an edge with an existing chunk of your land. Hover over the tile, check the coordinates and follow the denial message in chat. **Administrator:** The relevant limits and adjacency rule are in [Configuration](Configuration).

### What happens when I reach my claim limit?

Players can own one land and be members of several others. The chunk limit for a land is set by `claims.maximum-chunks-per-land`, which defaults to 25. Unclaim a chunk you no longer need or ask an administrator about the server's policy. **Administrator:** Review that key in the LandWard config and apply changes with `/claimadmin reload`. See [Configuration](Configuration).

### What if the chunk is already claimed?

Hover over the map tile to see its owner and coordinates. A chunk can belong to only one land or Safe Zone. Pick a different chunk or ask its owner to add you as a member. For a boundary dispute, contact an administrator and give them the world and chunk coordinates. See [the chunk map guide](Claim-Management#understanding-the-chunk-map).

### Why can't I rename my land?

Use **Rename land** from owner management. Enter a unique name of 3–24 characters and submit it through the anvil output. Names that differ only by case are already in use. Some servers charge XP levels for a rename via `rename.experience-level-cost`. If the name and balance are valid, check the [anvil troubleshooting steps](#why-wont-the-anvil-submit-my-text).

### Why can't I unclaim a chunk?

Open your own land map, verify the selected chunk and complete the confirmation. Members cannot unclaim an owner's chunks. A combat tag can temporarily prevent unclaiming. Unclaiming the last chunk removes the entire land, so read the confirmation before proceeding. **Administrator:** Use ClaimAdmin for moderation and consult [Protection and Warps](Protection-and-Warps) and [combat tagger settings](Integrations#combat-taggers).

## Members and permissions

### Why can't I add a member?

The land owner uses **Land settings → Access and members → Add member**. Ask the target player to join the same backend server and select their player head from the online list. Check whether they're already a member. See [Claim Management](Claim-Management#member-rights).

### What can an owner do that a member cannot?

The owner claims or unclaims chunks, renames or deletes the land and manages its members and rules. Members get access according to the land's rules and their assigned rights. A member can belong to several lands while owning a separate land. See [Permissions](Permissions#land-membership).

### Why can't a member build, open a chest or use a door?

The owner should select that player in **Members** and check their individual **Build** and **Containers** rights. Doors use the land-wide door rule in **Access and members**. Confirm the player is in the correct chunk. If the relevant LandWard right is already granted, an administrator should check server spawn protection or another protection plugin. See [Permissions](Permissions) and [Integrations](Integrations).

### Why didn't changing a default update existing members?

Land defaults are used when adding new members. Existing members keep their stored build, container and protected-entity rights. Edit the individual member to change those rights. Doors and interaction blocks have land-wide rules. See [Land membership](Permissions#land-membership).

## GUI problems

### Why does /claim open the wrong menu or no menu?

Try `/landward` from in-game. Another plugin may own `/claim`. If LandWard opens a welcome screen or member lands, check whether you own a land on this server. **Administrator:** Check that LandWard enabled successfully and that the player has `landward.use`. In a disabled world, try again from an active world. See [Commands](Commands).

### Why does a menu button do nothing?

Hover over the item for a status or disabled reason. The information book and decorative panes have no action. Some buttons require ownership or admin access, or become unavailable at the navigation limit. Close and reopen the menu if the land or your permissions changed while it was open. If an actionable button still fails, ask an administrator to check the log at the time of the click. See [Claim Management](Claim-Management).

### Why won't the anvil submit my text?

Type the requested name and click the output slot to confirm. For a land name, use 3–24 characters and check for a duplicate. Cancel and reopen the input from the menu if the screen got out of sync. **Administrator:** If no output can be clicked even with valid input, record the exact server build, client version, LandWard version and console error. The [Installation guide](Installation) lists supported server software.

### Why is a list empty or missing a next-page button?

A members list is empty if nobody has been added. Member lands and world-dependent entries reflect the selected land, account and world. When another page exists, red glass goes back and blue glass goes forward. The arrow returns to the previous menu. Chunk-map controls move the view across chunks rather than paging through a list. See [Claim Management](Claim-Management#moving-the-map-since-1040).

## Worlds and protection

### Why does LandWard say claiming is disabled in this world?

Move to a world where claims are enabled. **Administrator:** Check **Active worlds** in `/claimadmin` or `claims.disabled-worlds` in `plugins/LandWard/config.yml`. Reopen the map after you enable a world. `/landward info` and `/landward update` can still run in disabled claim worlds, subject to permission. See [Configuration](Configuration) and [Commands](Commands).

### Why can't I claim near spawn or inside a WorldGuard region?

One chunk can overlap protection even when your exact position looks free. Try a chunk fully outside spawn or the WorldGuard region. From LandWard 1.1.0.0, the spawn-protection message tells you to move farther from spawn and choose a chunk entirely outside the protected area. **Administrator:** Check `server.properties` and `integrations.vanilla-spawn-protection.enabled`, then inspect the effective WorldGuard region. LandWard can reserve the primary world's vanilla spawn area and refuse overlapping player claims. With `/claimadmin` and `landward.admin`, you can designate a server-owned Safe Zone inside vanilla spawn protection. See [spawn protection and WorldGuard](Integrations#vanilla-spawn-protection-and-essentialsx).

### Why is building blocked even though LandWard allows it?

LandWard permissions apply alongside vanilla spawn protection, WorldGuard and EssentialsX AntiBuild or Protect. **Administrator:** Reproduce with the affected non-operator account, identify which plugin or server setting denies the action and adjust only the intended permission or region. An operator's temporary `/claim bypass` can make their own results differ from a regular player's. See [Integrations](Integrations#vanilla-spawn-protection-and-essentialsx) and [Permissions](Permissions#the-admin-bypass).

### Why is PvP unavailable, or why can combat continue in a claim?

If the menu says **Unavailable**, the current world's PvP setting or an effective WorldGuard flag prevents it from being changed there. Ask an administrator to inspect those rules at the affected location. If two tagged combatants can still fight inside a normal player claim, check `integrations.combat-tag.claim-pvp-bypass`. It can allow an existing fight to continue until the tag expires, subject to world and WorldGuard restrictions. See [WorldGuard](Integrations#worldguard) and [Combat taggers](Integrations#combat-taggers).

### Why does a Safe Zone behave differently from a player land?

Safe Zone map entries show the zone's name and number. From 1.0.7.0 each zone has its own map color and access rules. **Administrator:** Open the selected zone in ClaimAdmin to check its public settings and the player's member rights. Safe Zones can be created over vanilla spawn protection or WorldGuard overlap restrictions for *claim creation*. WorldGuard's gameplay protections still apply. See [Claim Management](Claim-Management) and [Integrations](Integrations).

## Database and persistence

### What should I do if SQLite reports a lock, permission error or corruption?

**Administrator:** Check that one server process uses the database, its data directory is writable, and the disk has space. SQLite defaults to `plugins/LandWard/landward.db`. Before recovery work, stop the server and copy the complete LandWard data directory, including any SQLite sidecar files present. Keep the original and test a known-good backup on a separate copy of the server. See [Storage](Storage).

### How do I diagnose a MySQL or MariaDB connection failure?

**Administrator:** Verify the database service is reachable from the Minecraft host. Check `storage.mysql` for the host, port, database name, account and TLS settings, and make sure the account can create and modify LandWard tables in that database. Run `/claimadmin storage status mysql` from an authorized account. Use the SQLState or vendor code in the server log to distinguish connection, authentication and schema errors. See [MySQL storage](Storage#mysql).

### Why are claims missing after a restart or world move?

**Administrator:** Check the startup banner for the active storage type and loaded claim count. Verify you're using the original server data folder, SQLite file or SQL schema. Then check the world: claims use the world's UUID, so a replacement or newly generated world with the same name may not match. Preserve the data before changing config or restoring a world. See [Installation](Installation) and [Storage](Storage).

### What should I do when migration reports failure or a non-empty target?

**Administrator:** Leave the active backend configured. Inspect the phase and differing record in the log, and run `/claimadmin storage status mysql` or `/claimadmin storage status sqlite` for the target. LandWard will reuse a previously imported copy only when every record matches, so matching counts alone are insufficient. Back up both sides and follow the step-by-step [migration and troubleshooting guide](Storage#migration-troubleshooting-since-1041). In-game, these commands require `landward.admin` and `landward.dbadmin`.

### What should I back up before recovery or upgrading?

**Administrator:** Stop the server for a consistent local copy of `plugins/LandWard/` and the worlds. For MySQL/MariaDB, also create a database backup of the LandWard schema with your database tools. Keep the matching config and server version with your backup, and test restoration separately before replacing live data. LandWard's migration backups complement regular server backups. See [Storage](Storage) and [Updating](Installation#updating).

## Integrations

### Why does Vault economy say it is unavailable?

**Administrator:** `payments.mode: vault` needs Vault and an enabled economy provider registered with it. Verify both compatible plugins started successfully and that the player can cover the configured cost. The other supported payment modes are `free` and `experience`. See [Vault economy](Integrations#economy-vault) and [Configuration](Configuration).

### Why does a LandWard placeholder show blank or stay as literal text?

A blank `%landward_current_claim%` in wilderness can be the configured default. Test it in a known claimed chunk. **Administrator:** For literal `%landward_…%` text, check that the displaying plugin supports PlaceholderAPI, `integrations.placeholderapi.enabled` is enabled and PlaceholderAPI loaded. LandWard registers its expansion itself. Use `placeholders.unclaimed-land-name` if you want a translated wilderness label. See [PlaceholderAPI](Integrations#placeholderapi).

### Why are claims missing from BlueMap, squaremap or Pl3xMap?

**Administrator:** Check that the map renders its world and that its LandWard marker layer is visible. Use a map plugin build compatible with your server. Check the matching `integrations.bluemap.enabled`, `integrations.squaremap.enabled` or `integrations.pl3xmap.enabled` setting and reload LandWard. BlueMap's resource setup and each web map's port are managed by the map plugin. See [Map integrations](Integrations#bluemap-squaremap-and-pl3xmap).

### Where are the LandWard statistics in Plan?

Look under Plan's **Plugins Overview** after both plugins have enabled successfully. **Administrator:** Check `integrations.plan.enabled`, the Plan startup log and compatibility with your server. Plan has its own configuration and web interface. See [Plan](Integrations#plan).

### Why are bStats charts empty or missing?

**Administrator:** Check `metrics.enabled` in LandWard and the global `enabled` setting in `plugins/bStats/config.yml`. If both allow reporting, wait for submissions and aggregation. Custom charts also need a LandWard version that provides them. They show aggregate counts and categories. See [Anonymous metrics](Metrics).

### Can an optional integration stop working after a server upgrade?

Yes. An integration may require a different build for your server software or Minecraft version, or another dependency such as WorldEdit for WorldGuard. **Administrator:** Check the integration's startup messages and the provider's compatibility information. Confirm LandWard starts and test the integration separately. See [Integrations](Integrations).

## Updates

### How do I check which version is installed?

Use `/landward info` or check the LandWard startup banner. For available stable builds and their supported Minecraft versions, see [GitHub Releases](https://github.com/DEVKruidenier/LandWard/releases/latest). **Administrator:** If the in-game update check is unavailable, check `updates.enabled` and whether the Minecraft server can reach GitHub. See [Updating](Installation#updating).

### Where does /landward update put the JAR, and why is the running version unchanged?

**Administrator:** With `landward.admin`, `/landward update` downloads the latest verified stable asset to `plugins/LandWard/updates/`. The running JAR stays in service until you stop the server and replace it. Back up `plugins/LandWard/`, install the downloaded JAR in `plugins/` in place of the old one, start the server and confirm the version. An existing different file in the download location is preserved. See [Updating](Installation#updating).

### Why didn't the updater offer a beta or a newer release?

The update command uses the latest official stable GitHub release. Drafts and prereleases are excluded. **Administrator:** Check the release's supported platform, Minecraft and Java versions before installing its JAR. For beta testing, use a separate server and a copy of your worlds and LandWard data. See [Installation](Installation) and [GitHub Releases](https://github.com/DEVKruidenier/LandWard/releases).

## Personal Block Protection

These answers apply to installations that offer **Block Protection**. See the [Personal Block Protection guide](Block-Protection) for the full setup and supported blocks.

### Why is Block Protection missing, or why can't I select a block?

Check whether your installed version includes it and whether you're in a player land where you have permission to create a lock. **Administrator:** Check `block-protection.enabled` on a supported build. In **Protect Block**, right-click an eligible block in the selected land. Members need a recorded placement they own. Only the land owner may protect older blocks with no recorded placer. If selection expired or the chosen block was invalid, start it again. See [Protecting a block](Block-Protection#protecting-a-block).

### Why can't a shared member open a locked block, or why can't I break it?

Shared access and ordinary land rights both apply. Check the block's Shared access list and the member's underlying container or interaction rights. The personal owner can break their protected block where they have build rights. Both halves and the lock are removed when breaking a two-part door. If one half of a double chest survives, it keeps the lock. See [Supported blocks and access](Block-Protection#supported-blocks-and-access).

If you own or share a lock and lose the ordinary container or door right, ask
the land owner to check **Access and members**. Restoring the right applies
immediately. An administrator can also check WorldGuard, vanilla spawn protection
and other plugins for an additional denial.

### What happens when an administrator disables Block Protection?

Normal land and server protection stays active. Personal locks and sharing
remain saved for use when Block Protection is enabled again.

### Why does a hopper or a lever fail to operate a protected block?

A hopper draining private storage needs a recorded placement owned by the same player. Replace an older unrecorded hopper as its actual owner to establish ownership. A protected lever can operate a nearby protected door in the same land if both blocks have the same owner and the player may operate both. The lever must sit next to the door or reach it through its supporting block. See the [Personal Block Protection guide](Block-Protection) for the access and automation rules.
