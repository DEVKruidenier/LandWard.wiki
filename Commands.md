# Commands

The main command is `/claim`. `/land` and `/landward` are equivalent aliases, so
servers can use the name their players find most natural.

| Command | Description |
| --- | --- |
| `/claim` | Open the LandWard management GUI. Players without a land see the create-land flow. |
| `/claim help` | Show command help. |
| `/claim menu` | Open the land-management GUI. |
| `/claimadmin` | Open administration: claim moderation and active-world controls. Requires `landward.admin`. |

Only the land owner can add members, remove members, rename the land or change rights. Members may belong to multiple lands. The management GUI provides a name-tag action that opens Minecraft's native anvil input; confirm the name by clicking its output slot. A shown vanilla cost label does not deduct XP when `rename.experience-level-cost` is `0`. Legacy typed mutation subcommands redirect to the GUI so every action follows the same confirmation and permission flow.
