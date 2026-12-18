if not game:IsLoaded() then game.Loaded:Wait() end
local cloneref = cloneref or function(v) return v end
local getgenv = getgenv or function() return _G end
local newcclosure = newcclosure or function(f) return f end

local env = (type(getgenv) == "function" and getgenv()) or _G
local SESSION_ID = tostring(os.clock()) .. "_" .. tostring(math.random(100000, 999999))
env.__SupaStickSession = SESSION_ID

if type(env.__SupaStickCleanup) == "function" then
    pcall(env.__SupaStickCleanup)
    env.__SupaStickCleanup = nil
end

local oldHub = env.SupaStickHub
if type(oldHub) == "table" then
    if oldHub.ConnectionController and oldHub.ConnectionController.Connections then
        for i, v in next, oldHub.ConnectionController.Connections do
            pcall(function() v:Disconnect() end)
            oldHub.ConnectionController.Connections[i] = nil
        end
    end
    if oldHub.TasksController and oldHub.TasksController.Tasks then
        for i, v in next, oldHub.TasksController.Tasks do
            pcall(function() task.cancel(v) end)
            oldHub.TasksController.Tasks[i] = nil
        end
    end
    if oldHub.UIController and oldHub.UIController.Window then
        pcall(function() oldHub.UIController.Window:Destroy() end)
    end
    env.SupaStickHub = nil
end

if type(env.__SupaStickGuis) == "table" then
    for _, gui in ipairs(env.__SupaStickGuis) do
        pcall(function()
            if gui and gui.Parent then
                gui:Destroy()
            end
        end)
    end
    env.__SupaStickGuis = nil
end

pcall(function()
    local lp = cloneref(game:GetService("Players")).LocalPlayer
    if lp then
        cloneref(game:GetService("RunService")):UnbindFromRenderStep("SupaStickRender_" .. tostring(lp.UserId))
    end
end)

pcall(function()
    local containers = { cloneref(game:GetService("CoreGui")) }
    if type(gethui) == "function" then
        local okHui, hui = pcall(gethui)
        if okHui and hui then table.insert(containers, hui) end
    end
    local lp = cloneref(game:GetService("Players")).LocalPlayer
    local pg = lp and lp:FindFirstChildOfClass("PlayerGui")
    if pg then table.insert(containers, pg) end

    for _, container in ipairs(containers) do
        for _, sg in ipairs(container:GetChildren()) do
            if sg:IsA("ScreenGui") and (sg.Name == "Blossom" or sg.Name == "WindUI" or sg.Name == "SupaFloaterFlingUI") then
                sg:Destroy()
            end
        end
    end
end)

task.wait(0.1)

local DISCORD_INVITE = "8H42JBm783"
local HUB_LOGO = "https://thumbs.dreamstime.com/b/ntk-logo-ntk-letter-ntk-letter-logo-design-initials-ntk-logo-linked-circle-uppercase-monogram-logo-ntk-typography-397917166.jpg"
local DEV_AVATAR = "https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTxVkPCcV9jKF5bpR5vMSIP1QhRA6g4BcL5JLwsao7khA&s=10"

local Services = setmetatable({}, {
    __index = function(self, Index)
        local ok, service = pcall(game.GetService, game, Index)
        if not ok or service == nil then
            ok, service = pcall(function() return game:FindService(Index) end)
        end
        if not ok or service == nil then
            ok, service = pcall(function() return game[Index] end)
        end
        if not ok or service == nil then return nil end
        local wrapped = service
        pcall(function() wrapped = cloneref(service) end)
        rawset(self, Index, wrapped)
        return wrapped
    end
})

for _, name in ipairs({ "Players", "RunService", "UserInputService", "TweenService", "HttpService", "Workspace", "StarterGui", "ContentProvider" }) do
    local _ = Services[name]
end

local Players = Services.Players
local RunService = Services.RunService
local UserInputService = Services.UserInputService
local TweenService = Services.TweenService
local HttpService = Services.HttpService
local Workspace = Services.Workspace
local StarterGui = Services.StarterGui
local ContentProvider = Services.ContentProvider

local localPlayer = Players.LocalPlayer
while not localPlayer do
    task.wait()
    localPlayer = Players.LocalPlayer
end

getgenv().SupaStickHub = {
    UIController = {
        Window = nil,
        Tabs = {},
    },
    ConnectionController = {
        Connections = {},
    },
    TasksController = {
        Tasks = {},
    },
}

function SupaStickHub.ConnectionController.Insert(Connection)
    table.insert(SupaStickHub.ConnectionController.Connections, Connection)
    return Connection
end

function SupaStickHub.TasksController.Insert(Task)
    table.insert(SupaStickHub.TasksController.Tasks, Task)
    return Task
end

-- ================= CẤU HÌNH MẶC ĐỊNH (TỰ RESET MỖI LẦN CHẠY) =================
local Config = {
    -- Supa Dash
    Enabled = false,
    TechMode = "Supa Tech (Floater)", -- "Supa Tech (Legit)", "Supa Tech (Floater)"
    CooldownEnabled = false,
    CooldownTime = 4.9,
    AimRange = 6,
    IncludeDummies = true,
    Delay = 0.290,
    TweenBackDist = 3,
    BackOnlyWhenClose = true,
    BackTargetGap = 5.0,
    TweenSpeed = 0.45,
    LookUpDegree = 70,
    LookUpTime = 0.44,
    LookDuration = 0.18,
    TapJumpAfter = false,
    LegitSmoothTurnTime = 0.08,
    CancelDelay = 0,

    -- Auto Stick
    StickEnabled = true,
    StickMode = "Snap",
    StickPosition = "Closest Side",
    StickTiming = "At Dash",
    StickDistance = 2.0,
    StickDuration = 0.50,
    StopSlideAtEnd = true,
    StickSmoothSpeed = 130,
    StickFaceTarget = true,
    StickPredict = true,
    StickPredictTime = 0.10,
    CameraLock = false,

    -- Pure-Y Fling (~30 Studs Sau Khi Trúng Dash)
    TouchFling = true,
    FlingMode = "While Tech",
    FlingAutoStepIn = true,
    FlingAutoPing = true,
    FlingRealTouchOnly = true,
    FlingRange = 1.6,
    FlingDelayAfterDash = 0.19,
    TouchFlingPower = 200,
    FlingTargetVelY = 75,
    FlingCooldown = 0.50,
}

local DefaultConfig = {}
for k, v in pairs(Config) do
    DefaultConfig[k] = v
end

-- ================= BIẾN & LOGIC SUPA + STICK + FLING =================
local conns = {}
local touchConns = {}
local lastTrigger = 0
local supaActive = false
local runToken = 0
local animConn = nil
local activeTargetRoot = nil
local flingDoneThisRun = false
local dashClearedForFling = false
local running = true
local cleanedUp = false
local RENDER_NAME = "SupaStickRender_" .. tostring(localPlayer.UserId)
local renderBound = false
local avgDt = 1 / 60
local syncingMode = false

local flingBurstUntil = 0
local targetFlingCooldown = {}
local activeTouchBurst = {}

local function isAlive()
    return running and not cleanedUp and env.__SupaStickSession == SESSION_ID
end

local function isLegitMode()
    return Config.TechMode == "Supa Tech (Legit)"
end

local function isFloaterMode()
    return Config.TechMode == "Supa Tech (Floater)"
end

local function trackConn(c)
    table.insert(conns, c)
    SupaStickHub.ConnectionController.Insert(c)
    return c
end

local function getLowFpsBonus()
    return math.clamp((avgDt - (1 / 45)) * 2.5, 0, 0.16)
end

local function getFlingStartDelay()
    local pingBonus = 0
    if Config.FlingAutoPing then
        local ok, p = pcall(function() return localPlayer:GetNetworkPing() end)
        if ok and type(p) == "number" then
            pingBonus = math.clamp(p * 0.5, 0, 0.22)
        end
    end
    return Config.Delay + Config.FlingDelayAfterDash + pingBonus
end

local function unbindStickRender()
    if renderBound then
        pcall(function()
            RunService:UnbindFromRenderStep(RENDER_NAME)
        end)
        renderBound = false
    end
end

local function isRagdolled(char)
    if not char then
        return true
    end
    local hum = char:FindFirstChildOfClass("Humanoid")
    if not hum or hum.Health <= 0 then
        return true
    end
    local st = hum:GetState()
    return st == Enum.HumanoidStateType.Ragdoll
        or st == Enum.HumanoidStateType.Physics
        or st == Enum.HumanoidStateType.GettingUp
end

local function getFlatDistance(posA, posB)
    local dx = posA.X - posB.X
    local dz = posA.Z - posB.Z
    return math.sqrt(dx * dx + dz * dz)
end

local function getClosestTargetRoot(maxRange)
    local char = localPlayer.Character
    local myRoot = char and char:FindFirstChild("HumanoidRootPart")
    if not myRoot then
        return nil, nil
    end

    local bestDist = maxRange or Config.AimRange
    local bestRoot, bestModel = nil, nil

    for _, plr in ipairs(Players:GetPlayers()) do
        if plr ~= localPlayer and plr.Character then
            local r = plr.Character:FindFirstChild("HumanoidRootPart")
            local h = plr.Character:FindFirstChildOfClass("Humanoid")
            if r and h and h.Health > 0 then
                local d = (myRoot.Position - r.Position).Magnitude
                if d < bestDist then
                    bestDist = d
                    bestRoot = r
                    bestModel = plr.Character
                end
            end
        end
    end

    if not bestRoot and Config.IncludeDummies then
        local live = Workspace:FindFirstChild("Live")
        if live then
            for _, m in ipairs(live:GetChildren()) do
                if m:IsA("Model") and (m.Name:lower():find("dummy") or m.Name == "Weakest Dummy") then
                    local r = m:FindFirstChild("HumanoidRootPart")
                    local h = m:FindFirstChildOfClass("Humanoid")
                    if r and h and h.Health > 0 then
                        local d = (myRoot.Position - r.Position).Magnitude
                        if d < bestDist then
                            bestDist = d
                            bestRoot = r
                            bestModel = m
                        end
                    end
                end
            end
        end
    end

    return bestRoot, bestModel
