## Static Methods
### VBot.Subscribe(event_name, callback)
### VBot.Unsubscribe(event_name, callback)
### VBot.CallEvent(event_name, ...)
### VBot.GetPairs()
### VBot.GetAll()

## Functions
### VBot:IsValid()
### VBot:GetControlledCharacter()
### VBot:GetPing()
### VBot:GetValue(key)
### bot1 == bot2 / bot1 ~= bot2 support
### VBot:GetID() 
* This could be duplicated compared to nanos IDs, IDs starting from 500201 for bots (Bot Nanos ID)
### VBot:GetSteamID()
* Returns Bot ID (starting from 1)
### VBot:GetAccountID()
* Returns Bot ID (starting from 1)
### VBot:GetAccountName()
* Returns "Bot " .. tostring(self.ID)
### VBot:GetAccountIconURL()
* Returns ""
### VBot:GetName()
### VBot:GetVOIPChannel()
### VBot:GetVOIPSetting()
### GetBotFromBotID(bot_id)
### GetBotFromNanosBotID(bot_nanos_id)

## Events
### VBot.Subscribe("Spawn", function(bot) end)
### VBot.Subscribe("Destroy", function(bot) end)
### VBot.Subscribe("ValueChange", function(bot, key, value) end)
### VBot.Subscribe("Possess", function(bot, char) end)
### VBot.Subscribe("UnPossess", function(bot, char) end)

## Useless Methods
### VBot:StartCameraFade()
### VBot:SetManualCameraFade()
### VBot:StopCameraFade()
### VBot:SetCameraLocation()
### VBot:SetCameraRotation()
### VBot:TranslateCameraTo()
### VBot:RotateCameraTo()
### VBot:SetCameraSocketOffset()
### VBot:SetCameraArmLength()
### VBot:AttachCameraTo()
### VBot:ResetCamera()
### VBot:Spectate()
