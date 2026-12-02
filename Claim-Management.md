# Claim Management

**LandWard 1.0.3.0** adds settings categories for Access & members, Environment &
damage and named Warps. See [Protection and Warps](Protection-and-Warps) for the
new controls, safe migration defaults and teleport requirements. The existing
nine access controls keep their ordering in their own submenu.

LandWard is intentionally built around the Minecraft inventory GUI. There are no golden shovels, selection wands or claim-shop steps.

Menus use a compact layout with gray glass in unused slots. Settings follow the fixed order described below. Back navigation is at the bottom-left; the close button is at the bottom-right. The ordinary chunk map initially places the current-chunk compass at slot 22 and uses its bottom-left arrow to return.

The bottom row contains navigation, including on chunk maps. Access settings place member management in the center of that row. The player and admin main menus put their hopper delete button in the bottom center. A barrier closes the menu. Lists remember your page when returning from management and move back to the last valid page if the final entry is removed.

From **1.0.6.3-beta1**, choose **Rename land** (the name tag) in the middle row of your own land's main menu, next to **Block Protection** when that button is available. The back arrow is available in submenus. In earlier versions, use **Settings → Access and members → Rename land**.

Lists of worlds, lands and members resize to their contents. Larger lists have red glass for the previous page and blue glass for the next page in the bottom row. The arrow is the back button.

Functional icons sit directly next to one another in centered rows; back and close remain at the bottom corners. Chunk maps retain their spatial grid.

The information book in your land's main menu is centered above the action buttons and only shows land details.

In ClaimAdmin, Player Claims, Safe Zones and Settings sit together at the top center. The middle row is empty. The bottom center groups Worlds, Delete and Reload in that order.

From **1.0.6.3-beta2**, the ClaimAdmin main menu has a close button. The back arrow is available in its submenus.

Player-land and Safe Zone settings occupy the top row in this order: PvP, building, containers, doors, signs and interactions, entity interactions, passive mobs, hostile mobs, and hostile mob spawning. One empty gray-glass row separates these controls from member management in the bottom row.

Hover over a button to read what it does before clicking. Settings explain their
effect, with scope information for individual members and public Safe Zone access
where relevant. Entity tooltips cover animals, vehicles, armor stands, frames,
paintings and spawn eggs; separate PvP and mob rules still apply. Navigation,
page controls, land selection and anvil confirmation also show localized hints.
Server owners can edit these texts in each language's YAML file; updates add
missing keys without replacing custom wording.

If the current world or WorldGuard regions at your location disable PvP, the PvP button shows **Unavailable** and explains
why. Clicking it does not change the stored land or Safe Zone PvP setting. The
world's and WorldGuard's rules take priority, even when a land's own PvP switch is enabled.
WorldGuard's effective region flags (including the global region) are checked for
the current location without applying an operator's personal protection bypass.

## Create your first land

1. Run `/claim`.
2. Select **Create land**.
3. Enter a name in the native anvil window and click the output slot.
4. Open **Chunk map**. The compass marks your current chunk; click an available grey chunk next to your land to claim it.

Once your land exists, `/claim` opens its main menu. The clip walks through
the available buttons and opens **Land settings**.

![Exploring the land menu and opening Land settings after creating a land.](images/gui-showcase/1.0.6.0-beta9/landward-main-menu.gif)

## Understanding the chunk map

| Tile state | Meaning |
| --- | --- |
| Compass | Your current chunk; the map is centred on this position. |
| Green | A chunk owned by your land. |
| Grey | An unclaimed chunk that may be eligible to claim. |
| Red | A chunk owned by another player. |
| Purple, blue, orange and other zone colors | A server-owned Safe Zone (admin claim). |

The tooltip shows the chunk coordinates and owner. By default, you can only
claim a chunk next to one you already own. Unclaiming always asks for
confirmation. Server owners can change this in [Configuration](Configuration).

The clip compares chunk tooltips and pans north, east, south and west to
return to the starting view.

![Moving the chunk map in all four directions.](images/gui-showcase/1.0.6.0-beta9/landward-chunk-map.gif)

### Moving the map (since 1.0.4.0)

Player maps, Safe Zone maps and selected player-land maps in ClaimAdmin have
four controls in the bottom row: **Left (west)**, **Up (north)**, **Down (south)**
and **Right (east)**. They move the view one chunk per click without moving or
teleporting you. The center information item shows the X/Z offset from where
you opened the map. Up/down change Z, not the world's vertical Y coordinate.
The bottom row contains no chunks: unused slots have silent, non-clickable black
glass panes, distinct from gray unclaimed chunks. Available movement controls
use cyan panes; the actual chunk grid remains in the five rows above.

By default the center can move 30 chunks in each direction from its fixed
opening position. Set `claims.map-navigation-limit` to adjust this (0 disables
movement; supported range 0–1024). The visible 9-by-5 grid extends another four
chunks along X and two along Z around the center. At the movement limit the
corresponding control is disabled. Closing and reopening the map starts a new
view from your current chunk, or the selected player land for a remote admin map.

Claiming, unclaiming and cancelling confirmation preserve the current view.
Clicks apply to the displayed chunk and world, with the normal ownership,
payment, adjacency, claim-limit and protection checks. Administrators retain
their existing moderation privileges. The compass only appears if your actual
chunk is visible; it never marks a remote center as your location. No chunk
generation or player teleport is needed to move this inventory view.

## Owner controls

Only an owner can:

- rename the land;
- teleport to the first claimed chunk from the menu;
- claim and unclaim chunks;
- permanently delete the complete land after an explicit confirmation;
- add or remove members;
- set the default rules for members;
- customise the rights of each individual member;
- open the land map and member management controls.

