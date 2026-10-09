# Configuration and versioning

PlainBase stores its main settings in `plugins/PlainBase/config.yml` and module settings in `plugins/PlainBase/modules/`. The main file controls which modules are active. Each module file contains that module's settings.

## Modules and files

The current main configuration lists `spawn`, `joinitems`, `messages`, `teleport`, `vanish`, `menu`, `moderation`, and `team`. All are set to `false` by default. A module file is created when its module is enabled and loaded.

Edit `modules.<name>` in `config.yml`, then run `/plainbase reload` or restart. `/plainbase toggle <module>` changes the value, saves the main config, and reloads modules. Both commands require `plainbase.admin`.

If a module key is missing, the code currently treats it as enabled. Keep the module list in the main config intact when editing it.

## Config version checks

The plugin compares `version` in `config.yml` and each loaded module file against values in the installed JAR. Current source values:

| File | Required version |
| --- | ---: |
| `config.yml` | 1.7 |
| `modules/spawn.yml` | 1.2 |
| `modules/joinitems.yml` | 1.2 |
| `modules/messages.yml` | 1.1 |
| `modules/teleport.yml` | 1.0 |
| `modules/vanish.yml` | 1.1 |
| `modules/menu.yml` | 1.1 |
| `modules/moderation.yml` | 2.0 |
| `modules/team.yml` | 1.2 |

At startup, the plugin logs a warning for a checked file whose version is lower than expected. A player with `plainbase.admin` also sees a warning on join. Disabled module configs are not checked until loaded.

A warning does not migrate or rewrite a file. Compare it with the default file for the installed release, copy custom values into the current structure, and update the version after checking the settings. The repository's `main` branch can be newer than the JAR installed on your server.

## Reloading

`/plainbase reload` stops active modules, reloads the main configuration, and loads modules whose main `modules` value is true. Use it after editing settings. Some commands also save runtime changes, such as spawn commands updating the spawn config.

## MiniMessage and placeholders

Configured text uses MiniMessage where supported by the module. Common tags include `<red>`, `<bold>`, and `<gradient:gold:yellow>text</gradient>`. PlainBase tokens such as `%player%` are replaced by the relevant module. PlaceholderAPI tokens are available only when PlaceholderAPI is installed and in fields that resolve them. See [PlaceholderAPI](PlaceholderAPI) and the module pages.