end

local function turnYawPreservingPitch(cfHolder, targetPos)
    local lv = cfHolder.CFrame.LookVector
    local curFlat = Vector3.new(lv.X, 0, lv.Z)
    if curFlat.Magnitude < 0.001 then
        curFlat = Vector3.new(0, 0, -1)
    end
    local toTarget = targetPos - cfHolder.CFrame.Position
    local tgtFlat = Vector3.new(toTarget.X, 0, toTarget.Z)
    if tgtFlat.Magnitude < 0.05 then
        return
    end
    local curYaw = math.atan2(-curFlat.X, -curFlat.Z)
    local tgtYaw = math.atan2(-tgtFlat.X, -tgtFlat.Z)
    local diff = (tgtYaw - curYaw + math.pi) % (math.pi * 2) - math.pi
    cfHolder.CFrame = CFrame.new(cfHolder.CFrame.Position) * CFrame.Angles(0, diff, 0) * cfHolder.CFrame.Rotation
end

local function getStickPosition(myPos, tgtRoot)
    local basePos = tgtRoot.Position
    if Config.StickPredict and avgDt < 0.035 then
        local v = tgtRoot.AssemblyLinearVelocity
        local flatV = Vector3.new(v.X, 0, v.Z)
        if flatV.Magnitude > 1 then
            local lead = flatV * Config.StickPredictTime
            if lead.Magnitude > 8 then
                lead = lead.Unit * 8
            end
            basePos = basePos + lead
        end
    end

    local dist = Config.StickDistance
    local cf = tgtRoot.CFrame
    local lookFlat = Vector3.new(cf.LookVector.X, 0, cf.LookVector.Z)
    local fwd = lookFlat.Magnitude > 0.01 and lookFlat.Unit or Vector3.new(0, 0, -1)

    if Config.StickPosition == "Target Front" then
        return basePos + fwd * dist
    elseif Config.StickPosition == "Target Behind" then
        return basePos - fwd * dist
    elseif Config.StickPosition == "Above" then
        return basePos + Vector3.new(0, dist + 1.5, 0)
    else
        local toMe = Vector3.new(myPos.X - basePos.X, 0, myPos.Z - basePos.Z)
        local dir = toMe.Magnitude > 0.05 and toMe.Unit or fwd
        return basePos + dir * dist
    end
end

local function clearBodyMovers(hrp, clearGyro)
    if not hrp then return end
    for _, child in ipairs(hrp:GetChildren()) do
        if child:IsA("BodyVelocity") or child:IsA("LinearVelocity") or child:IsA("BodyPosition")
            or (clearGyro and child:IsA("BodyGyro")) then
            child:Destroy()
        end
    end
end

local function stopDashSlide(hrp)
    if not hrp then
        return
    end
    clearBodyMovers(hrp, false)
    local vel = hrp.AssemblyLinearVelocity
    hrp.AssemblyLinearVelocity = Vector3.new(0, math.min(vel.Y, 0), 0)
end

local function forceCancelDash(onlyToken)
    if onlyToken ~= nil and onlyToken ~= runToken then
        return
    end
    unbindStickRender()
    activeTargetRoot = nil
    supaActive = false
    flingDoneThisRun = false
    dashClearedForFling = false
    local char = localPlayer.Character
    if char then
        local hrp = char:FindFirstChild("HumanoidRootPart")
        if hrp then
            clearBodyMovers(hrp, true)
            local vel = hrp.AssemblyLinearVelocity
            hrp.AssemblyLinearVelocity = Vector3.new(0, math.min(vel.Y, 0), 0)
        end
        local hum = char:FindFirstChildOfClass("Humanoid")
        if hum then
            hum.AutoRotate = true
        end
    end
end

local function clearTouchConns()
    for _, c in ipairs(touchConns) do
        pcall(function() c:Disconnect() end)
    end
    touchConns = {}
end

local function isTargetOnCooldown(key, now)
    return targetFlingCooldown[key] and now < targetFlingCooldown[key]
end

local function canRunBackgroundFling()
    if not Config.TouchFling then return false end
    if Config.FlingMode == "While Tech" then
        if isLegitMode() then return false end
    end
    return true
end

local function triggerTouchFling(otherPart)
    if not isAlive() or not canRunBackgroundFling() or not otherPart or otherPart.Anchored or not otherPart.Parent then
        return
    end
    local char = localPlayer.Character
    if not char or otherPart:IsDescendantOf(char) then
        return
    end
    local now = os.clock()
    if Config.FlingMode == "While Tech" then
        if not supaActive or flingDoneThisRun or (now - lastTrigger) < getFlingStartDelay() then
            return
        end
    end
    local model = otherPart:FindFirstAncestorOfClass("Model")
    local key = model or otherPart
    if isTargetOnCooldown(key, now) then
        return
    end
    if not activeTouchBurst[key] then
        local dur = 0.18 + getLowFpsBonus()
        activeTouchBurst[key] = now + dur
        task.delay(dur, function()
            activeTouchBurst[key] = nil
            targetFlingCooldown[key] = os.clock() + Config.FlingCooldown
        end)
    end
    flingBurstUntil = math.max(flingBurstUntil, activeTouchBurst[key])
end

local function hookTouchOnPart(part)
    if part:IsA("BasePart") then
        table.insert(touchConns, part.Touched:Connect(triggerTouchFling))
    end
end

local function bindStickRender()
    unbindStickRender()
    if isLegitMode() then return end
    renderBound = true
    RunService:BindToRenderStep(RENDER_NAME, Enum.RenderPriority.Camera.Value + 1, function()
        if not isAlive() then
            unbindStickRender()
            return
        end
        if isLegitMode() then
            unbindStickRender()
            return
        end
        if not supaActive or flingDoneThisRun or not Config.Enabled or not Config.StickEnabled then
            if not supaActive then
                unbindStickRender()
            end
            return
        end
        local elapsed = os.clock() - lastTrigger
        local stickStart = (Config.StickTiming == "From Start") and 0 or Config.Delay
        if elapsed < stickStart then
            return
        end
        local tgt = activeTargetRoot
        if not tgt or not tgt.Parent then
            return
        end
        local char = localPlayer.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp or isRagdolled(char) then
            return
        end
        local flingAt = getFlingStartDelay()
        local flingDur = 0.32 + getLowFpsBonus()
        local allowStepIn = Config.TouchFling and Config.FlingAutoStepIn and isFloaterMode()
        local inFlingStepIn = allowStepIn and elapsed >= flingAt and elapsed < (flingAt + flingDur)
        if inFlingStepIn then
            hrp.CFrame = CFrame.new(tgt.Position - Vector3.new(0, 1.0, 0)) * hrp.CFrame.Rotation
        elseif Config.StickMode == "Snap" then
            local stickPos = getStickPosition(hrp.Position, tgt)
            hrp.CFrame = CFrame.new(stickPos) * hrp.CFrame.Rotation
        end
        if Config.StickFaceTarget then
            turnYawPreservingPitch(hrp, tgt.Position)
        end
        if Config.CameraLock and Workspace.CurrentCamera then
            turnYawPreservingPitch(Workspace.CurrentCamera, tgt.Position)
        end
    end)
end

