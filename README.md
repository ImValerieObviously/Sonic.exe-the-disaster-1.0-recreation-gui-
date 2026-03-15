local OrionLib = loadstring(game:HttpGet(('https://raw.githubusercontent.com/jensonhirst/Orion/main/source')))()
local Window = OrionLib:MakeWindow({Name = "TD 1.0 REBORN Gui", HidePremium = false, SaveConfig = true, ConfigFolder = "OrionTest"})
 
--[[
Name = <string> - The name of the UI.
HidePremium = <bool> - Whether or not the user details shows Premium status or not.
SaveConfig = <bool> - Toggles the config saving in the UI.
ConfigFolder = <string> - The name of the folder where the configs are saved.
IntroEnabled = <bool> - Whether or not to show the intro animation.
IntroText = <string> - Text to show in the intro animation.
IntroIcon = <string> - URL to the image you want to use in the intro animation.
Icon = <string> - URL to the image you want displayed on the window.
CloseCallback = <function> - Function to execute when the window is closed.
]]
local Tab = Window:MakeTab({
 Name = "Characters",
 Icon = "rbxassetid://4483345998",
 PremiumOnly = false
})
 
--[[
Name = <string> - The name of the tab.
Icon = <string> - The icon of the tab.
PremiumOnly = <bool> - Makes the tab accessible to Sirus Premium users only.
]]
local Section = Tab:AddSection({
 Name = "Character Section"
})
 
--[[
Name = <string> - The name of the section.
]]
Tab:AddButton({
 Name = "Tails",
 Callback = function()
local args = {
 "tails"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Knuckles",
 Callback = function()
local args = {
 "knuckles"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Eggman",
 Callback = function()
local args = {
 "eggman"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Amy Rose",
 Callback = function()
local args = {
 "amy"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Cream",
 Callback = function()
local args = {
 "cream"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Sally",
 Callback = function()
local args = {
 "sally"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Shadow",
 Callback = function()
local args = {
 "shadow"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Rouge",
 Callback = function()
local args = {
 "rouge"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Sonic.exe",
 Callback = function()
local args = {
 "sonicexe"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("characterRequest"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
local Tab = Window:MakeTab({
 Name = "OP SPAM",
 Icon = "rbxassetid://4483345998",
 PremiumOnly = false
})
 
--[[
Name = <string> - The name of the tab.
Icon = <string> - The icon of the tab.
PremiumOnly = <bool> - Makes the tab accessible to Sirus Premium users only.
]]
local Section = Tab:AddSection({
 Name = "Spam Ability Section"
})
 
--[[
Name = <string> - The name of the section.
]]
Tab:AddButton({
 Name = "Tails/Cream's Glide",
 Callback = function()
while wait() do
local args = {
 "glide"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
 
Tab:AddButton({
 Name = "Block (Might Not Work)",
 Callback = function()
while wait() do
local args = {
 "block"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Punch (Knuckles)",
 Callback = function()
while wait() do
local args = {
 "punch"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Eggman Shock (Eggman)",
 Callback = function()
while wait() do
local args = {
 "set shock"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Hammer Attack (Amy)",
 Callback = function()
while wait() do
local args = {
 "hammer attack"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Hammer Throw (Amy)",
 Callback = function()
while wait() do
local args = {
 "throw hammer"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Pick Up Hammer (Amy)",
 Callback = function()
while wait() do
local args = {
 "pick up hammer"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Speed Boost",
 Callback = function()
while wait() do
local args = {
 "speed boost"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Roll",
 Callback = function()
while wait() do
local args = {
 "roll"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Dash (Shadow)",
 Callback = function()
while wait() do
local args = {
 "dash"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Slide (Rouge)",
 Callback = function()
while wait() do
local args = {
 "slide"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Invisible",
 Callback = function()
while wait() do
local args = {
 "invisibility"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Visible",
 Callback = function()
while wait() do
local args = {
 "visible"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Invisible and Visible",
 Callback = function()
while wait() do
local args = {
 "invisibility"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
wait(1)
local args = {
 "visible"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Attack (EXE)",
 Callback = function()
while wait() do
local args = {
 "attack"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
end
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
local Tab = Window:MakeTab({
 Name = "Abilites",
 Icon = "rbxassetid://4483345998",
 PremiumOnly = false
})
 
--[[
Name = <string> - The name of the tab.
Icon = <string> - The icon of the tab.
PremiumOnly = <bool> - Makes the tab accessible to Sirus Premium users only.
]]
local Section = Tab:AddSection({
 Name = "No Spam Ability Section"
})
 
--[[
Name = <string> - The name of the section.
]]
Tab:AddButton({
 Name = "Tails/Cream's Glide",
 Callback = function()
local args = {
 "glide"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
 
Tab:AddButton({
 Name = "Block",
 Callback = function()
local args = {
 "block"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Punch (Knuckles)",
 Callback = function()
local args = {
 "punch"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Eggman Shock (Eggman)",
 Callback = function()
local args = {
 "set shock"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Hammer Attack (Amy)",
 Callback = function()
local args = {
 "hammer attack"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Hammer Throw (Amy)",
 Callback = function()
local args = {
 "throw hammer"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Pick Up Hammer (Amy)",
 Callback = function()
local args = {
 "pick up hammer"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Speed Boost",
 Callback = function()
local args = {
 "speed boost"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Roll",
 Callback = function()
local args = {
 "roll"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Dash (Shadow)",
 Callback = function()
local args = {
 "dash"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Slide",
 Callback = function()
local args = {
 "slide"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Invisible",
 Callback = function()
local args = {
 "invisibility"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Visible",
 Callback = function()
local args = {
 "visible"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Invisible and Visible",
 Callback = function()
local args = {
 "invisibility"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
wait(1)
local args = {
 "visible"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Attack (EXE)",
 Callback = function()
local args = {
 "attack"
}
game:GetService("ReplicatedStorage"):WaitForChild("remoteEvents"):WaitForChild("abilities"):FireServer(unpack(args))
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
local Tab = Window:MakeTab({
 Name = "Some Scripts",
 Icon = "rbxassetid://4483345998",
 PremiumOnly = false
})
 
--[[
Name = <string> - The name of the tab.
Icon = <string> - The icon of the tab.
PremiumOnly = <bool> - Makes the tab accessible to Sirus Premium users only.
]]
local Section = Tab:AddSection({
 Name = "I swear I didn't steal these"
})
 
--[[
Name = <string> - The name of the section.
]]
Tab:AddButton({
 Name = "Infinite Yield",
 Callback = function()
loadstring(game:HttpGet("https://raw.githubusercontent.com/EdgeIY/infiniteyield/master/source"))()
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Dex Explorer",
 Callback = function()
loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-Dex-Explorer-DPP-73687"))()
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "Animation Logger",
 Callback = function()
loadstring(game:HttpGet("https://rawscripts.net/raw/Universal-Script-ANIMATION-LOGGER-by-Irfannnnn-65862"))()
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "RemoteSpy",
 Callback = function()
loadstring(game:HttpGetAsync("https://raw.githubusercontent.com/78n/SimpleSpy/main/SimpleSpyBeta.lua"))()
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
Tab:AddButton({
 Name = "TurtleSpy (if not familiar with RemoteSpy)",
 Callback = function()
loadstring(game:HttpGet("https://raw.githubusercontent.com/Turtle-Brand/Turtle-Spy/main/source.lua", true))()
        print("button pressed")
   end    
})
 
--[[
Name = <string> - The name of the button.
Callback = <function> - The function of the button.
]]
