--[[
    ANIMAL HUB PREMIUM - OPTIMIZED
    Atalho: Right Shift | Fechar: Botão X
    FIXED: SURVIVALS + KILLERS
]]

local Players = game:GetService("Players")
local RS = game:GetService("ReplicatedStorage")
local TS = game:GetService("TweenService")
local UIS = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")

local LocalPlayer = Players.LocalPlayer
if not LocalPlayer then
	warn("Animal Hub precisa ser LocalScript.")
	return
end

local PlayerGui = LocalPlayer:WaitForChild("PlayerGui")

---------------------------------------------------------
-- // CONFIG
---------------------------------------------------------

local Config = {
	Visible = true,

	-- VISUALS
	FullBright = false,
	KillerESP = false,
	SurvivorESP = false,
	ItemESP = false,
	GeneratorESP = false,
	HitboxESP = false,
	PlayerInfoESP = false,
	ShowStats = false,
	DistanceESP = false,
	AntiLag = false,

	-- MOVEMENT
	Speed = 16,
	InfStamina = false,
	AutoGenerator = false,

	-- COMBAT
	AntiStun = false,
	NoCooldown = false,
	AutoCleanStatus = false,
	AutoHeal = false,

	-- CHARACTER PICK
	SelectedSurvivor = "Chance",
	SelectedKiller = "Jason",
	RequestedCharacter = "",
	PlayAsRole = "Survivor"
}

local Theme = {
	Bg = Color3.fromRGB(12, 12, 15),
	Sidebar = Color3.fromRGB(18, 18, 22),
	Accent = Color3.fromRGB(0, 255, 180),
	Text = Color3.fromRGB(255, 255, 255),
	Secondary = Color3.fromRGB(150, 150, 150)
}

local LightingDefaults = {
	Ambient = Lighting.Ambient,
	ColorShift_Bottom = Lighting.ColorShift_Bottom,
	ColorShift_Top = Lighting.ColorShift_Top,
	GlobalShadows = Lighting.GlobalShadows,
	ClockTime = Lighting.ClockTime
}

local ActiveItemESP = {}
local ActiveGeneratorESP = {}
local ModifiedHitboxes = {}
local SprintingCache = nil
local StatsLabel = nil

local SurvivorNames = {
	"Builderman",
	"Shedletsky",
	"007n7",
	"#SWATOfficer",
	"Taph",
	"Chance",
	"TwoTime",
	"Guest1337",
	"#MArtist",
	"Elliot",
	"Veeronica",
	"!NoobTheWorld",
	"JaneDoe",
	"Noob",
	"Dusekkar",
	"1xFunny",
	"c00lkiddFunny",
	"JohnDoeFunny"
}

local KillerNames = {
	"Jason",
	"Noli",
	"!slasher_FRIDAY",
	"!Brimstone",
	"Erlking",
	"!Sancho",
	"!SukunaKiller",
	"Sixer",
	"!OgGubby",
	"Nosferatu",
	"!Horse",
	"!Fog",
	"!Skinwalker",
	"!JohnDoe_MARCH",
	"1x1x1x1",
	"ShedletskyFunny",
	"Slasher",
	"c00lkidd",
	"JohnDoe"
}

local CharacterOverrides = {
	Survivor = {},
	Killer = {}
}

---------------------------------------------------------
-- // CLEAN OLD GUI
---------------------------------------------------------

local Old = PlayerGui:FindFirstChild("AnimalHub_Final")
if Old then
	Old:Destroy()
end

---------------------------------------------------------
-- // HELPERS
---------------------------------------------------------

local function GetCharacter()
	return LocalPlayer.Character
end

local function GetHumanoid()
	local Char = GetCharacter()
	if not Char then
		return nil
	end
	return Char:FindFirstChild("Humanoid")
end

local function GetRootPart(model)
	if not model then
		return nil
	end

	if model:IsA("Model") then
		return model.PrimaryPart or model:FindFirstChild("HumanoidRootPart") or model:FindFirstChildWhichIsA("BasePart")
	end

	if model:IsA("BasePart") then
		return model
	end

	return nil
end

local function GetDistanceFromLocal(part)
	local char = GetCharacter()
	local root = char and GetRootPart(char)
	if not root or not part then
		return nil
	end
	return (root.Position - part.Position).Magnitude
end

local function GetSprintingModule()
	if SprintingCache then
		return SprintingCache
	end

	local systems = RS:FindFirstChild("Systems")
	if not systems then
		return nil
	end

	local characterFolder = systems:FindFirstChild("Character")
	if not characterFolder then
		return nil
	end

	local gameFolder = characterFolder:FindFirstChild("Game")
	if not gameFolder then
		return nil
	end

	local sprinting = gameFolder:FindFirstChild("Sprinting")
	if not sprinting then
		return nil
	end

	local ok, mod = pcall(require, sprinting)
	if ok and type(mod) == "table" then
		SprintingCache = mod
		return mod
	end

	return nil
end

local function SetInfiniteStamina(state)
	local sprinting = GetSprintingModule()
	if not sprinting then
		return
	end

	sprinting.StaminaLossDisabled = state

	if state then
		sprinting.timeUntilStaminaRecovers = 0
		sprinting.Stamina = sprinting.MaxStamina or 100
	end
end

local function ApplyFullBright()
	Lighting.Ambient = Color3.new(1, 1, 1)
	Lighting.ColorShift_Bottom = Color3.new(1, 1, 1)
	Lighting.ColorShift_Top = Color3.new(1, 1, 1)
	Lighting.GlobalShadows = false
	Lighting.ClockTime = 12
end

local function RestoreFullBright()
	Lighting.Ambient = LightingDefaults.Ambient
	Lighting.ColorShift_Bottom = LightingDefaults.ColorShift_Bottom
	Lighting.ColorShift_Top = LightingDefaults.ColorShift_Top
	Lighting.GlobalShadows = LightingDefaults.GlobalShadows
	Lighting.ClockTime = LightingDefaults.ClockTime
end

