# Prometheus Data Module Basics

>  #### Make sure to have [Installed](https://github.com/awesomebanana2018/Prometheus-Data-Module/wiki/Installation) PDM before doing this!

### How to retrieve data
***
#### Basics
To retrieve either a player's data or other game data,use the `Get` command:

    local Datastore = require(game.ServerStorage.PDM)
    game.Players.PlayerAdded:Connect(function(Player)
        local Money = Datastore:Get(Player,"Money")
        print("Player has: ".. Money.. " money")
    end)
>  #### This won't work yet, so keep reading
If the player never played before and didn't have any value stored in their data, you would set a default value, which is done like this:

    local Datastore = require(game.ServerStorage.PDM)
    game.Players.PlayerAdded:Connect(function(Player)
        local Money = Datastore:Get(Player,"Money",0)
        print("Player has: ".. Money.. " money")
    end)

That would automatically set the player's money to zero if the player didn't have any value in the datastore.

#### Preloading (not essential)

By default, PDM automatically gets the instance's data table the first time you call a `Get` command that includes them. If you want to get the instance's data before that, then you would preload it like this:

    local Datastore = require(game.ServerStorage.PDM)
    game.Players.PlayerAdded:Connect(function(Player)
        Datastore:GetStore(Player)
    end)

That would make it so that there were no delays because the data needed to be retrieved.

### Setting Data in-game

***


#### Basics

Prometheus Data Module is designed to be able to store, set and get values all in one, eliminating the need for leaderstats or Stats folders in your game. Because of that, it offers the ability to set data values in game without actually saving the data. To do that you use the `Set` command:

    local Datastore = require(game.ServerStorage.PDM)
    Datastore:Set(Player,"FoundSuperChest,true)

The like the `Get` command, it first is the instance and then the specific datapoint, but then, instead of the default, the third parameter is the value to set the datapoint to.

#### Incrementing
Sometimes it can be annoying to have to write a `Set` command that includes a `Get` command, so, to help with that, PDM offers a `Increment` command that automatically adds a certain amount to the passed value, this works the same as the `Get` command except that instead of the value to set something to the third parameter is the value to add to something, along with a forth parameter that acts as a default value, like in the `Get` command. It will error if one of the values isn't a number.

Sometimes it can be annoying to have

### Saving Data to datastores

***

#### The `Update` command

The main way to save data is with the update command. In the future player's data will autosave when they leave, but because of a currently unfixed bug, that feature hasn't been added yet. The `Update` command saves the data in the Instance's Data into the Datastore. It is used like this:
    local Datastore = require(game.ServerStorage.PDM)
    Datastore:Set(Player,"FoundSuperChest",true)
    Datastore:Update(Player)
So now "FoundSuperChest" in the Player will be saved in the Roblox Datastore.

If the update yields longer than expected, it is probably because you sent too many datastore commands and PDM's auto-yield is running. This shouldn't happen, because the data is saved into a table, but if you don't like it happening and it happens a lot, you can turn it off in settings. However, it is recommended that you keep it on, because otherwise your scripts could break.

#### Auto-saving

Along with using the `Update` function, PDM auto-saves your data on a certain interval. You can customize whether it auto-saves, the interval at which it auto-saves, and the auto-save key (you usually don't need to worry about the auto-save key.) The data doesn't auto-save if it isn't changed.

### Other Important Information

***

#### Player Data vs Game Data

As an input to the instance parameters, you can either put in a string value, or a player instance. A string value would be used for game data, like "GlobalPolls", for example. Game data is like datastore analytics or global settings. There is currently no infrastructure of ensuring no servers override each other with game data, but there may be a `SendGlobalUpdate` function in the future that would use cross server messaging and or `UpdateAsync` to eliminate server override. A player instance will automatically convert into `"Player_".. Player.UserId`, so you can access offline player's datastores by using a string value with the conversion stated earlier as the input for the instance.

#### Futher Reading

Reference materials and more advanced articles will be added soon!







