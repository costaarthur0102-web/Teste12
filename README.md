local env = (getgenv and getgenv()) or _G
if env.W and env.W.unload then pcall(env.W.unload) end
env.W = {conns = {}, clean = {}}
local W = env.W

W.cfg = {
    aim = false, aimMode = "Hold button", hitPart = "Head",
    fov = 150, showFov = true, smooth = 0.25,
    predict = true, predtime = 0.12, drop = false, bulletSpeed = 900,
    maxDist = 1500, wallcheck = true, sticky = false, teamcheck = true,
    esp = true, chams = true, names = true, health = true,
    dist = true, weapon = true, tracers = false,
    showTeam = false, espDist = 2000, scale = 1,
}

local lp = game:GetService("Players").LocalPlayer

function W.make(class, props, parent)
    local o = Instance.new(class)
    for k, v in pairs(props) do o[k] = v end
    o.Parent = parent
    return o
end

function W.parentGui(g)
    local ok = pcall(function()
        g.Parent = (gethui and gethui()) or game:GetService("CoreGui")
    end)
    if not ok or not g.Parent then
        g.Parent = lp:WaitForChild("PlayerGui")
    end
end

local function sameTeam(p)
    if p.Team and lp.Team then return p.Team == lp.Team end
    local a, b = p:GetAttribute("Team"), lp:GetAttribute("Team")
    if a ~= nil and b ~= nil then return a == b end
    return false
end

function W.enemy(p)
    if p == lp then return false end
    if W.cfg.teamcheck and sameTeam(p) then return false end
    return true
end

function W.alive(p)
    local c = p.Character
    local h = c and c:FindFirstChildOfClass("Humanoid")
    if c and h and h.Health > 0 and c:FindFirstChild("HumanoidRootPart") then
        return c, h
    end
end

function W.unload()
    pcall(function()
        game:GetService("RunService"):UnbindFromRenderStep("W_aim")
    end)
    for _, c in ipairs(W.conns) do pcall(function() c:Disconnect() end) end
    for _, f in ipairs(W.clean) do pcall(f) end
    env.W = nil
end

print("W 1/6 ok")local env = (getgenv and getgenv()) or _G
local W = env.W
if not W then warn("rode a parte 1 primeiro") return end
local Players = game:GetService("Players")
local RS = game:GetService("RunService")
local lp = Players.LocalPlayer
local cam = workspace.CurrentCamera
local cfg = W.cfg

local function torso(c)
    return c:FindFirstChild("UpperTorso") or c:FindFirstChild("Torso")
        or c:FindFirstChild("HumanoidRootPart")
end

local function pickPart(c, center)
    local w = cfg.hitPart
    if w == "Head" then return c:FindFirstChild("Head") or torso(c) end
    if w == "Torso" then return torso(c) end
    if w == "Root" then return c:FindFirstChild("HumanoidRootPart") end
    local best, bd = nil, math.huge
    for _, part in ipairs(c:GetChildren()) do
        if part:IsA("BasePart") and part.Name ~= "HumanoidRootPart" then
            local sp, on = cam:WorldToViewportPoint(part.Position)
            if on then
                local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                if d < bd then best, bd = part, d end
            end
        end
    end
    return best or torso(c)
end

local rp = RaycastParams.new()
rp.FilterType = Enum.RaycastFilterType.Exclude

local function visible(part, char)
    if not cfg.wallcheck then return true end
    rp.FilterDescendantsInstances = {lp.Character, char}
    local o = cam.CFrame.Position
    return workspace:Raycast(o, part.Position - o, rp) == nil
end

function W.aimPoint(part)
    local pos = part.Position
    local dist = (pos - cam.CFrame.Position).Magnitude
    local t = dist / math.max(cfg.bulletSpeed, 1)
    if cfg.predict then
        local v = part.AssemblyLinearVelocity
        local tt = (cfg.drop and t or 0) + cfg.predtime
        if v.Magnitude > 1 then pos = pos + v * tt end
    end
    if cfg.drop then
        pos = pos + Vector3.new(0, 0.5 * workspace.Gravity * t * t, 0)
    end
    return pos
end

