<p align="center">
    Welcome to the BadgeService3 documentation!
</p>

**BadgeService3 will work in a profile system. You can do functions on these profiles, to award, remove, detect changes, check if a badge is owned, garbage collect, etc.**

### How to set-up?

First of all, you're supposed to create a local script on StarterPlayerScripts which requires the "_Client_" sub-module, here's an [example](https://devforum.roblox.com/t/badgeservice3-documentation-details/1112693/3?u=lucastutoriaissaimo).

#### Now you'll have to add your badges!

You'll see the "Badges" sub-module inside BadgeService3, this holds the badges you want.

A badge follows this template:

```
["badgeId"] = {
    Name = "Badge notification name!",
    Description = "This badge is awarded when you join the game!"; --// not used currently.
},
```
You can have as many badges as you want, the badgeId is what you use to award a badge for example.

***

#### How to set this up with ProfileService?

Well, you'll have to use :onUpdate(), I'm going to give you some examples. It's pseudo-code though, it won't work, but it shows how you set it up.


```
local Players = game:GetService('Players');
local profileService = require(game.ServerScriptService.ProfileService)
local profileStore = profileService.GetProfileStore("PlayerData", {
    Cash = 0;
    Badges = {};
})

local badgeService3 = require(game.ReplicatedStorage.BadgeService3)

local function onPlayerAdded(plr)
    local profile = profileStore:LoadProfileAsync("Player_"..plr.UserId, "ForceLoad")
    if profile then
        local badgeProfile = badgeService3:LoadProfile(plr, profile.Data.Badges)
        delay(5, function()
            if plr.Parent ~= Players then return end;
            badgeProfile:AwardBadge("Welcome")
        end)
        badgeProfile:onUpdate(function()
            profile.Data.Badges = badgeProfile.Data
        end)
    else
        plr:Kick()
    end
end

for _, plr in ipairs(Players:GetPlayers()) do
    coroutine.wrap(onPlayerAdded)(plr);
end

Players.PlayerAdded:Connect(onPlayerAdded)
```

### How to set this up with DS2?

You'll do something similar as ProfileService, using :onUpdate() and in this case, doing :Set() on a Badges store. Make sure to combine everything.

Because I discourage the use of DataStore2 for now, I won't be giving many examples.


