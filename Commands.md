# Commands

The main command is `/claim`. `/land` and `/landward` are equivalent aliases, so
servers can use the name their players find most natural.

| Command | Description |
| --- | --- |
| `/claim` | Open the LandWard management GUI. Players without a land see the create-land flow. |
| `/claim help` | Show command help. |
| `/claim info` | Show the installed LandWard version and author. |
| `/claim menu` | Open the land-management GUI. |
| `/claim adminbypass` | Toggle the temporary admin protection bypass. Requires `landward.bypass`; it resets when the player leaves. |
| `/claim update` | Stage a checksum-verified official GitHub Release JAR for manual installation. Requires `landward.admin`. |
| `/claimadmin` | Open administration: separate player-claim moderation, admin claims and active-world controls. Requires `landward.admin`. |
| `/claimadmin reload` | Reload config, language files and map layers. Requires `landward.admin`. |
| `/claimadmin migrate <sqlite\|mysql> confirm` | Console-only migration to an empty configured target backend. Requires no online players and creates a verified full backup before setting the new backend for the next restart. |

Only the land owner can add members, remove members, rename the land or change rights. Members may belong to multiple lands. The management GUI provides a name-tag action that opens Minecraft's native anvil input; confirm the name by clicking its output slot. A shown vanilla cost label does not deduct XP when `rename.experience-level-cost` is `0`. Legacy typed mutation subcommands redirect to the GUI so every action follows the same confirmation and permission flow.

## Administrative claims

The **Admin claims** card is for server-owned protected areas such as spawn. Its map uses purple tiles. Clicking an unclaimed chunk creates or extends the server-owned administrative area, even when the chunk overlaps WorldGuard or vanilla spawn protection. The **Player claims** card can only review or remove player claims; the Admin claims card can only remove administrative claims.

Use **Admin claim settings** to manage its public access: PvP, hostile/passive mob kills, hostile mob spawning, containers, doors/trapdoors, and signs/buttons/levers. Trusted members added there always have full access.

The admin reload does not replace the active storage backend. Change `storage.type` or its database connection settings only while the server is stopped.
