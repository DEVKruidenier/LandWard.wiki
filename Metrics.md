# Anonymous metrics

LandWard uses [bStats](https://bstats.org/plugin/bukkit/LandWard/35128) for
aggregated usage statistics. Standard charts include server/player counts,
plugin/server/Java versions, operating system, architecture and country-level
server location.

## Feature-usage charts (upcoming 1.0.4.0)

These additions are available in 1.0.4.0-beta1 development builds, not 1.0.3.0.

| Chart | Meaning |
|---|---|
| Storage backend | Active SQLite or MySQL/MariaDB storage; follows live migrations |
| Configured language | Supported `language.default` value; not each player's client language |
| Player lands | Number of player-owned lands, excluding Safe Zones |
| Claimed chunks | Total claimed chunks, including player lands and Safe Zones |
| Safe Zones | Number of server-owned lands, not their chunk count |
| Named land warps | Number of saved named destinations |
| Claim payment mode | Configured `free`, `experience` or `vault` mode |
| Integration availability | Enabled plugin and LandWard configuration, per supported integration |

Counts are reported only as **0, 1–10, 11–50, 51–100, 101–500 or 501+**.
No player identifiers, land/warp names, world names, coordinates, server
addresses, credentials or database connection details are included.

Integration availability covers WorldGuard, Vault, PlaceholderAPI, BlueMap,
squaremap, Pl3xMap and Plan. It is not an API health check: available plugins
may still have their own configuration or initialization errors. WorldGuard
is available when enabled because LandWard always respects its PvP rules;
the overlap-check switch only controls claim creation. Vault availability is
separate from the configured claim payment mode and does not assert that an
economy provider is registered.

LandWard refreshes a small in-memory snapshot once per minute on the server
thread. Metrics submissions read this snapshot without querying the database.

## Opting out

Set `metrics.enabled: false` in `plugins/LandWard/config.yml`, then run
`/claimadmin reload` or restart. From 1.0.4.0, reload applies the metrics switch
immediately and stops the previous metrics session and snapshot task.

The global `enabled: false` setting in `plugins/bStats/config.yml` is also
respected. Restart or reload LandWard after changing it. LandWard never
overrides the global setting. Existing standard charts remain available.
