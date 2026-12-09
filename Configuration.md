# Configuration

**LandWard 1.0.3.0** adds `player-claims.environment`,
`admin-claims.environment`, `teleportation.warps.base-limit`,
`teleportation.warp-delay-seconds` and `teleportation.admin-warp-delay-seconds`.
These environment sections define defaults for new lands, not global overrides.
See [Protection and Warps](Protection-and-Warps) for all settings and upgrade behavior.

`plugins/LandWard/config.yml` contains all LandWard settings. Each setting has an English explanation in the file itself.

`plugin-version` at the top is informational only. LandWard sets it to the
installed JAR version automatically; do not edit it.

> **Safe updates:** Your changed values are kept when LandWard updates. New settings are added automatically; check the file after a major update.

From 1.0.6.2, an invalid `config.yml` is left in place. If a live reload
fails, LandWard keeps the running settings. Check the console, correct the YAML
and try `/claimadmin reload` again.

## Language and storage

```yaml
language:
  default: en_US
  use-client-locale: true

storage:
  type: sqlite
```

Language packs live in `plugins/LandWard/lang/`. LandWard includes English,
Dutch, German, French, Spanish and several other common languages. With
`use-client-locale: true`, players see a matching installed language when
available; otherwise LandWard uses the `default` language above.

See [Storage](Storage) before changing the backend.

## Claims and worlds

```yaml
claims:
  require-adjacent-chunks: true
  maximum-chunks-per-land: 25 # -1 means unlimited
  # LandWard is active everywhere except worlds listed here.
  disabled-worlds:
    - myworld
```

LandWard is active in every world by default. List only worlds where it should
be off, such as creative or minigame worlds. `myworld` is only an example; you
can remove it.

From **1.0.6.2**, the world switch also pauses personal block protection.
Re-enabling a world restores its valid stored locks.

Each player can own one land and belong to multiple other lands.
The legacy `claims.maximum-lands-per-player` entry does not change this limit.

## Payments and rename cost

```yaml
payments:
  mode: free # free, experience or vault
  experience-points-per-chunk: 150
  vault-money-per-chunk: 100.0

rename:
  experience-level-cost: 0

teleportation:
  player-land-delay-seconds: 2
```

- `free` charges nothing.
- `experience` charges total experience points for each newly claimed chunk.
- `vault` uses Vault’s active economy provider, such as EssentialsX Economy.
- `experience-level-cost: 0` keeps renaming free; a positive value charges that many XP levels after a successful anvil confirmation.
- `player-land-delay-seconds` is the wait before an owner teleports to the first
  claimed chunk from the land menu. Set it to `0` for an immediate teleport.

## Player-claim member defaults

```yaml
player-claims:
  member-rights:
    build: true
    containers: true
    entities: true
```

These values are copied to a player land when it is created. The owner can
change the land's defaults in **Settings** and can then customise build,
container and protected-entity access for any individual member. Existing lands
and members keep their saved choices when this section changes. Changing a
land's default affects members added afterwards and never replaces an existing
member's individual choice.

## Admin claims

```yaml
admin-claims:
  # Keep default-name: '' to use the name from the selected LandWard language.
  # To set a custom name, use for example: default-name: Spawn
  default-name: ''
  member-rights:
    build: true
    containers: true
    entities: true
  protection:
    allow-build: false
    allow-entities: false
    allow-pvp: false
    allow-hostile-mob-kills: false
    allow-passive-mob-kills: true
    allow-containers: false
    allow-doors: false
    allow-interactions: false
    allow-hostile-mob-spawns: false
```

Admin claims are server-owned Safe Zones, for example at spawn. Starting in
1.0.7.0, **Admin claims** in ClaimAdmin lists each zone separately.
`default-name`, `member-rights`, `environment` and `protection` supply
defaults when a zone is created. Keep `default-name: ''` to show the translated
Safe Zone name. Change an existing zone's public rules, environment, name and
member rights through its management menu. During the upgrade LandWard keeps
existing zones and members and initializes each zone with the existing public
rules.

## Integrations and updates

The Minecraft 26.4 compatibility beta applies the **Mob block changes** rule
to block formation caused by mobs, including freezing where the server emits
the corresponding event.

See [Languages](Languages) for all available language codes, English defaults
and the language catalogs included in 1.0.4.0.

LandWard 1.0.4.0 adds `claims.map-navigation-limit: 30` for the maximum
chunk-map center offset per X/Z direction. 0 disables movement; values are
clamped to 0–1024. See [Moving the map](Claim-Management#moving-the-map-since-1040).

The remaining sections configure optional integrations, metrics and release
checks. Turning on a setting does not install another plugin; LandWard simply
uses that integration when the other plugin is installed.

See [Integrations](Integrations) for what each bridge does.

See [Anonymous metrics](Metrics) for collected fields and opt-out settings,
including the 1.0.4.0 feature-usage charts.

```yaml
updates:
  enabled: true
  # Login notices are available from LandWard 1.0.2.0.
  notify-on-join: true
  maximum-download-megabytes: 32
```

When an official release is newer, `/claim update` can download a verified JAR
to `plugins/LandWard/updates/`. It is deliberately staged only: Paper does not
provide a safe live replacement for a running plugin's classes, listeners,
integrations and open storage connections. Stop the server, replace the plugin
JAR with the staged file, then start the server normally.

From 1.0.2.0, with `notify-on-join: true`, operators and players with `landward.pladmin` see
a colored update summary after joining when a newer official release exists.
Set it to `false` to disable login notices while keeping update checks and the
console summary. Setting `enabled: false` disables release checks entirely.

---

Next: [Storage](Storage) · [Integrations](Integrations) · [Installation](Installation)
