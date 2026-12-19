# HOODSIDE-
(ACTUALIZACIÓN)

-- HOODSIDE HUB V1.0
-- Black / Red Neon UI
-- LocalScript en StarterPlayerScripts

local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local player = Players.LocalPlayer

local gui = Instance.new("ScreenGui")
gui.Name = "HoodsideHub"
gui.ResetOnSpawn = false
gui.Parent = player:WaitForChild("PlayerGui")

local red = Color3.fromRGB(255, 20, 35)
local dark = Color3.fromRGB(13, 10, 12)
local card = Color3.fromRGB(27, 22, 24)
local white = Color3.fromRGB(245,245,245)

local main = Instance.new("Frame", gui)
main.Size = UDim2.new(0.9,0,0.78,0)
main.Position = UDim2.new(0.05,0,0.1,0)
main.BackgroundColor3 = dark
main.BorderSizePixel = 0

local corner = Instance.new("UICorner",main)
corner.CornerRadius = UDim.new(0,15)

local stroke = Instance.new("UIStroke",main)
stroke.Color = red
stroke.Thickness = 2

local header = Instance.new("Frame",main)
header.Size = UDim2.new(1,0,0,65)
header.BackgroundColor3 = Color3.fromRGB(8,5,7)
header.BorderSizePixel = 0

local title = Instance.new("TextLabel",header)
title.Size = UDim2.new(0.7,0,1,0)
title.Position = UDim2.new(0.04,0,0,0)
title.BackgroundTransparency = 1
title.Text = "♛ HOODSIDE HUB"
title.TextColor3 = red
title.TextSize = 25
title.Font = Enum.Font.GothamBold
title.TextXAlignment = Enum.TextXAlignment.Left

local version = Instance.new("TextLabel",header)
version.Size = UDim2.new(0,55,0,28)
version.Position = UDim2.new(0.77,0,0.28,0)
version.BackgroundColor3 = red
version.Text = "v1.0"
version.TextColor3 = white
version.Font = Enum.Font.GothamBold
version.TextSize = 14
Instance.new("UICorner",version).CornerRadius = UDim.new(0,8)

local close = Instance.new("TextButton",header)
close.Size = UDim2.new(0,40,0,40)
close.Position = UDim2.new(0.91,0,0.2,0)
close.BackgroundColor3 = card
close.Text = "×"
close.TextColor3 = red
close.TextSize = 30
close.Font = Enum.Font.GothamBold
Instance.new("UICorner",close)

local sidebar = Instance.new("Frame",main)
sidebar.Position = UDim2.new(0,0,0,65)
sidebar.Size = UDim2.new(0.25,0,1,-65)
sidebar.BackgroundColor3 = Color3.fromRGB(17,13,15)
sidebar.BorderSizePixel = 0

local content = Instance.new("ScrollingFrame",main)
content.Position = UDim2.new(0.27,0,0,75)
content.Size = UDim2.new(0.71,0,1,-90)
content.BackgroundTransparency = 1
content.BorderSizePixel = 0
content.ScrollBarThickness = 4
content.ScrollBarImageColor3 = red
content.AutomaticCanvasSize = Enum.AutomaticSize.Y

local layout = Instance.new("UIListLayout",content)
layout.Padding = UDim.new(0,10)

local padding = Instance.new("UIPadding",content)
padding.PaddingRight = UDim.new(0,8)
padding.PaddingBottom = UDim.new(0,10)

local tabs = {
 "🎯 AIM",
 "📦 AUTO FARM",
 "💼 TRABAJOS",
 "👁 ESP",
 "⚙ VISUALES",
 "🔧 CONFIG"
}

local sections = {}

local function makeSection(name)
 local frame = Instance.new("Frame",content)
 frame.Size = UDim2.new(1,-5,0,50)
 frame.BackgroundColor3 = card
 frame.BorderSizePixel = 0
 frame.AutomaticSize = Enum.AutomaticSize.Y

 Instance.new("UICorner",frame).CornerRadius = UDim.new(0,10)

 local list = Instance.new("UIListLayout",frame)
 list.Padding = UDim.new(0,4)

 local pad = Instance.new("UIPadding",frame)
 pad.PaddingLeft = UDim.new(0,10)
 pad.PaddingRight = UDim.new(0,10)
 pad.PaddingTop = UDim.new(0,8)
 pad.PaddingBottom = UDim.new(0,8)

 local label = Instance.new("TextLabel",frame)
 label.Size = UDim2.new(1,0,0,30)
 label.BackgroundTransparency = 1
 label.Text = name
 label.TextColor3 = red
 label.TextSize = 19
 label.Font = Enum.Font.GothamBold
 label.TextXAlignment = Enum.TextXAlignment.Left

 sections[name] = frame
 return frame