local function hookCharacter(character)
    local hum = character:WaitForChild("Humanoid", 5)
    local hrp = character:WaitForChild("HumanoidRootPart", 5)
    if not running or not hum or not hrp then
        return
    end

    clearTouchConns()
    local bodyParts = { HumanoidRootPart = true, Torso = true, UpperTorso = true, LowerTorso = true }
    for name in pairs(bodyParts) do
        local p = character:FindFirstChild(name)
        if p then
            hookTouchOnPart(p)
        end
    end
    table.insert(touchConns, character.ChildAdded:Connect(function(ch)
        if bodyParts[ch.Name] then
            hookTouchOnPart(ch)
        end
    end))

    if animConn then
        animConn:Disconnect()
        animConn = nil
    end

    animConn = trackConn(hum.AnimationPlayed:Connect(function(track)
        if not isAlive() then
            return
        end
        if not track.Animation or track.Animation.AnimationId ~= "rbxassetid://10503381238" then
            return
        end
        if not Config.Enabled or isRagdolled(character) then
            return
        end
        if Config.CooldownEnabled and (os.clock() - lastTrigger) < Config.CooldownTime then
            return
        end

        lastTrigger = os.clock()
        supaActive = true
        flingDoneThisRun = false
        dashClearedForFling = false
        runToken += 1
        local myToken = runToken
        local legit = isLegitMode()

        if not legit then
            bindStickRender()
        else
            unbindStickRender()
        end

        local targetRoot = getClosestTargetRoot(Config.AimRange)
        activeTargetRoot = targetRoot
        local backUnit = nil
        local startDist = nil
        if targetRoot then
            hum.AutoRotate = false
            local dir = Vector3.new(targetRoot.Position.X - hrp.Position.X, 0, targetRoot.Position.Z - hrp.Position.Z)
            startDist = dir.Magnitude
            if startDist > 0.05 then
                backUnit = dir.Unit
                if legit and Config.LegitSmoothTurnTime > 0 then
                    task.spawn(function()
                        local startRot = hrp.CFrame.Rotation
                        local t0 = os.clock()
                        local turnT = Config.LegitSmoothTurnTime
                        while isAlive() and hrp.Parent and myToken == runToken and (os.clock() - t0) < turnT do
                            local goalDir = backUnit
                            if targetRoot.Parent then
                                local d = Vector3.new(targetRoot.Position.X - hrp.Position.X, 0, targetRoot.Position.Z - hrp.Position.Z)
                                if d.Magnitude > 0.05 then
                                    goalDir = d.Unit
                                    backUnit = goalDir
                                end
                            end
                            local a = math.clamp((os.clock() - t0) / turnT, 0, 1)
                            local goalRot = CFrame.lookAt(hrp.Position, hrp.Position + goalDir).Rotation
                            hrp.CFrame = CFrame.new(hrp.Position) * startRot:Lerp(goalRot, a)
                            RunService.Heartbeat:Wait()
                        end
                    end)
                else
                    hrp.CFrame = CFrame.lookAt(hrp.Position, hrp.Position + backUnit)
                end
            end
        end

        local backDist = Config.TweenBackDist
        if Config.BackOnlyWhenClose then
            if not targetRoot or not startDist or startDist >= Config.BackTargetGap then
                backDist = 0
            else
                backDist = math.min(Config.TweenBackDist, math.max(0, Config.BackTargetGap - startDist))
            end
        end

        if (legit or not Config.StickEnabled or Config.StickTiming ~= "From Start") and backDist > 0 then
            task.spawn(function()
                local slideTime = math.max(Config.TweenSpeed, 0.05)
                local lv = hrp.CFrame.LookVector
                local flatLv = Vector3.new(lv.X, 0, lv.Z)
                local slideDir = backUnit and (-backUnit) or (flatLv.Magnitude > 0.01 and -flatLv.Unit or Vector3.new(0, 0, 1))
                local t0 = os.clock()
                local moved = 0
                while isAlive() and hrp.Parent and myToken == runToken and (os.clock() - t0) < Config.Delay do
                    if Config.BackOnlyWhenClose and targetRoot and targetRoot.Parent then
                        local curDist = getFlatDistance(hrp.Position, targetRoot.Position)
                        if curDist >= Config.BackTargetGap then
                            break
                        end
                    end

                    local a = math.clamp((os.clock() - t0) / slideTime, 0, 1)
                    local cur = backDist * (1 - (1 - a) ^ 3)
                    local step = cur - moved

                    if Config.BackOnlyWhenClose and targetRoot and targetRoot.Parent then
                        local curDist = getFlatDistance(hrp.Position, targetRoot.Position)
                        local remainGap = math.max(0, Config.BackTargetGap - curDist)
                        step = math.min(step, remainGap)
                    end

                    if step > 0 then
                        hrp.CFrame = hrp.CFrame + slideDir * step
                        moved = moved + step
                    end

                    if a >= 1 or moved >= backDist then
                        break
                    end
                    RunService.Heartbeat:Wait()
                end
            end)
        end

        task.delay(Config.LookUpTime, function()
            if not isAlive() or myToken ~= runToken or not Config.Enabled or isRagdolled(character) or not hrp.Parent then
                return
            end
            hum.AutoRotate = false
            local gyro = Instance.new("BodyGyro")
            gyro.P = 20000
            gyro.MaxTorque = Vector3.new(math.huge, math.huge, math.huge)
            gyro.CFrame = hrp.CFrame * CFrame.Angles(math.rad(Config.LookUpDegree), 0, 0)
            gyro.Parent = hrp
            task.wait(Config.LookDuration)
            if gyro.Parent then
                gyro:Destroy()
            end
            if hum.Parent and not supaActive then
                hum.AutoRotate = true
            end
        end)

        task.delay(Config.Delay, function()
            if not isAlive() or myToken ~= runToken or not Config.Enabled or isRagdolled(character) or not character.Parent then
                return
            end
            local tgt = (activeTargetRoot and activeTargetRoot.Parent) and activeTargetRoot or getClosestTargetRoot(Config.AimRange)
            activeTargetRoot = tgt
            if tgt and hrp.Parent then
                if not legit and Config.StickEnabled then
                    local stickPos = getStickPosition(hrp.Position, tgt)
                    hrp.CFrame = CFrame.new(stickPos) * hrp.CFrame.Rotation
                end
                if legit or Config.StickFaceTarget then
                    turnYawPreservingPitch(hrp, tgt.Position)
                end
            end
            local comm = character:FindFirstChild("Communicate")
            if comm then
                pcall(function()
                    comm:FireServer({ Dash = Enum.KeyCode.W, Key = Enum.KeyCode.Q, Goal = "KeyPress" })
                end)
                if Config.TapJumpAfter then
                    pcall(function()
                        comm:FireServer({ Goal = "KeyPress", Key = Enum.KeyCode.Space })
                    end)
                    task.delay(0.08, function()
                        pcall(function()
                            comm:FireServer({ Goal = "KeyRelease", Key = Enum.KeyCode.Space })
                        end)
                    end)
                end
            end
        end)

        if Config.CancelDelay > 0 and Config.CancelDelay < 10 then
            task.delay(Config.CancelDelay, function()
                forceCancelDash(myToken)
            end)
        end
    end))
end

-- ================= TẢI THƯ VIỆN UI (WINDUI - NTK HUB) =================
local function fetchSource(url)
    local ok, body = pcall(function() return game:HttpGet(url) end)
    if ok and type(body) == "string" and #body > 0 then return body end
    local req = (syn and syn.request) or request or http_request or (http and http.request)
    if req then
        local ok2, res = pcall(req, { Url = url, Method = "GET" })
        if ok2 and type(res) == "table" and type(res.Body) == "string" and #res.Body > 0 then
            return res.Body
        end
    end
    return nil
end

pcall(function()
    StarterGui:SetCore("SendNotification", { Title = "NTK HUB", Text = "Loading Script", Duration = 6 })
end)

local libSource = fetchSource("https://raw.githubusercontent.com/kietkidlo-hub/main-99-NIGHT/refs/heads/main/README.md")
local libLoader = libSource and loadstring(libSource)
local module = libLoader and libLoader()
if not module then
    warn("[NTK HUB] could not load the UI library")
    return
end

-- Preload NTK logo asset
do
    local req = http_request or request or (syn and syn.request) or (fluxus and fluxus.request)
    local getAsset = getcustomasset or getsynasset
    local mkfolder = makefolder or function() end
    task.spawn(function()
        pcall(function()
            if not isfolder("Assets") then mkfolder("Assets") end
            if not isfolder("Assets/Data") then mkfolder("Assets/Data") end
            local filePath = "Assets/Data/owner_icon.jpg"
            local okRead, existing = pcall(readfile, filePath)
            if not okRead or not existing or #existing < 120 then
                if req then
                    local res = req({ Url = HUB_LOGO .. "?v=" .. tostring(os.time()), Method = "GET" })
                    if res and res.StatusCode == 200 and res.Body and #res.Body >= 120 and writefile then
                        writefile(filePath, res.Body)
                    end
                end
            end
            if isfile and isfile(filePath) and getAsset then
                local okA, assetId = pcall(getAsset, filePath)
                if okA and assetId then
                    pcall(function() ContentProvider:PreloadAsync({ assetId }) end)
                end
            end
        end)
    end)
end

-- Custom Themes
do
    module:AddTheme({
        Name = "Mid Summer",
        Accent = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFD194"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FF7E5F"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF5F6D"), Transparency = 0 },
        }, { Rotation = 45 }),
        Dialog = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFF3E0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FFE0B2"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FFD194"), Transparency = 0 },
        }, { Rotation = 45 }),
        Outline = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FF8C42"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FF7E5F"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF6A88"), Transparency = 0 },
        }, { Rotation = 45 }),
        Text = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#6B4226"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#8B4513"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#A0522D"), Transparency = 0 },
        }, { Rotation = 45 }),
        Placeholder = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#D9B08C"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#C68642"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#B5651D"), Transparency = 0 },
        }, { Rotation = 45 }),
        Background = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFE5B4"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FFC87C"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FFAA5C"), Transparency = 0 },
        }, { Rotation = 45 }),
        Button = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFAA5C"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FF7E5F"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF5F6D"), Transparency = 0 },
        }, { Rotation = 45 }),
        Icon = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FF7F50"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FF6A88"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF5F6D"), Transparency = 0 },
        }, { Rotation = 45 }),
    })

    module:AddTheme({
        Name = "Lunar Moon",
        Accent = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#232526"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#636363"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#E0E0E0"), Transparency = 0 },
        }, { Rotation = 90 }),
        Dialog = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#1C1C1C"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#3A3A3A"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#636363"), Transparency = 0 },
        }, { Rotation = 90 }),
        Outline = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#B0B0B0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#C0C0C0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#E0E0E0"), Transparency = 0 },
        }, { Rotation = 90 }),
        Text = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFFFFF"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#D9D9D9"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#BFBFBF"), Transparency = 0 },
        }, { Rotation = 90 }),
        Placeholder = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#A0A0A0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#B0B0B0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#C0C0C0"), Transparency = 0 },
        }, { Rotation = 90 }),
        Background = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#101010"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#3A3A3A"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#636363"), Transparency = 0 },
        }, { Rotation = 90 }),
        Button = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#3A3A3A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#636363"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#A2A2A2"), Transparency = 0 },
        }, { Rotation = 90 }),
        Icon = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#C0C0C0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#E0E0E0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FFFFFF"), Transparency = 0 },
        }, { Rotation = 90 }),
    })

    module:AddTheme({
        Name = "Winter Frost",
        Accent = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#D0E8F2"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#A0D4F2"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#70C0F2"), Transparency = 0 },
        }, { Rotation = 45 }),
        Dialog = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#E0F7FF"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#B0EFFF"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#80E7FF"), Transparency = 0 },
        }, { Rotation = 45 }),
        Outline = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#70C0F2"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#50B0E0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#30A0D0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Text = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#0D3B66"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#145DA0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#1E81B0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Placeholder = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#7FB3D5"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#5FA2C5"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#3F91B5"), Transparency = 0 },
        }, { Rotation = 45 }),
        Background = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#E6F0FA"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#CDE0F5"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#B4D1F0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Button = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#50B0E0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#30A0D0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#108FC0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Icon = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#30A0D0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#108FC0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#0D81B0"), Transparency = 0 },
        }, { Rotation = 45 }),
    })

    module:AddTheme({
        Name = "Elegant Night",
        Accent = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#3B0D5C"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#6A1B9A"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#9C27B0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Dialog = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#1A001A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#3D003D"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#6A006A"), Transparency = 0 },
        }, { Rotation = 45 }),
        Outline = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#9C27B0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#7B1FA2"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#6A1B9A"), Transparency = 0 },
        }, { Rotation = 45 }),
        Text = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFFFFF"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#E0E0E0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#C0C0C0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Placeholder = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#B0A0B5"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#9C8FA0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#7B6F8C"), Transparency = 0 },
        }, { Rotation = 45 }),
        Background = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#10001A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#1A0033"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#30004D"), Transparency = 0 },
        }, { Rotation = 45 }),
        Button = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#6A1B9A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#9C27B0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#B55BC5"), Transparency = 0 },
        }, { Rotation = 45 }),
        Icon = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#9C27B0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#B55BC5"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#D084E0"), Transparency = 0 },
        }, { Rotation = 45 }),
    })

    module:AddTheme({
        Name = "Lunar Abyss",
        Accent = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#0D0D1A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#1A1A33"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#2E2E5C"), Transparency = 0 },
        }, { Rotation = 90 }),
        Dialog = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#101026"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#1A1A3D"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#333366"), Transparency = 0 },
        }, { Rotation = 90 }),
        Outline = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#2E2E5C"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#404080"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#5050A0"), Transparency = 0 },
        }, { Rotation = 90 }),
        Text = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#A0A0FF"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#C0C0FF"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#E0E0FF"), Transparency = 0 },
        }, { Rotation = 90 }),
        Placeholder = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#6060A0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#8080C0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#A0A0E0"), Transparency = 0 },
        }, { Rotation = 90 }),
        Background = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#0A0A1A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#1A1A33"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#2E2E5C"), Transparency = 0 },
        }, { Rotation = 90 }),
        Button = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#404080"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#5050A0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#6060C0"), Transparency = 0 },
        }, { Rotation = 90 }),
        Icon = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#6060C0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#8080E0"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#A0A0FF"), Transparency = 0 },
        }, { Rotation = 90 }),
    })

    module:AddTheme({
        Name = "Lunar Eclipse",
        Accent = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#33001A"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#660033"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#99004D"), Transparency = 0 },
        }, { Rotation = 45 }),
        Dialog = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#1A0014"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#330028"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#66003F"), Transparency = 0 },
        }, { Rotation = 45 }),
        Outline = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#99004D"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#CC3366"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF6699"), Transparency = 0 },
        }, { Rotation = 45 }),
        Text = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#FFE6F0"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FFB3CC"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF80A0"), Transparency = 0 },
        }, { Rotation = 45 }),
        Placeholder = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#CC6699"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#FF99CC"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FFB3D9"), Transparency = 0 },
        }, { Rotation = 45 }),
        Background = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#1A0014"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#330028"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#66003F"), Transparency = 0 },
        }, { Rotation = 45 }),
        Button = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#66003F"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#99004D"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#CC3366"), Transparency = 0 },
        }, { Rotation = 45 }),
        Icon = module:Gradient({
            ["0"] = { Color = Color3.fromHex("#99004D"), Transparency = 0 },
            ["50"] = { Color = Color3.fromHex("#CC3366"), Transparency = 0 },
            ["100"] = { Color = Color3.fromHex("#FF6699"), Transparency = 0 },
        }, { Rotation = 45 }),
    })
