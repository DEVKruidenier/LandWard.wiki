# Integrations

All integrations are optional. LandWard works normally when none are installed.

## Vanilla spawn protection and EssentialsX

Download: [EssentialsX](https://essentialsx.net/downloads.html), including its
optional AntiBuild module.

LandWard can reserve the primary world's built-in `server.properties`
`spawn-protection` square, even when no protection plugin is installed. It can
be disabled here:

```yaml
integrations:
  vanilla-spawn-protection:
    enabled: true
```

EssentialsX AntiBuild and Protect are soft dependencies. They apply their global
build and interaction rules alongside LandWard; use WorldGuard for a shaped
spawn region. Vanilla spawn protection blocks **player claims** only; ClaimAdmin
Safe Zones deliberately bypass it so the spawn can be protected by LandWard.

## Economy: Vault

Download: [Vault](https://dev.bukkit.org/projects/vault) and an economy provider
such as [EssentialsX](https://essentialsx.net/downloads.html). LandWard uses
Vault only when claim payments are configured as money; it keeps working when
Vault or an economy provider is absent.

## WorldGuard

Download: [WorldGuard](https://enginehub.org/worldguard). WorldGuard requires
[WorldEdit](https://enginehub.org/worldedit).

When WorldGuard is installed, LandWard refuses a **player claim** that overlaps
a protected WorldGuard region. This includes typical spawn regions. ClaimAdmin
Safe Zones deliberately bypass this overlap check for server-owned areas.

WorldGuard's PvP rules still apply in both player lands and Safe Zones. If PvP
is denied by the world or by WorldGuard at your current location, the PvP button
shows **Unavailable** and cannot change the stored setting. The check includes
the global region and does not use an operator's personal WorldGuard bypass.
The configuration below controls claim-overlap checks; disabling those checks
does not disable WorldGuard's own protection.

```yaml
integrations:
  worldguard:
    enabled: true
    deny-any-overlap: true
```

## BlueMap, Squaremap and Pl3xMap

Downloads: [BlueMap](https://modrinth.com/plugin/bluemap),
[squaremap](https://modrinth.com/plugin/squaremap), and
[Pl3xMap](https://hangar.papermc.io/granny/Pl3xMap/).

Install the map plugin build that matches your server software. For example,
Paper-only BlueMap or squaremap JARs must not be installed on a Spigot server.
LandWard itself detects every map plugin at runtime and simply leaves that
integration inactive when it is not installed.

When BlueMap, Squaremap or Pl3xMap is installed, LandWard publishes claims in a dedicated, toggleable marker layer. The layer refreshes after a chunk is claimed, unclaimed or renamed.

```yaml
integrations:
  bluemap:
    enabled: true
  squaremap:
    enabled: true
  pl3xmap:
    enabled: true
```

Each map remains optional; LandWard never opens a web port. If you run more than
one map plugin, assign a separate web port in each map plugin's own configuration.
BlueMap may additionally require the server owner to accept its Mojang-resource
download before it can render maps.

![Actual BlueMap claim overlay: chunk boundaries follow exact 16×16 chunks.](images/codex-clipboard-9963635d-7113-4cf3-a038-4ecfbc94da43.png)

## Plan

Download: [Plan](https://github.com/plan-player-analytics/Plan/releases).

When [Plan](https://github.com/plan-player-analytics/plan) is installed and this setting is enabled, LandWard adds read-only claim statistics to the Plan web panel.

```yaml
integrations:
  plan:
    enabled: true
```

- Per player: owned land with claimed chunks, and lands where the player is a member.
- Per server: Player lands, Claimed chunks, Safe Zones, Safe Zone chunks, Unique land owners and Land memberships.

The statistics appear in Plan's standard **Plugins Overview** page. LandWard
does not add a duplicate navigation item or modify any Plan files.

Plan is optional. If Plan is not installed, LandWard simply starts without these statistics.

## PlaceholderAPI

Download: [PlaceholderAPI](https://placeholderapi.com/downloads/).

When PlaceholderAPI is installed, LandWard registers these placeholders:

| Placeholder | Returns |
| --- | --- |
| `%landward_land_name%` | The player's owned land name; since 1.0.2.2, configurable translated fallback when absent (empty by default). |
| `%landward_is_owner%` | `true` when the player owns a land; otherwise `false`. |
| `%landward_owned_chunks%` | Number of chunks in the player's owned land, or `0`. |
| `%landward_member_lands%` | Number of other lands the player belongs to. |
| `%landward_current_claim%` | Name of the land in the player's current chunk, including Safe Zones. Since 1.0.2.2: configurable translated fallback in wilderness, empty by default. |
| `%landward_current_owner%` | Owner name of the current chunk. Since 1.0.2.2: configurable translated fallback in wilderness (empty by default), or a translated Server label in Safe Zones. |
| `%landward_current_chunk_claimed%` | `true` when the player's current chunk is claimed; otherwise `false`. |

LandWard registers this expansion automatically. You do **not** download it from eCloud.

Since 1.0.2.2, configure optional labels with language keys. Keep the double quotes;
`""` means an empty value. To enable text, put the key inside those quotes:

```yaml
placeholders:
  unclaimed-land-name: "placeholders.unclaimed"
  no-land-name: "placeholders.no-land"
  unclaimed-owner-name: "placeholders.unclaimed"
  server-owner-name: "placeholders.server-owner"
```

The first three values default to `""`. Edit the matching entries in
`lang/<locale>.yml`: English defaults are Unclaimed, No land and Server;
Dutch defaults are Ongeclaimd, Geen land and Server. Text follows the requested
player's language; offline owner requests use `language.default`. Real land and
player names are unchanged. Numeric and boolean values are not translated.

## Combat taggers

LandWard always has its own short-lived PvP-hit tracker, so combat protection
works even when no combat plugin is installed. When PlaceholderAPI and a
supported combat tagger are present, LandWard also checks the configured
external placeholders. The default mappings are:

| Combat tagger | Placeholder | Tagged value |
| --- | --- | --- |
| [CombatLogX](https://www.spigotmc.org/resources/combatlogx.31689/) | `%combatlogx_in_combat%` | `true` |
| [DeluxeCombat](https://deluxecombat.com/wiki) | `%deluxecombat_in_combat%` | `true` |
| [PvPManager](https://github.com/ChanceSD/PvPManager) | `%pvpmanager_combat_timeleft%` | a number greater than `0` |
| [EternalCombat](https://hangar.papermc.io/EternalCodeTeam/EternalCombat/) | `%eternalcombat_opponent%` | a non-empty opponent name |

With the following settings, LandWard can let two tagged players continue an
existing fight in a Safe Zone. World and WorldGuard PvP rules still apply. Player
lands use their own PvP rules. A combat tag also blocks unclaiming and can block
warp travel. If a placeholder is unavailable, the internal PvP-hit tracker can
still detect a tag on its own.

```yaml
integrations:
  combat-tag:
    enabled: true
    claim-pvp-bypass: true
    block-claim-abandon: true
```

---

Next: [Configuration](Configuration) · [FAQ: Integrations](FAQ-and-Troubleshooting#integrations)
