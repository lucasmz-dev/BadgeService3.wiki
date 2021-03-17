
## Profile getting functions:

### `:LoadProfile(plr, profileData)`


This function loads a profile into the module. If you need a profile again, you use the next two functions.

### `:FindFirstProfile(plr)`


This function allows you to do something similarly to how `:FindFirstChild()` would work. If a profile doesn't exist, it will return nil.

### `:WaitForProfile(plr)`


This waits until a profile exists, or until the player has left. In case the player has left, it will return nil, therefore, check if it exists before using any of it's functions.


---

### `:GetBadges()`


This returns you all badges inputted into the badges sub-module, should be used for listing badges.

### `:GetBadgeAmount()`

Will return you a number, of how many badges there are set-up.

### `:SetGlobalSettings(settingsTable)`

Will set the settings you requested to what they should be now.

---

# Profile functions:

### `:AwardBadge(badgeId)`


Awards a badge to a player with it's badgeId, if the badge wasn't already owned, [a notification like this should show up.](https://devforum.roblox.com/t/badgeservice3-documentation-details/1112693/2?u=lucastutoriaissaimo) 

### `:RemoveBadge(badgeId)`


Removes a badge from a player's profile. It will not notify the user about it.

### `:OwnsBadge(badgeId)`


Will return a boolean. If the badge from that badgeId is owned, then it will return true, else, it will return false. If the badgeId does not collerate to an actual badge, then it will error.

### `:GetOwnedBadges()`


This returns an array with all owned badges' badgeIds.

### `:onUpdate(function()`


The function you give will fire whenever the badgeProfile updates. That can be on `:AwardBadge()`, `:RemoveBadge()`, etc.
This is used to add support for modules like DS2, or ProfileService which require you to update data as it changes.

### `:onBadgeAwarded(function(badgeId)`

The function you give will whenever a badge that was never awarded before was awarded.

### `:Delete()`


Deletes a profile and all it's connections, you can think of it as a `:Destroy()`. This is handled automatically on player leaving and BindToClose();