local function ApplyAntiLag()
	for _, v in ipairs(workspace:GetDescendants()) do
		if v:IsA("ParticleEmitter") or v:IsA("Trail") then
			v.Enabled = false
		elseif v:IsA("Beam") then
			v.Enabled = false
		end
	end

	Lighting.GlobalShadows = false
end

local function CreateStatsUI(screenGui)
	if StatsLabel then
		return
	end

	StatsLabel = Instance.new("TextLabel")
	StatsLabel.Name = "StatsLabel"
	StatsLabel.Size = UDim2.new(0, 210, 0, 68)
	StatsLabel.Position = UDim2.new(0, 10, 1, -78)
	StatsLabel.BackgroundColor3 = Color3.fromRGB(0, 0, 0)
	StatsLabel.BackgroundTransparency = 0.3
	StatsLabel.TextColor3 = Color3.new(1, 1, 1)
	StatsLabel.TextXAlignment = Enum.TextXAlignment.Left
	StatsLabel.TextYAlignment = Enum.TextYAlignment.Top
	StatsLabel.TextSize = 14
	StatsLabel.Font = Enum.Font.Gotham
	StatsLabel.Text = ""
	StatsLabel.Parent = screenGui
	Instance.new("UICorner", StatsLabel)
end

local function DestroyStatsUI()
	if StatsLabel then
		StatsLabel:Destroy()
		StatsLabel = nil
	end
end

local function BypassCooldowns()
	local assets = RS:FindFirstChild("Assets")
	if not assets then
		return
	end

	local killers = assets:FindFirstChild("Killers")
	if not killers then
		return
	end

	for _, killer in ipairs(killers:GetChildren()) do
		local config = killer:FindFirstChild("Config")
		if config and config:IsA("ModuleScript") then
			pcall(function()
				local data = require(config)
				if data.SlashCooldown ~= nil then data.SlashCooldown = 0 end
				if data.Cooldown ~= nil then data.Cooldown = 0 end
				if data.Windup ~= nil then data.Windup = 0 end
				if data.AttackCooldown ~= nil then data.AttackCooldown = 0 end
				if data.PunchCooldown ~= nil then data.PunchCooldown = 0 end
			end)
		end
	end
end

local function IsKillerReal(p)
	if not p or not p.Character then
		return false
	end

	local assets = RS:FindFirstChild("Assets")
	if assets and assets:FindFirstChild("Killers") then
		if assets.Killers:FindFirstChild(p.Character.Name) then
			return true
		end
	end

	if p:GetAttribute("IsKiller") == true or p.Character:GetAttribute("Role") == "Killer" then
		return true
	end

	if p.Character:FindFirstChild("Weapon") or p.Character:FindFirstChild("Knife") then
		return true
	end

	return false
end

---------------------------------------------------------
-- // CHARACTER CONFIG HELPERS
---------------------------------------------------------

local function GetAssetsFolder()
	return RS:FindFirstChild("Assets")
end

local function GetRoleFolder(role)
	local assets = GetAssetsFolder()
	if not assets then
		return nil
	end
	if role == "Survivor" then
		return assets:FindFirstChild("Survivors")
	end
	return assets:FindFirstChild("Killers")
end

local function FindCharacterFolder(role, selectedName)
	local folder = GetRoleFolder(role)
	if not folder then
		return nil
	end

	local direct = folder:FindFirstChild(selectedName)
	if direct then
		return direct
	end

	for _, obj in ipairs(folder:GetChildren()) do
		if string.lower(obj.Name) == string.lower(selectedName) then
			return obj
		end
	end

	return nil
end

local function GetConfigModuleFromFolder(folder)
	if not folder then
		return nil
	end

	local direct = folder:FindFirstChild("Config")
	if direct and direct:IsA("ModuleScript") then
		return direct
	end

	for _, d in ipairs(folder:GetDescendants()) do
		if d.Name == "Config" and d:IsA("ModuleScript") then
			return d
		end
	end

	return nil
end

local function SafeRequire(moduleScript)
	if not moduleScript then
		return nil
	end

	local ok, data = pcall(require, moduleScript)
	if ok and type(data) == "table" then
		return data
	end

	return nil
end

local function GetSelectedName(role)
	return role == "Survivor" and Config.SelectedSurvivor or Config.SelectedKiller
end

local function SetSelectedName(role, value)
	if role == "Survivor" then
		Config.SelectedSurvivor = value
	else
		Config.SelectedKiller = value
	end
end

local function EnsureOverrideBucket(role, name)
	CharacterOverrides[role][name] = CharacterOverrides[role][name] or {}
	return CharacterOverrides[role][name]
end

local function SetOverride(role, name, key, value)
	local bucket = EnsureOverrideBucket(role, name)
	bucket[key] = value
end

local function ApplyOverridesToConfig(role, name)
	local folder = FindCharacterFolder(role, name)
	if not folder then
		return nil, nil
	end

	local configModule = GetConfigModuleFromFolder(folder)
	local data = SafeRequire(configModule)
	if not data then
		return folder, nil
	end

	local bucket = CharacterOverrides[role][name]
	if bucket then
		for key, value in pairs(bucket) do
			if type(data[key]) == "number" then
				data[key] = value
			end
		end
	end

	return folder, data
end

local function PublishCharacterRequest()
	LocalPlayer:SetAttribute("SelectedSurvivorName", Config.SelectedSurvivor)
	LocalPlayer:SetAttribute("SelectedKillerName", Config.SelectedKiller)
	LocalPlayer:SetAttribute("RequestedCharacter", Config.RequestedCharacter)
	LocalPlayer:SetAttribute("PlayAsRole", Config.PlayAsRole)
end

local function UseSelectedCharacter(role)
	Config.PlayAsRole = role
	Config.RequestedCharacter = GetSelectedName(role)
	PublishCharacterRequest()
end

local function KeyLooksUseful(key)
	local lower = string.lower(key)

	local patterns = {
		"damage", "cooldown", "windup", "linger", "stun", "range", "size",
		"chance", "duration", "speed", "force", "radius", "heal", "amount",
		"distance", "delay", "knockback", "fuse", "blind", "time", "level",
		"bonus", "penalty", "throw", "width", "offset", "health", "limit",
		"count", "blood", "charge", "pity", "success", "failure"
	}

	for _, pattern in ipairs(patterns) do
		if lower:find(pattern) then
			return true
		end
	end

	return false
