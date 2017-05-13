### Permission Nodes
Recommended | Node | Usage
---|---|---
Everybody | pokexpmultiplier.enable | Enables the algorithm for the user/group
Everybody | pokexpmultiplier.info.me | `/pokexp info`<br>Shows the algorithm's info message (or the default one if none is found)
Admin | pokexpmultiplier.admin.reload | `/pokexp reload`<br>Reloads the config
Admin | pokexpmultiplier.info.others | `/pokexp info [player]`<br>Same as `/pokexp info` but with the given player

### Permission Metas
Metas are used to set a different algorithm/value per player

Meta | Example | Usage
---|---|---
pokexp_value | 3.5, 1, 0.5 | Gives the user/group a custom value which would be used in the algorithm (`#VALUE`)
pokexp_algorithm | multiplier, no_exp | Gives the user/group a custom value which will be used when gaining experience

Plugin | Info | Command(s)
---|---|---
PermissionsEx | [Wiki](https://github.com/PEXPlugins/PermissionsEx/wiki/Commands)<br>(search for "option") | `/pex user <user> set <meta> <value>`<br>`/pex group <group> set <meta> <value>`
LuckPerms | [Wiki](https://github.com/lucko/LuckPerms/wiki/Command-Usage#meta---lp-user-user-meta---lp-group-group-meta-) | `/lp user <user> meta set <meta> <value>`<br>`/lp group <group> meta set <meta> <value>`
PermissionManager | [Wiki](https://permissionmanager.readme.io/docs/set-an-option) | `/pm user <user> set option <meta> <value>`<br>`/pm group <group> set option <meta> <value>`