The owner teleport uses a configurable delay of two seconds by default. It is
always performed only to an active LandWard world.

## Member rights

When a player land is created, it receives the member-right defaults from the
server configuration. In **Settings**, its owner can change those defaults and
select any member to customise build access, containers and protected entities
for that person. The member-specific value takes priority over the land's
default. Changing the land default affects members added afterwards; it never
silently replaces a member's individual choice.

Since 1.0.2.1, a bug no longer blocks owners from using their own doors and
interaction blocks when member access is disabled.

Doors, interaction blocks, mob rules and PvP between members are land-wide
protection rules. They apply to every trusted member of that land. The world's
own PvP setting always remains the upper limit.

**Land settings** groups member access and land-wide environment rules into
two screens. The clip opens **Access and members**.

![Land settings categories for access and environment.](images/gui-showcase/1.0.6.0-beta9/landward-land-settings.gif)

**Access and members** shows the land's rules along the top row. The player-head
button opens the **Members** list.

![Exploring access rules and opening the Members list.](images/gui-showcase/1.0.6.0-beta9/landward-access-members.gif)

**Members** lists the people who have been added to the land. This test land
has no members, so the clip shows the empty list and the Back button.

![An empty Members list with its navigation controls.](images/gui-showcase/1.0.6.0-beta9/landward-member-management.gif)

## Administration and Safe Zones

ClaimAdmin keeps server-owned Safe Zones separate from player claims. Administrators can review player claims, manage Safe Zones and choose which worlds use LandWard.

Starting in 1.0.7.0-beta1, open **Admin claims** and choose **Create Safe Zone** while standing in an unclaimed chunk in a world managed by LandWard. The current chunk becomes the first chunk of the new zone. Select a zone from the list to open its map, settings and members or to rename, reset the name or remove the zone. The map adds free chunks to the selected zone and can remove its individual chunks. Removing the whole zone requires confirmation.

Each zone has a persistent number and map color. Its tooltip shows the name, number and chunk coordinates. **Restore default name** returns the selected zone to the translated Safe Zone name. Several zones can share that name and retain their own chunks, public rules and trusted members. Existing zones keep their stored name until an administrator renames or resets it.

Starting in 1.0.7.0-beta2, choose the **Teleport to claim** ender pearl in the selected zone's menu to travel to that zone. Opening its map keeps you at your current location.

Selecting a player land opens its full management menu. It includes
**Teleport to claim**, **Change owner**, **Statistics**, **Settings**, **Claim map**,
**Warps** and **Remove claim**. Use **Settings** to reach members and access rules.
Opening the map shows the selected land without moving
you. Only **Teleport to claim** teleports you. The compass marks your actual
chunk when it is visible; a remotely viewed map center is not your location.

**Administration** is the starting point for player claims, Safe Zones and
world settings. The clip explores the buttons and opens **Active worlds**.

![The Administration menu and its navigation buttons.](images/gui-showcase/1.0.6.0-beta9/landward-admin-main-menu.gif)

In **Player claims**, hover over a land to see its owner and chunk count.
Select the land to open its management menu.

![Opening a player claim from the ClaimAdmin list.](images/gui-showcase/1.0.6.0-beta9/landward-player-claims-page-1.gif)

The **Player claim** menu groups the controls for that land, including its
settings, map and warps. The red removal tooltip explains the confirmation.

![The controls for a selected player claim.](images/gui-showcase/1.0.6.0-beta9/landward-admin-player-claim.gif)

The **Safe Zone map** uses one color for each nearby zone, starting with purple,
blue and orange. The palette repeats after eight colors. The direction buttons
move the map view while you stay in place. The clip shows the earlier single-zone map.

![Navigating the Safe Zone map.](images/gui-showcase/1.0.6.0-beta9/landward-safe-zone-map.gif)

The **Active worlds** screen lets administrators enable or disable LandWard per
world. The clip shows the tooltips for enabled and disabled worlds.

![Reviewing which worlds have LandWard enabled.](images/gui-showcase/1.0.6.0-beta9/landward-active-worlds.gif)

Safe Zone settings control public PvP, mob rules, building, entity interactions,
containers, doors and signs. Public building and entity interactions are disabled
by default; their config settings are:

```yaml
admin-claims:
  protection:
    allow-build: false
    allow-entities: false
```

In 1.0.6.2 and later, Safe Zone entity interaction rights do not override
the separate PvP or mob-killing switches.
Safe Zone members start with the configured member-right defaults described in
[Configuration](Configuration). Administrators can customise build, container and protected-entity
access for each member separately.

The **Admin claim settings** clip shows the public access rules and the
buttons for managing trusted Safe Zone members.

![Exploring the controls for public Safe Zone access in Admin claim settings.](images/gui-showcase/1.0.6.0-beta9/landward-admin-settings.gif)

## Members who own a land too

A player may be a member of multiple other lands *and* own one separate land. `/claim` continues to show their create/owned-land flow while providing a read-only **Member lands** overview for lands that they do not own. It deliberately does not include the claim map or owner settings.

If you already own a land, open `/claim` and choose the **Member lands** book in your own land's main menu (available from `1.0.6.1`). If you belong to one other land, its overview opens directly. If you belong to several, select the land from the list.

## Entry and protection feedback

Players receive a concise localized notice when entering a claimed area. Protection feedback explains why an action is blocked. Operators who have `landward.bypass` must deliberately enable it with `/claim bypass`; it switches off automatically when they leave.

---

Next: [Commands](Commands) · [Permissions](Permissions) · [FAQ: Claims and land management](FAQ-and-Troubleshooting#claims-and-land-management)