end

local function GetSliderRangeForKey(key, value)
	local lower = string.lower(key)

	if lower:find("chance") or lower:find("pity") or lower:find("success") or lower:find("failure") then
		return 0, 100
	elseif lower:find("damage") then
		return 0, math.max(250, math.ceil(value * 3 + 20))
	elseif lower:find("cooldown") or lower:find("windup") or lower:find("linger") or lower:find("duration") or lower:find("delay") or lower:find("time") or lower:find("fuse") then
		return 0, math.max(60, math.ceil(value * 3 + 5))
	elseif lower:find("speed") then
		return 0, math.max(200, math.ceil(value * 3 + 10))
	elseif lower:find("range") or lower:find("radius") or lower:find("distance") or lower:find("width") or lower:find("size") or lower:find("offset") then
		return 0, math.max(200, math.ceil(value * 3 + 10))
	elseif lower:find("level") then
		return 0, 20
	elseif lower:find("health") then
		return 0, math.max(1000, math.ceil(value * 3 + 50))
	elseif lower:find("limit") or lower:find("count") or lower:find("charge") then
		return 0, math.max(20, math.ceil(value * 3 + 5))
	elseif lower:find("force") or lower:find("knockback") then
		return 0, math.max(200, math.ceil(value * 3 + 10))
	elseif lower:find("heal") or lower:find("amount") or lower:find("bonus") or lower:find("penalty") then
		return 0, math.max(250, math.ceil(value * 3 + 20))
	end

	if value <= 5 then
		return 0, 25
	elseif value <= 20 then
		return 0, 100
	elseif value <= 100 then
		return 0, 250
	end

	return 0, math.max(500, math.ceil(value * 2))
end

local function FormatNiceKey(key)
	local formatted = key:gsub("(%l)(%u)", "%1 %2")
	formatted = formatted:gsub("_", " ")
	return formatted
end

---------------------------------------------------------
-- // PLAYER INFO ESP
---------------------------------------------------------

local function EnsurePlayerInfoESP(character)
	local head = character and character:FindFirstChild("Head")
	if not head then
		return nil
	end

	local bill = head:FindFirstChild("AnimalPlayerInfoBill")
	if not bill then
		bill = Instance.new("BillboardGui")
		bill.Name = "AnimalPlayerInfoBill"
		bill.Size = UDim2.new(0, 170, 0, 52)
		bill.StudsOffset = Vector3.new(0, 3.2, 0)
		bill.AlwaysOnTop = true
		bill.MaxDistance = 250
		bill.ResetOnSpawn = false
		bill.Parent = head

		local txt = Instance.new("TextLabel")
		txt.Name = "Label"
		txt.Size = UDim2.new(1, 0, 1, 0)
		txt.BackgroundTransparency = 1
		txt.TextScaled = false
		txt.TextWrapped = true
		txt.TextSize = 13
		txt.Font = Enum.Font.GothamBold
		txt.TextStrokeTransparency = 0
		txt.RichText = false
		txt.Parent = bill
	end

	return bill
end

local function RemovePlayerInfoESP(character)
	if not character then
		return
	end

	local head = character:FindFirstChild("Head")
	if not head then
		return
	end

	local bill = head:FindFirstChild("AnimalPlayerInfoBill")
	if bill then
		bill:Destroy()
	end
end

local function UpdatePlayerInfoESP(player)
	if not player or player == LocalPlayer or not player.Character then
		return
	end

	local character = player.Character
	local humanoid = character:FindFirstChild("Humanoid")
	local root = GetRootPart(character)
	local bill = EnsurePlayerInfoESP(character)

	if not humanoid or not root or not bill then
		return
	end

	local dist = GetDistanceFromLocal(root) or 0
	local health = math.floor(humanoid.Health)
	local maxHealth = math.floor(humanoid.MaxHealth)
	local role = IsKillerReal(player) and "Killer" or "Survivor"

	bill.Enabled = Config.PlayerInfoESP or Config.DistanceESP
	bill.Label.TextColor3 = IsKillerReal(player) and Color3.fromRGB(255, 90, 90) or Color3.fromRGB(120, 220, 255)
	bill.Label.Text =
		player.Name ..
		"\nHP: " .. health .. "/" .. maxHealth ..
		"\nDist: " .. math.floor(dist) .. "m [" .. role .. "]"
end

---------------------------------------------------------
-- // ITEM ESP
---------------------------------------------------------

local function GetIngameFolder()
	local map = workspace:FindFirstChild("Map")
	if not map then
		return nil
	end
	return map:FindFirstChild("Ingame")
end

local function IsItemObject(obj)
	if not obj then
		return false
	end

	if obj:FindFirstAncestorWhichIsA("Tool") then
		return true
	end

	if obj:IsA("Tool") then
		return true
	end

	if obj:FindFirstChild("ItemRoot", true) then
		return true
	end

	local prompt = obj:FindFirstChildWhichIsA("ProximityPrompt", true)
	if prompt and prompt:GetAttribute("Theme") == "Item" then
		return true
	end

	return false
end

local function GetItemHost(obj)
	if not obj then
		return nil
	end

	if obj:IsA("Tool") then
		return obj
	end

	local tool = obj:FindFirstAncestorWhichIsA("Tool")
	if tool then
		return tool
	end

	if obj:IsA("Model") then
		return obj
	end

	local model = obj:FindFirstAncestorOfClass("Model")
	if model then
		return model
	end

	return obj
end

local function GetItemAdornee(obj)
	if not obj then
		return nil
	end

	local host = GetItemHost(obj)
	if not host then
		return nil
	end

	if host:IsA("BasePart") then
		return host
	end

	local root = host:FindFirstChild("ItemRoot", true)
	if root and root:IsA("BasePart") then
		return root
	end

	if host:IsA("Tool") then
		local handle = host:FindFirstChild("Handle")
		if handle and handle:IsA("BasePart") then
			return handle
		end
	end

	if host:IsA("Model") then
		return host.PrimaryPart or host:FindFirstChildWhichIsA("BasePart", true)
	end

	return host:FindFirstChildWhichIsA("BasePart", true)
