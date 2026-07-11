-- SERVICES
local Players = game:GetService("Players")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Workspace = game:GetService("Workspace")

local LocalPlayer = Players.LocalPlayer

--// ScreenGui
local ScreenGui = Instance.new("ScreenGui")
ScreenGui.Name = "ModernUI"
ScreenGui.ResetOnSpawn = false
ScreenGui.DisplayOrder = 9999
ScreenGui.Parent = LocalPlayer:WaitForChild("PlayerGui")

--// Main Window
local Main = Instance.new("Frame")
Main.Size = UDim2.new(0, 500, 0, 320)
Main.Position = UDim2.new(0.5, -250, 0.5, -160)
Main.BackgroundColor3 = Color3.fromRGB(255,255,255)
Main.BorderSizePixel = 0
Main.Active = true
Main.Parent = ScreenGui

Instance.new("UICorner", Main).CornerRadius = UDim.new(0,14)

local Stroke = Instance.new("UIStroke")
Stroke.Color = Color3.fromRGB(220,220,220)
Stroke.Parent = Main

--========================
-- Dragging (PC + Mobile)
--========================
local dragging = false
local dragStart
local startPos

Main.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 or input.UserInputType == Enum.UserInputType.Touch then
		dragging = true
		dragStart = input.Position
		startPos = Main.Position

		input.Changed:Connect(function()
			if input.UserInputState == Enum.UserInputState.End then
				dragging = false
			end
		end)
	end
end)

