[Home](Home) / [Fishing](Fishing) / Fishing odds

**Luck +4 removes water junk.** Luck of the Sea III and a [Potion of Luck](Potions) get you there with a regular rod. The Blazing Fishing Pole adds one more point. Thunderstorms add another point and speed up bites. Ordinary rain speeds up bites without adding luck.

## Water catches

First the game picks junk, fish or treasure. These percentages apply to a successful reel-in with a rod. They assume no [curse](Enchantments) cancels the catch.

| Luck | Junk | Fish | Treasure |
| --- | --- | --- | --- |
| -30 | 70% | 30% | 0% |
| -20 | 70% | 30% | 0% |
| -10 | 70% | 30% | 0% |
| -5 | 45% | 55% | 0% |
| -3 | 35% | 65% | 0% |
| -1 | 25% | 73% | 2% |
| 0 | 20% | 77% | 3% |
| 1 | 15% | 81% | 4% |
| 2 | 10% | 85% | 5% |
| 3 | 5% | 89% | 6% |
| 4 | 0% | 93% | 7% |
| 5 | 0% | 92% | 8% |
| 6 | 0% | 91% | 9% |

[Curse of Misfortune of the Sea](Enchantments) gives -10, -20 or -30 luck before other bonuses. At **-10 luck or lower**, junk is capped at 70%. The remaining 30% of water catches are fish. Lower luck still affects fish tiers. Biome and depth alone determine which fish table applies. The tier odds below only apply if the game reaches a fish table.

The fish roll then selects a [biome or cave table](Fishing). In an unsupported biome the mod uses the default fish table. If that also yields nothing, it falls back to vanilla fish.

## Four-tier catches

These odds apply **within** a four-tier table. The same distribution applies to the lava tables. Outside the Nether, the final column in lava is a Blazing Fishing Pole.

| Luck | Tier 1 | Tier 2 | Tier 3 | Tier 4 |
| --- | --- | --- | --- | --- |
| -30 | 88.46% | 11.54% | 0% | 0% |
| -20 | 85% | 15% | 0% | 0% |
| -10 | 78.57% | 21.43% | 0% | 0% |
| -5 | 72.73% | 27.27% | 0% | 0% |
| -3 | 67.66% | 29.85% | 2.49% | 0% |
| -1 | 56% | 30% | 9.5% | 4.5% |
| 0 | 50% | 30% | 13% | 7% |
| 1 | 44% | 30% | 16.5% | 9.5% |
| 2 | 38% | 30% | 20% | 12% |
| 3 | 32% | 30% | 23.5% | 14.5% |
| 4 | 26% | 30% | 27% | 17% |
| 5 | 20% | 30% | 30.5% | 19.5% |
| 6 | 14% | 30% | 34% | 22% |

For example, at zero luck a surface jungle catch has a 77% chance to be fish. Mandarinfish is the only tier 4 catch there, so its overall chance is **77% × 7% = 5.39%**.

## Dripstone Caves, Ice Caves, Lush Caves, Sulfur Caves, Mushroom Fields and the End

| Luck | Tier 1 | Tier 2 | Tier 3 |
| --- | --- | --- | --- |
| -30 | 100% | 0% | 0% |
| -20 | 100% | 0% | 0% |
| -10 | 86.54% | 13.46% | 0% |
| -5 | 70% | 24% | 6% |
| -3 | 62% | 28% | 10% |
| -1 | 54% | 32% | 14% |
| 0 | 50% | 34% | 16% |
| 1 | 46% | 36% | 18% |
| 2 | 42% | 38% | 20% |
| 3 | 38% | 40% | 22% |
| 4 | 34% | 42% | 24% |
| 5 | 30% | 44% | 26% |
| 6 | 26% | 46% | 28% |

For custom luck values, each entry gets a weight of `max(0, floor(weight + quality × luck))`. Divide each weight by the sum of all eligible weights. Values in the tables are rounded.

## Nether lava

There is no junk roll. Treasure starts at 3% and gains one percentage point per point of luck. At -10, -20 and -30 luck, treasure is at 0% and every catch uses the four-tier table. At +5 luck, 8% of catches are treasure and 92% use the biome table.

| Treasure | Share of treasure | Overall at +5 |
| --- | ---: | ---: |
| Wither Skeleton Skull | 2/9 | 1.78% |
| Blazing Fishing Pole | 4/9 | 3.56% |
| Enchanted Blazing Fishing Pole | 3/9 | 2.67% |

Poles caught in lava have at most about a quarter of their durability left.