end

local GAME_FOLDER = "SupaDash"
local PREF_FOLDER = "NTK_HUB_SupaDash"
local DEFAULT_BG = ""
local OLD_BGS = {
    ["rbxassetid://133610205520685"] = true,
    ["https://preview.redd.it/friendly-eminder-that-shaula-would-murder-everyone-in-the-v0-zr423j0ler3h1.jpeg?width=1080&crop=smart&auto=webp&s=1e5c4555ebe9d5db56c687f3f2dd2e4bb4267767"] = true,
    ["https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcR20CnqmXad_imOv95BuiZJuNlIiNC4_qlOrBVeJ656gQ&s=10"] = true,
}

local function ensureFolder(path)
    if makefolder and isfolder and not isfolder(path) then
        pcall(makefolder, path)
    end
end

local function deleteFileSafe(path)
    pcall(function()
        if isfile and delfile and isfile(path) then
            delfile(path)
        end
    end)
end

local function normalizeBg(val)
    val = tostring(val or ""):match("^%s*(.-)%s*$")
    if val == "" then return nil end
    if val:match("^%d+$") then return "rbxassetid://" .. val end
    return val
end

local function resolveBg(val)
    if type(val) ~= "string" then return val end
    if val:match("^https?://") then
        local getAsset = getcustomasset or getsynasset
        local req = http_request or request or (syn and syn.request) or (fluxus and fluxus.request)
        if type(getAsset) == "function" and type(writefile) == "function" then
            ensureFolder(GAME_FOLDER)
            ensureFolder(GAME_FOLDER .. "/assets")
            local clean = val:match("^([^?#]+)") or val
            local ext = (clean:match("%.([%w]+)$") or "jpeg"):lower()
            if ext ~= "jpg" and ext ~= "jpeg" and ext ~= "png" and ext ~= "webp" then
                ext = "jpeg"
            end
            local name = val:gsub("^https?://", ""):gsub("[^%w%-_]", "_"):sub(-50)
            local filePath = GAME_FOLDER .. "/assets/" .. name .. "" .. ext
            if not (isfile and isfile(filePath)) then
                local ok, body = pcall(function()
                    if req then
                        local res = req({
                            Url = val,
                            Method = "GET",
                            Headers = { ["User-Agent"] = "Mozilla/5.0", ["Accept"] = "image/*,*/*" },
                        })
                        if res and res.StatusCode == 200 and res.Body and #res.Body > 120 then
                            return res.Body
                        end
                    end
                    return game:HttpGet(val)
                end)
                if ok and type(body) == "string" and #body > 120 then
                    pcall(writefile, filePath, body)
                end
            end
            if isfile and isfile(filePath) then
                local okAsset, asset = pcall(getAsset, filePath)
                if okAsset and asset then return asset end
            end
        end
    end
    return val
end

-- Dọn sạch các file tự lưu / tự load cũ để mỗi lần chạy luôn reset 100%
ensureFolder("WindUI")
ensureFolder("WindUI/" .. GAME_FOLDER)
deleteFileSafe("WindUI/" .. GAME_FOLDER .. "/autosave-state.json")
deleteFileSafe("WindUI/" .. GAME_FOLDER .. "/autoload-state.json")
deleteFileSafe("WindUI/" .. GAME_FOLDER .. "/config/__autosave.json")
deleteFileSafe(PREF_FOLDER .. "/WindowPrefs.json")

local darkTheme = module:GetThemes()["Dark"]
if darkTheme then
    darkTheme.Background = Color3.fromHex("#080808")
end

-- Giao diện luôn reset về mặc định mỗi lần chạy
local selectedTheme = "Dark"
local bgImage = DEFAULT_BG
local bgTransparency = 0.6
module:SetTheme(selectedTheme)

local notifyEnabled = true
local function notify(title, content, icon, duration, bg)
    if not notifyEnabled then return end
    module:Notify({
        Title = title or "Notify",
        Content = content or "No content",
        Icon = icon or "check",
        Duration = duration or 5,
        Background = bg or "rbxassetid://78131090774816",
    })
end

local TouchEnabled = UserInputService.TouchEnabled
pcall(function()
    local platform = localPlayer.OsPlatform
    if platform == Enum.Platform.IOS or platform == Enum.Platform.Android then
        TouchEnabled = true
    end
end)

local function gradientText(str, c1, c2)
    local out = ""
    local len = #str
    for i = 1, len do
        local t = (i - 1) / math.max(len - 1, 1)
        local r = math.floor(c1.R * 255 + (c2.R * 255 - c1.R * 255) * t)
        local g = math.floor(c1.G * 255 + (c2.G * 255 - c1.G * 255) * t)
        local b = math.floor(c1.B * 255 + (c2.B * 255 - c1.B * 255) * t)
        out = out .. string.format('<font color="rgb(%d,%d,%d)">%s</font>', r, g, b, str:sub(i, i))
    end
    return out
end

local trackedGuis = {}
local existingGuis = {}

local function getUiContainers()
    local list = {}
    local okCore, coreGui = pcall(function()
        return cloneref(game:GetService("CoreGui"))
    end)
    if okCore and coreGui then
        table.insert(list, coreGui)
    end
    if type(gethui) == "function" then
        local okHui, hui = pcall(gethui)
        if okHui and hui then
            table.insert(list, hui)
        end
    end
    local pg = localPlayer and localPlayer:FindFirstChildOfClass("PlayerGui")
    if pg then
        table.insert(list, pg)
    end
    return list
end

for _, container in ipairs(getUiContainers()) do
    for _, child in ipairs(container:GetChildren()) do
        if child:IsA("ScreenGui") then
            existingGuis[child] = true
        end
    end
end

local Window = module:CreateWindow({
    Title = gradientText("NTK HUB - Supa Dash", Color3.fromRGB(0, 128, 255), Color3.fromRGB(255, 140, 0)),
    Author = "discord.gg/8H42JBm783",
    Theme = selectedTheme,
    Size = TouchEnabled and UDim2.fromOffset(580, 350) or UDim2.fromOffset(700, 700),
    Folder = GAME_FOLDER,
    SideBarWidth = 180,
    ScrollBarEnabled = true,
    Icon = HUB_LOGO,
    BackgroundImageTransparency = bgTransparency,
    Background = resolveBg(bgImage),
})

SupaStickHub.UIController.Window = Window

do
    local bgHolder = Window and Window.UIElements and Window.UIElements.Main and Window.UIElements.Main:FindFirstChild("Background")
    if bgHolder then
        for _, child in ipairs(bgHolder:GetChildren()) do
            if child:IsA("ImageLabel") and child:FindFirstChildOfClass("UICorner") then
                child.AnchorPoint = Vector2.new(0.5, 0.5)
                child.Position = UDim2.fromScale(0.5, 0.5)
                child.Size = UDim2.fromScale(1, 1)
                child.ScaleType = Enum.ScaleType.Stretch
                break
            end
        end
    end
end

Window:Tag({ Title = "Keyless", Color = Color3.fromHex("#176BE8"), Radius = 8 })
Window.IsPC = false
Window:SetUIScale(0.9)
Window:SetToggleKey(Enum.KeyCode.RightShift)

Window:EditOpenButton({
    Title = "NTK HUB",
    Icon = HUB_LOGO,
    CornerRadius = UDim.new(1, 0),
    StrokeThickness = 1.6,
    Scale = 0.85,
    Position = UDim2.new(0.5, 0, 0, 22),
    Draggable = true,
    OnlyMobile = false,
    Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 191, 255)),
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(168, 85, 247)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(255, 105, 180)),
    }),
    Enabled = true,
})
Window.IsPC = false

