# HellfireFrostbite

Paper 1.21.11 plugin (Java 21).

## Commands (permission `hellfire.use`, default: op)
| Command | What it does |
|---|---|
| `/hellfire <player>` | Lifts the player up to 5 blocks, freezes them in place and gives them a **Hellfire Shard** |
| `/frostbite <player>` | Same, ice themed. Gives a **Frost Shard** |

## Crafting
Put **3** Hellfire Shards in a crafting table (shapeless) to get the **Shard of Destruction**.
Put **3** Frost Shards in a crafting table to get the **Shard of Ice**.

## Shard of Destruction / Shard of Ice
* **Right click** – lava (or ice) appears where you look, does 4 hearts, and disappears after 4 seconds.
* **Shift + right click** – fires 3 fast fireballs (or snowballs), 1.5 hearts each.

Everything (hold time, shards needed, damage, seconds, burst size) is in `config.yml`.

## Build
Push to GitHub. The **Build plugin** Action builds `HellfireFrostbite.jar`
(Actions tab -> latest run -> Artifacts). Locally: `mvn package`.
