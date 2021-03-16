# What is a badge profile?

A player profile is a profile that allows you to do something on someone's badges, you can use functions on it, like `:AwardBadge()` or `:OwnsBadge()` for example.



## How do I get one?

You need to load one first, how do you load one? Well,
You'll have to use the function inside BadgeService3 called `:LoadProfile(plr, badgeData)`.
This function should be called with the player argument, and also the badgeData, which is a table. If there's no past data about badges, use {}.
If you need a profile from another script you'll HAVE to use `:FindFirstProfile(plr)` or `:WaitForProfile(plr)`.
`:LoadProfile()` should only be called once on player added.