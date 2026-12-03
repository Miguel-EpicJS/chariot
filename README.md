# The Chariot

The Chariot automatically rerolls the shop until a selected card appears or your configured reserve would be crossed. It requires [Steamodded](https://github.com/Steamodded/smods).

## Install

1. Install and launch Balatro with Steamodded once. Steamodded creates a `Mods` folder during setup; see its [installation guide](https://github.com/Steamodded/smods/wiki).
2. Download **`The-Chariot-v0.1.1.zip`** from the [Releases page](https://github.com/Miguel-EpicJS/chariot/releases/latest).
3. Extract the archive into Steamodded's `Mods` folder. The result should be a `Mods/The-Chariot/` folder containing `Chariot.lua`, `meta.json`, and the `localization` folder. Do not leave the files nested inside an extra zip-named directory.
4. Start Balatro and confirm **The Chariot** is enabled in Steamodded's Mods menu.

## Use

1. Enter a shop.
2. Open the collection (or use [Too Many Jokers](https://github.com/cg-223/toomanyjokers)) and click the card you want to find.
3. The collection closes and the shop rerolls automatically. It stops when that card appears or when another reroll would take your money below the configured **Spend limit**.
4. To stop early, open the in-game Options menu. The next scheduled reroll will cancel.

The Spend limit is the amount of money to keep in reserve; options are `$0`, `$10`, `$25`, `$50`, `$75`, `$100`, `$250`, and `$500`. The default is `$25`. For example, with `$25` reserved, rerolling stops when you cannot pay the next reroll cost and still have at least `$25` left.

## Troubleshooting

- If The Chariot does not appear in the Mods menu, check that Steamodded is installed and that `Chariot.lua` is directly inside `Mods/The-Chariot/`.
- If rerolling stops before the selected card appears, lower the Spend limit or earn more money before starting.
- The mod does not reroll through a shop once you leave it.
