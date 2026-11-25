# Personal Block Protection

**Development preview: 1.0.6.0-beta1.** This feature is not part of stable 1.0.5.0.
No additional protection plugin, command, sign or special item is required.

## Protecting a block

Open your land menu, choose **Block Protection → Protect Block**, then right-click
an eligible block inside that land. Sneak and left-click to cancel. Selection
expires after 60 seconds and is cleared on logout and configuration reload.

Choose **Private** to create a personal lock. **Shared** first creates a private
lock and then lets you grant access to selected members. Each member's head shows
their current access. An empty sharing list is private. You can manage existing
locks through **My Protected Blocks** without travelling to each block.

Members can protect blocks that LandWard recorded them placing. For older blocks
without a recorded placer, only the current land owner can create the first lock.
Even the land owner cannot claim another member's recorded placement. This avoids
letting members seize shared or pre-existing storage. LandWard does not scan old
worlds to guess block ownership.

## Supported blocks and access

- Normal and trapped chests, including double chests.
- Barrels and shulker boxes, including colored variants.
- Doors, trapdoors and fence gates supported by the server's material tags.

A double chest and a two-part door each have one logical lock. Access through
either half uses the same record. Remove the lock before breaking a protected
block or joining another chest to it. This also prevents breaking one half from
silently exposing the remaining half. A double chest counts as one lock toward
the configured limit.

The lock owner and explicitly shared eligible members may use a block only when
ordinary land rights and other applicable protections also permit it. Sharing
never grants container or interaction rights that the land denies. Lock ownership
uses UUIDs, so a username change does not change the owner.

## Land-owner and administrator management

**Manage All Protections** lists every lock in the selected player land and can
filter by owner. The land owner may remove a problematic lock after confirming
that normal land access will be restored. This does not change its personal
owner or silently edit another member's sharing list.

`land-owner-bypass: false` prevents the land owner from directly opening another
member's private storage. Administrative record management and direct access use
separate permissions:

| Permission | Default | Purpose |
| --- | --- | --- |
| `landward.protection.create` | Everyone | Create eligible personal locks in a player land you own or belong to. |
| `landward.protection.own` | Everyone | Manage locks owned by your UUID. |
| `landward.protection.manage` | Everyone | Manage lock records in a land you currently own. Does not grant inventory access. |
| `landward.admin.protection.manage` | Operators | Manage personal lock records through the land overview in ClaimAdmin. |
| `landward.admin.protection.bypass` | Operators | Bypass personal LandWard locks. Normal claim access and other plugins' restrictions still apply. |

The ordinary `/claim bypass` toggle does not itself bypass personal locks.
Server-owned Safe Zones do not support personal block locks.

## Leaving, removal and ownership changes

The member land menu provides **Leave land** when this feature is enabled. Its
confirmation shows the number of personal locks and warns that storage can become
accessible under ordinary land permissions. Leaving or being removed deletes
that member's locks and removes their entries from other sharing lists in the
same land. Offline members are handled by UUID. Physical blocks and contents are
preserved.

An ownership transfer does not transfer personal locks. The new owner receives
management rights immediately. The former owner retains locks only if they remain
a member; otherwise their locks and sharing entries are removed. Other eligible
members keep their locks. A transfer affecting personal locks requires confirmation.

Deleting a land deletes its lock, sharing and placement records. Unclaiming a
chunk removes the locks touching that chunk, including an entire double-chest
unit spanning a boundary. Reclaiming does not reactivate those locks. These
operations preserve blocks and contents.

## Automation and physical changes

Automation has no trustworthy player identity. Transfers into or out of protected
storage are therefore blocked, including hopper minecarts. Unrelated hoppers
continue working. Pistons, relevant dispenser actions, explosions, fire, fluid
replacement and entity block changes cannot move or destroy a locked unit.
Supporting blocks beneath protected doors are protected from destruction too.

Locked access blocks reject unattributed redstone, including power originating
from buttons, levers, pressure plates and observers. Authorized players operate
wooden access blocks normally; permitted right-clicks operate locked iron doors
directly. Existing event cancellations remain authoritative. This is access
control, not automatic closing after every use: players must close doors they open.

Block changes observed while protection is disabled invalidate destroyed/replaced
records without denying the underlying change. Chunk loading checks known
recorded locations rather than scanning world blocks. Administrative world edits
made outside Bukkit's events, especially replacing an identical material while
the server is offline, cannot be attributed reliably. Remove obsolete locks in
the management overview after such edits. No protection system can defend against
another plugin deliberately bypassing server events.

## Configuration and storage

```yaml
block-protection:
  enabled: true
  auto-protect: false
  max-blocks-per-player: -1
  land-owner-bypass: false
```

Fresh configurations enable the feature. Existing configuration files without
an explicit `block-protection.enabled` value are migrated with **false**, so an
update does not unexpectedly enable personal locks. Set it to true to opt in.
`auto-protect` locks eligible placements by players with creation permission;
otherwise they use the GUI. The maximum applies per player across all their
lands; `-1` is unlimited and `0` prevents creating new locks.

Use `/claimadmin reload` to apply settings; no restart is required. Disabling
hides the menus, prevents selection and edits, and stops all personal access and
automation denials. Existing claim rules continue operating. Stored lock data is
preserved, and known replacements/destruction and membership changes still clean
up the corresponding obsolete records. Placement ownership continues to be
recorded so enabling the feature does not let members seize new shared storage.
Re-enabling uses current membership and ownership, not cached former-owner rights.

SQLite, MySQL and MariaDB store locks, unit positions, sharing lists and placement
generations. LandWard migration verification and versioned backups include all
these records. An uncertain or failed write denies access to the affected
locations while the feature is enabled and logs diagnostics instead of silently
granting access. Investigate the server log before retrying or restarting.

When using an external lock plugin, disable LandWard's personal block protection
to let that plugin operate independently. LandWard never un-cancels another
plugin's event or grants bypass rights over WorldGuard, vanilla spawn protection
or Essentials AntiBuild.

### Recovering from storage failures

Failed ownership writes are recorded in `block-protection-quarantine.txt`, so a
restart does not discard their safety block. Do not delete this file to bypass a
warning. Repair the storage problem first and verify the physical blocks and
ownership. A confirmed administrative lock removal clears the corresponding
failure entries after its database transaction commits; an observed, successfully
saved replacement also clears its entries. Back up the full LandWard folder.

If the failure journal itself cannot be verified, personal block access in player
lands stays blocked. If storage cannot be loaded at startup while this feature is
enabled, LandWard keeps configured claim worlds temporarily read-only instead of
disabling protection and exposing unverifiable blocks. The console explains the
error. Repair storage and restart to return to normal operation. This emergency
state is distinct from intentionally setting `enabled: false`.
