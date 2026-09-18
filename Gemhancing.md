# Gemhancing

Gemhancing turns colored gems into temporary area effects. The system has two stages: cut a gem to establish its quality, then place the cut gem in a Gemhancer.

## Supported gems

| Gem | Main field benefits |
| --- | --- |
| Ruby | +4 maximum health and Strength |
| Amber | Absorption and Resistance |
| Sapphire | Slow Falling and a Fortune-style mining bonus |
| Amethyst Shard | Luck and improved enchanting |

Ruby, Amber, and Sapphire occur in world generation and loot. Amethyst uses the vanilla Amethyst Shard.

## Cutting a gem

Place one supported gem in a Gem Cutting Table and press **Cut Gem**. Each attempt:

- takes 80 ticks, or four seconds;
- costs exactly one XP level in Survival;
- can only be performed once on that individual gem;
- assigns a final quality from 35 through 100.

The formula is:

**20 + random 0–22 + random 0–22 + 15 + random 0–20**, capped at 100.

## Quality tiers

| Tier | Quality | Chance from an ordinary cut |
| --- | --- | --- |
| I | 35–69 | 58.349% |
| II | 70–86 | 37.555% |
| III | 87–100 | 4.096% |

Tier III is intentionally rare, but it should appear in roughly one out of every 24 ordinary cuts.

## Using a Gemhancer

Insert one cut gem into a Gemhancer. It projects a 24-block-radius field and refreshes its benefits once per second while the gem has radiance remaining.

Effect strength follows the quality tier:

- Ruby grants Strength I, II, or III in addition to its maximum-health bonus.
- Amber grants Absorption I, II, or III. Resistance is I at tiers I–II and II at tier III.
- Sapphire grants Slow Falling and supplies at least Fortune I, II, or III to eligible block drops. It does not override Silk Touch or a stronger Fortune enchantment.
- Amethyst grants Luck I, II, or III. It refunds part of enchanting-level costs and has a tier-scaled chance to raise one applied enchantment by one level, up to that enchantment's normal maximum.

## Radiance

A gem's lifetime is based on its quality: **6,000 + quality × 420 ticks**. The timer runs while the gem is active in a Gemhancer. When it reaches zero, the gem is consumed and the field shuts down.

## Broken Gemhancers

A Broken Gemhancer only drops itself when mined with Silk Touch. Otherwise it drops one or two Cosmic Coils, making ruined Gemhancers an important progression find.

See [[Important Recipes]] for the Gem Cutting Table and Gemhancer recipes.