end

local function ApplyItemESP(obj)
	local host = GetItemHost(obj)
	if not host or not host.Parent then
		return
	end

	local adornee = GetItemAdornee(host)
	if not adornee then
		return
	end

	local hl = host:FindFirstChild("AnimalItemHighlight")
	if not hl then
		hl = Instance.new("Highlight")
		hl.Name = "AnimalItemHighlight"
		hl.FillColor = Color3.fromRGB(255, 220, 90)
		hl.OutlineColor = Color3.fromRGB(255, 255, 255)
		hl.FillTransparency = 0.45
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.Parent = host
	end

	local bill = host:FindFirstChild("AnimalItemBillboard")
	if not bill then
		bill = Instance.new("BillboardGui")
		bill.Name = "AnimalItemBillboard"
		bill.Size = UDim2.new(0, 170, 0, 34)
		bill.StudsOffset = Vector3.new(0, 2.4, 0)
		bill.AlwaysOnTop = true
		bill.MaxDistance = 130
		bill.Parent = host

		local txt = Instance.new("TextLabel")
		txt.Name = "Label"
		txt.Size = UDim2.new(1, 0, 1, 0)
		txt.BackgroundTransparency = 1
		txt.TextScaled = true
		txt.Font = Enum.Font.GothamBold
		txt.TextColor3 = Color3.fromRGB(255, 220, 90)
		txt.TextStrokeTransparency = 0
		txt.Parent = bill
	end

	local dist = GetDistanceFromLocal(adornee)
	local shownName = host.Name

	if host:IsA("Tool") and host:GetAttribute("DisplayName") then
		shownName = tostring(host:GetAttribute("DisplayName"))
	end

	bill.Adornee = adornee
	bill.Label.Text = dist and (shownName .. " [" .. math.floor(dist) .. "m]") or shownName
	ActiveItemESP[host] = true
end

local function RemoveItemESP(obj)
	local host = GetItemHost(obj) or obj
	if not host then
		return
	end

	local bill = host:FindFirstChild("AnimalItemBillboard")
	if bill then
		bill:Destroy()
	end

	local hl = host:FindFirstChild("AnimalItemHighlight")
	if hl then
		hl:Destroy()
	end

	ActiveItemESP[host] = nil
end

local function ClearItemESP()
	for obj, _ in pairs(ActiveItemESP) do
		if obj then
			RemoveItemESP(obj)
		end
	end
	table.clear(ActiveItemESP)
end

---------------------------------------------------------
-- // GENERATOR ESP
---------------------------------------------------------

local function IsGeneratorObject(obj)
	if not obj then
		return false
	end

	local n = string.lower(obj.Name)
	if n:find("generator") then
		return true
	end

	if obj:FindFirstChild("Remotes") and obj.Remotes:FindFirstChild("BE") then
		return true
	end

	return false
end

local function GetGeneratorAdornee(obj)
	if obj:IsA("BasePart") then
		return obj
	end

	if obj:IsA("Model") then
		return obj.PrimaryPart or obj:FindFirstChildWhichIsA("BasePart", true)
	end

	return nil
end

local function ApplyGeneratorESP(obj)
	local adornee = GetGeneratorAdornee(obj)
	if not adornee then
		return
	end

	local hl = obj:FindFirstChild("AnimalGeneratorHighlight")
	if not hl then
		hl = Instance.new("Highlight")
		hl.Name = "AnimalGeneratorHighlight"
		hl.FillColor = Color3.fromRGB(0, 255, 140)
		hl.OutlineColor = Color3.fromRGB(255, 255, 255)
		hl.FillTransparency = 0.45
		hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
		hl.Parent = obj
	end

	local bill = obj:FindFirstChild("AnimalGeneratorBillboard")
	if not bill then
		bill = Instance.new("BillboardGui")
		bill.Name = "AnimalGeneratorBillboard"
		bill.Size = UDim2.new(0, 140, 0, 28)
		bill.StudsOffset = Vector3.new(0, 3, 0)
		bill.AlwaysOnTop = true
		bill.MaxDistance = 110
		bill.Parent = obj

		local txt = Instance.new("TextLabel")
		txt.Name = "Label"
		txt.Size = UDim2.new(1, 0, 1, 0)
		txt.BackgroundTransparency = 1
		txt.TextScaled = true
		txt.Font = Enum.Font.GothamBold
		txt.TextColor3 = Color3.fromRGB(0, 255, 140)
		txt.TextStrokeTransparency = 0
		txt.Parent = bill
	end

	local dist = GetDistanceFromLocal(adornee)
	bill.Adornee = adornee
	bill.Label.Text = dist and ("GERADOR [" .. math.floor(dist) .. "m]") or "GERADOR"
	ActiveGeneratorESP[obj] = true
end

local function RemoveGeneratorESP(obj)
	local hl = obj and obj:FindFirstChild("AnimalGeneratorHighlight")
	if hl then
		hl:Destroy()
	end

	local bill = obj and obj:FindFirstChild("AnimalGeneratorBillboard")
	if bill then
		bill:Destroy()
	end

	ActiveGeneratorESP[obj] = nil
end

local function ClearGeneratorESP()
	for obj, _ in pairs(ActiveGeneratorESP) do
		if obj and obj.Parent then
			RemoveGeneratorESP(obj)
		end
	end
	table.clear(ActiveGeneratorESP)
end

---------------------------------------------------------
-- // HITBOX ESP
---------------------------------------------------------

local function GetHitboxesFolder()
	return workspace:FindFirstChild("Hitboxes")
end

local function ApplyHitboxESP(part)
	if not part or not part:IsA("BasePart") then
		return
	end

	if not ModifiedHitboxes[part] then
		ModifiedHitboxes[part] = {
			Transparency = part.Transparency,
			Material = part.Material,
			Color = part.Color
		}
	end

	part.Transparency = part:GetAttribute("Hidden") and 0.8 or 0.55
	part.Material = Enum.Material.ForceField
	part.Color = Color3.fromRGB(255, 80, 80)
