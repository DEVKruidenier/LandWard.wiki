# Integrations

All integrations are optional. LandWard works normally when none are installed.

## WorldGuard

When WorldGuard is installed, LandWard refuses a claim that overlaps a protected WorldGuard region. This includes typical spawn regions. Configure this under `integrations.worldguard`.

## BlueMap and Dynmap

When BlueMap or Dynmap is installed, LandWard publishes claims in a dedicated, toggleable marker layer. The layer refreshes after a chunk is claimed or unclaimed.

## Plan

When [Plan](https://github.com/plan-player-analytics/plan) is installed and `integrations.plan.enabled` is `true`, LandWard adds read-only claim statistics to the Plan web panel.

- Per player: owns a land, owned chunks, and member lands.
- Per server: number of lands and claimed chunks.

No additional LandWard database table is created for this integration. Plan is a soft dependency, so LandWard starts normally without it.
