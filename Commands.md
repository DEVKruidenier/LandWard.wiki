# Commands

The main command is `/claim`. `/land` and `/landward` are equivalent aliases, so
servers can use the name their players find most natural.

| Command | Description |
| --- | --- |
| `/claim` | Open the LandWard management GUI. Players without a land see the create-land flow. |
| `/claim help` | Show command help. |
| `/claim create <name>` | Legacy compatibility command: create the player's land and claim the current chunk. The GUI is recommended. |
| `/claim claim` | Legacy compatibility command: claim the current chunk. The chunk map is recommended. |
| `/claim unclaim` | Legacy compatibility command: release the current chunk. The GUI includes a confirmation screen. |
| `/claim info` | Show information about the current chunk. |
| `/claim list` | Open the nearby chunk map. Free chunks can be claimed by clicking them. |
| `/claim menu` | Open the land-management GUI. |
| `/claim rename <name>` | Legacy compatibility command: rename the owner's land. Use the name tag in management instead. |
| `/claim add <player>` | Add an online player as a member. |
| `/claim remove <player>` | Remove an online member. |
| `/claim rights <player> <build|containers|entities> <on|off>` | Change one member permission. |

Only the land owner can add members, remove members, rename the land or change rights. Members may belong to multiple lands. The management GUI provides a name-tag action that opens Minecraft's native anvil input; confirm the name by clicking its output slot. A shown vanilla cost label does not deduct XP when `rename.experience-level-cost` is `0`.