end

local function RemoveHitboxESP(part)
	if not part or not part:IsA("BasePart") then
		return
	end

	local old = ModifiedHitboxes[part]
	if old then
		part.Transparency = old.Transparency
		part.Material = old.Material
		part.Color = old.Color
		ModifiedHitboxes[part] = nil
	else
		part.Transparency = 1
	end
end

local function ClearHitboxESP()
	for part, _ in pairs(ModifiedHitboxes) do
		if part and part.Parent then
			RemoveHitboxESP(part)
		end
	end
	table.clear(ModifiedHitboxes)
end

---------------------------------------------------------
-- // AUTO GENERATOR HELPER
---------------------------------------------------------

local function GetPuzzleUI()
	for _, gui in ipairs(PlayerGui:GetChildren()) do
		if gui.Name == "PuzzleUI" then
			return gui
		end
	end
	return nil
end

local function HandleGeneratorUI()
	local puzzle = GetPuzzleUI()
	if not puzzle then
		return
	end

	local container = puzzle:FindFirstChild("Container")
	if not container then
		return
	end

	local tutorial = container:FindFirstChild("Tutorial")
	if tutorial then
		tutorial.Visible = false
	end
end

---------------------------------------------------------
-- // UI
---------------------------------------------------------

local ScreenGui = Instance.new("ScreenGui", PlayerGui)
ScreenGui.Name = "AnimalHub_Final"
ScreenGui.ResetOnSpawn = false
ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
ScreenGui.Enabled = true

local Main = Instance.new("Frame", ScreenGui)
Main.Size = UDim2.new(0, 540, 0, 420)
Main.Position = UDim2.new(0.5, 0, 0.5, 0)
Main.AnchorPoint = Vector2.new(0.5, 0.5)
Main.BackgroundColor3 = Theme.Bg
Main.BorderSizePixel = 0
Main.ClipsDescendants = true
Main.Visible = true
Instance.new("UICorner", Main).CornerRadius = UDim.new(0, 12)

local Stroke = Instance.new("UIStroke", Main)
Stroke.Thickness = 2
Stroke.Color = Theme.Accent
Stroke.Transparency = 0.4

local Sidebar = Instance.new("Frame", Main)
Sidebar.Size = UDim2.new(0, 150, 1, 0)
Sidebar.BackgroundColor3 = Theme.Sidebar
Sidebar.BorderSizePixel = 0

local SidebarLine = Instance.new("Frame", Sidebar)
SidebarLine.Size = UDim2.new(0, 2, 1, 0)
SidebarLine.Position = UDim2.new(1, 0, 0, 0)
SidebarLine.BackgroundColor3 = Theme.Accent
SidebarLine.BackgroundTransparency = 0.7

local Title = Instance.new("TextLabel", Sidebar)
Title.Size = UDim2.new(1, 0, 0, 60)
Title.Text = "ANIMAL HUB"
Title.Font = Enum.Font.GothamBold
Title.TextColor3 = Theme.Accent
Title.TextSize = 18
Title.BackgroundTransparency = 1

local DragArea = Instance.new("Frame", Main)
DragArea.Size = UDim2.new(1, 0, 0, 36)
DragArea.BackgroundTransparency = 1

local CloseBtn = Instance.new("TextButton", Main)
CloseBtn.Size = UDim2.new(0, 30, 0, 30)
CloseBtn.Position = UDim2.new(1, -35, 0, 5)
CloseBtn.Text = "×"
CloseBtn.TextColor3 = Color3.new(1, 0.2, 0.2)
CloseBtn.TextSize = 32
CloseBtn.BackgroundTransparency = 1
CloseBtn.MouseButton1Click:Connect(function()
	RestoreFullBright()
	ClearItemESP()
	ClearGeneratorESP()
	ClearHitboxESP()
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer and p.Character then
			RemovePlayerInfoESP(p.Character)
		end
	end
	DestroyStatsUI()
	ScreenGui:Destroy()
end)

local PageContainer = Instance.new("Frame", Main)
PageContainer.Size = UDim2.new(1, -170, 1, -20)
PageContainer.Position = UDim2.new(0, 160, 0, 10)
PageContainer.BackgroundTransparency = 1

local Pages = {}

local function NewPage(name, id)
	local p = Instance.new("ScrollingFrame", PageContainer)
	p.Size = UDim2.new(1, 0, 1, 0)
	p.BackgroundTransparency = 1
	p.Visible = (id == 1)
	p.ScrollBarThickness = 0
	p.AutomaticCanvasSize = Enum.AutomaticSize.Y
	p.CanvasSize = UDim2.new()

	local padding = Instance.new("UIPadding", p)
	padding.PaddingBottom = UDim.new(0, 10)

	local list = Instance.new("UIListLayout", p)
	list.Padding = UDim.new(0, 10)

	Pages[name] = p

	local tabBtn = Instance.new("TextButton", Sidebar)
	tabBtn.Size = UDim2.new(1, -20, 0, 38)
	tabBtn.Position = UDim2.new(0, 10, 0, 80 + (id - 1) * 45)
	tabBtn.Text = name
	tabBtn.Font = Enum.Font.GothamMedium
	tabBtn.TextSize = 14
	tabBtn.BackgroundColor3 = Theme.Bg
	tabBtn.TextColor3 = Theme.Secondary
	Instance.new("UICorner", tabBtn)

	tabBtn.MouseButton1Click:Connect(function()
		for _, pg in pairs(Pages) do
			pg.Visible = false
		end
		p.Visible = true

		for _, b in pairs(Sidebar:GetChildren()) do
			if b:IsA("TextButton") then
				TS:Create(b, TweenInfo.new(0.2), {TextColor3 = Theme.Secondary}):Play()
			end
		end

		TS:Create(tabBtn, TweenInfo.new(0.2), {TextColor3 = Theme.Accent}):Play()
	end)

	if id == 1 then
		tabBtn.TextColor3 = Theme.Accent
	end

	return p
