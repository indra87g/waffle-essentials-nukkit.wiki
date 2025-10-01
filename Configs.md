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
    
fast_messages:
  example: "Lorem ipsum dolor sit amet"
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