local locked
function W.getTarget()
    local vp = cam.ViewportSize
    local center = Vector2.new(vp.X / 2, vp.Y / 2)
    if cfg.sticky and locked and locked.Parent then
        local plr = Players:GetPlayerFromCharacter(locked.Parent)
        if plr and W.alive(plr) and W.enemy(plr) then return locked end
    end
    locked = nil
    local best, bestd = nil, cfg.fov
    for _, p in ipairs(Players:GetPlayers()) do
        if W.enemy(p) then
            local c = W.alive(p)
            local part = c and pickPart(c, center)
            if part then
                local dist = (part.Position - cam.CFrame.Position).Magnitude
                local sp, on = cam:WorldToViewportPoint(part.Position)
                if on and dist <= cfg.maxDist then
                    local d = (Vector2.new(sp.X, sp.Y) - center).Magnitude
                    if d < bestd and visible(part, c) then
                        best, bestd = part, d
                    end
                end
            end
        end
    end
    locked = best
    return best
end

local function aimStep()
    cam = workspace.CurrentCamera
    if W.fovRing then
        W.fovRing.Visible = cfg.showFov
        W.fovRing.Size = UDim2.new(0, cfg.fov * 2, 0, cfg.fov * 2)
    end
    if W.holdBtn then
        W.holdBtn.Visible = cfg.aim and cfg.aimMode == "Hold button"
    end
    if not cfg.aim then locked = nil return end
    if cfg.aimMode == "Hold button" and not W.holding then locked = nil return end
    local t = W.getTarget()
    if t then
        local goal = CFrame.new(cam.CFrame.Position, W.aimPoint(t))
        cam.CFrame = cam.CFrame:Lerp(goal, math.clamp(cfg.smooth, 0.01, 1))
    end
end
RS:BindToRenderStep("W_aim", Enum.RenderPriority.Camera.Value + 1, aimStep)

print("W 2/6 ok")local env = (getgenv and getgenv()) or _G
local W = env.W
if not W then warn("rode a parte 1 primeiro") return end
local Players = game:GetService("Players")
local RS = game:GetService("RunService")
local lp = Players.LocalPlayer
local cfg, make = W.cfg, W.make

local root = make("Folder", {Name = "W_esp"}, nil)
W.parentGui(root)
local objs = {}
local hasDrawing = pcall(function()
    local t = Drawing.new("Line"); t:Remove()
end)

local function build(p)
    if objs[p] or p == lp then return end
    local o = {}
    o.hl = make("Highlight", {
        FillTransparency = 0.55, OutlineTransparency = 0,
        DepthMode = Enum.HighlightDepthMode.AlwaysOnTop,
    }, root)
    o.bb = make("BillboardGui", {
        Size = UDim2.new(0, 150, 0, 46),
        StudsOffset = Vector3.new(0, 3.4, 0), AlwaysOnTop = true,
    }, root)
    o.tx = make("TextLabel", {
        Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1,
        TextColor3 = Color3.new(1, 1, 1), TextStrokeTransparency = 0,
        TextSize = 12, Font = Enum.Font.Code, RichText = true,
    }, o.bb)
    if hasDrawing then
        o.line = Drawing.new("Line")
        o.line.Thickness = 1
        o.line.Visible = false
    end
    objs[p] = o
end

local function drop(p)
    local o = objs[p]
    if not o then return end
    o.hl:Destroy(); o.bb:Destroy()
    if o.line then pcall(function() o.line:Remove() end) end
    objs[p] = nil
end

for _, p in ipairs(Players:GetPlayers()) do build(p) end
table.insert(W.conns, Players.PlayerAdded:Connect(build))
table.insert(W.conns, Players.PlayerRemoving:Connect(drop))
table.insert(W.clean, function()
    for p in pairs(objs) do drop(p) end
    root:Destroy()
end)

local function hex(c)
    return string.format("#%02x%02x%02x", c.R * 255, c.G * 255, c.B * 255)
end