end

local VisualsTab = NewPage("VISUALS", 1)
local MovementTab = NewPage("MOVEMENT", 2)
local CombatTab = NewPage("COMBAT", 3)
local SurvivalsTab = NewPage("SURVIVALS", 4)
local KillersTab = NewPage("KILLERS", 5)

---------------------------------------------------------
-- // UI COMPONENTS
---------------------------------------------------------

local interactingWithControl = false

local function CreateToggle(parent, text, callback)
	local btn = Instance.new("TextButton", parent)
	btn.Size = UDim2.new(1, -10, 0, 44)
	btn.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
	btn.Text = "  " .. text
	btn.TextColor3 = Theme.Secondary
	btn.TextXAlignment = Enum.TextXAlignment.Left
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 14
	Instance.new("UICorner", btn)

	local status = Instance.new("Frame", btn)
	status.Size = UDim2.new(0, 35, 0, 18)
	status.Position = UDim2.new(1, -45, 0.5, -9)
	status.BackgroundColor3 = Color3.fromRGB(50, 50, 55)
	Instance.new("UICorner", status).CornerRadius = UDim.new(1, 0)

	local active = false

	btn.MouseButton1Click:Connect(function()
		interactingWithControl = true
		active = not active

		TS:Create(status, TweenInfo.new(0.2), {
			BackgroundColor3 = active and Theme.Accent or Color3.fromRGB(50, 50, 55)
		}):Play()

		btn.TextColor3 = active and Theme.Accent or Theme.Secondary
		callback(active)
	end)
end

local function CreateSlider(parent, text, min, max, default, callback)
	local frame = Instance.new("Frame", parent)
	frame.Size = UDim2.new(1, -10, 0, 66)
	frame.BackgroundTransparency = 1

	local label = Instance.new("TextLabel", frame)
	label.Size = UDim2.new(1, 0, 0, 25)
	label.Text = text .. ": " .. tostring(default)
	label.TextColor3 = Theme.Text
	label.Font = Enum.Font.Gotham
	label.BackgroundTransparency = 1
	label.TextXAlignment = Enum.TextXAlignment.Left
	label.TextSize = 14

	local bar = Instance.new("Frame", frame)
	bar.Size = UDim2.new(1, 0, 0, 6)
	bar.Position = UDim2.new(0, 0, 0, 40)
	bar.BackgroundColor3 = Color3.fromRGB(40, 40, 45)
	Instance.new("UICorner", bar)

	local fill = Instance.new("Frame", bar)
	local div = (max - min)
	local pct = div ~= 0 and ((default - min) / div) or 0
	fill.Size = UDim2.new(math.clamp(pct, 0, 1), 0, 1, 0)
	fill.BackgroundColor3 = Theme.Accent
	Instance.new("UICorner", fill)

	local draggingSlider = false

	local function UpdateSlider()
		local barWidth = math.max(bar.AbsoluteSize.X, 1)
		local pctNow = math.clamp((UIS:GetMouseLocation().X - bar.AbsolutePosition.X) / barWidth, 0, 1)
		fill.Size = UDim2.new(pctNow, 0, 1, 0)
		local raw = min + (max - min) * pctNow
		local val = math.floor(raw + 0.5)
		label.Text = text .. ": " .. tostring(val)
		callback(val)
	end

	bar.InputBegan:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 then
			interactingWithControl = true
			draggingSlider = true
			UpdateSlider()
		end
	end)

	UIS.InputChanged:Connect(function(i)
		if draggingSlider and i.UserInputType == Enum.UserInputType.MouseMovement then
			UpdateSlider()
		end
	end)

	UIS.InputEnded:Connect(function(i)
		if i.UserInputType == Enum.UserInputType.MouseButton1 then
			draggingSlider = false
		end
	end)

	return frame
end

local function CreateCycleButton(parent, text, values, defaultValue, callback)
	local btn = Instance.new("TextButton", parent)
	btn.Size = UDim2.new(1, -10, 0, 44)
	btn.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
	btn.TextColor3 = Theme.Text
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 14
	Instance.new("UICorner", btn)

	local index = 1
	for i, v in ipairs(values) do
		if v == defaultValue then
			index = i
			break
		end
	end

	local function Refresh()
		btn.Text = text .. ": " .. tostring(values[index] or "N/A")
		callback(values[index])
	end

	btn.MouseButton1Click:Connect(function()
		interactingWithControl = true
		if #values == 0 then
			return
		end
		index += 1
		if index > #values then
			index = 1
		end
		Refresh()
	end)

	Refresh()
	return btn
end

local function CreateButton(parent, text, callback)
	local btn = Instance.new("TextButton", parent)
	btn.Size = UDim2.new(1, -10, 0, 44)
	btn.BackgroundColor3 = Color3.fromRGB(25, 25, 30)
	btn.Text = text
	btn.TextColor3 = Theme.Text
	btn.Font = Enum.Font.GothamSemibold
	btn.TextSize = 14
	Instance.new("UICorner", btn)

	btn.MouseButton1Click:Connect(function()
		interactingWithControl = true
		callback()
	end)

	return btn
end

local function CreateSectionLabel(parent, text)
	local lbl = Instance.new("TextLabel", parent)
	lbl.Size = UDim2.new(1, -10, 0, 26)
	lbl.BackgroundTransparency = 1
	lbl.Text = text
	lbl.TextXAlignment = Enum.TextXAlignment.Left
	lbl.Font = Enum.Font.GothamBold
	lbl.TextSize = 15
	lbl.TextColor3 = Theme.Accent
	return lbl
end

local function ClearDynamicPage(page)
	for _, child in ipairs(page:GetChildren()) do
		if not child:IsA("UIListLayout") and not child:IsA("UIPadding") then
			child:Destroy()
		end
	end
end

local RebuildPageSurvivors
local RebuildPageKillers

