<img alt="WAFFLE CORE" src="https://github.com/user-attachments/assets/1390ac00-d3c9-47db-8a82-b177f4e18ea1" />

This page is an in depth documentation of all permissions & commands.

## Commands Table

<table>
  <tr>
    <th>Name</th>
    <th>Description</th>
    <th>Usage</th>
  </tr>
  <tr>
    <td>setblock</td>
    <td>Sets a block at the player's location</td>
    <td><code>/setblock {x} {y} {z} {block_id}</code></td>
  </tr>
  <tr>
    <td>servers</td>
    <td>Shows a list of available servers</td>
    <td><code>/servers</code></td>
  </tr>
  <tr>
    <td>fastmsg</td>
    <td>Sends a predefined broadcast message</td>
    <td><code>/fastmsg {template}</code></td>
  </tr>
  <tr>
    <td>clearchat</td>
    <td>Clear your chat</td>
    <td><code>/clearchat</code></td>
  </tr>
  <tr>
    <td>info</td>
    <td>Shows player and server information</td>
    <td><code>/info {player|playerpp|server}</code></td>
  </tr>
  <tr>
    <td>redeem</td>
    <td>Redeem code for rewards</td>
    <td><code>/redeem {redeem_code}</code></td>
  </tr>
</table>

## Permissions

- `waffle.*`
    - Root permission
- `waffle.{command_name}`
    - Permission for commands
- `waffle.{command_name}.{subcommand_name`
    - Permission for subcommands
