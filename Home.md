<!-- Generated from ActionLimits/developer-docs. Edit the source in master. -->

# Action Limits · Developer guide

[简体中文](https://github.com/tozyx/ActionLimits/wiki/Home-zh-CN) · [Project home](https://github.com/tozyx/ActionLimits/blob/master/README.md)

## Choose an integration

- [Java API](https://github.com/tozyx/ActionLimits/wiki/API) for add-ons. Register static rules with `CraftLimitsApi.registerRules` and restart the server after changes.
- [Data pack rules](https://github.com/tozyx/ActionLimits/wiki/Datapack) for both loaders. Add JSON files and run `/reload`.
- [KubeJS scripts](https://github.com/tozyx/ActionLimits/wiki/KubeJS) for NeoForge packs with KubeJS 7. Define recipes and rules in the same `server_scripts` file and run `/reload`.
- [Compatibility](https://github.com/tozyx/ActionLimits/wiki/Compatibility) lists supported manual and automated crafting paths, bypass risks and verification steps.

## Usage and persistence

Recipe IDs select crafts. The rule ID identifies the counter, so multiple recipes can share a quota. Each manual craft must satisfy every matching rule. Item quotas must cover the entire output of that craft. Automation never charges a player and is blocked if any matching rule denies it.

Usage is stored by player UUID and rule ID in `<world>/data/actionlimits_craft.dat` and shared across dimensions in that save. Removing a rule preserves its history.

## Commands

Prefix each command with `/actionlimits craft`. Players can check their own usage. All other operations require permission level 2.

| Subcommand | Purpose |
| --- | --- |
| `query <ruleId>` | Check your usage |
| `rules` | List loaded rules |
| `info <ruleId>` | Inspect a rule |
| `query <ruleId> <player>` | Check another player’s usage |
| `set <player> <ruleId> <amount>` | Set usage without changing the limit |
| `reset <player> <ruleId>` | Clear this player’s usage for the rule |
