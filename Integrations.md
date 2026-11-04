# Integrations

All integrations are optional. LandWard works normally when none are installed.

## Vanilla spawn protection and EssentialsX

LandWard can reserve the primary world's built-in `server.properties`
`spawn-protection` square, even when no protection plugin is installed. It can
be disabled with `integrations.vanilla-spawn-protection.enabled`.

EssentialsX AntiBuild and Protect are soft dependencies. They apply their global
build and interaction rules alongside LandWard; use WorldGuard for a shaped
spawn region.

## WorldGuard

When WorldGuard is installed, LandWard refuses a claim that overlaps a protected WorldGuard region. This includes typical spawn regions. Configure this under `integrations.worldguard`.

## BlueMap, Dynmap, Squaremap and Pl3xMap

When BlueMap, Dynmap, Squaremap or Pl3xMap is installed, LandWard publishes claims in a dedicated, toggleable marker layer. The layer refreshes after a chunk is claimed, unclaimed or renamed.

## Plan

When [Plan](https://github.com/plan-player-analytics/plan) is installed and `integrations.plan.enabled` is `true`, LandWard adds read-only claim statistics to the Plan web panel.

- Per player: owns a land, owned chunks, and member lands.
- Per server: number of lands and claimed chunks.

No additional LandWard database table is created for this integration. Plan is a soft dependency, so LandWard starts normally without it.

## PlaceholderAPI

When PlaceholderAPI is installed, LandWard registers `%landward_...%` placeholders:
`land_name`, `is_owner`, `owned_chunks`, `member_lands`, `current_claim`,
`current_owner` and `current_chunk_claimed`.
