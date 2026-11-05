# Configuration

`plugins/LandWard/config.yml` controls the installed server.

## Updating safely

LandWard never overwrites an existing value in `config.yml`. On startup after an
update, it automatically adds only newly introduced configuration keys with their
default values. Database credentials, payment settings, world lists and all other
administrator changes remain untouched.

## Language and storage

`language.default` selects the fallback language. With `language.use-client-locale: true`, a player's Minecraft locale is used when a bundled translation is available. `storage.type` is `sqlite` by default; set it to `mysql` and fill in `storage.mysql` to use MySQL/MariaDB.

## Claims

```yaml
claims:
  require-adjacent-chunks: true
  maximum-lands-per-player: 1
  maximum-chunks-per-land: 25 # -1 means unlimited
  # Example world: LandWard is disabled in this world until you remove it from this list.
  disabled-worlds:
    - myworld
```

LandWard is active in every world except those explicitly listed under `disabled-worlds`. Fresh configurations include `myworld` as a harmless example: remove or replace it with worlds where claims should stay disabled. These lists scope claims, protection and map markers.

## Admin claims

```yaml
admin-claims:
  default-name: "" # empty uses the selected language: Safe Zone / Veilige Zone
  protection:
    allow-pvp: false
    allow-hostile-mob-kills: false
    allow-passive-mob-kills: true
    allow-containers: false
    allow-doors: false
    allow-interactions: false
    allow-hostile-mob-spawns: false
```

Admin claims are server-owned purple areas for spawn and other server facilities. They are created from the **Admin claims** map and may overlap WorldGuard and vanilla spawn protection. Trusted members added through Admin claim settings always have full access; the public settings can be changed from that GUI or in this configuration section.

## Payments

```yaml
payments:
  mode: free
  experience-points-per-chunk: 150
  vault-money-per-chunk: 100.0
```

`free` does not charge players. `experience` charges the configured number of total experience points for every new claimed chunk. `vault` charges the active Vault economy provider (such as EssentialsX Economy); LandWard refuses the claim when Vault or its economy provider is unavailable.

## Rename cost and integrations

`rename.experience-level-cost: 0` makes renaming free. Set a positive number to charge that many XP levels only after a successful native-anvil confirmation.

`integrations.vanilla-spawn-protection.enabled` rejects claims that overlap the
primary world's built-in `server.properties` `spawn-protection` square. Set it to
`false` only when that area should be claimable.

WorldGuard, BlueMap, Dynmap, Squaremap, Pl3xMap, PlaceholderAPI, Plan and combat-tag settings are in the `integrations` section. With `integrations.worldguard.deny-any-overlap: true`, LandWard refuses a chunk if it overlaps any WorldGuard region, including spawn regions. `integrations.plan.enabled: true` makes land statistics available in Plan's web panel when Plan is installed. An integration setting does not install the dependency; it only enables LandWard's integration when that plugin is present and supported.