for _, container in ipairs(getUiContainers()) do
    for _, child in ipairs(container:GetChildren()) do
        if child:IsA("ScreenGui") and not existingGuis[child] then
            table.insert(trackedGuis, child)
        end
    end
end
env.__SupaStickGuis = trackedGuis

task.defer(function()
    local openBtnMain = Window.OpenButtonMain
    local btn = openBtnMain and openBtnMain.Button
    local holder = btn and btn.Parent
    if not btn or not holder then return end

    btn.BackgroundTransparency = 0.15
    for _, d in ipairs(btn:GetDescendants()) do
        if d:IsA("UICorner") and d.Parent and d.Parent:IsA("ImageLabel") then
            d.CornerRadius = UDim.new(1, 0)
        end
    end

    local uiScale = btn:FindFirstChildOfClass("UIScale")
    local uiStroke = btn:FindFirstChildOfClass("UIStroke")
    local strokeGrad = uiStroke and uiStroke:FindFirstChildOfClass("UIGradient")

    local visConn = holder:GetPropertyChangedSignal("Visible"):Connect(function()
        if holder.Visible and uiScale then
            uiScale.Scale = 0.65
            TweenService:Create(
                uiScale,
                TweenInfo.new(0.28, Enum.EasingStyle.Back, Enum.EasingDirection.Out),
                { Scale = 0.85 }
            ):Play()
        end
    end)
    SupaStickHub.ConnectionController.Insert(visConn)

    if strokeGrad then
        local rotTask = task.spawn(function()
            while running and not Window.Destroyed and strokeGrad.Parent do
                if holder.Visible then
                    strokeGrad.Rotation = (strokeGrad.Rotation + 4.5) % 360
                end
                task.wait(0.05)
            end
        end)
        SupaStickHub.TasksController.Insert(rotTask)
    end
end)

-- Sidebar Structure
local HomeSection = Window:Section({ Title = "Home", Icon = "star", Opened = true })
local DiscordTab = HomeSection:Tab({ Title = "Discord", Icon = "messages-square" })
local DeveloperTab = HomeSection:Tab({ Title = "Developer", Icon = "code-xml" })
Window:Divider()
local FeaturesSection = Window:Section({ Title = "Features", Icon = "box", Opened = true })
local SupaTab = FeaturesSection:Tab({ Title = "Supa Dash", Icon = "crosshair" })
local StickTab = FeaturesSection:Tab({ Title = "Stick & Combo", Icon = "magnet" })
local FlingTab = FeaturesSection:Tab({ Title = "Fling", Icon = "wand-sparkles" })
Window:Divider()
local SettingsTab = Window:Tab({ Title = "Settings", Icon = "settings" })

SupaStickHub.UIController.Tabs.Discord = DiscordTab
SupaStickHub.UIController.Tabs.Developer = DeveloperTab
SupaStickHub.UIController.Tabs.SupaDash = SupaTab
SupaStickHub.UIController.Tabs.StickCombo = StickTab
SupaStickHub.UIController.Tabs.FloaterFling = FlingTab
SupaStickHub.UIController.Tabs.Settings = SettingsTab

-- Config Manager (Chỉ lưu/tải thủ công, KHÔNG Auto Save / Auto Load)
local ConfigManager = Window.ConfigManager
Window.PendingFlags = Window.PendingFlags or {}

local function shallowCopy(t)
    local out = {}
    for k, v in pairs(t or {}) do out[k] = v end
    return out
end

local function sanitizeFlag(s)
    local v = tostring(s or "Control"):gsub("[^%w]+", "_"):gsub("^_+", ""):gsub("_+$", "")
    return v ~= "" and v or "Control"
end

local function trackSection(sec, prefix)
    if not sec or sec.__NTKConfigTracked then return sec end
    sec.__NTKConfigTracked = true
    for _, kind in ipairs({ "Toggle", "Dropdown", "Slider", "Input", "Colorpicker", "Keybind" }) do
        local orig = sec[kind]
        if orig then
            sec[kind] = function(self, opts, ...)
                local copy = type(opts) == "table" and shallowCopy(opts) or opts
                if type(copy) == "table" and not copy.Flag and prefix then
                    copy.Flag = prefix .. "_" .. kind .. "_" .. sanitizeFlag(copy.Title)
                end
                local elem = orig(self, copy, ...)
                if elem and type(copy) == "table" and copy.Flag then
                    Window.PendingFlags = Window.PendingFlags or {}
                    Window.PendingFlags[copy.Flag] = elem
                end
                return elem
            end
        end
    end
    return sec
end

local function trackTab(tab, prefix)
    if not tab or tab.__NTKTabTracked then return tab end
    tab.__NTKTabTracked = true
    local origSection = tab.Section
    if origSection then
        function tab:Section(opts, ...)
            local key = type(opts) == "table" and (opts.ConfigFlagKey or opts.Title) or "Section"
            local copy = type(opts) == "table" and shallowCopy(opts) or opts
            if type(copy) == "table" then copy.ConfigFlagKey = nil end
            local created = origSection(self, copy, ...)
            return trackSection(created, prefix and (prefix .. "_" .. sanitizeFlag(key)) or nil)
        end
    end
end

trackTab(SupaTab, "Supa")
trackTab(StickTab, "Stick")
trackTab(FlingTab, "Fling")
trackTab(SettingsTab, "Settings")

-- Helper binding UI <-> Config
local uiElements = {}

local function extractDropdownValue(value)
    if type(value) == "string" then return value end
    if type(value) == "table" then
        if type(value[1]) == "string" then return value[1] end
        for k, v in pairs(value) do
            if v == true and type(k) == "string" then return k end
            if type(v) == "string" then return v end
        end
    end
    return nil
end

local function addConfigToggle(section, field, title, desc, onChange, customFlag)
    local elem = section:Toggle({
        Title = title,
        Desc = desc,
        Flag = customFlag or ("Supa_" .. field),
        Value = Config[field] == true,
        Callback = function(state)
            Config[field] = state == true
            if onChange then
                onChange(Config[field])
            end
        end,
    })
    uiElements[field] = { kind = "Toggle", elem = elem }
    return elem
end

local function addConfigSlider(section, field, title, desc, minV, maxV, step, customFlag)
    local elem = section:Slider({
        Title = title,
        Desc = desc,
        Flag = customFlag or ("Supa_" .. field),
        Step = step or 1,
        Value = { Min = minV, Max = maxV, Default = Config[field] },
        Callback = function(value)
            local num = tonumber(value)
            if num ~= nil then
                Config[field] = math.clamp(num, minV, maxV)
            end
        end,
    })
    uiElements[field] = { kind = "Slider", elem = elem }
    return elem
end

local function addConfigDropdown(section, field, title, desc, values, onChange, customFlag)
    local elem = section:Dropdown({
        Title = title,
        Desc = desc,
        Flag = customFlag or ("Supa_" .. field),
        Values = values,
        Value = Config[field],
        Multi = false,
        Callback = function(value)
            local v = extractDropdownValue(value)
            if type(v) == "string" then
                Config[field] = v
                if onChange then
                    onChange(v)
                end
            end
        end,
    })
    uiElements[field] = { kind = "Dropdown", elem = elem }
    return elem
end

local function resetAllToDefaults()
    forceCancelDash()
    syncingMode = true
    for k, v in pairs(DefaultConfig) do
        Config[k] = v
    end
    for field, info in pairs(uiElements) do
        local val = DefaultConfig[field]
        pcall(function()
            if info.kind == "Dropdown" then
                if info.elem.Select then
                    info.elem:Select(val)
                elseif info.elem.Set then
                    info.elem:Set(val)
                end
            elseif info.kind == "Slider" then
                if info.elem.Set then
                    info.elem:Set(tonumber(val))
                end
            elseif info.elem.Set then
                info.elem:Set(val)
            end
        end)
    end
    task.defer(function()
        syncingMode = false
    end)
    notify("Đặt lại mặc định", "Đã khôi phục toàn bộ cài đặt về ban đầu!", "rotate-ccw", 3)
end


-- HOME: DISCORD & DEVELOPER TABS