end

local function makeToggle(parent,name)
 local button = Instance.new("TextButton",parent)
 button.Size = UDim2.new(1,0,0,36)
 button.BackgroundColor3 = Color3.fromRGB(35,29,31)
 button.Text = name.."                         OFF"
 button.TextColor3 = white
 button.TextSize = 14
 button.Font = Enum.Font.GothamMedium
 button.TextXAlignment = Enum.TextXAlignment.Left

 Instance.new("UICorner",button).CornerRadius = UDim.new(0,6)

 local enabled = false

 button.MouseButton1Click:Connect(function()
  enabled = not enabled
  button.Text = name.."                         "..(enabled and "ON" or "OFF")
  button.BackgroundColor3 = enabled and Color3.fromRGB(100,15,25) or Color3.fromRGB(35,29,31)
 end)

 return button
end

local function makeButton(parent,name,callback)
 local b = Instance.new("TextButton",parent)
 b.Size = UDim2.new(1,0,0,38)
 b.BackgroundColor3 = red
 b.Text = name
 b.TextColor3 = white
 b.TextSize = 15
 b.Font = Enum.Font.GothamBold
 Instance.new("UICorner",b).CornerRadius = UDim.new(0,7)
 b.MouseButton1Click:Connect(callback or function() end)
 return b
end

local function clearContent()
 for _,v in pairs(content:GetChildren()) do
  if v:IsA("Frame") then
   v:Destroy()
  end
 end
end

local function showTab(tab)
 clearContent()

 if tab == "🎯 AIM" then
  local s = makeSection("🎯 AIM ASSIST")
  makeToggle(s,"Aim Assist")
  makeToggle(s,"Aim Settings")

  local s2 = makeSection("🎯 AIM CONFIG")
  makeToggle(s2,"Mostrar indicador")
  makeToggle(s2,"Asistencia de cámara")

 elseif tab == "📦 AUTO FARM" then
  local s = makeSection("📦 AUTO FARM")
  makeToggle(s,"Auto Job")
  makeToggle(s,"Job Detector")
  makeToggle(s,"Auto Collect")
  makeToggle(s,"Auto Complete")
  makeToggle(s,"Auto Sell")

 elseif tab == "💼 TRABAJOS" then
  local s = makeSection("💼 TRABAJOS")
  makeToggle(s,"Trabajar automáticamente")
  makeToggle(s,"Repetir trabajo")
  makeButton(s,"Seleccionar trabajo")

 elseif tab == "👁 ESP" then
  local s = makeSection("👁 ESP")
  makeToggle(s,"ESP Players")
  makeToggle(s,"ESP Boxes")
  makeToggle(s,"ESP Names")
  makeToggle(s,"ESP Distance")

 elseif tab == "⚙ VISUALES" then
  local s = makeSection("⚙ VISUALES")
  makeToggle(s,"Mostrar jugadores")
  makeToggle(s,"Indicadores visuales")
  makeToggle(s,"Interfaz compacta")

 elseif tab == "🔧 CONFIG" then
  local s = makeSection("🔧 CONFIGURATION")
  makeButton(s,"Minimizar menú",function()
   main.Visible = false
   open.Visible = true
  end)
  makeButton(s,"Cerrar menú",function()
   gui:Destroy()
  end)
 end
end

for i,tab in ipairs(tabs) do
 local b = Instance.new("TextButton",sidebar)
 b.Size = UDim2.new(0.92,0,0,42)
 b.Position = UDim2.new(0.04,0,0,(i-1)*48+10)
 b.BackgroundColor3 = card
 b.Text = tab
 b.TextColor3 = white
 b.TextSize = 13
 b.Font = Enum.Font.GothamBold
 Instance.new("UICorner",b).CornerRadius = UDim.new(0,8)

 b.MouseButton1Click:Connect(function()
  showTab(tab)
 end)
end

local open = Instance.new("TextButton",gui)
open.Size = UDim2.new(0,55,0,55)
open.Position = UDim2.new(0,15,0.4,0)
open.BackgroundColor3 = red
open.Text = "♛"
open.TextColor3 = white
open.TextSize = 28
open.Visible = false
Instance.new("UICorner",open).CornerRadius = UDim.new(1,0)

open.MouseButton1Click:Connect(function()
 main.Visible = true
 open.Visible = false
end)

close.MouseButton1Click:Connect(function()
 main.Visible = false
 open.Visible = true
end)

showTab("🎯 AIM")

print("HOODSIDE HUB V1.0 LOADED")

