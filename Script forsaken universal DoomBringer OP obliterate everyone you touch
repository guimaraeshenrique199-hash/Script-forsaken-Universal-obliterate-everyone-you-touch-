local l_name = game.Players.LocalPlayer.Name
local antilag = false
if antilag then pcall(function() workspace.Hitboxes:Destroy() end) end
while task.wait() do
    local args = {
        l_name .. "DB_StreakBounce",
        {
            buffer.fromstring("true")
        }
    }
    game:GetService("ReplicatedStorage"):WaitForChild("Modules"):WaitForChild("Network"):WaitForChild("RemoteEvent"):FireServer(unpack(args))

end
