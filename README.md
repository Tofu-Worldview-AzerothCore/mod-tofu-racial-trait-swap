# mod-racial-trait-swap

Fork of [mod-racial-trait-swap](https://github.com/azerothcore/mod-racial-trait-swap) by the AzerothCore team, which adds an NPC who trades a character's racial traits (abilities each race starts with) for another race's. This fork keeps swaps across logins and adds a swap for a race's base stats.

<!-- screenshot: Swirl's page for one race, listing the traits gained and lost (docs/mod-racial-trait-swap.png) -->

- Each class gets its own version of every trait.
- Each race's page lists the traits gained and lost.
- Swirl says whether the choices suit the character's talents and gear.

## Install

Clone into your AzerothCore source: `git clone https://github.com/Tofu-Worldview-AzerothCore/mod-tofu-racial-trait-swap modules/mod-racial-trait-swap`, re-run CMake, and rebuild. Copy `conf/RacialTraitSwap.conf.dist` to `RacialTraitSwap.conf`. Spawn Swirl with `.npc add 98888`.

Requires Tofu Worldview core patch 0009 to compile and the Tofu client patch for the custom spells. The stat swap needs `Tofu.Players.LevelStatsHook = 1`.

License: MIT. Maintained for [Tofu Worldview](https://github.com/Tofu-Worldview-AzerothCore).