do
    local function copyLink(title, text)
        local ok = pcall(function() setclipboard(text) end)
        notify(title, ok and "Copied to clipboard" or text, ok and "check" or "link", 3)
    end

    local function fetchJson(url)
        local req = http_request or request or (syn and syn.request) or (fluxus and fluxus.request)
        if not req then return nil end
        local ok, res = pcall(function()
            return req({
                Url = url,
                Method = "GET",
                Headers = { ["User-Agent"] = "RobloxBot/1.0", Accept = "application/json" },
            })
        end)
        if not ok or not res or not res.Body then return nil end
        local ok2, decoded = pcall(function() return HttpService:JSONDecode(res.Body) end)
        return ok2 and decoded or nil
    end

    local function formatNumber(n)
        local str = tostring(math.max(tonumber(n) or 0, 0))
        local formatted
        repeat
            local nextStr, count = str:gsub("^(%-?%d+)(%d%d%d)", "%1,%2")
            formatted = nextStr
            str = nextStr
        until count == 0
        return formatted
    end

    local discordSec = DiscordTab:Section({
        Title = "NTK HUB Community",
        Icon = "users-round",
        Box = true,
        BoxBorder = true,
        Opened = true,
    })

    local refreshing = false
    local cardParagraph

    local function refreshStats(manual)
        if refreshing then return end
        refreshing = true
        cardParagraph:SetTitle("Syncing community")
        cardParagraph:SetDesc("Fetching live member and online counts from Discord")
        cardParagraph:SetImage("loader-circle", 34)
        task.spawn(function()
            local data = fetchJson("https://discord.com/api/v10/invites/" .. DISCORD_INVITE .. "?with_counts=true&with_expiration=true")
            if data and data.guild then
                local guild = data.guild
                local iconUrl = guild.icon and ("https://cdn.discordapp.com/icons/" .. guild.id .. "/" .. guild.icon .. ".png?size=1024") or "messages-square"
                cardParagraph:SetTitle(guild.name or "NTK HUB Community")
                cardParagraph:SetDesc(
                    '<font color="#22C55E"><b>LIVE</b></font>  Official community server'
                    .. "\n\n<b>" .. formatNumber(data.approximate_member_count) .. "</b> members"
                    .. "   •   <b>" .. formatNumber(data.approximate_presence_count) .. '</b> online\n<font color="#94A3B8">discord.gg/' .. DISCORD_INVITE .. '</font>'
                )
                cardParagraph:SetImage(iconUrl, 46)
                if manual then
                    notify("Discord", "Community stats updated", "refresh-cw", 2)
                end
            else
                cardParagraph:SetTitle("Community unavailable")
                cardParagraph:SetDesc("Discord did not return server information.\nUse Refresh stats to try again")
                cardParagraph:SetImage("wifi-off", 34)
                if manual then
                    notify("Discord", "Could not refresh server stats", "triangle-alert", 3)
                end
            end
            refreshing = false
        end)
    end

    cardParagraph = discordSec:Paragraph({
        Title = "Connecting to Discord",
        Desc = "Preparing the NTK HUB community card",
        Image = "messages-square",
        ImageSize = 46,
        Buttons = {
            {
                Title = "Copy invite",
                Icon = "copy",
                Variant = "Primary",
                Callback = function()
                    copyLink("Discord", "https://discord.gg/" .. DISCORD_INVITE)
                end,
            },
            {
                Title = "Refresh stats",
                Icon = "refresh-cw",
                Variant = "Secondary",
                Callback = function()
                    refreshStats(true)
                end,
            },
        },
    })

    DiscordTab:Space()

    DiscordTab:Section({ Title = "Why join?", Icon = "sparkles", Box = true, Opened = true }):Paragraph({
        Title = "Play smarter",
        Desc = "• Get script updates and announcements\n• Report bugs and receive support\n• Follow updates and configs in one place",
        Image = "radio-tower",
        ImageSize = 34,
    })

    task.spawn(function()
        task.wait(3)
        pcall(function() refreshStats(false) end)
    end)

    local devSec = DeveloperTab:Section({
        Title = "Developer",
        Icon = "code-xml",
        Box = true,
        BoxBorder = true,
        Opened = true,
    })

    local devCard = devSec:Paragraph({
        Title = "Kietlackid",
        Desc = "Script developer and owner.\nJoin Discord for releases, support and bug reports",
        Image = "user",
        ImageSize = 46,
        Locked = false,
    })

    task.spawn(function()
        pcall(function()
            devCard:SetImage(DEV_AVATAR, 46)
        end)
    end)
end


-- FEATURES: TAB 1 - SUPA DASH (2 CHẾ ĐỘ + NÚT ĐẶT LẠI)

local GeneralSection = SupaTab:Section({
    Title = "General",
    Icon = "crosshair",
    Box = true,
    BoxBorder = true,
    Opened = true,
})

addConfigToggle(GeneralSection, "Enabled", "Enable Supa Dash", "automatically activates upon M4 Uppercut =)", function(on)
    if not on then
        forceCancelDash()
    end
end)

addConfigDropdown(GeneralSection, "TechMode", "Supa Tech Mode", "Legit = chỉ Supa mượt; Floater = tự bật Fling", {
    "Supa Tech (Legit)",
    "Supa Tech (Floater)",
}, function(mode)
    if syncingMode then return end
    syncingMode = true
    local useFling = (mode == "Supa Tech (Floater)")

    Config.TouchFling = useFling

    if uiElements.TouchFling and uiElements.TouchFling.elem and uiElements.TouchFling.elem.Set then
        pcall(function() uiElements.TouchFling.elem:Set(useFling) end)
    end
    syncingMode = false
end, "Supa_TechModeV3")

addConfigToggle(GeneralSection, "CooldownEnabled", "Cooldown", "Tránh kích hoạt chồng khi spam")
addConfigSlider(GeneralSection, "CooldownTime", "Cooldown Time", "Thời gian hồi chiêu (s)", 1, 10, 0.1)
addConfigSlider(GeneralSection, "AimRange", "Target Range", "Khoảng cách tìm mục tiêu tối đa (3 - 13 studs, Mặc định: 6)", 3, 13, 1)
addConfigToggle(GeneralSection, "IncludeDummies", "Target Dummies", "Nhận cả Dummy để test")

GeneralSection:Button({
    Title = "Đặt lại cài đặt (Reset Default)",
    Icon = "rotate-ccw",
    Callback = resetAllToDefaults,
})

SupaTab:Space()

local DashLookSection = SupaTab:Section({
    Title = "Dash & Look Up",
    Icon = "gauge",
    Box = true,
    BoxBorder = true,
    Opened = true,
})

addConfigSlider(DashLookSection, "Delay", "Dash Delay", "Độ trễ trước khi phóng dash (s)", 0, 1, 0.005)
addConfigSlider(DashLookSection, "TweenBackDist", "Max Back Distance", "Khoảng cách lùi tối đa (studs)", 0, 10, 0.5)
addConfigToggle(DashLookSection, "BackOnlyWhenClose", "Only Back When Close", "Chỉ lùi khi đứng sát đối thủ; đủ khoảng cách rồi thì thôi")
addConfigSlider(DashLookSection, "BackTargetGap", "Back Stop Distance", "Đủ khoảng cách này so với đối thủ thì ngừng lùi (studs)", 2, 12, 0.5)
addConfigSlider(DashLookSection, "TweenSpeed", "Back Slide Time", "Thời gian trượt lùi (s)", 0.1, 2, 0.05)
addConfigSlider(DashLookSection, "LookUpDegree", "Look Up Angle", "Góc ngước lên khi dash (°)", 0, 180, 1)
addConfigSlider(DashLookSection, "LookUpTime", "Look Up Delay", "Độ trễ trước khi ngước lên (s)", 0, 2, 0.01)
addConfigSlider(DashLookSection, "LookDuration", "Look Up Duration", "Thời gian giữ góc ngước lên (s)", 0, 2, 0.01)
addConfigToggle(DashLookSection, "TapJumpAfter", "Jump After Dash", "Nhảy bồi nhẹ khi phóng dash")
addConfigSlider(DashLookSection, "LegitSmoothTurnTime", "Legit Turn Time (s)", "Thời gian xoay mặt mượt khi chọn Supa Tech (Legit)", 0, 0.25, 0.01)
addConfigSlider(DashLookSection, "CancelDelay", "Auto Cancel After (0 = Off)", "Tự hủy dash sau X giây (0 = Tắt)", 0, 5, 0.05)


-- FEATURES: TAB 2 - STICK & COMBO

local StickSection = StickTab:Section({
    Title = "Auto Stick To Player",
    Icon = "locate-fixed",
    Box = true,
    BoxBorder = true,
    Opened = true,
})

addConfigToggle(StickSection, "StickEnabled", "Enable Stick", "Dính vào địch để dash trúng 100% (tự tắt khi ở mode Legit)")
addConfigDropdown(StickSection, "StickMode", "Stick Mode", "Kiểu bám mục tiêu", { "Snap", "Smooth" })
addConfigDropdown(StickSection, "StickPosition", "Stick Spot", "Vị trí bám quanh đối thủ", { "Closest Side", "Target Front", "Target Behind", "Above" })
addConfigDropdown(StickSection, "StickTiming", "Stick Timing", "Thời điểm bắt đầu bám mục tiêu", { "At Dash", "From Start" })
addConfigSlider(StickSection, "StickDistance", "Stick Distance", "Khoảng cách bám đối thủ (studs)", 1, 8, 0.2)
addConfigSlider(StickSection, "StickDuration", "Stick Duration", "Thời gian duy trì stick (s)", 0.15, 1.2, 0.02)
addConfigToggle(StickSection, "StopSlideAtEnd", "Stop Slide At End", "Phanh đứng sau khi kết thúc tech")
addConfigSlider(StickSection, "StickSmoothSpeed", "Smooth Speed", "Tốc độ bám khi ở chế độ Smooth (st/s)", 30, 250, 5)
addConfigToggle(StickSection, "StickFaceTarget", "Face Target", "Luôn quay mặt vào người địch")
addConfigToggle(StickSection, "StickPredict", "Predict Movement", "Đón nhẹ hướng chạy (tự tắt nếu FPS thấp để tránh lệch)")
addConfigSlider(StickSection, "StickPredictTime", "Predict Lead", "Thời gian dự đoán hướng chạy (s)", 0, 0.25, 0.01)
addConfigToggle(StickSection, "CameraLock", "Lock Camera (Tùy Chọn)", "Tắt = giữ camera tự do hoàn toàn")


-- FEATURES: TAB 3 - FLING

local FlingSection = FlingTab:Section({
    Title = "Fling (~30 Studs)",
    Icon = "wand-sparkles",
    Box = true,
    BoxBorder = true,
    Opened = true,
})

addConfigToggle(FlingSection, "TouchFling", "Enable Fling", "Trúng dash xong tự ngắt đà ngang rồi hất thẳng lên +Y", nil, "Supa_TouchFlingV3")
addConfigDropdown(FlingSection, "FlingMode", "Fling Mode", "Chế độ kích hoạt fling", { "While Tech", "Always" })
addConfigToggle(FlingSection, "FlingAutoStepIn", "Auto Overlap After Hit", "Xóa đà ngang + chui sát tâm địch để fling chúng dễ hơn")
addConfigToggle(FlingSection, "FlingAutoPing", "Auto Ping Delay", "Tự bù ping để dash trúng hẳn rồi mới fling")
addConfigSlider(FlingSection, "FlingDelayAfterDash", "Delay After Dash", "Chờ sau khi dash hit mới fling (s)", 0, 0.5, 0.01)
addConfigSlider(FlingSection, "TouchFlingPower", "Upward Power (~30st)", "Lực hất thẳng trục +Y (Mặc định: 200; máy yếu nên đặt 260-320)", 100, 800, 10)
addConfigSlider(FlingSection, "FlingTargetVelY", "Cutoff Up Speed (~30st)", "Ngắt fling khi mục tiêu đạt tốc độ bay lên này", 35, 160, 5)
addConfigToggle(FlingSection, "FlingRealTouchOnly", "Real Touch Only", "Cho chế độ Always: phải chạm sát thân mới fling")
addConfigSlider(FlingSection, "FlingRange", "Close Range", "Khoảng cách kích hoạt khi tắt Real Touch Only (studs)", 1.2, 4.0, 0.1)
addConfigSlider(FlingSection, "FlingCooldown", "Touch Cooldown", "Thời gian hồi giữa mỗi lần fling cùng mục tiêu (s)", 0.1, 1.5, 0.05)

