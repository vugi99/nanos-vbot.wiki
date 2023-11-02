### Here's some behaviors of this package
* VBot instances can be passed through Remote Events and Events BUT LOOSE THEIR METATABLE, YOU NEED TO CALL setmetatable(arg, VBot.prototype) to put it again, or find the bot again in the list using its ID in the table
* Bots are destroyed on package reload all
* Character:GetPlayer() returns the bot possessing the character too
* Player.GetPairs() returns the Player.GetAll() table along with the bots
* Player.GetAll() returns the Player.GetAll() table along with the bots
* When Calling a remote Event or Broadcasting a remote event to a bot, an Event with event_name = "BOT_" .. event_name and with bot, ... params will be called serverside (Subscribe with Events.Subscribe to catch it)
* Bots creation is synced and bots that are there will be passed on player join

### To check if the entity is a bot : if ply.BOT then print("This player is a bot") end