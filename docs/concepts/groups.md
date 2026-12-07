# Groups

A **server group** shares files between templates. Everything in `groups/<group>/` is copied into every server of
the group's templates, after `templates/global/` and before the template itself.

Use it for plugins and configs several game modes need: an anti-cheat, ranks, a chat filter.

```
group create PvP Duels,FFA
group addt PvP Bedwars
group removet PvP FFA
group list
group remove PvP
```

Then put the shared files in the group folder:

```
groups/PvP/plugins/AntiCheat.phar
groups/PvP/plugin_data/AntiCheat/config.yml
```

The folder works like a template folder: `plugins/`, `plugin_data/`, `resource_packs/` and other files are
copied in.

`server stop PvP` stops every server of the group's templates.

Groups are saved in `groups/groups.json` and shown in the web panel's **Groups** page.
