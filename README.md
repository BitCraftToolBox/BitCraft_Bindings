# Bitcraft Bindings

This repo houses [SpacetimeDB](https://github.com/clockworklabs/SpacetimeDB) SDK bindings for Bitcraft Online, one branch per language and module. They are regenerated automatically when the game's schema changes.

| | C# | TypeScript | Rust |
| --- | --- | --- | --- |
| **SDK 2.x**, region module | `cs-region-2` | `ts-region-2` | `rs-region-2` |
| **SDK 2.x**, global module | `cs-global-2` | `ts-global-2` | `rs-global-2` |
| SDK 1.x, region module | `cs-region` | `ts-region` | `rs-region` |
| SDK 1.x, global module | `cs-global` | `ts-global` | `rs-global` |

Use the `-2` branches (SpacetimeDB SDK 2.x); they also include private tables. The SDK 1.x branches are still updated for existing users, but will be removed soon.

`global`, `global-old` and `region-old` are no longer updated.

For more information on how to use these bindings, see https://github.com/BitCraftToolBox
