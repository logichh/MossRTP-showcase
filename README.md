# MossRTP

MossRTP gives players a clean way to leave spawn and start exploring without dropping them into lava, on the Nether roof or inside somebody else's town. The command is simple; most of the work happens behind it.

## What it does

- Searches configured radii for a safe destination instead of choosing blindly
- Supports multiple worlds with separate centers, limits, icons and permissions
- Offers both direct commands and a styled 9×3 world-selection menu
- Adds optional warmups, movement cancellation, cooldowns and a particle ring
- Can prevent teleports into Towny towns
- Handles Nether-specific hazards and unsafe standing blocks
- Keeps the GUI usable for Bedrock players by simplifying Java-style filler elements

Every world can be enabled independently and placed in its own menu slot. Staff can tune search attempts, display names and access rules, then reload the plugin without restarting the server. Player-facing messages and action bars make it clear when a teleport is warming up, cancelled or cooling down.

## Source availability

MossRTP is used on a private server network. This repository is a showcase for the project; its source code and production world configuration are not public.