table.insert(W.conns, RS.RenderStepped:Connect(function()
    local cam = workspace.CurrentCamera
    local vp = cam.ViewportSize
    for p, o in pairs(objs) do
        local c, h = W.alive(p)
        local isEnemy = W.enemy(p)
        local show = c and cfg.esp and (isEnemy or cfg.showTeam)
        if show then
            local rootp = c.HumanoidRootPart
            local d = (cam.CFrame.Position - rootp.Position).Magnitude
            if d > cfg.espDist then show = false end
            if show then
                local col = isEnemy and Color3.fromRGB(255, 70, 70)
                    or Color3.fromRGB(70, 220, 110)
                o.hl.Enabled = cfg.chams
                o.hl.Adornee = c
                o.hl.FillColor = col
                o.hl.OutlineColor = Color3.new(1, 1, 1)
                o.bb.Adornee = c:FindFirstChild("Head") or rootp
                o.bb.Enabled = true
                local lines, row = {}, {}
                if cfg.names then
                    lines[#lines + 1] = '<font color="' .. hex(col) .. '">' .. p.Name .. "</font>"
                end
                if cfg.health and h then
                    local pct = math.clamp(h.Health / math.max(h.MaxHealth, 1), 0, 1)
                    local hc = Color3.fromRGB(255 * (1 - pct), 255 * pct, 60)
                    row[#row + 1] = '<font color="' .. hex(hc) .. '">' .. math.floor(h.Health) .. "hp</font>"
                end
                if cfg.dist then row[#row + 1] = math.floor(d) .. "m" end
                if #row > 0 then lines[#lines + 1] = table.concat(row, " | ") end
                if cfg.weapon then
                    local tool = c:FindFirstChildOfClass("Tool")
                    if tool then lines[#lines + 1] = tool.Name end
                end
                o.tx.Text = table.concat(lines, "\n")
                if o.line then
                    local sp, on = cam:WorldToViewportPoint(rootp.Position)
                    o.line.Visible = cfg.tracers and on
                    o.line.Color = col
                    o.line.From = Vector2.new(vp.X / 2, vp.Y)
                    o.line.To = Vector2.new(sp.X, sp.Y)
                end
            end
        end
        if not show then
            o.hl.Enabled = false
            o.bb.Enabled = false
            if o.line then o.line.Visible = false end
        end
    end
end))

print("W 3/6 ok")local env = (getgenv and getgenv()) or _G
local W = env.W
if not W then warn("rode a parte 1 primeiro") return end
local UIS = game:GetService("UserInputService")
local cfg, make = W.cfg, W.make

W.PANEL = Color3.fromRGB(30, 30, 40)
W.ACC = Color3.fromRGB(70, 150, 255)

local gui = make("ScreenGui", {
    Name = "W_menu", ResetOnSpawn = false, DisplayOrder = 999, IgnoreGuiInset = true,
}, nil)
W.parentGui(gui)
W.gui = gui
table.insert(W.clean, function() gui:Destroy() end)

-- anel do fov
W.fovRing = make("Frame", {
    AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
    BackgroundTransparency = 1, Active = false,
}, gui)
make("UICorner", {CornerRadius = UDim.new(1, 0)}, W.fovRing)
make("UIStroke", {Color = Color3.new(1, 1, 1), Thickness = 1.5, Transparency = 0.2}, W.fovRing)

-- botao AIM (segurar)
W.holding = false
local hb = make("TextButton", {
    Size = UDim2.new(0, 72, 0, 72), Position = UDim2.new(1, -100, 0.55, 0),
    BackgroundColor3 = Color3.fromRGB(200, 50, 50), BackgroundTransparency = 0.25,
    Text = "AIM", Font = Enum.Font.Code, TextSize = 16,
    TextColor3 = Color3.new(1, 1, 1), AutoButtonColor = false,
}, gui)
make("UICorner", {CornerRadius = UDim.new(1, 0)}, hb)
W.holdBtn = hb
local function isPress(i)
    return i.UserInputType == Enum.UserInputType.Touch
        or i.UserInputType == Enum.UserInputType.MouseButton1
end
hb.InputBegan:Connect(function(i)
    if isPress(i) then
        W.holding = true
        hb.BackgroundColor3 = Color3.fromRGB(60, 200, 90)
    end
end)
hb.InputEnded:Connect(function(i)
    if isPress(i) then
        W.holding = false
        hb.BackgroundColor3 = Color3.fromRGB(200, 50, 50)
    end
end)

-- janela
local win = make("Frame", {
    Size = UDim2.new(0, 280, 0, 330), Position = UDim2.new(0, 12, 0.18, 0),
    BackgroundColor3 = Color3.fromRGB(18, 18, 24), BackgroundTransparency = 0.05,
    BorderSizePixel = 0,
}, gui)
make("UICorner", {CornerRadius = UDim.new(0, 8)}, win)
W.win = win
W.uiscale = make("UIScale", {Scale = cfg.scale}, win)

local title = make("TextLabel", {
    Size = UDim2.new(1, 0, 0, 28), BackgroundColor3 = W.PANEL, BorderSizePixel = 0,
    Text = "  W  |  entrenched", TextXAlignment = Enum.TextXAlignment.Left,
    Font = Enum.Font.Code, TextSize = 13, TextColor3 = Color3.new(1, 1, 1),
}, win)
make("UICorner", {CornerRadius = UDim.new(0, 8)}, title)

local dragging, startIn, startPos
title.InputBegan:Connect(function(i)
    if isPress(i) then dragging, startIn, startPos = true, i.Position, win.Position end
end)
table.insert(W.conns, UIS.InputChanged:Connect(function(i)
    if dragging and (i.UserInputType == Enum.UserInputType.Touch
        or i.UserInputType == Enum.UserInputType.MouseMovement) then
        local d = i.Position - startIn
        win.Position = UDim2.new(startPos.X.Scale, startPos.X.Offset + d.X,
            startPos.Y.Scale, startPos.Y.Offset + d.Y)
    end
end))
table.insert(W.conns, UIS.InputEnded:Connect(function(i)
    if isPress(i) then dragging = false end
end))

-- abas
local tabsRow = make("Frame", {
    Size = UDim2.new(1, -8, 0, 28), Position = UDim2.new(0, 4, 0, 32),
    BackgroundTransparency = 1,
}, win)
make("UIListLayout", {FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 4)}, tabsRow)

local pages, tabBtns = {}, {}
function W.showTab(name)
    for n, pg in pairs(pages) do pg.Visible = (n == name) end
    for n, b in pairs(tabBtns) do b.BackgroundColor3 = (n == name) and W.ACC or W.PANEL end
end

function W.newTab(name)
    local b = make("TextButton", {
        Size = UDim2.new(0.25, -3, 1, 0), BackgroundColor3 = W.PANEL, Text = name,
        Font = Enum.Font.Code, TextSize = 12, TextColor3 = Color3.new(1, 1, 1),
        BorderSizePixel = 0,
    }, tabsRow)
    make("UICorner", {CornerRadius = UDim.new(0, 5)}, b)
    local pg = make("ScrollingFrame", {
        Size = UDim2.new(1, -8, 1, -68), Position = UDim2.new(0, 4, 0, 64),
        BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3,
        AutomaticCanvasSize = Enum.AutomaticSize.Y, CanvasSize = UDim2.new(0, 0, 0, 0),
        Visible = false,
    }, win)
    make("UIListLayout", {Padding = UDim.new(0, 4)}, pg)
    pages[name], tabBtns[name] = pg, b
    b.MouseButton1Click:Connect(function() W.showTab(name) end)
    return pg
end

-- botao W (abre/fecha)
local ob = make("TextButton", {
    Size = UDim2.new(0, 34, 0, 34), Position = UDim2.new(0, 12, 0.08, 0),
    BackgroundColor3 = W.ACC, Text = "W", Font = Enum.Font.Code, TextSize = 16,
    TextColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0,
}, gui)
make("UICorner", {CornerRadius = UDim.new(1, 0)}, ob)
ob.MouseButton1Click:Connect(function() win.Visible = not win.Visible end)

print("W 4/6 ok")local env = (getgenv and getgenv()) or _G
local W = env.W
if not W or not W.newTab then warn("rode as partes 1 a 4 primeiro") return end
local UIS = game:GetService("UserInputService")
local cfg, make = W.cfg, W.make

local function row(pg, h)
    local f = make("TextButton", {
        Size = UDim2.new(1, -6, 0, h), BackgroundColor3 = W.PANEL, BorderSizePixel = 0,
        Font = Enum.Font.Code, TextSize = 12, TextColor3 = Color3.new(1, 1, 1),
        TextXAlignment = Enum.TextXAlignment.Left, AutoButtonColor = false, Text = "",
    }, pg)
    make("UICorner", {CornerRadius = UDim.new(0, 5)}, f)
    make("UIPadding", {PaddingLeft = UDim.new(0, 8)}, f)
    return f
end

function W.toggle(pg, label, key)
    local b = row(pg, 30)
    local function paint()
        local on = cfg[key]
        b.Text = label .. (on and "   [ON]" or "   [off]")
        b.TextColor3 = on and Color3.fromRGB(110, 230, 140) or Color3.fromRGB(230, 120, 120)
    end
    b.MouseButton1Click:Connect(function() cfg[key] = not cfg[key]; paint() end)
    paint()
end

function W.cycle(pg, label, key, options)
    local b = row(pg, 30)
    local function paint() b.Text = label .. ": " .. tostring(cfg[key]) .. "  >" end
    b.MouseButton1Click:Connect(function()
        local i = table.find(options, cfg[key]) or 0
        cfg[key] = options[i % #options + 1]
        paint()
    end)
    paint()
end

function W.button(pg, label, fn)
    local b = row(pg, 30)
    b.BackgroundColor3 = Color3.fromRGB(70, 50, 50)
    b.Text = label
    b.MouseButton1Click:Connect(fn)
end

function W.slider(pg, label, key, min, max, dec, onChange)
    local fr = row(pg, 42)
    local lb = make("TextLabel", {
        Size = UDim2.new(1, -10, 0, 18), Position = UDim2.new(0, 0, 0, 3),
        BackgroundTransparency = 1, Font = Enum.Font.Code, TextSize = 12,
        TextColor3 = Color3.new(1, 1, 1), TextXAlignment = Enum.TextXAlignment.Left,
    }, fr)
    local bar = make("Frame", {
        Size = UDim2.new(1, -16, 0, 10), Position = UDim2.new(0, 0, 0, 26),
        BackgroundColor3 = Color3.fromRGB(55, 55, 70), BorderSizePixel = 0,
    }, fr)
    make("UICorner", {CornerRadius = UDim.new(1, 0)}, bar)
    local fill = make("Frame", {
        BackgroundColor3 = W.ACC, BorderSizePixel = 0, Size = UDim2.new(0, 0, 1, 0),
    }, bar)
    make("UICorner", {CornerRadius = UDim.new(1, 0)}, fill)

    local function paint()
        local a = (cfg[key] - min) / (max - min)
        fill.Size = UDim2.new(math.clamp(a, 0, 1), 0, 1, 0)
        local v = dec > 0 and string.format("%." .. dec .. "f", cfg[key]) or tostring(math.floor(cfg[key]))
        lb.Text = label .. ": " .. v
    end
    local function setFrom(x)
        local a = math.clamp((x - bar.AbsolutePosition.X) / bar.AbsoluteSize.X, 0, 1)
        local m = 10 ^ dec
        cfg[key] = math.floor((min + (max - min) * a) * m + 0.5) / m
        paint()
        if onChange then onChange(cfg[key]) end
    end

    local dragging = false
    fr.InputBegan:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.Touch
            or i.UserInputType == Enum.UserInputType.MouseButton1 then
            dragging = true
            pg.ScrollingEnabled = false
            setFrom(i.Position.X)
        end
    end)
    table.insert(W.conns, UIS.InputChanged:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.Touch
            or i.UserInputType == Enum.UserInputType.MouseMovement) then
            setFrom(i.Position.X)
        end
    end))
    table.insert(W.conns, UIS.InputEnded:Connect(function(i)
        if dragging and (i.UserInputType == Enum.UserInputType.Touch
            or i.UserInputType == Enum.UserInputType.MouseButton1) then
            dragging = false
            pg.ScrollingEnabled = true
        end
    end))
    paint()
end

print("W 5/6 ok")local env = (getgenv and getgenv()) or _G
local W = env.W
if not W or not W.slider then warn("rode as partes 1 a 5 primeiro") return end

local pAim = W.newTab("Aim")
W.toggle(pAim, "Aimbot", "aim")
W.cycle(pAim, "Modo", "aimMode", {"Hold button", "Always"})
W.cycle(pAim, "Mirar em", "hitPart", {"Head", "Torso", "Root", "Closest"})
W.toggle(pAim, "Mostrar FOV", "showFov")
W.slider(pAim, "Tamanho do FOV", "fov", 30, 500, 0)
W.slider(pAim, "Suavidade", "smooth", 0.05, 1, 2)
W.toggle(pAim, "Team check", "teamcheck")
W.toggle(pAim, "Wall check", "wallcheck")
W.toggle(pAim, "Travar no alvo", "sticky")
W.slider(pAim, "Distancia maxima", "maxDist", 100, 3000, 0)

local pPred = W.newTab("Predict")
W.toggle(pPred, "Aim predict", "predict")
W.slider(pPred, "Tempo de predicao (s)", "predtime", 0, 0.5, 2)
W.toggle(pPred, "Compensar queda", "drop")
W.slider(pPred, "Vel. da bala (studs/s)", "bulletSpeed", 100, 3000, 0)

local pEsp = W.newTab("ESP")
W.toggle(pEsp, "ESP", "esp")
W.toggle(pEsp, "Chams", "chams")
W.toggle(pEsp, "Nomes", "names")
W.toggle(pEsp, "Vida", "health")
W.toggle(pEsp, "Distancia", "dist")
W.toggle(pEsp, "Arma na mao", "weapon")
W.toggle(pEsp, "Tracers", "tracers")
W.toggle(pEsp, "Mostrar aliados", "showTeam")
W.slider(pEsp, "Distancia do ESP", "espDist", 100, 4000, 0)

local pMisc = W.newTab("Misc")
W.slider(pMisc, "Tamanho do menu", "scale", 0.6, 1.4, 2, function(v)
    W.uiscale.Scale = v
end)
W.button(pMisc, "Fechar menu (botao W reabre)", function() W.win.Visible = false end)
W.button(pMisc, "Descarregar script", function() W.unload() end)

W.showTab("Aim")
print("W 6/6 ok")
