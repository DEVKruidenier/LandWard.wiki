# Permissions

**LandWard 1.0.3.0** adds named warp limits: positive explicit numeric nodes such
as `landward.warps.5` grant that limit; the highest numeric node wins. Without one,
the configured base limit applies. Explicit `landward.warps.unlimited` grants no
limit and is false by default, including for operators. Owners manage warps;
members may travel; `landward.admin` enables travel through ClaimAdmin. See
[Protection and Warps](Protection-and-Warps).

| Permission | Default | Purpose |
| --- | --- | --- |
| `landward.use` | Everyone | Use `/claim`, `/land` and `/landward`. |
| `landward.admin` | Operators | Use ClaimAdmin, reload and release staging. |
| `landward.pladmin` | Operators | From 1.0.2.0: receive update notifications when joining. This does not grant download or claim-administration access. |
| `landward.bypass` | Operators | Allows `/claim bypass`; it does **not** bypass claims until the holder deliberately enables it. |
| `landward.dbadmin` | Operators | Use storage migration and storage maintenance. |

## The admin bypass

`landward.bypass` is permission to *toggle* the bypass, not a permanent bypass. An operator must run `/claim bypass` and receives clear feedback when it is enabled or disabled. The state resets when that player leaves the server, preventing accidental edits in another player’s land.

From 1.0.6.2-beta1, permission removal also ends the active bypass. Enable it
again explicitly after permission is restored.

## Land membership

Land membership is not a Bukkit permission. The configuration supplies the
initial build, container and protected-entity rights for new lands. In the
land's **Settings** menu, the owner can change those defaults and can select a
member to set those three rights for that person individually. An individual
member choice takes priority over the land default. Changing the default affects
future members only; it does not silently replace existing individual choices.

- build and block breaking/placing;
- containers;
- protected entities;

Doors, interaction blocks, hostile/passive mob rules, hostile spawning and PvP
between members are settings for the whole player land. PvP always remains
subject to the world's PvP setting and WorldGuard's effective region flags.
When either prohibits PvP at your location, the menu cannot enable it, including
for operators. Safe Zone administrators have the same
per-member build, container and entity controls in ClaimAdmin.

Land owners retain ordinary land rights. A member's personal lock has its own
access rules. The land owner can manage or remove locks if authorized, and
`block-protection.land-owner-bypass` controls direct access to other members'
private locks. Sharing a lock grants personal authorization only. The underlying
container or door permission and external protection rules still apply.
Members can belong to multiple lands and own their own land.
See [Personal Block Protection](Block-Protection).

---

Next: [Claim Management](Claim-Management) · [Commands](Commands) · [FAQ: Members and permissions](FAQ-and-Troubleshooting#members-and-permissions)
