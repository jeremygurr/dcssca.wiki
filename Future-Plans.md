# Experimental features option page at game startup

Ideally most of these features would be selectable when starting a game with this fork. You could turn off the ones you really don't like, and play with the ones you do. This is a bit of work, and I'd probably just implement the easier ones at first, but I'm especially going to try to get the more controversial ones in there. Theoretically, with all of the experimental features switched off, it should be nearly identical to playing a trunk game with the main DCSS code (since I merge that in regularly).

# Merge rods into wands

There may be an important reason for rods that I'm not getting, but at least from my limited experience with them, they seem to be just like wands, basically giving the player the ability to cast spells without spell skills or magic required, except that, unlike wands, they charge back up. 

Why not just have all wands have a charging rate, which is usually 0 (meaning they don't charge up on their own at all), but in some rare cases you find a wand that has a charge rate of +1 or even +2 (maybe one out of 20 or even 50 chance). A recharge scroll used on a self-charging wand would increase it's charging rate, instead of actually recharging it. 

But on normal wands the recharge scroll behaves normally. Of course, they should charge up as a player gets experience, so players aren't encouraged to just sit around between battles until they charge up. You would find self-charging wands much more often among the more common wands, like the flame, etc, but only in extremely rare cases (god gifts, troves, boss drops) would you find a self charging wand of teleportation or hasting, and then probably only one in 10 games. Some wands maybe would never appear as a self charging wand, such as wands of healing. 

# Remove wands of healing

I have made potions of healing more powerful (always fully healing the player), but more rare. And there are so many abuse cases of wands of healing, that just getting rid of them simplifies a lot of these other proposals (such as the previous one about self-charging wands). But then what will a Deep Dwarf do without the wand of healing? Well they could start with say 3 healing potions, and then they'd have to do what they would normally do anyway, get onboard with Makleb or Ely or find some other way to get healing. They may need a little more buffing in other ways, at least for the early game, to compensate, but I think it's not all that different from what they had to do otherwise. 

# Eliminate door dancing

If a monster is adjacent to a door, the player can't close it. Problem solved. No more opening and closing doors until the player heals.

# Eliminate stair dancing

Hmm... a bit more extreme, but might be fun to try. What if monsters could freely follow you up and down the stairs, as long as they saw you go up them first? No more escaping to the stairs. This would change gameplay considerably for most of us. Good or bad? I have no idea yet.

# Expansion of identification mini game

Identification becomes pointless after about halfway through the game, with identify scrolls nearly worthless. I think that can be changed in a fun way to carry through all the way to the end of a 15 rune run. Here's a crude outline of some ideas I've had:
Identity scrolls don't always work. For the main beginning usages, they will always work. But occasionally there will be a powerful unique item, that requires more "identification power". Identification power is based purely on the players intelligence, enabling those with lower intelligence to quaff a brilliance potion if necessary to identify some of the harder items. But I'm not talking about a scrolls being lost when failing, like they were long ago. If you attempt to identify something that's out of your league, the game will tell you that you aren't yet smart enough to do that, but the identify scroll will remain in your inventory. 

There will be more rare and super rare items, both good and bad, that will be more difficult to identify than normal. Super rare potions and scrolls, as well as unique weapons and armour. They would be infrequent enough not to cause a nuisance, but rewarding enough to be worth some effort to unlock their awesomeness. Identify scrolls will also be less common, forcing the player to consider carefully how to best use them. Do I read-id all my scrolls, but use ID scrolls on my potions? Or do I save the ID scrolls for more exotic items and quaff-id the potions too? Things should be balanced closely enough that there isn't a trivial solution to those questions. It should vary based on character combo and the various random circumstances that happen. This also increases the value of alternative forms of identification, such as Ash's powers, and the Djinni's native "insight" mutation, or even the rare chance that a non-djinni could get that mutation. 

Brilliance potions will be more rare, but maybe be stacked to boost the effect further, so that even low intelligence characters could identify some advanced items. Or an amplification scroll could be used (see below) in combination with the brilliance potion and / or identify scroll. 

3/4 of the unique items can still be identified by wearing them, although some will be cursed, and a more rare remove curse will be required (see below). But 1/4 of them can't be equipped at all until they are identified. They will tend to have an extra perk beyond what the other 3/4 have, and will never be cursed. 

# Curse enhancement

# Amplification scroll

# Mummy curses more scary

# Transmutation alterations

I never liked the fact that no matter how big or small you were, you always transmuted into exactly the same creature with a given spell. It seems more logical that an ogre that transformed into a spider, would be a larger and stronger spider, than a spriggan that transformed into the same spider. Not only that, but the whole mechanic of equipped items vanishing on transformation seems a little silly. If you are 50% stronger than the average humanoid with poison resistance, then when you transform into a dragon, it should be 50% stronger than the average dragon, and have proportionally increased poison resistance (meaning it would stack with poison resistance it may have already had). Yes this is obviously a big buff, and to keep things balanced, we would need to weaken transmutation in other ways, such as increasing the cost, decreasing the duration, etc. I've tried playing transmuters many times and just never could have that much fun with it. I think there is a lot of unlocked potential here.