UIS.InputChanged:Connect(function(input)
	if dragging and (input.UserInputType == Enum.UserInputType.MouseMovement or input.UserInputType == Enum.UserInputType.Touch) then
		local delta = input.Position - dragStart
		Main.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

--========================
-- Sidebar & Tabs
--========================
local Sidebar = Instance.new("Frame")
Sidebar.Size = UDim2.new(0,70,1,0)
Sidebar.BackgroundColor3 = Color3.fromRGB(245,245,245)
Sidebar.BorderSizePixel = 0
Sidebar.Parent = Main

Instance.new("UICorner", Sidebar).CornerRadius = UDim.new(0,14)

local Layout = Instance.new("UIListLayout")
Layout.Padding = UDim.new(0,10)
Layout.HorizontalAlignment = Enum.HorizontalAlignment.Center
Layout.VerticalAlignment = Enum.VerticalAlignment.Center
Layout.Parent = Sidebar

local function MakeTab(name)
	local Button = Instance.new("TextButton")
	Button.Size = UDim2.new(0,50,0,50)
	Button.BackgroundColor3 = Color3.fromRGB(255,255,255)
	Button.Text = name
	Button.Font = Enum.Font.GothamBold
	Button.TextScaled = true
	Button.TextColor3 = Color3.fromRGB(40,40,40)
	Button.AutoLocalize = false

	Instance.new("UICorner", Button).CornerRadius = UDim.new(1,0)

	local S = Instance.new("UIStroke")
	S.Color = Color3.fromRGB(220,220,220)
	S.Parent = Button

	Button.Parent = Sidebar
	return Button
end

local Tab1 = MakeTab("1")
local Tab2 = MakeTab("2")
local Tab3 = MakeTab("3")

--========================
-- Pages
--========================
local Content = Instance.new("Frame")
Content.Position = UDim2.new(0,80,0,10)
Content.Size = UDim2.new(1,-90,1,-20)
Content.BackgroundTransparency = 1
Content.Parent = Main

local function MakePage()
	local Page = Instance.new("Frame")
	Page.Size = UDim2.fromScale(1,1)
	Page.BackgroundTransparency = 1
	Page.Visible = false
	Page.Parent = Content
	return Page
end

local Page1 = MakePage()
local Page2 = MakePage()
local Page3 = MakePage()

Page1.Visible = true

--========================
-- TAB 1: Highlights Toggle
--========================
local HighlightToggle = Instance.new("TextButton")
HighlightToggle.Name = "Highlights"
HighlightToggle.Size = UDim2.new(0,180,0,55)
HighlightToggle.Position = UDim2.new(0,20,0,20)
HighlightToggle.BackgroundColor3 = Color3.fromRGB(245,245,245)
HighlightToggle.Text = "Highlights : ON"
HighlightToggle.Font = Enum.Font.GothamBold
HighlightToggle.TextScaled = true
HighlightToggle.TextColor3 = Color3.fromRGB(0,170,0)
HighlightToggle.AutoLocalize = false
HighlightToggle.Parent = Page1

Instance.new("UICorner", HighlightToggle).CornerRadius = UDim.new(0,10)

local GUN_TOOL_NAME = "Gun"
local KNIFE_TOOL_NAME = "Knife"
local COLOR_GUN = Color3.fromRGB(0, 120, 255)
local COLOR_KNIFE = Color3.fromRGB(255, 40, 40)
local COLOR_NONE = Color3.fromRGB(40, 255, 80)
local HighlightEnabled = true

local function hasExactTool(player, toolName)
	return player.Backpack:FindFirstChild(toolName) or (player.Character and player.Character:FindFirstChild(toolName))
end

local function getOrCreateHighlight(character)
	local highlight = character:FindFirstChild("ToolHighlight")
	if not highlight then
		highlight = Instance.new("Highlight")
		highlight.Name = "ToolHighlight"
		highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		highlight.OutlineTransparency = 0
		highlight.FillTransparency = 0.5
		highlight.Parent = character
	end
	return highlight
end

local function clearAllHighlights()
	for _, player in ipairs(Players:GetPlayers()) do
		if player.Character and player.Character:FindFirstChild("ToolHighlight") then
			player.Character.ToolHighlight:Destroy()
		end
	end
end

local function updateHighlights()
	if not HighlightEnabled then return end
	for _, player in ipairs(Players:GetPlayers()) do
		if player == LocalPlayer then continue end
		local character = player.Character
		if not character or not character.PrimaryPart then continue end

		local highlight = getOrCreateHighlight(character)
		local hasGun = hasExactTool(player, GUN_TOOL_NAME)
		local hasKnife = hasExactTool(player, KNIFE_TOOL_NAME)

		if hasGun then
			highlight.FillColor = COLOR_GUN
			highlight.OutlineColor = COLOR_GUN
		elseif hasKnife then
			highlight.FillColor = COLOR_KNIFE
			highlight.OutlineColor = COLOR_KNIFE
		else
			highlight.FillColor = COLOR_NONE
			highlight.OutlineColor = COLOR_NONE
		end
	end
end

local function ToggleHighlights()
	HighlightEnabled = not HighlightEnabled
	if HighlightEnabled then
		HighlightToggle.Text = "Highlights : ON"
		HighlightToggle.TextColor3 = Color3.fromRGB(0,170,0)
	else
		HighlightToggle.Text = "Highlights : OFF"
		HighlightToggle.TextColor3 = Color3.fromRGB(220,60,60)
		clearAllHighlights()
	end
end

HighlightToggle.MouseButton1Click:Connect(ToggleHighlights)
HighlightToggle.TouchTap:Connect(ToggleHighlights)

RunService.Heartbeat:Connect(updateHighlights)

Players.PlayerRemoving:Connect(function(player)
	if player.Character and player.Character:FindFirstChild("ToolHighlight") then
		player.Character.ToolHighlight:Destroy()
	end
end)

--========================
-- TAB 2: Fixed Auto Knife + Gun Targets Only Knife Users
--========================
-- Get closest visible player (for Knife throw)
local function GetClosestVisiblePlayer()
	local MyChar = LocalPlayer.Character
	if not MyChar or not MyChar.PrimaryPart then return nil end
	local MyPos = MyChar.PrimaryPart.Position
	local Closest = nil
	local MinDist = math.huge

	for _, Target in ipairs(Players:GetPlayers()) do
		if Target == LocalPlayer then continue end
		local Char = Target.Character
		if not Char then continue end
		local Root = Char.PrimaryPart or Char:FindFirstChild("HumanoidRootPart")
		if not Root then continue end

		local Params = RaycastParams.new()
		Params.FilterDescendantsInstances = {MyChar, Char}
		Params.FilterType = Enum.RaycastFilterType.Exclude
		Params.IgnoreWater = true

		local Direction = Root.Position - MyPos
		local Result = Workspace:Raycast(MyPos, Direction.Unit * Direction.Magnitude, Params)

		if not Result or (Result.Instance and Result.Instance:IsDescendantOf(Char)) then
			local Dist = Direction.Magnitude
			if Dist < MinDist then
				MinDist = Dist
				Closest = Target
			end
		end
	end
	return Closest
end

-- ✅ NEW: Get closest visible player WHO HAS A KNIFE (red outline)
local function GetClosestKnifeUser()
	local MyChar = LocalPlayer.Character
	if not MyChar or not MyChar.PrimaryPart then return nil end
	local MyPos = MyChar.PrimaryPart.Position
	local Closest = nil
	local MinDist = math.huge

	for _, Target in ipairs(Players:GetPlayers()) do
		if Target == LocalPlayer then continue end
		-- ONLY target players holding a Knife
		if not hasExactTool(Target, KNIFE_TOOL_NAME) then continue end

		local Char = Target.Character
		if not Char then continue end
		local Root = Char.PrimaryPart or Char:FindFirstChild("HumanoidRootPart")
		if not Root then continue end

		local Params = RaycastParams.new()
		Params.FilterDescendantsInstances = {MyChar, Char}
		Params.FilterType = Enum.RaycastFilterType.Exclude
		Params.IgnoreWater = true

		local Direction = Root.Position - MyPos
		local Result = Workspace:Raycast(MyPos, Direction.Unit * Direction.Magnitude, Params)

		if not Result or (Result.Instance and Result.Instance:IsDescendantOf(Char)) then
			local Dist = Direction.Magnitude
			if Dist < MinDist then
				MinDist = Dist
				Closest = Target
			end
		end
	end
	return Closest
end

-- TOGGLE 1: Fixed Auto Throw Knife
local KnifeToggle = Instance.new("TextButton")
KnifeToggle.Name = "AutoThrowKnife"
KnifeToggle.Size = UDim2.new(0,280,0,55)
KnifeToggle.Position = UDim2.new(0,20,0,20)
KnifeToggle.BackgroundColor3 = Color3.fromRGB(245,245,245)
KnifeToggle.Text = "Auto Throw Knife : OFF"
KnifeToggle.Font = Enum.Font.GothamBold
KnifeToggle.TextScaled = true
KnifeToggle.TextColor3 = Color3.fromRGB(220,60,60)
KnifeToggle.AutoLocalize = false
KnifeToggle.Parent = Page2

Instance.new("UICorner", KnifeToggle).CornerRadius = UDim.new(0,10)

local KnifeEnabled = false
local lastThrow = 0
local THROW_DELAY = 0.75

local function SetKnifeNoClip(Knife)
	if not Knife then return end
	for _, Part in ipairs(Knife:GetDescendants()) do
		if Part:IsA("BasePart") then
			Part.CanCollide = false
			Part.CanTouch = false
		end
	end
end

task.spawn(function()
	while true do
		task.wait(0.2)
		if not KnifeEnabled then continue end

		local MyChar = LocalPlayer.Character
		if not MyChar then
			KnifeToggle.Text = "⏳ Waiting for character..."
			continue
		end

		local MyKnife = MyChar:FindFirstChild("Knife")
		if not MyKnife then
			KnifeToggle.Text = "⚠️ Equip Knife First!"
			continue
		end

		SetKnifeNoClip(MyKnife)
		local Target = GetClosestVisiblePlayer()

		if not Target then
			KnifeToggle.Text = "🔍 Scanning for players..."
			continue
		end

		if os.clock() - lastThrow < THROW_DELAY then continue end

		local MyPos = MyChar.PrimaryPart.Position
		local TargetPos = Target.Character.PrimaryPart.Position

		local args = {
			CFrame.new(MyPos, TargetPos) * CFrame.new(0, 1, -3),
			CFrame.new(TargetPos + Vector3.new(0, 1.5, 0))
		}

		local Events = MyKnife:FindFirstChild("Events")
		if Events then
			local ThrowEvent = Events:FindFirstChild("KnifeThrown")
			if ThrowEvent and ThrowEvent:IsA("RemoteEvent") then
				ThrowEvent:FireServer(unpack(args))
				lastThrow = os.clock()
				KnifeToggle.Text = "✅ Threw at "..Target.Name
				task.delay(0.6, function()
					if KnifeEnabled then KnifeToggle.Text = "🔍 Scanning for players..." end
				end)
			end
		end
	end
end)

local function ToggleKnife()
	KnifeEnabled = not KnifeEnabled
	if KnifeEnabled then
		KnifeToggle.Text = "🔍 Scanning for players..."
		KnifeToggle.TextColor3 = Color3.fromRGB(0,170,0)
	else
		KnifeToggle.Text = "Auto Throw Knife : OFF"
		KnifeToggle.TextColor3 = Color3.fromRGB(220,60,60)
	end
end

KnifeToggle.MouseButton1Click:Connect(ToggleKnife)
KnifeToggle.TouchTap:Connect(ToggleKnife)

-- TOGGLE 2: ✅ Auto Gun NOW ONLY SHOOTS KNIFE USERS (red outline)
local GunToggle = Instance.new("TextButton")
GunToggle.Name = "AutoGun"
GunToggle.Size = UDim2.new(0,300,0,55)
GunToggle.Position = UDim2.new(0,20,0,90)
GunToggle.BackgroundColor3 = Color3.fromRGB(245,245,245)
GunToggle.Text = "Auto Gun (Knife Only) : OFF"
GunToggle.Font = Enum.Font.GothamBold
GunToggle.TextScaled = true
GunToggle.TextColor3 = Color3.fromRGB(220,60,60)
GunToggle.AutoLocalize = false
GunToggle.Parent = Page2

Instance.new("UICorner", GunToggle).CornerRadius = UDim.new(0,10)

local GunEnabled = false

task.spawn(function()
	while task.wait(0.5) do
		if not GunEnabled then continue end

		local MyChar = LocalPlayer.Character
		local Gun = LocalPlayer.Backpack:FindFirstChild("Gun")
		if not Gun and MyChar then Gun = MyChar:FindFirstChild("Gun") end

		if not Gun then
			GunToggle.Text = "⚠️ Equip Gun First!"
			task.delay(2, function() if GunEnabled then GunToggle.Text = "🔫 Auto Gun (Knife Only)" end end)
			continue
		end

		-- ✅ ONLY targets players with Knife (red outline)
		local Target = GetClosestKnifeUser()
		if not Target then
			GunToggle.Text = "🔍 Looking for Knife Users..."
			continue
		end

		local MyPos = MyChar.PrimaryPart.Position
		local TargetPos = Target.Character.PrimaryPart.Position

		local args = {
			CFrame.new(MyPos, TargetPos) * CFrame.new(0, 1, -2),
			CFrame.new(TargetPos + Vector3.new(0, 1, 0))
		}

		local ShootEvent = Gun:FindFirstChild("Shoot")
		if ShootEvent and ShootEvent:IsA("RemoteEvent") then
			ShootEvent:FireServer(unpack(args))
			GunToggle.Text = "🎯 Shot Knife User: "..Target.Name
			task.delay(1.5, function() if GunEnabled then GunToggle.Text = "🔫 Auto Gun (Knife Only)" end end)
		else
			GunToggle.Text = "❌ Shoot Event Not Found!"
			task.delay(2, function() if GunEnabled then GunToggle.Text = "🔫 Auto Gun (Knife Only)" end end)
		end
	end
end)

local function ToggleGun()
	GunEnabled = not GunEnabled
	if GunEnabled then
		GunToggle.Text = "🔫 Auto Gun (Knife Only)"
		GunToggle.TextColor3 = Color3.fromRGB(0,170,0)
	else
		GunToggle.Text = "Auto Gun (Knife Only) : OFF"
		GunToggle.TextColor3 = Color3.fromRGB(220,60,60)
	end
end

GunToggle.MouseButton1Click:Connect(ToggleGun)
GunToggle.TouchTap:Connect(ToggleGun)

--========================
-- Tab Switching
--========================
local function Open(Page)
	Page1.Visible = false
	Page2.Visible = false
	Page3.Visible = false
	Page.Visible = true
end

Tab1.MouseButton1Click:Connect(function() Open(Page1) end)
Tab2.MouseButton1Click:Connect(function() Open(Page2) end)
Tab3.MouseButton1Click:Connect(function() Open(Page3) end)
