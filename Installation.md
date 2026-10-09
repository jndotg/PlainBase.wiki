# Installation

## Requirements
- **Server software:** Paper, Purpur or Folia
- **Minecraft version:** Check the release notes for supported versions. Plugin metadata targets API 1.21.6; the current Maven dependency targets Paper API 26.2 or newer.
- **Java:** 25 or newer
- Spigot/Bukkit (without Paper) is **not** supported : PlainBase relies on Paper-only APIs (Brigadier command registration, region schedulers, etc.).

## Steps
1. Download the `PlainBase-<version>.jar` from the [latest release](https://github.com/j-gaertig/PlainBase/releases/latest), [Modrinth](https://modrinth.com/plugin/plainbase) or [Hangar](https://hangar.papermc.io/j-gaertig/PlainBase).
2. Drop the jar into your server's `plugins/` folder.
3. Start (or restart) the server. This generates:
   - `plugins/PlainBase/config.yml` : the master file, only used to enable/disable modules.
   - `plugins/PlainBase/modules/*.yml` : module files are created when their module is enabled and loaded.
4. Open `config.yml` and set the modules you want to `true`.
5. Run `/plainbase reload` (or restart the server) to apply the change.
6. Edit the corresponding `modules/<name>.yml` file to configure that module, then `/plainbase reload` again.

## Optional Soft Dependencies
- **PlaceholderAPI** : if installed, PlainBase automatically registers its `%plainbase_*%` placeholder expansion. It's optional; everything else works fine without it. See [PlaceholderAPI](PlaceholderAPI).

## Updating PlainBase
1. Replace the old jar in `plugins/` with the new one and restart the server.
2. Check the console/OP join warnings for outdated config files : PlainBase does **not** silently rewrite your configs. See [Configuration & Versioning](Configuration-and-Versioning) for exactly how this works and what to do about it.
3. Read the release notes on the [Releases page](https://github.com/j-gaertig/PlainBase/releases) for anything module-specific.