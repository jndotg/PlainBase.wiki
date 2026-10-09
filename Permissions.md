# Permissions

Permission defaults are declared by PlainBase and vary by command. Player commands such as `/spawn`, teleport requests, `/rtp`, `/menu open`, and most `/team` actions default to everyone. Staff commands generally default to OP.

## Management

| Permission | Access |
| --- | --- |
| `plainbase.admin` | Required for `/plainbase reload`, `/plainbase toggle`, and `/plainbase update`. Also acts as a bypass in several module commands. |

## Module admin permissions

These permissions default to OP. They grant their related commands where the command implementation checks them:

- `plainbase.spawn.admin`
- `plainbase.teleport.admin`
- `plainbase.teleport.tpa.admin`
- `plainbase.teleport.rtp.admin`
- `plainbase.vanish.admin`
- `plainbase.menu.admin`
- `plainbase.moderation.admin`
- `plainbase.team.admin`

`plainbase.team.admin` also acts as team admin for every configured team. TPA and RTP admin permissions cover their respective parts of the Teleport module.

## Individual permissions

| Module | Permission nodes and defaults |
| --- | --- |
| Spawn | `plainbase.spawn.spawn` defaults to everyone. `plainbase.spawn.setspawn`, `.disablespawn`, `.setfirstspawn`, and `.disablefirstspawn` default to OP. |
| Teleport | `plainbase.teleport.tpa.tpa`, `.tpahere`, `.tpaccept`, `.tpdeny`, `.tpacancel`, `.tpauto`, and `plainbase.teleport.rtp.rtp` default to everyone. |
| Vanish | `plainbase.vanish.vanish`, `.vanish.other`, `.world`, `.all`, and `.see` default to OP. |
| Menu | `plainbase.menu.open` and `.list` default to everyone. `plainbase.menu.new` and `.delete` default to OP. |
| Moderation | `plainbase.moderation.ban`, `.tempban`, `.unban`, `.kick`, `.banlist`, `.baninfo`, `.banip`, `.unbanip`, and `.notify` default to OP. `.exempt` defaults to nobody. |
| Team | `plainbase.team.invite`, `.add`, `.kick`, `.setrole`, `.request`, `.accept`, `.deny`, `.reject`, `.leave`, `.list`, `.info`, `.invites`, and `.requests` default to everyone. Administrative actions still require team-admin status. |

Join Items and Messages do not register commands and have no module-specific permissions.

With LuckPerms, you can grant a permission like this:

```text
/lp group default permission set plainbase.teleport.tpa.tpa true
```

Module and command configuration toggles can still disable a command even when the sender has its permission. See each module page for details.
