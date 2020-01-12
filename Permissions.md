### Permission Nodes
Recommended | Node | Usage
---|---|---
Everybody | `pokexpmultiplier.enable` | Enables the algorithm for the user/group
Everybody | `pokexpmultiplier.info.me` | `/pokexp info`<br>Shows the algorithm's info message (or the default one if none is found)
Admin | `pokexpmultiplier.info.others` | `/pokexp info [player]`<br>Same as `/pokexp info` but with the given player

> `/pokexp reload` has been deprecated, please use `/sponge plugins pokexpmultiplier reload` instead if you're trying to reload the configs.

### Permission Metas
Metas are used to set a different algorithm/value per player

Meta | Example | Usage
---|---|---
pokexp_value | 3.5, 1, 0.5 | Gives the user/group a custom value which would be used in the algorithm (`#VALUE`)
pokexp_algorithm | multiplier, no_exp | Gives the user/group a custom algorithm which will be used to calculate the experience

Plugin | Info | Command(s)
---|---|---
LuckPerms **recommended** | [Wiki](https://github.com/lucko/LuckPerms/wiki/Command-Usage#meta---lp-user-user-meta---lp-group-group-meta-) | `/lp user <user> meta set <meta> <value>`<br>`/lp group <group> meta set <meta> <value>`
PermissionsEx | [Wiki](https://github.com/PEXPlugins/PermissionsEx/wiki/Commands)<br>(search for "option") | `/pex user <user> set <meta> <value>`<br>`/pex group <group> set <meta> <value>`
PermissionManager | [Wiki](https://permissionmanager.readme.io/docs/set-an-option) | `/pm user <user> set option <meta> <value>`<br>`/pm group <group> set option <meta> <value>`