FlingTab:Space()

local StatusSection = FlingTab:Section({
    Title = "Status & Controls",
    Icon = "shield-check",
    Box = true,
    BoxBorder = true,
    Opened = true,
})

local StatusParagraph = StatusSection:Paragraph({
    Title = "Status: OFF",
    Desc = "Mode: Supa Tech (Floater) | Cooldown: No Cooldown",
    Image = "gauge",
    ImageSize = 34,
})

StatusSection:Button({
    Title = "Force Cancel Dash",
    Icon = "scan",
    Callback = function()
        forceCancelDash()
        notify("Supa Dash", "Dash cancelled", "check", 2)
    end,
})

StatusSection:Button({
    Title = "Reset Default Settings",
    Icon = "rotate-ccw",
    Callback = resetAllToDefaults,
})


-- SETTINGS TAB (CHỈ LƯU/TẢI THỦ CÔNG - TỰ RESET KHI CHẠY)

do
    local selectedConfig = ""
    local newConfigName = ""
    local configDropdown

    local function cleanName(s)
        local v = tostring(s or ""):match("^%s*(.-)%s*$")
        if v == "" or v == "-- no configs --" or v == "__autosave" then return nil end
        if v:find('[\\/:*?"<>|]') then return nil end
        return v
    end

    local function listConfigs()
        if not ConfigManager then return {} end
        local ok, res = pcall(function() return ConfigManager:AllConfigs() end)
        if not ok or type(res) ~= "table" then return {} end
        local list = {}
        for _, v in ipairs(res) do
            if v ~= "__autosave" then table.insert(list, v) end
        end
        table.sort(list)
        return list
    end

    local function refreshConfigs()
        if not configDropdown then return end
        local list = listConfigs()
        if #list == 0 then list = { "-- no configs --" } end
        configDropdown:Refresh(list)
    end

    local cfgSec = SettingsTab:Section({ Title = "Config (Manual Only)", Icon = "database", Box = true, BoxBorder = true, Opened = true })
    if not ConfigManager then
        cfgSec:Paragraph({
            Title = "Config unavailable",
            Desc = "This WindUI build did not provide ConfigManager",
            Image = "triangle-alert",
            ImageSize = 34,
        })
    else
        cfgSec:Input({
            Title = "Config Name",
            Placeholder = "Type config name",
            Callback = function(value)
                newConfigName = tostring(value or "")
            end,
        })

        cfgSec:Button({
            Title = "Create Config",
            Icon = "file-plus-2",
            Callback = function()
                local name = cleanName(newConfigName)
                if not name then
                    notify("Config", "Enter a valid config name first", "triangle-alert", 3)
                    return
                end
                local ok, err = pcall(function()
                    local cfg = ConfigManager:CreateConfig(name)
                    if Window.PendingFlags then
                        for k, f in pairs(Window.PendingFlags) do cfg:Register(k, f) end
                    end
                    cfg:Save()
                end)
                if ok then
                    selectedConfig = name
                    refreshConfigs()
                end
                notify("Config", ok and ("Created: " .. name) or ("Error: " .. tostring(err)), ok and "check" or "triangle-alert", 3)
            end,
        })

        local initialConfigs = listConfigs()
        if #initialConfigs == 0 then initialConfigs = { "-- no configs --" } end

        configDropdown = cfgSec:Dropdown({
            Title = "Select Config",
            Values = initialConfigs,
            Value = initialConfigs[1],
            Callback = function(value)
                local v = type(value) == "table" and value[1] or value
                if v and v ~= "-- no configs --" then
                    selectedConfig = v
                end
            end,
        })

        cfgSec:Button({
            Title = "Load Config",
            Icon = "download",
            Callback = function()
                local name = cleanName(selectedConfig)
                if not name then
                    notify("Config", "Select config first", "triangle-alert", 3)
                    return
                end
                syncingMode = true
                local ok, err = pcall(function()
                    local cfg = ConfigManager:CreateConfig(name)
                    if Window.PendingFlags then
                        for k, f in pairs(Window.PendingFlags) do cfg:Register(k, f) end
                    end
                    cfg:Load()
                end)
                task.delay(0.5, function()
                    if Config.TechMode ~= "Supa Tech (Legit)" and Config.TechMode ~= "Supa Tech (Floater)" then
                        Config.TechMode = "Supa Tech (Floater)"
                    end
                    syncingMode = false
                end)
                notify("Config", ok and ("Loaded: " .. name) or ("Error: " .. tostring(err)), ok and "check" or "triangle-alert", 3)
            end,
        })

        cfgSec:Button({
            Title = "Overwrite Config",
            Icon = "save",
            Callback = function()
                local name = cleanName(selectedConfig)
                if not name then
                    notify("Config", "Select config first", "triangle-alert", 3)
                    return
                end
                local ok, err = pcall(function()
                    local cfg = ConfigManager:CreateConfig(name)
                    if Window.PendingFlags then
                        for k, f in pairs(Window.PendingFlags) do cfg:Register(k, f) end
                    end
                    cfg:Save()
                end)
                notify("Config", ok and ("Overwritten: " .. name) or ("Error: " .. tostring(err)), ok and "check" or "triangle-alert", 3)
            end,
        })

        cfgSec:Button({
            Title = "Delete Config",
            Icon = "trash-2",
            Callback = function()
                local name = cleanName(selectedConfig)
                if not name then
                    notify("Config", "Select config first", "triangle-alert", 3)
                    return
                end
                local ok, res = pcall(function()
                    if ConfigManager.DeleteConfig then
                        return ConfigManager:DeleteConfig(name)
                    end
                    return ConfigManager:CreateConfig(name):Delete()
                end)
                if ok and res ~= false then
                    selectedConfig = ""
                    refreshConfigs()
                end
                notify("Config", ok and res ~= false and ("Deleted: " .. name) or "Delete failed", ok and res ~= false and "check" or "triangle-alert", 3)
            end,
        })

        cfgSec:Button({
            Title = "Refresh Config List",
            Icon = "refresh-cw",
            Callback = function()
                refreshConfigs()
                notify("Config", "Config list refreshed", "check", 2)
            end,
        })
    end

    SettingsTab:Space()

    local ifaceSec = SettingsTab:Section({ Title = "Interface", Icon = "panel-top", Box = true, BoxBorder = true, Opened = true })
    ifaceSec:Toggle({
        Title = "Toggle UI Key (RightShift)",
        Flag = "Settings_UIToggleKey",
        Value = true,
        Callback = function(value)
            if value then
                Window:SetToggleKey(Enum.KeyCode.RightShift)
            else
                Window:SetToggleKey(nil)
            end
        end,
    })

    ifaceSec:Slider({
        Title = "UI Scale",
        Desc = "Default: 0.9",
        Flag = "Settings_UIScale09",
        Value = { Min = 0.65, Max = 1.15, Default = 0.9 },
        Step = 0.05,
        Callback = function(value)
            Window:SetUIScale(math.clamp(tonumber(value) or 0.9, 0.65, 1.15))
        end,
    })

    ifaceSec:Toggle({
        Title = "Notifications",
        Flag = "Settings_Notifications",
        Value = true,
        Callback = function(value)
            notifyEnabled = value == true
        end,
    })

    ifaceSec:Button({
        Title = "Center Window",
        Icon = "scan",
        Callback = function()
            Window:SetToTheCenter()
            notify("Interface", "Window moved to the center", "check", 2)
        end,
    })

    SettingsTab:Space()

    local appSec = SettingsTab:Section({ Title = "Appearance", Icon = "palette", Box = true, BoxBorder = true, Opened = true })
    local themeNames = {}
    for k in pairs(module:GetThemes()) do table.insert(themeNames, k) end
    table.sort(themeNames)

    appSec:Dropdown({
        Title = "Select Theme",
        Flag = "Settings_SelectedTheme",
        Values = themeNames,
        Value = selectedTheme,
        Callback = function(value)
            selectedTheme = type(value) == "table" and value[1] or value
        end,
    })

    appSec:Button({
        Title = "Apply Theme",
        Callback = function()
            if selectedTheme then
                module:SetTheme(selectedTheme)
                notify("Theme Applied", "Now using theme: " .. selectedTheme, "check", 2)
            end
        end,
    })

    local bgInput = appSec:Input({
        Title = "Background ID / URL",
        Flag = "Settings_BackgroundImage",
        Value = bgImage,
        Placeholder = "Asset ID or https:// image URL",
        Callback = function(value)
            local v = normalizeBg(value) or ""
            if OLD_BGS[v] then v = DEFAULT_BG end
            bgImage = v
            Window:SetBackgroundImage(v ~= "" and resolveBg(v) or "")
        end,
    })

    appSec:Slider({
        Title = "Background Transparency",
        Desc = "0 is solid and 1 is fully transparent",
        Flag = "Settings_BackgroundTransparency",
        Value = { Min = 0, Max = 1, Default = bgTransparency },
        Step = 0.1,
        Callback = function(value)
            bgTransparency = math.clamp(tonumber(value) or 0.6, 0, 1)
            Window:SetBackgroundImageTransparency(bgTransparency)
        end,
    })

    appSec:Button({
        Title = "Restore Default Background",
        Icon = "rotate-ccw",
        Callback = function()
            bgImage = DEFAULT_BG
            Window:SetBackgroundImage(resolveBg(DEFAULT_BG))
            bgInput:Set(DEFAULT_BG)
            notify("Appearance", "Default background restored", "check", 2)
        end,
    })

    SettingsTab:Space()

    SettingsTab:Section({ Title = "About", Icon = "circle-help", Box = true, Opened = true }):Paragraph({
        Title = "Supa Tech (Auto Reset On Run)",
        Desc = "NTK HUB - Đã tắt Auto-Save & Auto-Load.\nMỗi lần chạy script sẽ tự động reset toàn bộ về cài đặt mặc định.",
        Image = "info",
        ImageSize = 34,
    })
