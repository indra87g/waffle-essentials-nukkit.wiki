<img alt="WAFFLE CORE" src="https://github.com/user-attachments/assets/1390ac00-d3c9-47db-8a82-b177f4e18ea1" />

This page contains examples of configuration files. 

## `config.yml`

Main configuration file

```yaml
commands:
  clearchat:
    description: "Clear your chat"
    enabled: true
  servers:
    description: "Shows a list of available servers."
    enabled: true
  setblock:
    description: "Sets a block at the player's location. Usage: /setblock <block_id>"
    enabled: true
  fastmsg:
    description: "Sends a predefined message. Usage: /fastmsg <message_key>"
    enabled: true
  info:
    description: "Shows your player information"
    enabled: true
  redeem:
    description: "Redeem a code for a reward"
    enabled: true
  wbuy:
    description: "Buy a command from the shop"
    enabled: true
  near:
    description: "Shows nearby players"
    enabled: true
    nearDetectionRadius: 100

fast_messages:
  contoh: "Lorem ipsum dolor sit amet"

near-no: "§cNo players found within %d blocks."
near-found: "§aPlayers within %d blocks:"
near-player: "§f%s (%d blocks)"
```

## `servers.yml`

Servers list for `/servers`

```yaml
servers:
  - name: "Lobby"
    address: "lobby.example.com"
    port: 19132
  - name: "Survival"
    address: "survival.example.com"
    port: 19133
  - name: "Creative"
    address: "creative.example.com"
    port: 19134
```

## `redeem_codes.yml`

A list of redeem codes for `/redeem`

```yaml
# Example 1: EconomyAPI money only
HY76-UJP0-FGH5U:
    type: 1 # EconomyAPI money
    money_value: 5000
    expired: 24 # 24 Hour
    quota: "1000" # Only 1000 players can redeem
    permission: "none" # All player can redeem

# Example 2: Items Only
R3D3-3M32-1T3M:
    type: 2 # Items
    item_id: 32
    item_value: 64 # 1 stack
    expired: 48 # 48 Hour
    quota: "infinite" # Infinite players can redeem
    permission: "netherite" # Only player with permission "netherite" can redeem

# Example 3: Effects Only
G1V3-M3PL-3FF3:
    type: 3 # Effects
    effect_name: "regeneration"
    effect_tier: 1 # Regeneration 1
    effect_time: "infinite" # For infinite time
    expired: 48
    quota: "1"
    permission: "none"

# Example 4: Multiple Rewards
MULT-1R3W-4RD5:
    type: 4 # All
    rewards:
        - money:
            value: 5000
        - item:
            id: 32
            value: 64
        - effect:
            name: "jump_boost"
            tier: 4
            time: "600"
    expired: 12
    permission: "vip"
```

## `wshop.yml`

A list of buyable things for `/wshop`

```yaml
wshop:
    command:
        mycommand:
            execute: "enchant %p silk_touch"
            price: 1500
```