local function BuildDynamicConfigControls(page, role)
	local selectedName = GetSelectedName(role)
	local folder, data = ApplyOverridesToConfig(role, selectedName)

	CreateSectionLabel(page, role == "Survivor" and "Selecionar Survivor" or "Selecionar Killer")

	local nameList = role == "Survivor" and SurvivorNames or KillerNames
	CreateCycleButton(page, role, nameList, selectedName, function(v)
		if v then
			SetSelectedName(role, v)
			if role == "Survivor" then
				RebuildPageSurvivors()
			else
				RebuildPageKillers()
			end
		end
	end)

	CreateButton(page, role == "Survivor" and "Jogar com Survivor Selecionado" or "Jogar com Killer Selecionado", function()
		UseSelectedCharacter(role)
	end)

	CreateSectionLabel(page, "Personagem Atual: " .. tostring(selectedName))

	if not folder then
		CreateSectionLabel(page, "Pasta não encontrada em Assets/" .. (role == "Survivor" and "Survivors" or "Killers"))
		return
	end

	if not data then
		CreateSectionLabel(page, "Config não encontrado ou require falhou")
		return
	end

	local numericKeys = {}
	for key, value in pairs(data) do
		if type(key) == "string" and type(value) == "number" and KeyLooksUseful(key) then
			table.insert(numericKeys, key)
		end
	end
	table.sort(numericKeys)

	if #numericKeys == 0 then
		CreateSectionLabel(page, "Esse personagem não expôs números úteis no Config")
		return
	end

	CreateSectionLabel(page, "Opções do Script")

	for _, key in ipairs(numericKeys) do
		local currentValue = data[key]
		local min, max = GetSliderRangeForKey(key, currentValue)

		CreateSlider(page, FormatNiceKey(key), min, max, currentValue, function(v)
			SetOverride(role, selectedName, key, v)
			if type(data[key]) == "number" then
				data[key] = v
			end
		end)
	end
end

RebuildPageSurvivors = function()
	ClearDynamicPage(SurvivalsTab)
	BuildDynamicConfigControls(SurvivalsTab, "Survivor")
end

RebuildPageKillers = function()
	ClearDynamicPage(KillersTab)
	BuildDynamicConfigControls(KillersTab, "Killer")
end

---------------------------------------------------------
-- // ORDERED TOGGLES
---------------------------------------------------------

CreateToggle(VisualsTab, "Full Bright", function(v)
	Config.FullBright = v
	if v then
		ApplyFullBright()
	else
		RestoreFullBright()
	end
end)

CreateToggle(VisualsTab, "ESP Killers", function(v)
	Config.KillerESP = v
end)

CreateToggle(VisualsTab, "ESP Survivors", function(v)
	Config.SurvivorESP = v
end)

CreateToggle(VisualsTab, "ESP Players Info", function(v)
	Config.PlayerInfoESP = v
	if not v and not Config.DistanceESP then
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer and p.Character then
				RemovePlayerInfoESP(p.Character)
			end
		end
	end
end)

CreateToggle(VisualsTab, "Distance ESP", function(v)
	Config.DistanceESP = v
	if not v and not Config.PlayerInfoESP then
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer and p.Character then
				RemovePlayerInfoESP(p.Character)
			end
		end
	end
end)

CreateToggle(VisualsTab, "ESP Itens", function(v)
	Config.ItemESP = v
	if not v then
		ClearItemESP()
	end
end)

CreateToggle(VisualsTab, "ESP Geradores", function(v)
	Config.GeneratorESP = v
	if not v then
		ClearGeneratorESP()
	end
end)

CreateToggle(VisualsTab, "ESP Hitboxes", function(v)
	Config.HitboxESP = v
	if not v then
		ClearHitboxESP()
	end
end)

CreateToggle(VisualsTab, "Mostrar Stats", function(v)
	Config.ShowStats = v
	if not v then
		DestroyStatsUI()
	end
end)

CreateToggle(VisualsTab, "Anti Lag", function(v)
	Config.AntiLag = v
end)

CreateSlider(MovementTab, "Velocidade", 16, 250, 16, function(v)
	Config.Speed = v
	local hum = GetHumanoid()
	if hum then
		hum:SetAttribute("BaseSpeed", v)
		hum.WalkSpeed = v
	end
end)

CreateToggle(MovementTab, "Stamina Infinita", function(v)
	Config.InfStamina = v
	SetInfiniteStamina(v)
end)

CreateToggle(MovementTab, "Auto Generator", function(v)
	Config.AutoGenerator = v
end)

CreateToggle(CombatTab, "Anti-Stun (Instant)", function(v)
	Config.AntiStun = v
end)

CreateToggle(CombatTab, "No Cooldown", function(v)
	Config.NoCooldown = v
end)

CreateToggle(CombatTab, "Auto Clean Status", function(v)
	Config.AutoCleanStatus = v
end)

CreateToggle(CombatTab, "Auto Heal", function(v)
	Config.AutoHeal = v
end)

RebuildPageSurvivors()
RebuildPageKillers()
PublishCharacterRequest()

---------------------------------------------------------
-- // CHARACTER REAPPLY
---------------------------------------------------------

LocalPlayer.CharacterAdded:Connect(function(Char)
	task.wait(1)

	local hum = Char:FindFirstChild("Humanoid")
	if hum then
		hum:SetAttribute("BaseSpeed", Config.Speed)
		hum.WalkSpeed = Config.Speed
	end

	if Config.InfStamina then
		SetInfiniteStamina(true)
	end

	PublishCharacterRequest()
end)

---------------------------------------------------------
-- // MAIN HEARTBEAT
---------------------------------------------------------