end

-- ================= KHỞI CHẠY LOGIC SUPA + STICK + FLING =================
SupaStickHub.TasksController.Insert(task.spawn(function()
    local movel = 0.1
    local lastScan = 0
    while isAlive() do
        RunService.Heartbeat:Wait()
        if not isAlive() then break end
        if canRunBackgroundFling() then
            local char = localPlayer.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hrp and not isRagdolled(char) then
                local now = os.clock()
                local flingAt = getFlingStartDelay()
                local modeOk = (Config.FlingMode == "Always")
                    or (supaActive and not flingDoneThisRun and (now - lastTrigger) >= flingAt)

                if modeOk then
                    local nearRoot, nearModel
                    if supaActive and activeTargetRoot and activeTargetRoot.Parent then
                        if (hrp.Position - activeTargetRoot.Position).Magnitude <= 7 then
                            nearRoot, nearModel = activeTargetRoot, activeTargetRoot.Parent
                        end
                    elseif (now - lastScan) >= 0.08 then
                        lastScan = now
                        nearRoot, nearModel = getClosestTargetRoot(7)
                    end

                    if nearRoot and nearRoot.AssemblyLinearVelocity.Y >= Config.FlingTargetVelY then
                        local key = nearModel or nearRoot
                        activeTouchBurst[key] = nil
                        targetFlingCooldown[key] = now + Config.FlingCooldown
                        flingBurstUntil = 0
                        flingDoneThisRun = true
                    elseif supaActive and Config.FlingAutoStepIn and isFloaterMode() and not flingDoneThisRun and (now - lastTrigger) >= flingAt then
                        flingBurstUntil = math.max(flingBurstUntil, now + 0.12 + getLowFpsBonus())
                    elseif not Config.FlingRealTouchOnly and nearRoot then
                        local dist = (hrp.Position - nearRoot.Position).Magnitude
                        if dist <= Config.FlingRange then
                            local key = nearModel or nearRoot
                            if not isTargetOnCooldown(key, now) then
                                if not activeTouchBurst[key] then
                                    local dur = 0.18 + getLowFpsBonus()
                                    activeTouchBurst[key] = now + dur
                                    task.delay(dur, function()
                                        activeTouchBurst[key] = nil
                                        targetFlingCooldown[key] = os.clock() + Config.FlingCooldown
                                    end)
                                end
                                flingBurstUntil = math.max(flingBurstUntil, activeTouchBurst[key])
                            end
                        end
                    end
                end

                if modeOk and now < flingBurstUntil then
                    local vel = hrp.AssemblyLinearVelocity
                    hrp.AssemblyLinearVelocity = Vector3.new(0, Config.TouchFlingPower, 0)

                    RunService.RenderStepped:Wait()
                    if not running then break end
                    if hrp.Parent then
                        hrp.AssemblyLinearVelocity = vel
                    end

                    RunService.Stepped:Wait()
                    if not running then break end
                    if hrp.Parent then
                        hrp.AssemblyLinearVelocity = vel + Vector3.new(0, movel, 0)
                        movel = -movel
                    end
                end
            end
        end
    end
end))

trackConn(RunService.Heartbeat:Connect(function(dt)
    avgDt = avgDt * 0.85 + math.min(dt, 0.25) * 0.15
    if not isAlive() or not supaActive then
        return
    end

    local now = os.clock()
    local elapsed = now - lastTrigger
    local flingAt = getFlingStartDelay()
    local flingEnd = flingAt + 0.32 + getLowFpsBonus()
    local allowFloaterFling = isFloaterMode() and Config.TouchFling and Config.FlingAutoStepIn
    local minFlingEnd = allowFloaterFling and (flingEnd + 0.04) or 0
    local windowEnd = math.max(Config.Delay + Config.StickDuration, Config.LookUpTime + Config.LookDuration + 0.05, minFlingEnd)

    if flingDoneThisRun or elapsed >= windowEnd then
        unbindStickRender()
        supaActive = false
        activeTargetRoot = nil
        local char = localPlayer.Character
        if char then
            if Config.StopSlideAtEnd and not isLegitMode() then
                stopDashSlide(char:FindFirstChild("HumanoidRootPart"))
            end
            local hum = char:FindFirstChildOfClass("Humanoid")
            if hum then
                hum.AutoRotate = true
            end
        end
        return
    end

    if isLegitMode() then
        return
    end

    if not Config.Enabled or not Config.StickEnabled then
        return
    end

    local stickStart = (Config.StickTiming == "From Start") and 0 or Config.Delay
    if elapsed < stickStart then
        return
    end

    local char = localPlayer.Character
    local hrp = char and char:FindFirstChild("HumanoidRootPart")
    local hum = char and char:FindFirstChildOfClass("Humanoid")
    if not hrp or not hum or isRagdolled(char) then
        return
    end

    local tgt = (activeTargetRoot and activeTargetRoot.Parent) and activeTargetRoot or getClosestTargetRoot(Config.AimRange)
    if not tgt then
        return
    end
    activeTargetRoot = tgt

    local tgtHum = tgt.Parent and tgt.Parent:FindFirstChildOfClass("Humanoid")
    if tgtHum and tgtHum.Health <= 0 then
        return
    end

    if allowFloaterFling and tgt.AssemblyLinearVelocity.Y >= Config.FlingTargetVelY and elapsed >= flingAt then
        flingDoneThisRun = true
        flingBurstUntil = 0
        return
    end

    hum.AutoRotate = false
    local inFlingStepIn = allowFloaterFling and elapsed >= flingAt and elapsed < flingEnd

    if inFlingStepIn then
        if not dashClearedForFling then
            dashClearedForFling = true
            stopDashSlide(hrp)
        end
        hrp.CFrame = CFrame.new(tgt.Position - Vector3.new(0, 1.0, 0)) * hrp.CFrame.Rotation
    else
        local stickPos = getStickPosition(hrp.Position, tgt)
        if Config.StickMode == "Smooth" then
            local delta = stickPos - hrp.Position
            local dist = delta.Magnitude
            if dist > 0.05 then
                local step = math.min(dist, Config.StickSmoothSpeed * dt)
                hrp.CFrame = CFrame.new(hrp.Position + delta.Unit * step) * hrp.CFrame.Rotation
            end
        else
            hrp.CFrame = CFrame.new(stickPos) * hrp.CFrame.Rotation
        end
    end

    if Config.StickFaceTarget then
        turnYawPreservingPitch(hrp, tgt.Position)
    end
    if Config.CameraLock and Workspace.CurrentCamera then
        turnYawPreservingPitch(Workspace.CurrentCamera, tgt.Position)
    end
end))

if localPlayer.Character then
    SupaStickHub.TasksController.Insert(task.spawn(hookCharacter, localPlayer.Character))
end
trackConn(localPlayer.CharacterAdded:Connect(function(c)
    if not running then return end
    supaActive = false
    activeTargetRoot = nil
    flingBurstUntil = 0
    flingDoneThisRun = false
    dashClearedForFling = false
    targetFlingCooldown = {}
    activeTouchBurst = {}
    hookCharacter(c)
end))

-- Cập nhật Status & Cooldown lên UI
SupaStickHub.TasksController.Insert(task.spawn(function()
    local lastTitle, lastDesc = "", ""
    while isAlive() and Window and not Window.Destroyed do
        local newTitle
        if Config.Enabled then
            newTitle = supaActive and "Status: ACTIVE" or "Status: READY"
        else
            newTitle = "Status: OFF"
        end

        local cdStr
        if Config.CooldownEnabled and Config.CooldownTime > 0 then
            local elapsed = os.clock() - lastTrigger
            local rem = math.max(0, Config.CooldownTime - elapsed)
            if rem > 0 then
                cdStr = string.format("Cooldown: %.1fs / %.1fs", rem, Config.CooldownTime)
            else
                cdStr = "Cooldown: Ready"
            end
        else
            cdStr = "Cooldown: No Cooldown"
        end
        local newDesc = "Mode: " .. tostring(Config.TechMode) .. " | " .. cdStr

        if newTitle ~= lastTitle then
            lastTitle = newTitle
            pcall(function() StatusParagraph:SetTitle(newTitle) end)
        end
        if newDesc ~= lastDesc then
            lastDesc = newDesc
            pcall(function() StatusParagraph:SetDesc(newDesc) end)
        end

        task.wait(0.35)
    end
end))

local function shutdownScript(destroyWindow)
    if cleanedUp then return end
    cleanedUp = true
    running = false
    if env.__SupaStickSession == SESSION_ID then
        env.__SupaStickSession = nil
    end

    forceCancelDash()
    clearTouchConns()
    if animConn then
        pcall(function() animConn:Disconnect() end)
        animConn = nil
    end
    for _, c in ipairs(conns) do
        pcall(function() c:Disconnect() end)
    end
    table.clear(conns)

    local hubRef = env.SupaStickHub
    if type(hubRef) == "table" then
        if hubRef.ConnectionController and hubRef.ConnectionController.Connections then
            for i, v in next, hubRef.ConnectionController.Connections do
                pcall(function() v:Disconnect() end)
                hubRef.ConnectionController.Connections[i] = nil
            end
        end
        if hubRef.TasksController and hubRef.TasksController.Tasks then
            for i, v in next, hubRef.TasksController.Tasks do
                pcall(function() task.cancel(v) end)
                hubRef.TasksController.Tasks[i] = nil
            end
        end
    end

    if destroyWindow then
        if Window and not Window.Destroyed then
            pcall(function() Window:Destroy() end)
        end
        for _, gui in ipairs(trackedGuis) do
            pcall(function()
                if gui and gui.Parent then
                    gui:Destroy()
                end
            end)
        end
    end
    table.clear(trackedGuis)

    if env.__SupaStickSession == nil then
        env.SupaStickHub = nil
        env.__SupaStickGuis = nil
    end
end

Window:OnDestroy(function()
    shutdownScript(false)
end)

env.__SupaStickCleanup = function()
    shutdownScript(true)
end

return Window
