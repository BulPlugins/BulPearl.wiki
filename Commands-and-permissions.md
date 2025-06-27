<img id="commands" src="https://img.shields.io/badge/Commands-3AB5B5?style=for-the-badge" alt="Commands" style="pointer-events: none;">

| Command                         | Description                                                       | Permission |
|---------------------------------|-------------------------------------------------------------------|----------------
| bulpearl craft | Open a inventory that allows the creation of a craft for EnderPearl            | bulpearl.admin |
| bulpearl reload | Reload the configuration file            | bulpearl.admin |

<img id="permissions" src="https://img.shields.io/badge/Permissions-3AB5B5?style=for-the-badge" alt="Permissions" style="pointer-events: none;">

|Permission | Description |
|----|----|
| bulpearl.bypass.death | Prevent the player from dying due to damage from EnderPearl |
| bulpearl.cd.X| Applies a cooldown based on permission. Replace X with a number (1 to 600) representing the cooldown duration in seconds |
| bulpearl.bypass.cd | Bypass the EnderPearl cooldown entirely |

⚠️ **WARNING**: If a player has multiple bulpearl.cd.X permissions (e.g., bulpearl.cd.5 and bulpearl.cd.10), the lowest value will be applied.
In this example, the player's cooldown will be 5 seconds, not 10.
