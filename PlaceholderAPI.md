# PlaceholderAPI

PlaceholderAPI is optional. PlainBase registers its `plainbase` expansion when PlaceholderAPI is installed. Without it, PlainBase runs normally, but PlaceholderAPI tokens are unavailable.

PlainBase resolves PlaceholderAPI values only in text fields where the relevant module calls the PlaceholderAPI bridge. Menu titles, item names, lore, and messages support it. Check module details before assuming every text field supports external placeholders.

## PlainBase placeholders

| Placeholder | Result |
| --- | --- |
| `%plainbase_version%` | Installed PlainBase version |
| `%plainbase_vanished%` | `true` if the viewing player is vanished |
| `%plainbase_moderation_bancount%` | Player's recorded ban count |
| `%plainbase_moderation_kickcount%` | Player's recorded kick count |
| `%plainbase_moderation_banned%` | `true` if the player has an active ban |
| `%plainbase_spawn_enabled%` | Whether global spawn is enabled |
| `%plainbase_spawn_world%` | Configured global spawn world |
| `%plainbase_spawn_x%`, `%plainbase_spawn_y%`, `%plainbase_spawn_z%` | Configured global spawn coordinates |
| `%plainbase_firstspawn_enabled%` | Whether first-join spawn is enabled |
| `%plainbase_firstspawn_world%` | Configured first-join spawn world |
| `%plainbase_firstspawn_x%`, `%plainbase_firstspawn_y%`, `%plainbase_firstspawn_z%` | Configured first-join spawn coordinates |
| `%plainbase_teleport_tpa_autoaccept%` | Whether auto-accept is enabled for the viewing player |
| `%plainbase_joinitems_count%` | Number of configured item entries, including disabled entries |
| `%plainbase_vanish_cansee%` | Whether the viewing player has `plainbase.vanish.see` |
| `%plainbase_menu_count%` | Number of loaded menu entries |
| `%plainbase_team_names%` | Comma-separated team IDs for the viewing player |
| `%plainbase_team_count%` | Number of teams the viewing player belongs to |
| `%plainbase_team_primary%` | First team ID, or empty text |
| `%plainbase_team_pending_invites%` | Pending invite count for the viewing player |
| `%plainbase_teams_count%` | Number of configured teams |
| `%plainbase_team_role_<team>%` | `member`, `admin`, or `none` for that team |
| `%plainbase_team_members_<team>%` | Member count for the specified team |

Other PlaceholderAPI expansions can be used in PlainBase fields that resolve PlaceholderAPI values. See [Menu](Module-Menu) for supported fields.