RunService.Heartbeat:Connect(function()
	local Char = GetCharacter()
	if not Char then
		return
	end

	if Config.FullBright then
		ApplyFullBright()
	end

	if Config.NoCooldown then
		BypassCooldowns()
	end

	if Config.InfStamina then
		local sprinting = GetSprintingModule()
		if sprinting then
			sprinting.StaminaLossDisabled = true
			sprinting.timeUntilStaminaRecovers = 0
			sprinting.Stamina = sprinting.MaxStamina or 100
		end
	end

	if Config.AntiStun then
		local multipliers = Char:FindFirstChild("SpeedMultipliers")
		if multipliers then
			local stunVal = multipliers:FindFirstChild("Stunned")
			if stunVal then
				stunVal:Destroy()
			end
		end

		if Char:GetAttribute("Stunned") then
			Char:SetAttribute("Stunned", nil)
		end

		if Char:GetAttribute("StunnedDisabled") == nil then
			Char:SetAttribute("StunnedDisabled", true)
		end
	end

	if Config.AutoCleanStatus then
		local statuses = Char:FindFirstChild("SpeedMultipliers")
		if statuses then
			for _, v in ipairs(statuses:GetChildren()) do
				if v.Name ~= "Normal" then
					v:Destroy()
				end
			end
		end
	end

	if Config.AutoHeal then
		local hum = Char:FindFirstChild("Humanoid")
		if hum and hum.Health < hum.MaxHealth then
			hum.Health = hum.MaxHealth
		end
	end

	if Config.AntiLag then
		ApplyAntiLag()
	end

	ApplyOverridesToConfig("Survivor", Config.SelectedSurvivor)
	ApplyOverridesToConfig("Killer", Config.SelectedKiller)
	PublishCharacterRequest()
end)

---------------------------------------------------------
-- // RENDER STATS
---------------------------------------------------------

RunService.RenderStepped:Connect(function(dt)
	if Config.ShowStats then
		CreateStatsUI(ScreenGui)

		local fps = math.floor(1 / math.max(dt, 0.0001))
		local ping = 0
		pcall(function()
			ping = math.floor(LocalPlayer:GetNetworkPing() * 1000)
		end)

		local hum = GetHumanoid()
		local speed = hum and math.floor(hum.WalkSpeed) or 0

		if StatsLabel then
			StatsLabel.Text = "FPS: " .. fps .. "\nPing: " .. ping .. "ms\nSpeed: " .. speed
		end
	else
		DestroyStatsUI()
	end
end)

---------------------------------------------------------
-- // THROTTLED WORKERS
---------------------------------------------------------

task.spawn(function()
	while task.wait(0.35) do
		local anyPlayerEsp = Config.KillerESP or Config.SurvivorESP or Config.PlayerInfoESP or Config.DistanceESP

		if not anyPlayerEsp then
			for _, p in ipairs(Players:GetPlayers()) do
				if p ~= LocalPlayer and p.Character then
					local h = p.Character:FindFirstChild("AnimalHighlight")
					if h then
						h:Destroy()
					end
					RemovePlayerInfoESP(p.Character)
				end
			end
			continue
		end

		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer and p.Character then
				local isKiller = IsKillerReal(p)
				local highlight = p.Character:FindFirstChild("AnimalHighlight")
				local show = (isKiller and Config.KillerESP) or ((not isKiller) and Config.SurvivorESP)

				if show then
					if not highlight then
						highlight = Instance.new("Highlight")
						highlight.Name = "AnimalHighlight"
						highlight.Parent = p.Character
					end

					highlight.FillColor = isKiller and Color3.new(1, 0, 0) or Color3.new(0, 0.8, 1)
					highlight.OutlineColor = Color3.new(1, 1, 1)
					highlight.FillTransparency = 0.45
					highlight.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
				elseif highlight then
					highlight:Destroy()
				end

				if Config.PlayerInfoESP or Config.DistanceESP then
					UpdatePlayerInfoESP(p)
				else
					RemovePlayerInfoESP(p.Character)
				end
			end
		end
	end
end)

task.spawn(function()
	while task.wait(0.35) do
		if not Config.ItemESP then
			continue
		end

		local ingame = GetIngameFolder()
		if not ingame then
			continue
		end

		local seen = {}

		for _, obj in ipairs(ingame:GetDescendants()) do
			if IsItemObject(obj) then
				local host = GetItemHost(obj)
				if host and not seen[host] then
					seen[host] = true
					ApplyItemESP(host)
				end
			end
		end

		for obj, _ in pairs(ActiveItemESP) do
			if not obj or not obj.Parent or not seen[obj] then
				RemoveItemESP(obj)
			end
		end
	end
end)

task.spawn(function()
	while task.wait(0.5) do
		if not Config.GeneratorESP then
			continue
		end

		local map = workspace:FindFirstChild("Map")
		if map then
			for _, obj in ipairs(map:GetDescendants()) do
				if IsGeneratorObject(obj) then
					ApplyGeneratorESP(obj)
				end
			end
		end
	end
end)

task.spawn(function()
	while task.wait(0.12) do
		if not Config.HitboxESP then
			continue
		end

		local folder = GetHitboxesFolder()
		if folder then
			for _, obj in ipairs(folder:GetChildren()) do
				if obj:IsA("BasePart") then
					ApplyHitboxESP(obj)
				end
			end
		end
	end
end)

task.spawn(function()
	while task.wait(0.15) do
		if Config.AutoGenerator then
			HandleGeneratorUI()
		end
	end
end)

---------------------------------------------------------
-- // DRAG
---------------------------------------------------------

UIS.InputBegan:Connect(function(i, gpe)
	if not gpe and i.KeyCode == Enum.KeyCode.RightShift then
		Config.Visible = not Config.Visible
		Main.Visible = Config.Visible
	end
end)

local dragging = false
local dragInput = nil
local dragStart = nil
local startPos = nil

local function BeginDrag(input)
	dragging = true
	dragStart = input.Position
	startPos = Main.Position
end

DragArea.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 and not interactingWithControl then
		BeginDrag(input)
	end
end)

Sidebar.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 and not interactingWithControl then
		BeginDrag(input)
	end
end)

UIS.InputChanged:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseMovement then
		dragInput = input
	end
end)

UIS.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton1 then
		dragging = false
		interactingWithControl = false
	end
end)

RunService.RenderStepped:Connect(function()
	if dragging and dragInput and dragStart and startPos then
		local delta = dragInput.Position - dragStart
		Main.Position = UDim2.new(
			startPos.X.Scale,
			startPos.X.Offset + delta.X,
			startPos.Y.Scale,
			startPos.Y.Offset + delta.Y
		)
	end
end)

print("Animal Hub Loaded! Press Right Shift to Toggle.")
