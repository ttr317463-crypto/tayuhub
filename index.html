<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>Loader | Loadstring</title>
<style>
  :root { --bg:#1a1e30; --fg:#fff; --muted:#d1d1d1; --pane:#121626; --pane2:#0f1322; --kw:#569cd6; --str:#ce9178; }
  * { box-sizing:border-box; }
  body { margin:0; font-family:Roboto,Arial,sans-serif; background:var(--bg); color:var(--fg); display:flex; align-items:center; justify-content:center; min-height:100vh; }
  .container { text-align:center; padding:20px; width:min(900px,92vw); }
  .brand-text { font-size:18px; font-weight:600; margin-bottom:16px; }
  .editor { position:relative; text-align:left; border-radius:10px; background:linear-gradient(180deg,var(--pane),var(--pane2)); padding:14px 44px 14px 14px; overflow:auto; box-shadow:inset 0 0 0 1px rgba(255,255,255,.06); }
  pre { margin:0; white-space:pre; overflow:auto; }
  code { font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace; font-size:14px; line-height:1.5; }
  .kw { color:var(--kw); font-weight:600; }
  .str { color:var(--str); }
  .copy { position:absolute; top:8px; right:8px; border:0; border-radius:8px; background:#2a3150; color:#fff; padding:6px 10px; font-size:12px; cursor:pointer; }
  .copy:active { transform:scale(.97); }
  .hint { font-size:12px; color:var(--muted); margin-top:10px; }
</style>
</head>
<body>
<div class="container">
  <div class="brand-text">📜 Loadstring</div>
  <div class="editor">
    <button class="copy" id="copyBtn">Copy</button>
    <pre><code id="code"></code></pre>
  </div>
  <div class="hint">Contents can not be displayed on browser</div>
</div>

<script>
  var PAGE_URL = location.href.split("#")[0];
  var luaSource = 'loadstring(game:HttpGet("' + PAGE_URL + '"))()\n';
  function escapeHTML(e){return e.replace(/[&<>]/g,function(c){return {"&":"&amp;","<":"&lt;",">":"&gt;"}[c];});}
  function highlightLua(src){
    var t = escapeHTML(src), reKw = /\b(loadstring|game|HttpGet)\b/g;
    return t.replace(/"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/g,'<span class="str">$&</span>').replace(reKw,'<span class="kw">$1</span>');
  }
  document.getElementById("code").innerHTML = highlightLua(luaSource);
  document.getElementById("copyBtn").addEventListener("click", function(){
    var btn = this, done = function(){ btn.textContent = "Copied!"; setTimeout(function(){ btn.textContent = "Copy"; }, 900); };
    if (navigator.clipboard && navigator.clipboard.writeText) { navigator.clipboard.writeText(luaSource).then(done, function(){ fallback(done); }); }
    else { fallback(done); }
    function fallback(cb){ var ta=document.createElement("textarea"); ta.value=luaSource; document.body.appendChild(ta); ta.select(); try{document.execCommand("copy");cb();}catch(e){} ta.remove(); }
  });
</script>

<!--[
--[[
pcall(function()
    if setthreadidentity then
        setthreadidentity(8)
    end
end)
local P = game:GetService("Players")
local C = P.LocalPlayer
if not game:IsLoaded() then
    game.Loaded:Wait()
end
local P = {
    SelectedPetData = nil,
    AllAnimalsCache = nil,
    ListNeedsRedraw = true,
    MobileScaleObjects = {},
    RefreshMobileScale = nil,
}
do
    local C = { AUTO_STEAL = false, RADIUS = 12 }
    local r = {
        {
            min = Vector3.new(-337.448303, -3.898971, -122.397758),
            max = Vector3.new(-328.004578, -3.898971, 242.625626),
        },
        {
            min = Vector3.new(-327.25766, -3.899109, -122.228622),
            max = Vector3.new(-320.600891, -3.899109, 242.612259),
        },
        {
            min = Vector3.new(-319.783386, -3.89897, -122.227089),
            max = Vector3.new(-312.908325, -3.89897, 242.585617),
        },
        {
            min = Vector3.new(-312.445648, -3.899108, -122.389832),
            max = Vector3.new(-305.489899, -3.899108, 242.456818),
        },
        {
            min = Vector3.new(-305.037048, -3.89897, -122.230743),
            max = Vector3.new(-293.957489, -3.89897, 242.606873),
        },
        {
            min = Vector3.new(-491.448608, -3.898972, -122.253258),
            max = Vector3.new(-481.811737, -3.898972, 242.615005),
        },
        {
            min = Vector3.new(-498.971069, -3.89897, -122.382767),
            max = Vector3.new(-491.74884, -3.89897, 242.612061),
        },
        {
            min = Vector3.new(-506.436737, -3.898972, -122.411476),
            max = Vector3.new(-499.318542, -3.898972, 242.615982),
        },
        {
            min = Vector3.new(-513.783569, -3.898972, -122.223297),
            max = Vector3.new(-506.801849, -3.898972, 242.62709),
        },
        {
            min = Vector3.new(-525.236938, -3.898972, -122.409813),
            max = Vector3.new(-514.265015, -3.898972, 242.608932),
        },
    }
    local R = game:GetService("Players")
    local d = game:GetService("RunService")
    local n = R.LocalPlayer
    do
        local R
        local function f()
            n.DevEnableMouseLock = true
            n.DevCameraOcclusionMode = Enum.DevCameraOcclusionMode.Invisicam
            if R then
                R:Disconnect()
            end
            R = d.RenderStepped:Connect(function()
                local R = workspace.CurrentCamera
                if R and R.CameraSubject and R.CameraType == Enum.CameraType.Custom then
                    R.CFrame = R.CFrame
                end
            end)
        end
        f()
        n.CharacterAdded:Connect(function()
            task.wait(0.5)
            f()
        end)
    end
    local R = {}
    local d = {}
    local f = 0
    function _G.getSafePollRate()
        if os.clock() < f then
            return 0.27
        end
        return 0.1
    end
    function _G.triggerSafePollBoost()
        f = os.clock() + 3
    end
    local f = {}
    local function J()
        local a = n.Character
        return a and a:FindFirstChild("HumanoidRootPart")
    end
    local function n(a)
        for e, x in ipairs(r) do
            if
                a.X >= math.min(x.min.X, x.max.X)
                and a.X <= math.max(x.min.X, x.max.X)
                and a.Z >= math.min(x.min.Z, x.max.Z)
                and a.Z <= math.max(x.min.Z, x.max.Z)
            then
                return e
            end
        end
    end
    local function r(a)
        local e = a.Parent
        if not e then
            return
        end
        if e:IsA("Attachment") and e.Parent then
            e = e.Parent
        end
        if e:IsA("BasePart") then
            return e.Position
        elseif e:IsA("Model") then
            return e:GetPivot().Position
        end
    end
    local function a(e)
        if not P then
            return false
        end
        local x = P.SelectedPetData
        if not x then
            return false
        end
        local Q = e:FindFirstAncestorOfClass("Model")
        if not Q then
            return false
        end
        if x.plot then
            local V = e:FindFirstAncestor(x.plot)
            if not V then
                return false
            end
        end
        if x.slot then
            local V = e:FindFirstAncestor(x.slot)
            if V then
                return true
            end
            if Q.Name == x.slot then
                return true
            end
            if Q.Parent and Q.Parent.Name == x.slot then
                return true
            end
        end
        if x.name then
            local e = string.lower(x.name)
            local x = Q
            while x do
                if x.Name and string.lower(x.Name) == e then
                    return true
                end
                x = x.Parent
            end
        end
        return false
    end
    local function e(x, Q)
        if not x or not x.Parent then
            return false
        end
        if not x.Enabled then
            return false
        end
        local V = r(x)
        if not V then
            return false
        end
        local r = x:FindFirstAncestorOfClass("Model")
        if r then
            local r = workspace:FindFirstChild("Plots")
            if r then
                local i = x:FindFirstAncestorWhichIsA("Model")
                while i and i.Parent ~= r do
                    i = i.Parent
                end
                if i then
                    local r = i:FindFirstChild("PlotSign")
                    if r then
                        local i = r:FindFirstChildWhichIsA("SurfaceGui", true)
                        local r = i and i:FindFirstChildWhichIsA("TextLabel", true)
                        if r then
                            local i = r.Text:lower()
                            if
                                i:find(game.Players.LocalPlayer.Name:lower(), 1, true)
                                or i:find(game.Players.LocalPlayer.DisplayName:lower(), 1, true)
                            then
                                return false
                            end
                        end
                    end
                end
            end
        end
        if _G.NEAREST_INSTANT_MODE == true then
            local r = n(Q)
            local i = n(V)
            if not r or r ~= i then
                return false
            end
        end
        if _G.NEAREST_INSTANT_MODE ~= true then
            if not a(x) then
                return false
            end
        end
        local r = typeof(x.MaxActivationDistance) == "number"
                and x.MaxActivationDistance > 0
                and x.MaxActivationDistance
            or C.RADIUS
        local n = math.min(C.RADIUS, r)
        return (V - Q).Magnitude <= n
    end
    local function r(n, a)
        local x = os.clock()
        local Q = d[n]
        if Q and x - Q < a then
            return false
        end
        d[n] = x
        return true
    end
    local function n(a, x, Q)
        if not a or not a.Parent then
            return
        end
        if not a.Enabled then
            return
        end
        if not r(a, Q) then
            return
        end
        for r = 1, x do
            pcall(function()
                fireproximityprompt(a, 0)
            end)
        end
    end
    local function r(a)
        if R[a] then
            return
        end
        R[a] = true
        local function x()
            local Q = J()
            if not Q then
                return
            end
            local V = Q.Position
            if e(a, V) then
                C.AUTO_STEAL = true
                local Q = os.clock()
                local V = f[a]
                if not V or Q - V >= 0.08 then
                    f[a] = Q
                    n(a, 25, 0)
                end
            end
        end
        task.defer(function()
            x()
        end)
        pcall(function()
            a:GetPropertyChangedSignal("Enabled"):Connect(function()
                if a.Enabled then
                    x()
                end
            end)
        end)
        a.AncestryChanged:Connect(function()
            if not a:IsDescendantOf(workspace) then
                R[a] = nil
                d[a] = nil
                f[a] = nil
            end
        end)
    end
    local function d()
        local f = workspace:FindFirstChild("Plots")
        if not f then
            return
        end
        for a, a in ipairs(f:GetChildren()) do
            local f = a:FindFirstChild("AnimalPodiums")
            if f then
                for a, a in ipairs(f:GetDescendants()) do
                    if a:IsA("ProximityPrompt") then
                        r(a)
                    end
                end
            end
        end
    end
    d()
    workspace.DescendantAdded:Connect(function(d)
        if d:IsA("ProximityPrompt") and d:FindFirstAncestor("AnimalPodiums") then
            r(d)
        end
    end)
    task.spawn(function()
        while task.wait(_G.getSafePollRate()) do
            local r = J()
            if not r then
                C.AUTO_STEAL = false
                continue
            end
            local d = r.Position
            local r = false
            for f in pairs(R) do
                if e(f, d) then
                    r = true
                    if C.AUTO_STEAL then
                        n(f, 3, 0.12)
                    end
                end
            end
            C.AUTO_STEAL = r
        end
    end)
end
local C = {
    Players = game:GetService("Players"),
    RunService = game:GetService("RunService"),
    UserInputService = game:GetService("UserInputService"),
    ReplicatedStorage = game:GetService("ReplicatedStorage"),
    TweenService = game:GetService("TweenService"),
    HttpService = game:GetService("HttpService"),
    Workspace = game:GetService("Workspace"),
    Lighting = game:GetService("Lighting"),
    GuiService = game:GetService("GuiService"),
    TeleportService = game:GetService("TeleportService"),
}
local r = C.Players
local R = C.RunService
local d = C.UserInputService
local n = C.ReplicatedStorage
local f = C.TweenService
local J = C.HttpService
local a = C.Workspace
local e = C.Lighting
local e = C.GuiService
local e = C.TeleportService
local C = r.LocalPlayer
local x = C:WaitForChild("PlayerGui")
local Q
Q = setmetatable({}, {
    __index = function(V, V)
        local i = n.Packages.Net
        local O, U
        if V:sub(1, 3) == "RE/" then
            O = "RE/"
            U = V:sub(4)
        elseif V:sub(1, 3) == "RF/" then
            O = "RF/"
            U = V:sub(4)
        else
            return nil
        end
        local O
        for U, y in i:GetChildren() do
            if y.Name == V then
                O = i:GetChildren()[U + 1]
                break
            end
        end
        if O and not rawget(Q, V) then
            rawset(Q, V, O)
        end
        return rawget(Q, V)
    end,
})
local V = {}
function V:LarpNet(V)
    return Q[V]
end
local Q = a.CurrentCamera
local V = C:GetMouse()
local function V()
    return d.TouchEnabled and not d.KeyboardEnabled and not d.MouseEnabled
end
local d = V()
local V = {
    Positions = {
        AutoSteal = { X = 0.02, Y = 0.35, OffsetX = 0, OffsetY = 0 },
        TargetControls = { X = 0.26, Y = 0.35, OffsetX = 0, OffsetY = 0 },
    },
    MenuKey = "LeftControl",
    MobileGuiScale = 0.5,
    StealNearest = true,
    StealHighest = false,
    StealPriority = false,
    DefaultToNearest = true,
    DefaultToHighest = false,
    DefaultToPriority = false,
    UILocked = false,
    HideAutoSteal = false,
    CompactAutoSteal = false,
    InstantSteal = true,
    PriorityList = {
        "Strawberry Elephant",
        "Meowl",
        "Skibidi Toilet",
        "Headless Horseman",
        "Dragon Gingerini",
        "Dragon Cannelloni",
        "Ketupat Bros",
        "Hydra Dragon Cannelloni",
        "La Supreme Combinasion",
        "Love Love Bear",
        "Ginger Gerat",
        "Cerberus",
        "Capitano Moby",
        "La Casa Boo",
        "Burguro and Fryuro",
        "Spooky and Pumpky",
        "Cooki and Milki",
        "Rosey and Teddy",
        "Popcuru and Fizzuru",
        "Reinito Sleighito",
        "Fragrama and Chocrama",
        "Garama and Madundung",
        "Ketchuru and Musturu",
        "La Secret Combinasion",
        "Tralaledon",
        "Tictac Sahur",
        "Ketupat Kepat",
        "Tang Tang Keletang",
        "Orcaledon",
        "La Ginger Sekolah",
        "Los Spaghettis",
        "Lavadorito Spinito",
        "Swaggy Bros",
        "La Taco Combinasion",
        "Los Primos",
        "Chillin Chili",
        "Tuff Toucan",
        "W or L",
        "Chillin Chili",
        "Chipso and Queso",
    },
}
function DeepCopy(i)
    if type(i) ~= "table" then
        return i
    end
    local O = {}
    for U, y in pairs(i) do
        O[U] = DeepCopy(y)
    end
    return O
end
function MergeDefaults(i, O)
    for U, y in pairs(O) do
        if type(y) == "table" then
            if type(i[U]) ~= "table" then
                i[U] = DeepCopy(y)
            else
                MergeDefaults(i[U], y)
            end
        elseif i[U] == nil then
            i[U] = y
        end
    end
end
local i = DeepCopy(V)
function NormalizeKeyName(O, U)
    if type(O) ~= "string" or O == "" then
        return U
    end
    local y = {
        ALT = "LeftAlt",
        LALT = "LeftAlt",
        RALT = "RightAlt",
        CTRL = "LeftControl",
        CONTROL = "LeftControl",
        LCTRL = "LeftControl",
        RCTRL = "RightControl",
        SHIFT = "LeftShift",
        LSHIFT = "LeftShift",
        RSHIFT = "RightShift",
        WIN = "LeftSuper",
        CMD = "LeftSuper",
        META = "LeftSuper",
    }
    local K = string.upper(O)
    local q = y[K] or O
    return Enum.KeyCode[q] and q or O
end
function PrettyKeyName(O)
    local U = {
        LeftAlt = "ALT",
        RightAlt = "RALT",
        LeftControl = "CTRL",
        RightControl = "RCTRL",
        LeftShift = "SHIFT",
        RightShift = "RSHIFT",
        LeftSuper = "WIN",
        RightSuper = "RWIN",
    }
    return U[O] or tostring(O or "")
end
if isfile and isfile("SlicedzHub.json") then
    pcall(function()
        local O = readfile("SlicedzHub.json")
        if not O or O == "" then
            return
        end
        local U = J:JSONDecode(O)
        if type(U) ~= "table" then
            return
        end
        local O = nil
        if type(U.PriorityList) == "table" then
            O = DeepCopy(U.PriorityList)
        end
        MergeDefaults(U, V)
        if O ~= nil then
            U.PriorityList = O
        end
        i = U
    end)
end
if i.Positions then
    i.Positions.Settings = { X = 0.5, Y = 0.5, OffsetX = 0, OffsetY = 0 }
end
function EnsureSavedKeybinds()
    i.SavedKeybinds = i.SavedKeybinds or {}
    i.SavedKeybinds.MenuKey =
        NormalizeKeyName(i.SavedKeybinds.MenuKey or i.MenuKey, V.MenuKey or "LeftControl")
end
function ApplySavedKeybindsToConfig()
    EnsureSavedKeybinds()
    i.MenuKey = i.SavedKeybinds.MenuKey
end
function NormalizeAllKeybinds()
    EnsureSavedKeybinds()
    ApplySavedKeybindsToConfig()
end
NormalizeAllKeybinds()
local function U()
    if writefile then
        pcall(function()
            NormalizeAllKeybinds()
            local y = DeepCopy(i)
            y.MenuKey = i.SavedKeybinds.MenuKey
            writefile("SlicedzHub.json", J:JSONEncode(y))
        end)
    end
end
if _needMigrationSave then
    U()
end
local function q()
    local c = C:WaitForChild("PlayerScripts")
    local z = require(c:WaitForChild("PlayerModule"))
    return z:GetControls()
end
local c = q()
local function c()
    local z = pcall(function()
        game:Shutdown()
    end)
    if z then
        return
    end
    pcall(function()
        C:Kick("")
    end)
end

-- ============================================================
-- [紫テーマ] カラーテーブル W
-- ============================================================
local W = {
    Background = Color3.fromRGB(10, 10, 12),
    Surface = Color3.fromRGB(22, 22, 26),
    SurfaceHighlight = Color3.fromRGB(22, 22, 26),
    Accent1 = Color3.fromRGB(120, 120, 140),
    Accent2 = Color3.fromRGB(40, 40, 50),
    TextPrimary = Color3.fromRGB(240, 240, 245),
    TextSecondary = Color3.fromRGB(150, 150, 160),
    Success = Color3.fromRGB(90, 90, 100),
    Error = Color3.fromRGB(120, 120, 140),
}

-- ============================================================
-- [追加] 3つ目スクリプトのUIヘルパー関数
-- （名前衝突を避けるため _H プレフィックスを付与）
-- ============================================================

local function F(E, m)
    local A = x:FindFirstChild("lMWjwEoSnCPj")
    if A then
        A:Destroy()
    end
    local A = Instance.new("ScreenGui", x)
    A.Name = "lMWjwEoSnCPj"
    A.ResetOnSpawn = false
    local H = Instance.new("Frame", A)
    H.Size = UDim2.new(0, 290, 0, 54)
    H.Position = UDim2.new(0.5, -145.0, 0, 80)
    H.BackgroundColor3 = Color3.fromRGB(6, 6, 12)
    H.BackgroundTransparency = 1
    H.BorderSizePixel = 0
    Instance.new("UICorner", H).CornerRadius = UDim.new(0, 9)
    local _ = Instance.new("UIStroke", H)
    _.Thickness = 1
    _.Color = W.Accent2
    _.Transparency = 1
    local Z = Instance.new("Frame", H)
    Z.Size = UDim2.new(0, 3, 1, -12.0)
    Z.Position = UDim2.new(0, 5, 0, 6)
    Z.BackgroundColor3 = W.Accent1
    Z.BorderSizePixel = 0
    Z.BackgroundTransparency = 1
    Instance.new("UICorner", Z).CornerRadius = UDim.new(1, 0)
    local k = Instance.new("TextLabel", H)
    k.Size = UDim2.new(1, -22.0, 0, 18)
    k.Position = UDim2.new(0, 16, 0, 7)
    k.BackgroundTransparency = 1
    k.Text = E:upper()
    k.Font = Enum.Font.GothamBlack
    k.TextSize = 11
    k.TextColor3 = W.Accent1
    k.TextXAlignment = Enum.TextXAlignment.Left
    k.TextTransparency = 1
    local E = Instance.new("TextLabel", H)
    E.Size = UDim2.new(1, -22.0, 0, 15)
    E.Position = UDim2.new(0, 16, 0, 27)
    E.BackgroundTransparency = 1
    E.Text = m or ""
    E.Font = Enum.Font.GothamMedium
    E.TextSize = 10
    E.TextColor3 = W.TextSecondary
    E.TextXAlignment = Enum.TextXAlignment.Left
    E.TextTransparency = 1
    local m = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
    f:Create(H, m, { BackgroundTransparency = 0.08 }):Play()
    f:Create(_, m, { Transparency = 0.3 }):Play()
    f:Create(Z, m, { BackgroundTransparency = 0 }):Play()
    f:Create(k, m, { TextTransparency = 0 }):Play()
    f:Create(E, m, { TextTransparency = 0 }):Play()
    task.delay(2, function()
        if not A.Parent then
            return
        end
        local m = TweenInfo.new(0.2, Enum.EasingStyle.Quad, Enum.EasingDirection.In)
        f:Create(H, m, { BackgroundTransparency = 1 }):Play()
        f:Create(_, m, { Transparency = 1 }):Play()
        f:Create(Z, m, { BackgroundTransparency = 1 }):Play()
        f:Create(k, m, { TextTransparency = 1 }):Play()
        local H = f:Create(E, m, { TextTransparency = 1 })
        H:Play()
        H.Completed:Wait()
        if A.Parent then
            A:Destroy()
        end
    end)
end
local function z(I, p)
    local l, G = pcall(function()
        if type(I) ~= "string" or I == "" then
            return p
        end
        local b = Enum.KeyCode[I]
        if b then
            return b
        end
        if #I == 1 then
            local CG = string.upper(I)
            b = Enum.KeyCode[CG]
            if b then
                return b
            end
        end
        return p
    end)
    return l and G or p
end
local I = 0
local X = {}
local function t()
    for v = #X, 1, -1.0 do
        X[v] = nil
    end
    for v, M in ipairs(i.PriorityList or {}) do
        X[v] = M
    end
end
local function v()
    i.PriorityList = {}
    for M, w in ipairs(X) do
        i.PriorityList[M] = w
    end
end
t()
local function M(w)
    if not w then
        return nil
    end
    local b = a:FindFirstChild("Plots") and a.Plots:FindFirstChild(w.plot)
    if b then
        local D = b:FindFirstChild("AnimalPodiums")
        if D then
            local b = D:FindFirstChild(w.slot)
            if b then
                local w = b:FindFirstChild("Base")
                if w then
                    local b = w:FindFirstChild("Spawn")
                    if b then
                        return b
                    end
                    return w:FindFirstChildWhichIsA("BasePart") or w
                end
            end
        end
    end
    return nil
end
-- ★ iPad / iPhone 自動判定
local function getAutoMobileScale()
    local cam = workspace.CurrentCamera
    local vp = cam and cam.ViewportSize or Vector2.new(390, 760)
    local minSide = math.min(vp.X, vp.Y)
    if minSide >= 600 then
        return 0.75        -- iPad (タブレット)
    else
        return math.clamp(tonumber(i.MobileGuiScale) or 0.5, 0, 1)  -- iPhone (スマホ)
    end
end

local function w(b)
    if not b then
        return
    end
    if not d then
        return
    end
    local D = b:FindFirstChildOfClass("UIScale")
    if D then
        D:Destroy()
    end
    local D = Instance.new("UIScale")
    D.Parent = b
    P.MobileScaleObjects[b] = D
    if P.RefreshMobileScale then
        P.RefreshMobileScale()
    else
        D.Scale = getAutoMobileScale()  -- ★ 自動判定を使う
    end
end
P.RefreshMobileScale = function()
    local b = getAutoMobileScale()  -- ★ 自動判定を使う
    for D, F in pairs(P.MobileScaleObjects) do
        if D and D.Parent and F and F.Parent == D then
            F.Scale = b
        else
            P.MobileScaleObjects[D] = nil
        end
    end
end

-- ★ 画面サイズ変更時に自動再適用
task.spawn(function()
    local cam = workspace.CurrentCamera
    if cam then
        cam:GetPropertyChangedSignal("ViewportSize"):Connect(function()
            if P.RefreshMobileScale then
                pcall(P.RefreshMobileScale)
            end
        end)
    end
end)
local j = game:GetService("UserInputService")
local function D(F, E, m)
    local A, H, _, Z
    F.InputBegan:Connect(function(k)
        if i.UILocked then
            return
        end
        if
            k.UserInputType == Enum.UserInputType.MouseButton1
            or k.UserInputType == Enum.UserInputType.Touch
        then
            A = true
            _ = k.Position
            Z = E.Position
            k.Changed:Connect(function()
                if k.UserInputState == Enum.UserInputState.End then
                    A = false
                    if m then
                        i.Positions[m] = {
                            X = E.Position.X.Scale,
                            Y = E.Position.Y.Scale,
                            OffsetX = E.Position.X.Offset,
                            OffsetY = E.Position.Y.Offset,
                        }
                        U()
                    end
                end
            end)
        end
    end)
    F.InputChanged:Connect(function(F)
        if
            F.UserInputType == Enum.UserInputType.MouseMovement
            or F.UserInputType == Enum.UserInputType.Touch
        then
            H = F
        end
    end)
    j.InputChanged:Connect(function(F)
        if F == H and A then
            local m = F.Position - _
            E.Position = UDim2.new(Z.X.Scale, Z.X.Offset + m.X, Z.Y.Scale, Z.Y.Offset + m.Y)
        end
    end)
end
task.spawn(function()
    local S = n:WaitForChild("Packages")
    local CG = n:WaitForChild("Datas")
    local rG = n:WaitForChild("Shared")
    local rG = n:WaitForChild("Utils")
    local rG = require(S:WaitForChild("Synchronizer"))
    local function S(dG)
        if not dG then
            return false
        end
        if typeof(dG) == "Instance" then
            return dG == C
        end
        if type(dG) == "string" then
            return dG == C.Name
        end
        return false
    end
    local function dG(nG)
        local fG, JG = pcall(function()
            local aG = getthreadidentity and getthreadidentity() or nil
            if setthreadidentity then
                setthreadidentity(8)
            end
            local eG = rG:GetTableFromChannel(nG)
            if aG and setthreadidentity then
                pcall(setthreadidentity, aG)
            end
            return eG
        end)
        if fG and type(JG) == "table" then
            return JG
        end
        return nil
    end
    local rG = require(CG:WaitForChild("Animals"))
    local nG = require(CG:WaitForChild("Mutations"))
    local fG = require(CG:WaitForChild("Traits"))
    local CG = {
        "",
        "K",
        "M",
        "B",
        "T",
        "Qa",
        "Qi",
        "Sx",
        "Sp",
        "Oc",
        "No",
        "Dc",
        "Ud",
        "Dd",
        "Td",
        "Qad",
        "Qid",
        "Sxd",
        "Spd",
        "Ocd",
        "Nod",
        "Vg",
        "Uvg",
        "Dvg",
        "Tvg",
    }
    local function JG(aG, eG)
        eG = eG or 1
        local xG = math.abs(aG)
        local QG = math.max(1, xG)
        local xG = math.floor(math.log(QG, 1000))
        local QG = CG[xG + 1] or "e+" .. xG
        local CG = aG * (10 ^ eG / 1000 ^ xG)
        local aG = math.floor(CG) / 10 ^ eG
        return (("%." .. eG .. "f"):format(aG)):gsub("%.?0+$", "") .. QG
    end
    local function CG(aG, eG, xG)
        local QG = rG[aG]
        if not QG then
            return 0
        end
        local aG = QG.Generation or QG.Price * 0.1
        local QG = 1
        if eG and eG ~= "None" then
            local VG = nG[eG]
            if VG and VG.Modifier then
                QG = QG + VG.Modifier
            end
        end
        local nG = false
        if type(xG) == "table" then
            for eG, eG in ipairs(xG) do
                if eG == "Sleepy" then
                    nG = true
                else
                    local xG = fG[eG]
                    if xG and xG.MultiplierModifier then
                        QG = QG + xG.MultiplierModifier
                    end
                end
            end
        end
        local fG = math.round(aG * QG)
        if nG then
            fG = math.round(fG * 0.5)
        end
        return fG
    end
    local nG = true
    if i.DefaultToPriority and i.DefaultToHighest then
        i.DefaultToHighest = false
    end
    if i.DefaultToPriority and i.DefaultToNearest then
        i.DefaultToNearest = false
    end
    -- [修正] Highest と Nearest が両方 true の場合、Nearest を優先
    if i.DefaultToHighest and i.DefaultToNearest then
        i.DefaultToHighest = false
    end
    -- [修正] 全部 false の場合、Nearest をデフォルトにする
    if not i.DefaultToPriority and not i.DefaultToHighest and not i.DefaultToNearest then
        i.DefaultToNearest = true
    end
    local fG = false
    local aG = false
    local eG = false
    if i.DefaultToNearest then
        fG = true
        i.StealNearest = true
        i.StealHighest = false
        i.StealPriority = false
    elseif i.DefaultToHighest then
        aG = true
        i.StealHighest = true
        i.StealNearest = false
        i.StealPriority = false
    elseif i.DefaultToPriority then
        eG = true
        i.StealPriority = true
        i.StealNearest = false
        i.StealHighest = false
    else        fG = i.StealNearest
        aG = i.StealHighest
        eG = i.StealPriority
        if i.InstantSteal == nil then
            i.InstantSteal = false
        end
    end
    local xG = i.InstantSteal == true
    _G.NEAREST_INSTANT_MODE = (i.StealNearest == true and i.InstantSteal == true)
    local QG = false
    local VG = false
    local iG = 1
    local OG = nil
    local UG = nil
    local yG = {}
    local function KG()
        nG = fG == true or aG == true or eG == true
    end
    KG()
    local qG = {}
    local cG = {}
    local zG = nil
    local BG = nil
    local oG = {}
    local function YG(TG)
        if not TG or not TG.plot then
            return false
        end
        local IG = a:FindFirstChild("Plots")
        if not IG then
            return false
        end
        local pG = IG:FindFirstChild(TG.plot)
        if not pG then
            return false
        end
        local TG = dG(pG.Name)
        if TG then
            return S(TG.Owner)
        end
        return false
    end
    local function TG(IG)
        if not IG or IG == "None" then
            return ""
        end
        local pG = ""
        if IG == "Cursed" then
            pG = "<font color='rgb(200,0,0)'>Cur</font><font color='rgb(0,0,0)'>sed</font>"
        elseif IG == "Gold" then
            pG = "<font color='rgb(255,215,0)'>Gold</font>"
        elseif IG == "Diamond" then
            pG = "<font color='rgb(0,255,255)'>Diamond</font>"
        elseif IG == "YinYang" then
            pG = "<font color='rgb(255,255,255)'>Yin</font><font color='rgb(0,0,0)'>Yang</font>"
        elseif IG == "Candy" then
            pG = "<font color='rgb(255,105,180)'>Candy</font>"
        elseif IG == "Divine" then
            pG = "<font color='rgb(255,255,255)'>Divine</font>"
        elseif IG == "Rainbow" then
            local jG = {
                "rgb(255,0,0)",
                "rgb(255,127,0)",
                "rgb(255,255,0)",
                "rgb(0,255,0)",
                "rgb(0,0,255)",
                "rgb(75,0,130)",
                "rgb(148,0,211)",
            }
            for lG = 1, #IG do
                pG = pG .. "<font color='" .. jG[(lG - 1) % #jG + 1] .. "'>" .. IG:sub(lG, lG) .. "</font>"
            end
        elseif IG == "Radioactive" then
            pG = "<font color='rgb(132,255,0)'>Radioactive</font>"
        elseif IG == "Galaxy" then
            pG = "<font color='rgb(170,85,255)'>Galaxy</font>"
        else
            pG = IG
        end
        return "<font weight='800'>" .. pG .. " </font>"
    end
    local function IG(pG)
        if pG == "Gold" then
            return Color3.fromRGB(255, 215, 0)
        elseif pG == "Diamond" then
            return Color3.fromRGB(0, 255, 255)
        elseif pG == "Cursed" then
            return Color3.fromRGB(200, 0, 0)
        elseif pG == "YinYang" then
            return Color3.fromRGB(255, 255, 255)
        elseif pG == "Candy" then
            return Color3.fromRGB(255, 105, 180)
        elseif pG == "Divine" then
            return Color3.fromRGB(255, 255, 255)
        elseif pG == "Rainbow" then
            return Color3.fromRGB(148, 0, 211)
        elseif pG == "Radioactive" then
            return Color3.fromRGB(132, 255, 0)
        elseif pG == "Galaxy" then
            return Color3.fromRGB(170, 85, 255)
        end
        return Color3.fromRGB(190, 120, 255)
    end
    local function pG(jG)
        local lG = jG and jG.petName or "Unknown"
        return lG
    end
    local function jG(lG)
        local WG = lG and lG.mutation
        if WG and WG ~= "None" and WG ~= "" then
            return TG(WG), true
        end
        return "", false
    end
    local function TG()
        local lG = {}
        for WG, WG in ipairs(yG) do
            if WG.genValue >= 1 and not YG(WG) then
                table.insert(
                    lG,
                    {
                        petName = WG.name,
                        mpsText = WG.genText,
                        mpsValue = WG.genValue,
                        owner = WG.owner,
                        plot = WG.plot,
                        slot = WG.slot,
                        uid = WG.uid,
                        mutation = WG.mutation,
                        animalData = WG,
                    }
                )
            end
        end
        return lG
    end
    local lG = (gethui and gethui()) or game:GetService("CoreGui")
    local WG = Instance.new("ScreenGui")
    WG.Name = "cJPcVLFpwxgI"
    WG.ResetOnSpawn = false
    WG.Parent = lG
    local XG = Instance.new("Frame")
    local tG = d and 0.6 or 1

    -- ============================================================
    -- [紫テーマ] GG テーブル
    -- ============================================================
    local GG = {
        BG = Color3.fromRGB(10, 10, 12),
        SURF = Color3.fromRGB(22, 22, 26),
        SURF2 = Color3.fromRGB(22, 22, 26),
        TEXT = Color3.fromRGB(240, 240, 245),
        DIM = Color3.fromRGB(150, 150, 160),
        AQUA = Color3.fromRGB(120, 120, 140),
        AQUA2 = Color3.fromRGB(40, 40, 50),
        AQUA_STROKE = Color3.fromRGB(60, 60, 70),
    }
    XG.Size = UDim2.new(0, 230 * tG, 0, 460 * tG)
    XG.Position = UDim2.new(
        i.Positions.AutoSteal.X,
        i.Positions.AutoSteal.OffsetX or 0,
        i.Positions.AutoSteal.Y,
        i.Positions.AutoSteal.OffsetY or 0
    )
    XG.BackgroundColor3 = GG.BG
    XG.BackgroundTransparency = 0
    XG.BorderSizePixel = 0
    XG.ClipsDescendants = true
    XG.Parent = WG
    w(XG)
    Instance.new("UICorner", XG).CornerRadius = UDim.new(0, 14)
    local WG = Instance.new("UIStroke", XG)
    WG.Color = GG.AQUA_STROKE
    WG.Thickness = 1.3
    WG.Transparency = 0.25
    local WG = Instance.new("Frame", XG)
    WG.Size = UDim2.new(1, 0, 0, 44)
    WG.BackgroundTransparency = 1
    D(WG, XG, "AutoSteal")
    local vG = Instance.new("TextLabel", WG)
    vG.Size = UDim2.new(1, -20.0, 0, 26)
    vG.Position = UDim2.new(0, 10, 0, 8)
    vG.BackgroundTransparency = 1
    vG.Text = "STEAL TARGET"
    vG.Font = Enum.Font.GothamBlack
    vG.TextSize = 16
    vG.TextColor3 = GG.TEXT
    vG.TextXAlignment = Enum.TextXAlignment.Center
    local WG = Instance.new("Frame", XG)
    WG.AnchorPoint = Vector2.new(0.5, 0)
    WG.Position = UDim2.new(0.5, 0, 0, 42)
    WG.Size = UDim2.new(0, 90, 0, 2)
    WG.BackgroundColor3 = Color3.fromRGB(200, 160, 255)
    WG.BackgroundTransparency = 0.15
    WG.BorderSizePixel = 0
    local WG = Instance.new("ScrollingFrame", XG)
    WG.Size = UDim2.new(1, -10.0, 0, 360)
    WG.Position = UDim2.new(0, 5, 0, 58)
    WG.BackgroundTransparency = 1
    WG.BorderSizePixel = 0
    WG.ClipsDescendants = true
    WG.ScrollingDirection = Enum.ScrollingDirection.Y
    WG.AutomaticCanvasSize = Enum.AutomaticSize.None
    WG.ScrollBarImageTransparency = 1
    WG.ScrollBarThickness = 0
    WG.CanvasSize = UDim2.new(0, 0, 0, 0)
    local XG = Instance.new("Frame", WG)
    XG.Name = "Holder"
    XG.BackgroundTransparency = 1
    XG.BorderSizePixel = 0
    XG.Position = UDim2.new(0, 0, 0, 0)
    XG.Size = UDim2.new(1, 0, 0, 0)
    XG.ClipsDescendants = false
    local vG = Instance.new("UIListLayout", XG)
    vG.Padding = UDim.new(0, 3)
    vG.SortOrder = Enum.SortOrder.LayoutOrder
    local MG = x:FindFirstChild("bRXgmsaEVfze")
    if MG then
        MG:Destroy()
    end
    local MG = Instance.new("ScreenGui")
    MG.Name = "bRXgmsaEVfze"
    MG.ResetOnSpawn = false
    MG.IgnoreGuiInset = true
    MG.DisplayOrder = 998
    MG.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    MG.Parent = x

    -- ============================================================
    -- [紫テーマ] wG テーブル
    -- ============================================================
    local wG = {
        PANEL = Color3.fromRGB(10, 10, 12),
        PANEL2 = Color3.fromRGB(22, 22, 26),
        TEXT = Color3.fromRGB(240, 240, 245),
        STROKE = Color3.fromRGB(60, 60, 70),
        GLOW = Color3.fromRGB(120, 120, 140),
        TRACK = Color3.fromRGB(22, 22, 26),
        TRACK2 = Color3.fromRGB(22, 22, 26),
        FILL1 = Color3.fromRGB(120, 120, 140),
        FILL2 = Color3.fromRGB(240, 240, 245),
    }
       local bG = Instance.new("Frame", MG)
    bG.Name = "CurrentTargetHUD"
    bG.AnchorPoint = Vector2.new(0.5, 1)
    -- [変更] 1.5倍: 130→195, 36→54
    bG.Size = UDim2.new(0, 195 * tG, 0, 54 * tG)
    -- [変更] 保存された位置を使う（なければデフォルト）
    local savedHUDPos = i.Positions and i.Positions.CurrentTargetHUD
    if savedHUDPos then
        bG.Position = UDim2.new(savedHUDPos.X, savedHUDPos.OffsetX or 0, savedHUDPos.Y, savedHUDPos.OffsetY or 0)
    else
        bG.Position = UDim2.new(0.5, 0, 1, -200.0)
    end
    bG.BackgroundColor3 = wG.PANEL
    bG.BackgroundTransparency = 0.02
    bG.BorderSizePixel = 0
    bG.ZIndex = 70
    Instance.new("UICorner", bG).CornerRadius = UDim.new(0, math.floor(12 * tG))
    local MG = Instance.new("UIStroke", bG)
    MG.Color = wG.STROKE
    MG.Thickness = 1
    MG.Transparency = 0.35
    local MG = Instance.new("UIStroke", bG)
    MG.Color = wG.GLOW
    MG.Thickness = 3
    MG.Transparency = 0.84
    MG.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    local MG = Instance.new("TextLabel", bG)
    MG.Name = "TargetName"
    -- [変更] 高さ 13→20, 位置 3→5
    MG.Size = UDim2.new(1, -12.0, 0, 20 * tG)
    MG.Position = UDim2.fromOffset(6 * tG, 5 * tG)
    MG.BackgroundTransparency = 1
    MG.Font = Enum.Font.GothamBold
    -- [変更] 文字 9→14
    MG.TextSize = 11 * tG
    MG.TextColor3 = wG.TEXT
    MG.TextXAlignment = Enum.TextXAlignment.Center
    MG.TextTruncate = Enum.TextTruncate.AtEnd
    MG.ZIndex = 72
    MG.Text = "No target"
    local DG = Instance.new("Frame", bG)
    DG.Name = "ProgressBg"
    -- [変更] バー高さ 12→18, 位置 18→27
    DG.Size = UDim2.new(1, -12.0 * tG, 0, 18 * tG)
    DG.Position = UDim2.fromOffset(6 * tG, 27 * tG)
    DG.BackgroundColor3 = wG.TRACK
    DG.BorderSizePixel = 0
    DG.ZIndex = 72
    Instance.new("UICorner", DG).CornerRadius = UDim.new(0, math.floor(8 * tG))
    local bG = Instance.new("UIStroke", DG)
    bG.Color = wG.STROKE
    bG.Thickness = 1
    bG.Transparency = 0.55
    local bG = Instance.new("Frame", DG)
    bG.Name = "InnerTrack"
    bG.Size = UDim2.new(1, -2.0, 1, -2.0)
    bG.Position = UDim2.fromOffset(1, 1)
    bG.BackgroundColor3 = wG.TRACK2
    bG.BackgroundTransparency = 0.15
    bG.BorderSizePixel = 0
    bG.ZIndex = 72
    Instance.new("UICorner", bG).CornerRadius = UDim.new(0, math.floor(7 * tG))
    local bG = Instance.new("Frame", DG)
    bG.Name = "ProgressFill"
    bG.Size = UDim2.new(0, 0, 1, 0)
    bG.BackgroundColor3 = wG.FILL1
    bG.BorderSizePixel = 0
    bG.ZIndex = 73
    Instance.new("UICorner", bG).CornerRadius = UDim.new(0, math.floor(8 * tG))
    local FG = Instance.new("UIGradient", bG)
    FG.Color =
        ColorSequence.new({ ColorSequenceKeypoint.new(0, wG.FILL1), ColorSequenceKeypoint.new(1, wG.FILL2) })
    local FG = Instance.new("UIStroke", bG)
    FG.Color = Color3.fromRGB(200, 150, 255)
    FG.Thickness = 1
    FG.Transparency = 0.45
    local FG = Instance.new("TextLabel", DG)
    FG.Name = "Percent"
    FG.Size = UDim2.new(1, 0, 1, 0)
    FG.BackgroundTransparency = 1
    FG.Font = Enum.Font.GothamBold
    -- [変更] 文字 9→14
    FG.TextSize = 14 * tG
    FG.TextColor3 = wG.TEXT
    FG.TextStrokeTransparency = 0.7
    FG.TextXAlignment = Enum.TextXAlignment.Center
    FG.ZIndex = 74
    FG.Text = "0%"
    local wG = bG

    -- ============================================================
    -- [追加] HUDをドラッグで動かせるようにする
    -- ============================================================
    do
        local hudFrame = bG.Parent  -- CurrentTargetHUD本体
        -- bG はこの時点で ProgressFill を指しているので、親をたどる
        -- 実際には bG.Name == "CurrentTargetHUD" のフレームを探す
        local targetHUD = nil
        local parent = bG.Parent
        while parent do
            if parent.Name == "CurrentTargetHUD" then
                targetHUD = parent
                break
            end
            parent = parent.Parent
        end

        if targetHUD then
            local dragging = false
            local dragStart = nil
            local startPos = nil

            targetHUD.InputBegan:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1
                    or input.UserInputType == Enum.UserInputType.Touch then
                    dragging = true
                    dragStart = input.Position
                    startPos = targetHUD.Position
                end
            end)

            targetHUD.InputChanged:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseMovement
                    or input.UserInputType == Enum.UserInputType.Touch then
                    if dragging and dragStart and startPos then
                        local delta = input.Position - dragStart
                        targetHUD.Position = UDim2.new(
                            startPos.X.Scale,
                            startPos.X.Offset + delta.X,
                            startPos.Y.Scale,
                            startPos.Y.Offset + delta.Y
                        )
                    end
                end
            end)

            game:GetService("UserInputService").InputEnded:Connect(function(input)
                if input.UserInputType == Enum.UserInputType.MouseButton1
                    or input.UserInputType == Enum.UserInputType.Touch then
                    if dragging then
                        dragging = false
                        -- 位置を保存
                        i.Positions = i.Positions or {}
                        i.Positions.CurrentTargetHUD = {
                            X = targetHUD.Position.X.Scale,
                            Y = targetHUD.Position.Y.Scale,
                            OffsetX = targetHUD.Position.X.Offset,
                            OffsetY = targetHUD.Position.Y.Offset,
                        }
                        U()  -- 設定保存
                    end
                end
            end)
        end
    end

    -- ============================================================
    -- [追加] stickyBar（下部固定バー）
    -- ============================================================
    do
        local hud = MG.Parent
        local stickyBar = Instance.new("Frame", hud)
        stickyBar.Name = "StickyBar"
        stickyBar.AnchorPoint = Vector2.new(0.5, 1)
        stickyBar.Size = UDim2.new(0, 380 * tG, 0, 55 * tG)
        stickyBar.Position = UDim2.new(0.5, 0, 1, 100)
        stickyBar.BackgroundColor3 = Color3.fromRGB(10, 6, 18)
        stickyBar.BackgroundTransparency = 0.02
        stickyBar.BorderSizePixel = 0
        stickyBar.ZIndex = 70
        Instance.new("UICorner", stickyBar).CornerRadius = UDim.new(0, math.floor(8 * tG))
        local sStroke = Instance.new("UIStroke", stickyBar)
        sStroke.Color = Color3.fromRGB(140, 70, 220)
        sStroke.Thickness = 1
        sStroke.Transparency = 0.35
        local dot = Instance.new("Frame", stickyBar)
        dot.Size = UDim2.fromOffset(math.floor(14 * tG), math.floor(14 * tG))
        dot.Position = UDim2.new(0, math.floor(12 * tG), 0.5, -math.floor(7 * tG))
        dot.BackgroundColor3 = Color3.fromRGB(160, 80, 255)
        dot.BorderSizePixel = 0
        dot.ZIndex = 72
        Instance.new("UICorner", dot).CornerRadius = UDim.new(1, 0)
        local stickyLabel = Instance.new("TextLabel", stickyBar)
        stickyLabel.Size = UDim2.new(0.45, -20, 1, 0)
        stickyLabel.Position = UDim2.fromOffset(math.floor(28 * tG), 0)
        stickyLabel.BackgroundTransparency = 1
        stickyLabel.Font = Enum.Font.GothamBlack
        stickyLabel.TextSize = math.floor(16 * tG)
        stickyLabel.TextColor3 = Color3.fromRGB(245, 235, 255)
        stickyLabel.TextXAlignment = Enum.TextXAlignment.Left
        stickyLabel.ZIndex = 72
        stickyLabel.Text = "Tayu hub"
        local discordLabel = Instance.new("TextLabel", stickyBar)
        discordLabel.Size = UDim2.new(0.55, -10, 1, 0)
        discordLabel.Position = UDim2.new(0.45, 0, 0, 0)
        discordLabel.BackgroundTransparency = 1
        discordLabel.Font = Enum.Font.GothamBold
        discordLabel.TextSize = math.floor(16 * tG)
        discordLabel.TextColor3 = Color3.fromRGB(190, 140, 255)
        discordLabel.TextXAlignment = Enum.TextXAlignment.Right
        discordLabel.ZIndex = 72
        discordLabel.Text = "discord.gg/JdxKzK9z27"
        local sep = Instance.new("Frame", stickyBar)
        sep.Size = UDim2.new(0, 1, 0.6, 0)
        sep.Position = UDim2.new(0.45, -1, 0.2, 0)
        sep.BackgroundColor3 = Color3.fromRGB(140, 70, 220)
        sep.BackgroundTransparency = 0.4
        sep.BorderSizePixel = 0
        sep.ZIndex = 72
    end

    local DG = x:FindFirstChild("kzBUJxAKwhtf")
    if DG then
        DG:Destroy()
    end
    local DG = Instance.new("ScreenGui")
    DG.Name = "kzBUJxAKwhtf"
    DG.ResetOnSpawn = false
    DG.IgnoreGuiInset = true
    DG.DisplayOrder = 999
    DG.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    DG.Parent = lG
    local lG = Instance.new("Frame", DG)
    lG.Name = "TargetControlsFrame"
    lG.AutomaticSize = Enum.AutomaticSize.Y
    lG.Size = UDim2.new(0, 260 * tG, 0, 0)
    local tG = i.Positions.TargetControls and i.Positions.TargetControls.X
    local DG = i.Positions.TargetControls and i.Positions.TargetControls.Y
    local EG = i.Positions.TargetControls and i.Positions.TargetControls.OffsetX
    local mG = i.Positions.TargetControls and i.Positions.TargetControls.OffsetY
    if tG == nil or DG == nil then
        tG = i.Positions.AutoSteal.X + 0.28
        DG = i.Positions.AutoSteal.Y
        if tG > 0.78 then
            tG = math.max(0.02, i.Positions.AutoSteal.X - 0.28)
        end
        if DG > 0.72 then
            DG = 0.72
        end
        i.Positions.TargetControls = { X = tG, Y = DG }
    end
    lG.Position = UDim2.new(tG or 0.26, EG or 10, DG or 0.35, mG or 0)
    lG.BackgroundColor3 = Color3.fromRGB(16, 10, 28)
    lG.BackgroundTransparency = 0
    lG.BorderSizePixel = 0
    lG.ClipsDescendants = false
    lG.ZIndex = 100
    w(lG)

    -- ★ パディング追加（囲みを保証）
    local framePadding = Instance.new("UIPadding", lG)
    framePadding.PaddingBottom = UDim.new(0, 10)

    -- ============================================================
    -- [紫テーマ] b テーブル
    -- ============================================================
    local b = {
        BG = Color3.fromRGB(10, 10, 12),
        SURF = Color3.fromRGB(10, 10, 12),
        SURF2 = Color3.fromRGB(22, 22, 26),
        TEXT = Color3.fromRGB(240, 240, 245),
        DIM = Color3.fromRGB(150, 150, 160),
        AQUA = Color3.fromRGB(120, 120, 140),
        AQUA2 = Color3.fromRGB(40, 40, 50),
        AQUA_STROKE = Color3.fromRGB(60, 60, 70),
        GREEN1 = Color3.fromRGB(25, 25, 30),
        GREEN2 = Color3.fromRGB(25, 25, 30),
        GREEN_STROKE = Color3.fromRGB(90, 90, 100),
        OFF_BG = Color3.fromRGB(30, 30, 36),
        OFF_TEXT = Color3.fromRGB(120, 120, 130),
    }
    local function tG(DG, EG)
        local mG = Instance.new("UICorner")
        mG.CornerRadius = UDim.new(0, EG)
        mG.Parent = DG
        return mG
    end
    local function DG(EG, mG, AG, HG)
        local ZG = Instance.new("UIStroke")
        ZG.Color = mG
        ZG.Thickness = AG or 1
        ZG.Transparency = HG or 0
        ZG.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
        ZG.Parent = EG
        return ZG
    end
    local function EG(mG, AG, HG, ZG, kG)
        f:Create(
            mG,
            TweenInfo.new(AG or 0.2, ZG or Enum.EasingStyle.Quint, kG or Enum.EasingDirection.Out),
            HG
        ):Play()
    end
    local function mG(AG, HG, ZG, kG)
        local uG = Instance.new("UIGradient")
        uG.Color = ColorSequence.new({ ColorSequenceKeypoint.new(0, HG), ColorSequenceKeypoint.new(1, ZG) })
        uG.Rotation = kG or 0
        uG.Parent = AG
        return uG
    end
    tG(lG, 16)
    DG(lG, b.AQUA_STROKE, 1.2, 0.4)
    local AG = Instance.new("Frame", lG)
    AG.Size = UDim2.new(1, 0, 0, 40)
    AG.BackgroundTransparency = 1
    AG.ZIndex = 101
    D(AG, lG, "TargetControls")
    local HG = Instance.new("TextLabel", AG)
    HG.Size = UDim2.new(1, -16.0, 0, 24)
    HG.Position = UDim2.new(0, 8, 0, 8)
    HG.ZIndex = 102
    HG.BackgroundTransparency = 1
    HG.Text = "TARGET CONTROLS"
    HG.Font = Enum.Font.GothamBlack
    HG.TextSize = 14
    HG.TextColor3 = b.TEXT
    HG.TextXAlignment = Enum.TextXAlignment.Center
    local AG = Instance.new("Frame", lG)
    AG.AnchorPoint = Vector2.new(0.5, 0)
    AG.Position = UDim2.new(0.5, 0, 0, 36)
    AG.Size = UDim2.new(0, 90, 0, 2)
    AG.BackgroundColor3 = Color3.fromRGB(200, 160, 255)
    AG.BackgroundTransparency = 0.15
    AG.BorderSizePixel = 0
    AG.ZIndex = 101
    local AG = Instance.new("Frame", lG)
    AG.AutomaticSize = Enum.AutomaticSize.Y
    AG.Size = UDim2.new(1, -12.0, 0, 0)
    AG.Position = UDim2.fromOffset(6, 42)
    AG.BackgroundColor3 = b.SURF
    AG.BorderSizePixel = 0
    AG.ZIndex = 101
    tG(AG, 12)
    DG(AG, b.AQUA_STROKE, 1, 0.48)
    local lG = Instance.new("Frame", AG)
    lG.AutomaticSize = Enum.AutomaticSize.Y
    lG.Size = UDim2.new(1, -6.0, 0, 0)
    lG.Position = UDim2.fromOffset(3, 3)
    lG.BackgroundTransparency = 1
    lG.ZIndex = 102
    local AG = Instance.new("UIListLayout")
    AG.Padding = UDim.new(0, 4)
    AG.SortOrder = Enum.SortOrder.LayoutOrder
    AG.Parent = lG
    local AG = d and 1.2 or 1

    -- ============================================================
    -- [アニメーション追加] 行生成関数 HG（ホバーTween付き）
    -- ============================================================
    local function HG(ZG, kG, uG)
        local gG = Instance.new("Frame", ZG)
        gG.Name = kG:gsub("%s+", "") .. "Row"
        gG.Size = UDim2.new(1, 0, 0, math.floor(30 * AG))
        gG.BackgroundColor3 = b.SURF2
        gG.BackgroundTransparency = 0.02
        gG.BorderSizePixel = 0
        gG.LayoutOrder = math.floor((uG or 0) / math.max(1, 30 * AG)) + 1
        gG.ZIndex = 103
        tG(gG, 8)
        local ZG = DG(gG, b.AQUA_STROKE, 1, 0.52)
        local uG = Instance.new("TextLabel", gG)
        uG.BackgroundTransparency = 1
        uG.Position = UDim2.fromOffset(8, 0)
        uG.Size = UDim2.new(1, -68.0, 1, 0)
        uG.Font = Enum.Font.GothamBold
        uG.Text = kG
        uG.TextColor3 = b.TEXT
        uG.TextSize = 10 * AG
        uG.TextXAlignment = Enum.TextXAlignment.Left
        uG.ZIndex = 104
        local hG = Instance.new("TextButton", gG)
        hG.Name = kG:gsub("%s+", "") .. "Toggle"
        hG.AutoButtonColor = false
        hG.Size = UDim2.fromOffset(math.floor(52 * AG), math.floor(20 * AG))
        hG.Position = UDim2.new(1, -math.floor(58 * AG), 0.5, -math.floor(10 * AG))
        hG.BackgroundColor3 = b.OFF_BG
        hG.BorderSizePixel = 0
        hG.Text = ""
        hG.ZIndex = 104
        tG(hG, 5)
        local kG = DG(hG, b.AQUA_STROKE, 1, 0.55)
        local LG = Instance.new("Frame", hG)
        LG.Size = UDim2.new(1, 0, 1, 0)
        LG.BackgroundTransparency = 1
        LG.BorderSizePixel = 0
        LG.ZIndex = 104
        tG(LG, 5)
        mG(LG, b.GREEN1, b.GREEN2, 0)
        local sG = Instance.new("TextLabel", hG)
        sG.BackgroundTransparency = 1
        sG.Size = UDim2.fromScale(1, 1)
        sG.Font = Enum.Font.GothamBold
        sG.TextSize = 9 * AG
        sG.Text = "OFF"
        sG.TextColor3 = b.OFF_TEXT
        sG.ZIndex = 105
        -- [アニメーション] ホバーで背景色をTween
        gG.MouseEnter:Connect(function()
            EG(gG, 0.14, { BackgroundColor3 = Color3.fromRGB(52, 28, 84) })
            EG(ZG, 0.14, { Transparency = 0.38 })
        end)
        gG.MouseLeave:Connect(function()
            EG(gG, 0.14, { BackgroundColor3 = b.SURF2 })
            EG(ZG, 0.14, { Transparency = 0.52 })
        end)
        return { row = gG, label = uG, button = hG, knob = LG, stateLabel = sG, stroke = kG, rowStroke = ZG }
    end
    local ZG = HG(lG, "Nearest", 0)
    local kG = HG(lG, "Highest", 30 * AG)
    local uG = HG(lG, "Priority", 60 * AG)
    local LG
    local priorityListRow = Instance.new("Frame", lG)
    priorityListRow.Name = "PriorityListRow"
    priorityListRow.Size = UDim2.new(1, 0, 0, math.floor(30 * AG))
    priorityListRow.BackgroundColor3 = b.SURF2
    priorityListRow.BackgroundTransparency = 0.02
    priorityListRow.BorderSizePixel = 0
    priorityListRow.LayoutOrder = math.floor((75 * AG) / math.max(1, 30 * AG)) + 1
    priorityListRow.ZIndex = 103
    tG(priorityListRow, 8)
    local priorityListStroke = DG(priorityListRow, b.AQUA_STROKE, 1, 0.52)
    local priorityLabel = Instance.new("TextLabel", priorityListRow)
    priorityLabel.BackgroundTransparency = 1
    priorityLabel.Position = UDim2.fromOffset(8, 0)
    priorityLabel.Size = UDim2.new(1, -68.0, 1, 0)
    priorityLabel.Font = Enum.Font.GothamBold
    priorityLabel.Text = "Priority List"
    priorityLabel.TextColor3 = b.TEXT
    priorityLabel.TextSize = 10 * AG
    priorityLabel.TextXAlignment = Enum.TextXAlignment.Left
    priorityLabel.ZIndex = 104
    local priorityButton = Instance.new("TextButton", priorityListRow)
    priorityButton.Name = "PriorityListButton"
    priorityButton.AutoButtonColor = false
    priorityButton.Size = UDim2.fromOffset(math.floor(52 * AG), math.floor(20 * AG))
    priorityButton.Position = UDim2.new(1, -math.floor(58 * AG), 0.5, -math.floor(10 * AG))
    priorityButton.BackgroundColor3 = b.AQUA2
    priorityButton.BorderSizePixel = 0
    priorityButton.Text = "OPEN"
    priorityButton.TextColor3 = b.TEXT
    priorityButton.TextSize = 9 * AG
    priorityButton.Font = Enum.Font.GothamBold
    priorityButton.ZIndex = 104
    tG(priorityButton, 5)
    local priorityBtnStroke = DG(priorityButton, b.AQUA_STROKE, 1, 0.55)
    priorityListRow.MouseEnter:Connect(function()
        EG(priorityListRow, 0.14, { BackgroundColor3 = Color3.fromRGB(52, 28, 84) })
        EG(priorityListStroke, 0.14, { Transparency = 0.38 })
    end)
    priorityListRow.MouseLeave:Connect(function()
        EG(priorityListRow, 0.14, { BackgroundColor3 = b.SURF2 })
        EG(priorityListStroke, 0.14, { Transparency = 0.52 })
    end)
    local priorityEditorOpen = false
    local priorityEditorGui = nil
    local function createPriorityEditor()
        if priorityEditorGui then
            priorityEditorGui:Destroy()
            priorityEditorGui = nil
            priorityEditorOpen = false
            priorityButton.Text = "OPEN"
            return
        end
        local gui = Instance.new("ScreenGui")
        gui.Name = "PriorityEditor"
        gui.ResetOnSpawn = false
        gui.Parent = (gethui and gethui()) or game:GetService("CoreGui")
        local frame = Instance.new("Frame")
        frame.Size = UDim2.new(0, 300, 0, 460)
        frame.AnchorPoint = Vector2.new(0.5, 0.5)
        frame.Position = UDim2.new(0.5, 0, 0.5, 0)
        frame.BackgroundColor3 = Color3.fromRGB(16, 10, 28)
        frame.BorderSizePixel = 0
        frame.Parent = gui
        Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)
        local stroke = Instance.new("UIStroke", frame)
        stroke.Color = b.AQUA_STROKE
        stroke.Thickness = 1.2
        stroke.Transparency = 0.3
        local title = Instance.new("TextLabel", frame)
        title.Size = UDim2.new(1, 0, 0, 44)
        title.BackgroundTransparency = 1
        title.Text = "PRIORITY LIST"
        title.Font = Enum.Font.GothamBlack
        title.TextSize = 18
        title.TextColor3 = b.TEXT
        title.TextXAlignment = Enum.TextXAlignment.Center
        local closeBtn = Instance.new("TextButton", frame)
        closeBtn.Size = UDim2.new(0, 30, 0, 30)
        closeBtn.Position = UDim2.new(1, -38, 0, 7)
        closeBtn.BackgroundColor3 = b.SURF2
        closeBtn.Text = "X"
        closeBtn.Font = Enum.Font.GothamBold
        closeBtn.TextSize = 13
        closeBtn.TextColor3 = b.TEXT
        closeBtn.AutoButtonColor = false
        Instance.new("UICorner", closeBtn).CornerRadius = UDim.new(0, 6)
        closeBtn.MouseButton1Click:Connect(function()
            gui:Destroy()
            priorityEditorGui = nil
            priorityEditorOpen = false
            priorityButton.Text = "OPEN"
        end)
        local scroll = Instance.new("ScrollingFrame", frame)
        scroll.Size = UDim2.new(1, -14, 1, -70)
        scroll.Position = UDim2.new(0, 7, 0, 54)
        scroll.BackgroundTransparency = 1
        scroll.BorderSizePixel = 0
        scroll.ScrollBarThickness = 3
        scroll.ScrollBarImageColor3 = b.AQUA_STROKE
        scroll.CanvasSize = UDim2.new(0, 0, 0, 0)
        local listLayout = Instance.new("UIListLayout", scroll)
        listLayout.Padding = UDim.new(0, 3)
        listLayout.SortOrder = Enum.SortOrder.LayoutOrder
        listLayout:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
            scroll.CanvasSize = UDim2.new(0, 0, 0, listLayout.AbsoluteContentSize.Y + 8)
        end)
        local function refreshList()
            for _, child in ipairs(scroll:GetChildren()) do
                if child:IsA("Frame") and child.Name == "Item" then
                    child:Destroy()
                end
            end
            for idx, pet in ipairs(X) do
                local row = Instance.new("Frame", scroll)
                row.Name = "Item"
                row.Size = UDim2.new(1, 0, 0, 34)
                row.BackgroundColor3 = b.SURF2
                row.BackgroundTransparency = 0.05
                row.BorderSizePixel = 0
                Instance.new("UICorner", row).CornerRadius = UDim.new(0, 5)
                local label = Instance.new("TextLabel", row)
                label.Size = UDim2.new(1, -76, 1, 0)
                label.Position = UDim2.new(0, 8, 0, 0)
                label.BackgroundTransparency = 1
                label.Text = tostring(idx) .. ". " .. pet
                label.Font = Enum.Font.GothamBold
                label.TextSize = 11
                label.TextColor3 = b.TEXT
                label.TextXAlignment = Enum.TextXAlignment.Left
                local up = Instance.new("TextButton", row)
                up.Size = UDim2.new(0, 26, 0, 26)
                up.Position = UDim2.new(1, -58, 0.5, -13)
                up.BackgroundColor3 = b.AQUA2
                up.Text = "▲"
                up.Font = Enum.Font.GothamBold
                up.TextSize = 12
                up.TextColor3 = b.TEXT
                up.AutoButtonColor = false
                Instance.new("UICorner", up).CornerRadius = UDim.new(0, 4)
                up.MouseButton1Click:Connect(function()
                    if idx > 1 then
                        X[idx], X[idx - 1] = X[idx - 1], X[idx]
                        v()
                        U()
                        refreshList()
                        P.ListNeedsRedraw = true
                        if P.UpdateAutoStealUI then
                            P.UpdateAutoStealUI()
                        end
                    end
                end)
                local down = Instance.new("TextButton", row)
                down.Size = UDim2.new(0, 26, 0, 26)
                down.Position = UDim2.new(1, -28, 0.5, -13)
                down.BackgroundColor3 = b.AQUA2
                down.Text = "▼"
                down.Font = Enum.Font.GothamBold
                down.TextSize = 12
                down.TextColor3 = b.TEXT
                down.AutoButtonColor = false
                Instance.new("UICorner", down).CornerRadius = UDim.new(0, 4)
                down.MouseButton1Click:Connect(function()
                    if idx < #X then
                        X[idx], X[idx + 1] = X[idx + 1], X[idx]
                        v()
                        U()
                        refreshList()
                        P.ListNeedsRedraw = true
                        if P.UpdateAutoStealUI then
                            P.UpdateAutoStealUI()
                        end
                    end
                end)
            end
        end
        refreshList()
        priorityEditorGui = gui
        priorityEditorOpen = true
        priorityButton.Text = "CLOSE"
        D(frame, frame)
    end
    priorityButton.MouseButton1Click:Connect(createPriorityEditor)
    LG = HG(lG, "Instant Steal", 90 * AG)
    local function sG(SG, NG)
        KG()
        local function PB(CB, rB, RB)
            local dB = RB or b.AQUA
            if rB then
                CB.button.BackgroundColor3 = b.GREEN1
                CB.knob.BackgroundTransparency = 0
                CB.stateLabel.Text = "ON"
                CB.stateLabel.TextColor3 = Color3.fromRGB(232, 255, 240)
                CB.stroke.Color = b.GREEN_STROKE
                CB.stroke.Transparency = 0.22
            else
                CB.button.BackgroundColor3 = b.OFF_BG
                CB.knob.BackgroundTransparency = 1
                CB.stateLabel.Text = "OFF"
                CB.stateLabel.TextColor3 = b.OFF_TEXT
                CB.stroke.Color = b.AQUA_STROKE
                CB.stroke.Transparency = 0.55
            end
            if CB.rowStroke then
                CB.rowStroke.Transparency = rB and 0.38 or 0.52
            end
            if CB.label then
                CB.label.TextColor3 = rB and b.TEXT or b.TEXT
            end
        end
        PB(ZG, fG, W.Accent1)
        PB(kG, aG, W.Accent1)
        PB(uG, eG, W.Accent2)
        if LG then
            if xG then
                LG.stateLabel.Text = "ON"
                LG.stateLabel.TextColor3 = Color3.fromRGB(232, 255, 240)
                LG.button.BackgroundColor3 = b.GREEN1
                LG.knob.BackgroundTransparency = 0
                LG.stroke.Color = b.GREEN_STROKE
                LG.stroke.Transparency = 0.22
            else
                LG.stateLabel.Text = "OFF"
                LG.stateLabel.TextColor3 = b.OFF_TEXT
                LG.button.BackgroundColor3 = b.OFF_BG
                LG.knob.BackgroundTransparency = 1
                LG.stroke.Color = b.AQUA_STROKE
                LG.stroke.Transparency = 0.55
            end
            if LG.rowStroke then
                LG.rowStroke.Transparency = xG and 0.38 or 0.52
            end
        end
        if OG and NG then
            local PB = false
            for CB, rB in ipairs(NG) do
                if rB.uid == OG then
                    iG = CB
                    PB = true
                    break
                end
            end
        end
        if P.ListNeedsRedraw then
            for PB, PB in ipairs(XG:GetChildren()) do
                if PB:IsA("TextButton") then
                    PB:Destroy()
                end
            end
            oG = {}
            if NG and #NG > 0 then
                for PB = 1, #NG do
                    local CB = NG[PB]
                    local rB = Instance.new("TextButton")
                    rB.Size = UDim2.new(1, 0, 0, 26)
                    rB.BackgroundColor3 = GG.SURF2
                    rB.BorderSizePixel = 0
                    rB.Text = ""
                    rB.AutoButtonColor = false
                    rB.Parent = XG
                    rB.Position = UDim2.new(0, 0, 0, 0)
                    rB.ClipsDescendants = true
                    rB.ZIndex = 1
                    Instance.new("UICorner", rB).CornerRadius = UDim.new(0, 6)
                    local RB = Instance.new("Frame", rB)
                    RB.Name = "SelectedOverlay"
                    RB.Size = UDim2.new(1, 0, 1, 0)
                    RB.Position = UDim2.new(0, 0, 0, 0)
                    RB.BackgroundColor3 = Color3.fromRGB(12, 8, 22)
                    RB.BackgroundTransparency = 0.82
                    RB.BorderSizePixel = 0
                    RB.Visible = false
                    RB.ZIndex = 2
                    Instance.new("UICorner", RB).CornerRadius = UDim.new(0, 6)
                    local dB = Instance.new("UIGradient", RB)
                    dB.Rotation = 90
                    dB.Color = ColorSequence.new({
                        ColorSequenceKeypoint.new(0, Color3.fromRGB(0, 0, 0)),
                        ColorSequenceKeypoint.new(0.45, Color3.fromRGB(18, 22, 18)),
                        ColorSequenceKeypoint.new(1, Color3.fromRGB(0, 0, 0)),
                    })
                    dB.Transparency = NumberSequence.new({
                        NumberSequenceKeypoint.new(0, 0.12),
                        NumberSequenceKeypoint.new(0.18, 0.3),
                        NumberSequenceKeypoint.new(0.55, 0.52),
                        NumberSequenceKeypoint.new(1, 0.18),
                    })
                    local dB = Instance.new("Frame", rB)
                    dB.Size = UDim2.fromOffset(16, 16)
                    dB.Position = UDim2.fromOffset(5, 5)
                    dB.BackgroundColor3 = GG.SURF
                    dB.ZIndex = 3
                    dB.BorderSizePixel = 0
                    Instance.new("UICorner", dB).CornerRadius = UDim.new(0, 3)
                    local nB = Instance.new("UIStroke", dB)
                    nB.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
                    nB.Color = GG.AQUA_STROKE
                    nB.Thickness = 1
                    nB.Transparency = 0.45
                    local fB = Instance.new("TextLabel", dB)
                    fB.Size = UDim2.new(1, 0, 1, 0)
                    fB.BackgroundTransparency = 1
                    fB.Text = "#" .. PB
                    fB.Font = Enum.Font.GothamBold
                    fB.TextSize = 8
                    fB.TextColor3 = GG.TEXT
                    fB.TextXAlignment = Enum.TextXAlignment.Center
                    fB.ZIndex = 4
                    local JB = CB and CB.petName or "Unknown"
                    local aB = CB and CB.mpsText or "$0/s"
                    local eB = Instance.new("TextLabel", rB)
                    eB.Size = UDim2.new(1, -80.0, 0, 12)
                    eB.Position = UDim2.fromOffset(26, 1)
                    eB.BackgroundTransparency = 1
                    eB.RichText = false
                    eB.Text = JB
                    eB.Font = Enum.Font.GothamBold
                    eB.TextSize = 9
                    eB.TextColor3 = GG.TEXT
                    eB.TextXAlignment = Enum.TextXAlignment.Left
                    eB.TextTruncate = Enum.TextTruncate.None
                    eB.ClipsDescendants = false
                    eB.ZIndex = 4
                    local JB = Instance.new("UITextSizeConstraint", eB)
                    JB.MinTextSize = 7
                    JB.MaxTextSize = 9
                    local JB = Instance.new("TextLabel", rB)
                    JB.Size = UDim2.new(0, 60, 0, 12)
                    JB.Position = UDim2.new(1, -64.0, 0, 1)
                    JB.BackgroundTransparency = 1
                    JB.RichText = false
                    JB.Text = aB
                    JB.Font = Enum.Font.GothamBold
                    JB.TextSize = 9
                    JB.TextColor3 = Color3.fromRGB(56, 214, 110)
                    JB.TextXAlignment = Enum.TextXAlignment.Right
                    JB.TextTruncate = Enum.TextTruncate.AtEnd
                    JB.ZIndex = 4
                    local aB = Instance.new("TextLabel", rB)
                    aB.Size = UDim2.new(1, -80.0, 0, 11)
                    aB.Position = UDim2.fromOffset(26, 13)
                    aB.BackgroundTransparency = 1
                    local xB, QB = jG(CB)
                    aB.RichText = QB
                    aB.Text = xB
                    aB.Font = Enum.Font.GothamBold
                    aB.TextSize = 8
                    aB.TextColor3 = IG(CB.mutation)
                    aB.TextXAlignment = Enum.TextXAlignment.Left
                    aB.TextTruncate = Enum.TextTruncate.None
                    aB.ClipsDescendants = false
                    aB.ZIndex = 4
                    local QB = Instance.new("UITextSizeConstraint", aB)
                    QB.MinTextSize = 7
                    QB.MaxTextSize = 9
                    aB.Visible = xB ~= ""
                    oG[PB] = {
                        button = rB,
                        selectedOverlay = RB,
                        rankBox = dB,
                        rankBoxStroke = nB,
                        rank = fB,
                        info = eB,
                        rate = JB,
                        mutation = aB,
                        petData = CB,
                    }
                    rB.MouseButton1Click:Connect(function()
                        if UG == CB.uid then
                            UG = nil
                            OG = nil
                            _G.NEAREST_INSTANT_MODE = (fG and xG)
                        else
                            iG = PB
                            OG = CB.uid
                            UG = CB.uid
                            nG = true
                            _G.NEAREST_INSTANT_MODE = false
                        end
                        P.ListNeedsRedraw = true
                        sG(nG, TG())
                    end)
                end
            end
            P.ListNeedsRedraw = false
            local PB = #oG
            local CB = 0
            if PB > 0 then
                CB = PB * 26 + (PB - 1) * 3
            end
            XG.Size = UDim2.new(1, -0.0, 0, CB)
            WG.CanvasSize = UDim2.new(0, 0, 0, CB + 0)
        end
        for PB, PB in ipairs(oG) do
            local oG = PB.petData and UG and PB.petData.uid == UG
            PB.button.ZIndex = 1
            PB.button.BackgroundTransparency = 0
            PB.button.BackgroundColor3 = oG and Color3.fromRGB(90, 40, 160) or GG.SURF2
            if PB.selectedOverlay then
                PB.selectedOverlay.Visible = oG
                PB.selectedOverlay.ZIndex = 2
                PB.selectedOverlay.BackgroundColor3 = Color3.fromRGB(12, 8, 22)
                PB.selectedOverlay.BackgroundTransparency = oG and 0.9 or 1
            end
            if PB.rankBox then
                PB.rankBox.BackgroundColor3 = oG and Color3.fromRGB(70, 30, 130) or GG.SURF
                PB.rankBox.ZIndex = 3
            end
            if PB.rankBoxStroke then
                PB.rankBoxStroke.Color = oG and Color3.fromRGB(70, 30, 130) or GG.AQUA_STROKE
                PB.rankBoxStroke.Thickness = 1
                PB.rankBoxStroke.Transparency = oG and 1 or 0.45
            end
            if PB.rank then
                PB.rank.ZIndex = 4
                PB.rank.TextColor3 = oG and Color3.fromRGB(245, 235, 255) or GG.TEXT
            end
            if PB.info then
                PB.info.ZIndex = 4
                PB.info.RichText = false
                if PB.petData then
                    PB.info.Text = pG(PB.petData)
                end
                PB.info.TextColor3 = oG and Color3.fromRGB(0, 0, 0) or GG.TEXT
            end
            if PB.mutation then
                PB.mutation.ZIndex = 4
                if PB.petData then
                    local pG, GG = jG(PB.petData)
                    PB.mutation.RichText = GG
                    PB.mutation.Text = pG
                    PB.mutation.Visible = pG ~= ""
                end
                PB.mutation.TextColor3 = oG and Color3.fromRGB(0, 0, 0)
                    or IG(PB.petData and PB.petData.mutation)
            end
            if PB.rate then
                PB.rate.ZIndex = 4
                if PB.petData and PB.petData.mpsText then
                    PB.rate.Text = PB.petData.mpsText
                end
                PB.rate.TextColor3 = oG and Color3.fromRGB(0, 0, 0) or Color3.fromRGB(56, 214, 110)
            end
        end
        local oG = NG and NG[iG]
        P.SelectedPetData = oG
        if SG then
            if not fG then
                if oG then
                    MG.Text = string.format("%s - %s", oG.petName or "Unknown", oG.mpsText or "")
                else
                    MG.Text = "Searching..."
                end
            end
        else
            MG.Text = "Disabled"
            if zG then
                zG:Cancel()
                zG = nil
            end
            wG.Size = UDim2.new(0, 0, 1, 0)
        end
        FG.Text = string.format("%d%%", math.clamp(math.floor(wG.Size.X.Scale * 100 + 0.5), 0, 100))
        XG.Size = UDim2.new(1, -0.0, 0, math.max(0, vG.AbsoluteContentSize.Y))
        WG.CanvasSize = UDim2.new(0, 0, 0, math.max(0, vG.AbsoluteContentSize.Y) + 0)
    end
    vG:GetPropertyChangedSignal("AbsoluteContentSize"):Connect(function()
        XG.Size = UDim2.new(1, -0.0, 0, math.max(0, vG.AbsoluteContentSize.Y))
        WG.CanvasSize = UDim2.new(0, 0, 0, math.max(0, vG.AbsoluteContentSize.Y) + 0)
    end)
    P.UpdateAutoStealUI = function()
        sG(nG, TG())
    end
    task.spawn(function()
        while bG and bG.Parent do
            local oG = math.clamp(math.floor(wG.Size.X.Scale * 100 + 0.5), 0, 100)
            FG.Text = tostring(oG) .. "%"
            task.wait(0.05)
        end
    end)
    ZG.button.MouseButton1Click:Connect(function()
        fG = not fG
        if fG then
            aG = false
            eG = false
            UG = nil
        end
        i.StealNearest = fG
        i.StealHighest = aG
        i.StealPriority = eG
        KG()
        _G.NEAREST_INSTANT_MODE = (fG and xG)
        U()
        P.ListNeedsRedraw = false
        sG(nG, TG())
    end)
    kG.button.MouseButton1Click:Connect(function()
        aG = not aG
        if aG then
            fG = false
            eG = false
            UG = nil
        end
        i.StealNearest = fG
        i.StealHighest = aG
        i.StealPriority = eG
        KG()
        _G.NEAREST_INSTANT_MODE = (fG and xG)
        U()
        P.ListNeedsRedraw = false
        sG(nG, TG())
    end)
    uG.button.MouseButton1Click:Connect(function()
        eG = not eG
        if eG then
            fG = false
            aG = false
            UG = nil
        end
        i.StealNearest = fG
        i.StealHighest = aG
        i.StealPriority = eG
        KG()
        _G.NEAREST_INSTANT_MODE = (fG and xG)
        U()
        P.ListNeedsRedraw = false
        sG(nG, TG())
    end)
    LG.button.MouseButton1Click:Connect(function()
        xG = not xG
        if xG then
            QG = false
            VG = false
        else
            QG = false
            VG = false
        end
        i.InstantSteal = xG
        _G.NEAREST_INSTANT_MODE = (fG and xG)
        U()
        P.ListNeedsRedraw = false
        sG(nG, TG())
    end)
    task.spawn(function()
        while true do
            task.wait(1.5)
            if not xG then
                continue
            end
            xG = false
            QG = false
            VG = false
            i.InstantSteal = false
            _G.NEAREST_INSTANT_MODE = false
            task.wait(0.05)
            xG = true
            i.InstantSteal = true
            _G.NEAREST_INSTANT_MODE = (fG and true)
        end
    end)
    local function b(KG)
        if not KG then
            return nil
        end
        local oG = cG[KG.uid]
        if oG and oG.Parent then
            return oG
        end
        local oG = a.Plots:FindFirstChild(KG.plot)
        if not oG then
            return nil
        end
        local IG = oG:FindFirstChild("AnimalPodiums")
        if not IG then
            return nil
        end
        local pG = dG(oG.Name)
        local jG = pG and pG.AnimalList
        if not jG then
            local pG = IG:FindFirstChild(KG.slot)
            if pG then
                local lG = pG:FindFirstChild("Base")
                local pG = lG and lG:FindFirstChild("Spawn")
                if pG then
                    local lG = pG:FindFirstChild("PromptAttachment")
                    if lG then
                        for pG, pG in ipairs(lG:GetChildren()) do
                            if pG:IsA("ProximityPrompt") then
                                cG[KG.uid] = pG
                                return pG
                            end
                        end
                    end
                end
            end
            return nil
        end
        if not jG then
            return nil
        end
        local pG = KG.name and KG.name:lower() or ""
        local lG = KG.slot
        local WG = nil
        for XG, tG in pairs(jG) do
            if type(tG) == "table" and tostring(XG) == lG then
                local jG, lG = tG.Index, rG[tG.Index]
                if lG and (lG.DisplayName or jG):lower() == pG then
                    WG = IG:FindFirstChild(tostring(XG))
                    break
                end
            end
        end
        if not WG then
            WG = IG:FindFirstChild(KG.slot)
        end
        if WG then
            local IG = WG:FindFirstChild("Base")
            local jG = IG and IG:FindFirstChild("Spawn")
            if jG then
                local IG = jG:FindFirstChild("PromptAttachment")
                if IG then
                    for lG, lG in ipairs(IG:GetChildren()) do
                        if lG:IsA("ProximityPrompt") and lG.Enabled and lG.ActionText == "Steal" then
                            cG[KG.uid] = lG
                            return lG
                        end
                    end
                end
                local IG = jG.Position
                local jG, lG = IG.X, IG.Z
                local WG = nil
                local XG = math.huge
                for tG, tG in pairs(oG:GetDescendants()) do
                    if tG:IsA("ProximityPrompt") and tG.Enabled and tG.ActionText == "Steal" then
                        local oG = tG.Parent
                        local GG = nil
                        if oG and oG:IsA("BasePart") then
                            GG = oG.Position
                        elseif oG and oG:IsA("Attachment") and oG.Parent and oG.Parent:IsA("BasePart") then
                            GG = oG.Parent.Position
                        end
                        if GG then
                            local oG = IG.Y
                            if pG:find("la secret combinasion") then
                                oG = IG.Y - 5
                            end
                            local IG = math.sqrt((GG.X - jG) ^ 2 + (GG.Z - lG) ^ 2)
                            if IG < 5 and GG.Y > oG then
                                local IG = GG.Y - oG
                                if IG < XG then
                                    XG = IG
                                    WG = tG
                                end
                            end
                        end
                    end
                end
                if WG then
                    cG[KG.uid] = WG
                    return WG
                end
            end
        end
        return nil
    end
    local function KG(oG)
        if qG[oG] then
            return
        end
        local IG = { holdCallbacks = {}, triggerCallbacks = {}, holdEndCallbacks = {}, ready = true }
        local pG, jG = pcall(getconnections, oG.PromptButtonHoldBegan)
        if pG and type(jG) == "table" then
            for pG, pG in ipairs(jG) do
                if type(pG.Function) == "function" then
                    table.insert(IG.holdCallbacks, pG.Function)
                end
            end
        end
        local pG, jG = pcall(getconnections, oG.Triggered)
        if pG and type(jG) == "table" then
            for pG, pG in ipairs(jG) do
                if type(pG.Function) == "function" then
                    table.insert(IG.triggerCallbacks, pG.Function)
                end
            end
        end
        local pG, jG = pcall(getconnections, oG.PromptButtonHoldEnded)
        if pG and type(jG) == "table" then
            for pG, pG in ipairs(jG) do
                if type(pG.Function) == "function" then
                    table.insert(IG.holdEndCallbacks, pG.Function)
                end
            end
        end
        if #IG.holdCallbacks > 0 or #IG.triggerCallbacks > 0 or #IG.holdEndCallbacks > 0 then
            qG[oG] = IG
        end
    end
    local function oG(IG)
        for pG, pG in ipairs(IG) do
            task.spawn(pG)
        end
    end
    local function IG(pG)
        local jG = dG(pG)
        if jG then
            return S(jG.Owner)
        end
        return false
    end
    local function pG()
        local jG = C.Character and C.Character:FindFirstChild("HumanoidRootPart")
        if not jG then
            return nil, math.huge, nil
        end
        local lG = workspace:FindFirstChild("Plots")
        if not lG then
            return nil, math.huge, nil
        end
        local WG, XG, tG = nil, math.huge, nil
        for GG, GG in ipairs(lG:GetChildren()) do
            if IG(GG.Name) then
                continue
            end
            local IG = math.huge
            pcall(function()
                IG = (GG:GetPivot().Position - jG.Position).Magnitude
            end)
            if IG > 100 then
                continue
            end
            local IG = GG:FindFirstChild("AnimalPodiums")
            if not IG then
                continue
            end
            for lG, lG in ipairs(IG:GetChildren()) do
                local IG = lG:FindFirstChild("Base")
                local GG = IG and IG:FindFirstChild("Spawn")
                if not GG then
                    continue
                end
                local IG = (GG.Position - jG.Position).Magnitude
                if IG > 60 or IG >= XG then
                    continue
                end
                local jG = GG:FindFirstChild("PromptAttachment")
                if not jG then
                    continue
                end
                local GG = jG:FindFirstChildOfClass("ProximityPrompt")
                if GG and GG.Parent and GG.Enabled then
                    WG = GG
                    XG = IG
                    tG = lG.Name
                end
            end
        end
        return WG, XG, tG
    end
    local function IG(jG, lG)
        local WG = qG[jG]
        if not WG or not WG.ready then
            return false
        end
        WG.ready = false
        task.spawn(function()
            if BG ~= lG then
                if zG then
                    zG:Cancel()
                end
                wG.Size = UDim2.new(0, 0, 1, 0)
                BG = lG
            end
            if #WG.holdCallbacks > 0 then
                oG(WG.holdCallbacks)
            end
            wG.Size = UDim2.new(0, 0, 1, 0)
            wG.BackgroundTransparency = 0
            zG = f:Create(wG, TweenInfo.new(1.2, Enum.EasingStyle.Linear), { Size = UDim2.new(1, 0, 1, 0) })
            zG:Play()
            zG.Completed:Wait()
            if BG == lG and #WG.triggerCallbacks > 0 then
                oG(WG.triggerCallbacks)
            end
            WG.ready = true
        end)
        return true
    end
    local function oG(jG, lG)
        if not jG or not jG.Parent then
            return false
        end
        KG(jG)
        if not qG[jG] then
            return false
        end
        if BG ~= lG then
            if zG then
                zG:Cancel()
                zG = nil
            end
            wG.Size = UDim2.new(0, 0, 1, 0)
        end
        return IG(jG, lG)
    end
    local function qG()
        for BG, BG in pairs(cG) do
            if BG and BG.Parent then
                KG(BG)
            end
        end
    end
    task.spawn(function()
        while task.wait(2) do
            if nG then
                qG()
            end
        end
    end)
    local KG = {}
    local function qG(BG)
        if not BG then
            return ""
        end
        local IG = ""
        for jG, lG in pairs(BG) do
            if type(lG) == "table" then
                IG = IG .. tostring(jG) .. tostring(lG.Index) .. tostring(lG.Mutation)
            end
        end
        return IG
    end
    local function BG(IG)
        local jG = false
        pcall(function()
            local lG = dG(IG.Name)
            if not lG then
                return
            end
            local WG = lG.AnimalList
            local XG = lG.Owner
            if
                not XG
                or S(XG)
                or typeof(XG) == "Instance" and not r:FindFirstChild(XG.Name)
                or type(XG) == "string" and not r:FindFirstChild(XG)
            then
                KG[IG.Name] = nil
                for S = #yG, 1, -1.0 do
                    if yG[S].plot == IG.Name then
                        table.remove(yG, S)
                        jG = true
                    end
                end
                return
            end
            if not WG then
                KG[IG.Name] = nil
                for S = #yG, 1, -1.0 do
                    if yG[S].plot == IG.Name then
                        table.remove(yG, S)
                        jG = true
                    end
                end
                return
            end
            local S = typeof(XG) == "Instance" and XG.Name or tostring(XG)
            local lG = qG(WG, S)
            if KG[IG.Name] == lG then
                return
            end
            for qG = #yG, 1, -1.0 do
                if yG[qG].plot == IG.Name then
                    table.remove(yG, qG)
                end
            end
            for qG, XG in pairs(WG) do
                if type(XG) == "table" then
                    local WG, tG = XG.Index, rG[XG.Index]
                    if tG then
                        local rG = XG.Mutation or "None"
                        if rG == "Yin Yang" then
                            rG = "YinYang"
                        end
                        local GG = XG.Traits and #XG.Traits > 0 and table.concat(XG.Traits, ", ") or "None"
                        local vG = CG(WG, XG.Mutation, XG.Traits)
                        local CG = "$" .. JG(vG) .. "/s"
                        table.insert(
                            yG,
                            {
                                name = tG.DisplayName or WG,
                                genText = CG,
                                genValue = vG,
                                mutation = rG,
                                traits = GG,
                                owner = S,
                                plot = IG.Name,
                                slot = tostring(qG),
                                uid = IG.Name .. "_" .. tostring(qG),
                            }
                        )
                    end
                end
            end
            KG[IG.Name] = lG
            jG = true
        end)
        if jG then
            table.sort(yG, function(S, CG)
                return S.genValue > CG.genValue
            end)
            P.AllAnimalsCache = yG
            P.ListNeedsRedraw = true
            if P.UpdateAutoStealUI then
                P.UpdateAutoStealUI()
            end
        end
    end
    local function S(CG)
        local rG, JG = nil, 0
        while not rG and JG < 40 do
            rG = dG(CG.Name)
            if not rG then
                JG = JG + 1
                task.wait(0.07)
            end
        end
        if not rG then
            return
        end
        BG(CG)
        local function rG(JG)
            if not JG then
                return
            end
            JG.ChildAdded:Connect(function()
                task.wait(0.15)
                BG(CG)
            end)
            JG.ChildRemoved:Connect(function()
                for JG = #yG, 1, -1.0 do
                    if yG[JG].plot == CG.Name then
                        table.remove(yG, JG)
                    end
                end
                KG[CG.Name] = nil
                _getPetsCache = nil
                for JG in pairs(cG) do
                    if JG:sub(1, #CG.Name) == CG.Name then
                        cG[JG] = nil
                    end
                end
                P.ListNeedsRedraw = true
                if P.UpdateAutoStealUI then
                    P.UpdateAutoStealUI()
                end
                task.wait(0.15)
                BG(CG)
            end)
        end
        local JG = CG:FindFirstChild("AnimalPodiums")
        rG(JG)
        CG.ChildAdded:Connect(function(JG)
            if JG.Name == "AnimalPodiums" then
                rG(JG)
                BG(CG)
            end
        end)
        CG.ChildRemoved:Connect(function(rG)
            if rG.Name == "AnimalPodiums" then
                for rG = #yG, 1, -1.0 do
                    if yG[rG].plot == CG.Name then
                        table.remove(yG, rG)
                    end
                end
                KG[CG.Name] = nil
                _getPetsCache = nil
                P.ListNeedsRedraw = true
                if P.UpdateAutoStealUI then
                    P.UpdateAutoStealUI()
                end
            end
        end)
        task.spawn(function()
            while CG.Parent do
                task.wait(10)
                BG(CG)
            end
        end)
    end
    local CG = a:WaitForChild("Plots", 8)
    if CG then
        for rG, rG in ipairs(CG:GetChildren()) do
            S(rG)
        end
        CG.ChildAdded:Connect(function(rG)
            task.wait(0.5)
            S(rG)
        end)
        CG.ChildRemoved:Connect(function(S)
            KG[S.Name] = nil
            _getPetsCache = nil
            for CG = #yG, 1, -1.0 do
                if yG[CG].plot == S.Name then
                    table.remove(yG, CG)
                end
            end
            for CG in pairs(cG) do
                if CG:sub(1, #S.Name) == S.Name then
                    cG[CG] = nil
                end
            end
            P.ListNeedsRedraw = true
            if P.UpdateAutoStealUI then
                P.UpdateAutoStealUI()
            end
        end)
    end
    local function S(CG)
        if #CG == 0 then
            return
        end
        if UG then
            for rG, dG in ipairs(CG) do
                if dG.uid == UG then
                    if iG ~= rG then
                        iG = rG
                        OG = dG.uid
                    end
                    MG.Text = string.format("%s - %s", dG.petName or "Unknown", dG.mpsText or "")
                    return
                end
            end
            UG = nil
        end
        if eG then
            for rG, rG in ipairs(X) do
                local dG = rG:lower()
                for rG, JG in ipairs(CG) do
                    if JG.petName and JG.petName:lower() == dG then
                        if iG ~= rG then
                            iG = rG
                            OG = JG.uid
                        end
                        return
                    end
                end
            end
            if iG ~= 1 then
                iG = 1
                OG = CG[1] and CG[1].uid
            end
        elseif fG then
            local rG = C.Character
            local dG = rG and rG:FindFirstChild("HumanoidRootPart")
            if dG then
                local rG, JG = 1, math.huge
                for eG, KG in ipairs(CG) do
                    local qG = KG.animalData and M(KG.animalData)
                    if qG and qG:IsA("BasePart") then
                        local KG = (dG.Position - qG.Position).Magnitude
                        if KG < JG then
                            JG = KG
                            rG = eG
                        end
                    end
                end
                if CG[rG] then
                    local dG = CG[rG]
                    MG.Text = string.format("%s - %s", dG.petName or "Unknown", dG.mpsText or "")
                end
                if not xG and iG ~= rG then
                    iG = rG
                    OG = CG[rG] and CG[rG].uid
                end
            end
        elseif aG then
            if iG ~= 1 then
                iG = 1
                OG = CG[1] and CG[1].uid
            end
        end
    end
    R.Heartbeat:Connect(function()
        if not nG then
            return
        end
        S(TG())
    end)
    task.spawn(function()
        while true do
            task.wait(0.5)
            if nG then
                local S = TG()
                if #S > 0 then
                    P.ListNeedsRedraw = false
                    sG(nG, S)
                end
            end
        end
    end)
    R.Heartbeat:Connect(function()
        if not nG then
            return
        end
        if xG then
            if zG then
                zG:Cancel()
                zG = nil
            end
            wG.Size = UDim2.new(1, 0, 1, 0)
            wG.BackgroundTransparency = 0
            if not VG then
                VG = true
                task.spawn(function()
                    if not game:IsLoaded() then
                        game.Loaded:Wait()
                    end
                    task.wait(0.5)
                    QG = true
                end)
            end
            if QG then
                if fG and not UG then
                    local S, CG, rG = pG()
                    if S and CG <= 60 then
                    end
                else
                    local S = TG()
                    if #S > 0 then
                        if iG > #S then
                            iG = #S
                        end
                        if iG < 1 then
                            iG = 1
                        end
                        local CG = S[iG]
                        if CG and not YG(CG.animalData) then
                            local S = cG[CG.uid]
                            if not S or not S.Parent then
                                S = b(CG.animalData)
                            end
                            if S then
                            end
                        end
                    end
                end
            end
            return
        end
        local S = TG()
        if #S == 0 then
            return
        end
        if iG > #S then
            iG = #S
        end
        if iG < 1 then
            iG = 1
        end
        local CG = S[iG]
        if not CG or YG(CG.animalData) then
            return
        end
        local S = cG[CG.uid]
        if not S or not S.Parent then
            S = b(CG.animalData)
        end
        if S then
            oG(S, CG.uid)
        end
    end)
    task.spawn(function()
        while task.wait(0.5) do
            sG(nG, TG())
        end
    end)
    task.spawn(function()
        task.wait(1)
        P.ListNeedsRedraw = true
        sG(nG, TG())
    end)
    task.spawn(function()
        while true do
            P.AllAnimalsCache = yG
            task.wait(0.5)
        end
    end)
end)
-- ============================================================
-- [1] 古い stickyBar を削除
-- ============================================================
do
    local coreGui = gethui and gethui() or game:GetService("CoreGui")
    local playerGui = game:GetService("Players").LocalPlayer:FindFirstChild("PlayerGui")

    local function cleanUp(gui)
        if not gui then return end
        for _, child in ipairs(gui:GetDescendants()) do
            if child.Name == "StickyBar" then
                pcall(function() child:Destroy() end)
            end
        end
    end

    cleanUp(coreGui)
    cleanUp(playerGui)
end

-- ============================================================
-- [2] 新しい SLICEDZ HUB stickyBar + FPS/PING HUD（紫テーマ）
-- ============================================================
task.spawn(function()
    if x:FindFirstChild("IuCZFoVLhUds") then
        x.IuCZFoVLhUds:Destroy()
    end
    local J = Instance.new("ScreenGui")
    J.Name = "IuCZFoVLhUds"
    J.ResetOnSpawn = false
    J.IgnoreGuiInset = true
    J.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    J.Parent = gethui and gethui() or game:GetService("CoreGui")

    local function V(O, q)
        local c = Instance.new(O)
        for O, B in pairs(q or {}) do
            c[O] = B
        end
        return c
    end

        local O = V(
            "Frame",
            {
                Name = "Outer",
                AnchorPoint = Vector2.new(0.5, 1),
                Size = UDim2.new(0, 470, 0, 44),
                Position = UDim2.new(0.5, 0, 1, -86.0),
                BackgroundColor3 = Color3.fromRGB(10, 10, 12),
                BorderSizePixel = 0,
                Parent = J,
            }
        )
    local J = Instance.new("UIScale")
    J.Name = "ResponsiveScale"
    J.Parent = O

    local function q()
        local c = Q and Q.ViewportSize or Vector2.new(1920, 1080)
        local B = math.min(c.X / 1920, c.Y / 1080)
        J.Scale = math.clamp(B, 0.72, 1)
    end
    q()
    if Q then
        Q:GetPropertyChangedSignal("ViewportSize"):Connect(q)
    end

    V("UICorner", { CornerRadius = UDim.new(0, 11), Parent = O })
        V(
            "UIStroke",
            {
                Color = Color3.fromRGB(60, 60, 70),
                Thickness = 1,
                Transparency = 0.18,
                ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
                Parent = O,
            }
        )
    do
        local J = Instance.new("UIGradient")
        J.Rotation = 0
            J.Color = ColorSequence.new({
                ColorSequenceKeypoint.new(0, Color3.fromRGB(18, 18, 22)),
                ColorSequenceKeypoint.new(0.35, Color3.fromRGB(12, 12, 16)),
                ColorSequenceKeypoint.new(0.72, Color3.fromRGB(10, 10, 12)),
                ColorSequenceKeypoint.new(1, Color3.fromRGB(16, 16, 20)),
            })
        J.Parent = O
    end

    local J = V(
        "Frame",
        {
            Name = "Sheen",
            Position = UDim2.new(0, 10, 0, 3),
            Size = UDim2.new(1, -20.0, 0, 1),
            BackgroundColor3 = Color3.fromRGB(255, 255, 255),
            BackgroundTransparency = 0.95,
            BorderSizePixel = 0,
            ZIndex = 3,
            Parent = O,
        }
    )
    local J = V(
        "Frame",
        {
            Name = "Dot",
            AnchorPoint = Vector2.new(0.5, 0.5),
            Position = UDim2.new(0, 18, 0.5, 0),
            Size = UDim2.new(0, 8, 0, 8),
            BackgroundColor3 = Color3.fromRGB(120, 120, 140),
            BorderSizePixel = 0,
            ZIndex = 2,
            Parent = O,
        }
    )
    V("UICorner", { CornerRadius = UDim.new(1, 0), Parent = J })
    V(
        "UIStroke",
        {
            Color = Color3.fromRGB(150, 150, 160),
            Thickness = 1,
            Transparency = 0.35,
            ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
            Parent = J,
        }
    )

    local J = V(
        "TextLabel",
        {
            Name = "Title",
            BackgroundTransparency = 1,
            Position = UDim2.new(0, 30, 0, 0),
            Size = UDim2.new(0, 170, 1, 0),
            Font = Enum.Font.GothamBold,
            Text = "TAYU HUB",
            TextSize = 15,
            TextColor3 = Color3.fromRGB(240, 240, 245),
            TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 2,
            Parent = O,
        }
    )
    J.AutoLocalize = false
    J.TextStrokeTransparency = 0.92

    local J = V(
        "TextLabel",
        {
            Name = "Invite",
            BackgroundTransparency = 1,
            Position = UDim2.new(0, 130, 0, 0),
            Size = UDim2.new(0, 175, 1, 0),
            Font = Enum.Font.GothamBlack,
            Text = "discord.gg/JdxKzK9z27",
            TextSize = 15,
            TextColor3 = Color3.fromRGB(255, 255, 255),
            TextXAlignment = Enum.TextXAlignment.Center,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 2,
            Parent = O,
        }
    )
    J.AutoLocalize = false
    J.TextStrokeColor3 = Color3.fromRGB(30, 30, 36)
    J.TextStrokeTransparency = 0.4
    local Q = Instance.new("UIGradient")
    Q.Rotation = 0
    Q.Color = ColorSequence.new({
        ColorSequenceKeypoint.new(0, Color3.fromRGB(80, 80, 90)),
        ColorSequenceKeypoint.new(0.35, Color3.fromRGB(150, 150, 160)),
        ColorSequenceKeypoint.new(0.5, Color3.fromRGB(255, 255, 255)),
        ColorSequenceKeypoint.new(0.65, Color3.fromRGB(150, 150, 160)),
        ColorSequenceKeypoint.new(1, Color3.fromRGB(80, 80, 90)),
    })
    Q.Parent = J
    task.spawn(function()
        local q = tick()
        while J and J.Parent do
            local J = tick() - q
            Q.Offset = Vector2.new(J * 0.35 % 2 - 1, 0)
            task.wait()
        end
    end)

    local function J(Q, q)
        local c = V(
            "Frame",
            {
                AnchorPoint = Vector2.new(0, 1),
                Position = UDim2.new(0, Q, 1, 0),
                Size = UDim2.new(0, 3, 0, q),
                BackgroundColor3 = Color3.fromRGB(120, 120, 140),
                BorderSizePixel = 0,
                ZIndex = 2,
                Parent = O,
            }
        )
        V("UICorner", { CornerRadius = UDim.new(0, 1), Parent = c })
    end
    J(0, 5)
    J(6, 9)
    J(12, 14)
    J(18, 18)

    local function J(Q)
        V(
            "Frame",
            {
                Position = UDim2.new(0, Q, 0.5, -10.0),
                Size = UDim2.new(0, 1, 0, 20),
                BackgroundColor3 = Color3.fromRGB(60, 60, 70),
                BackgroundTransparency = 0.15,
                BorderSizePixel = 0,
                ZIndex = 2,
                Parent = O,
            }
        )
    end
    J(310)
    J(382)

    local J = V(
        "TextLabel",
        {
            BackgroundTransparency = 1,
            Position = UDim2.new(0, 324, 0, 6),
            Size = UDim2.new(0, 42, 0, 10),
            Font = Enum.Font.GothamBold,
            Text = "FPS",
            TextSize = 9,
            TextColor3 = Color3.fromRGB(150, 100, 200),
            TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 2,
            Parent = O,
        }
    )
    J.AutoLocalize = false

    local J = V(
        "TextLabel",
        {
            BackgroundTransparency = 1,
            Position = UDim2.new(0, 324, 0, 17),
            Size = UDim2.new(0, 46, 0, 16),
            Font = Enum.Font.GothamBold,
            Text = "0",
            TextSize = 14,
            TextColor3 = Color3.fromRGB(190, 130, 255),
            TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 2,
            Parent = O,
        }
    )
    J.AutoLocalize = false

    local Q = V(
        "TextLabel",
        {
            BackgroundTransparency = 1,
            Position = UDim2.new(0, 396, 0, 6),
            Size = UDim2.new(0, 50, 0, 10),
            Font = Enum.Font.GothamBold,
            Text = "PING",
            TextSize = 9,
            TextColor3 = Color3.fromRGB(150, 100, 200),
            TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 2,
            Parent = O,
        }
    )
    Q.AutoLocalize = false

    local Q = V(
        "TextLabel",
        {
            BackgroundTransparency = 1,
            Position = UDim2.new(0, 396, 0, 17),
            Size = UDim2.new(0, 60, 0, 16),
            Font = Enum.Font.GothamBold,
            Text = "0ms",
            TextSize = 14,
            TextColor3 = Color3.fromRGB(190, 130, 255),
            TextXAlignment = Enum.TextXAlignment.Left,
            TextYAlignment = Enum.TextYAlignment.Center,
            ZIndex = 2,
            Parent = O,
        }
    )
    Q.AutoLocalize = false

    local V = 0
    local q = tick()
    R.Heartbeat:Connect(function()
        V += 1
        local c = tick()
        if c - q >= 1 then
            J.Text = tostring(V)
            if V >= 60 then
                J.TextColor3 = Color3.fromRGB(56, 214, 110)
            elseif V >= 30 then
                J.TextColor3 = Color3.fromRGB(255, 165, 0)
            else
                J.TextColor3 = Color3.fromRGB(190, 130, 255)
            end
            V = 0
            q = c
        end
    end)
    task.spawn(function()
        while O and O.Parent do
            local J = math.floor(C:GetNetworkPing() * 1000)
            Q.Text = tostring(J) .. "ms"
            if J < 80 then
                Q.TextColor3 = Color3.fromRGB(56, 214, 110)
            elseif J < 150 then
                Q.TextColor3 = Color3.fromRGB(255, 165, 0)
            else
                Q.TextColor3 = Color3.fromRGB(190, 130, 255)
            end
            task.wait(0.25)
        end
    end)
end)
-- ============================================================
-- [追加] SERVER JOB ID 表示UI + Server Finder
-- ============================================================
task.spawn(function()
    local coreGui = gethui and gethui() or game:GetService("CoreGui")
    local playerGui = game:GetService("Players").LocalPlayer:FindFirstChild("PlayerGui")

    for _, container in ipairs({coreGui, playerGui}) do
        if container then
            local old = container:FindFirstChild("XiServerJobID")
            if old then old:Destroy() end
        end
    end

    local screenGui = Instance.new("ScreenGui")
    screenGui.Name = "XiServerJobID"
    screenGui.ResetOnSpawn = false
    screenGui.IgnoreGuiInset = true
    screenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    screenGui.Parent = coreGui

    local savedPos = i.Positions and i.Positions.ServerJobID
    local frame = Instance.new("Frame")
    frame.Name = "Main"
    frame.AnchorPoint = Vector2.new(0.5, 0)
    -- ★ 縦サイズを 96 → 128 に拡張（Server Finder ボタン分）
    frame.Size = UDim2.new(0, 260, 0, 128)

    -- ★ スマホ対応：画面サイズに応じて初期位置を調整
    local function getSafeDefaultPosition()
        local cam = workspace.CurrentCamera
        local vp = cam and cam.ViewportSize or Vector2.new(1920, 1080)
        local isSmall = vp.Y < 800 or vp.X < 500
        if isSmall then
            return UDim2.new(0.5, 0, 0, 60)
        else
            return UDim2.new(0.5, 0, 0, 100)
        end
    end

    if savedPos then
        frame.Position = UDim2.new(savedPos.X, savedPos.OffsetX or 0, savedPos.Y, savedPos.OffsetY or 0)
    else
        frame.Position = getSafeDefaultPosition()
    end
    -- ★ 紫テーマ：暗い紫背景
    frame.BackgroundColor3 = Color3.fromRGB(16, 10, 28)
    frame.BorderSizePixel = 0
    frame.Parent = screenGui

    -- ★ 画面内クランプ（保存位置が画面外なら補正）
    task.defer(function()
        task.wait(0.1)
        local cam = workspace.CurrentCamera
        local vp = cam and cam.ViewportSize
        if not vp or vp.X < 1 or vp.Y < 1 then return end

        local size = frame.AbsoluteSize
        if size.X < 1 or size.Y < 1 then
            size = Vector2.new(frame.Size.X.Offset, frame.Size.Y.Offset)
        end

        local pos = frame.Position
        local x = pos.X.Scale * vp.X + pos.X.Offset
        local y = pos.Y.Scale * vp.Y + pos.Y.Offset

        local marginTop = 40
        local marginSide = 8

        local cx = math.clamp(x, marginSide, math.max(marginSide, vp.X - size.X - marginSide))
        local cy = math.clamp(y, marginTop, math.max(marginTop, vp.Y - size.Y - marginSide))

        if math.abs(cx - x) > 1 or math.abs(cy - y) > 1 then
            frame.Position = UDim2.fromOffset(math.floor(cx), math.floor(cy))
            i.Positions = i.Positions or {}
            i.Positions.ServerJobID = {
                X = 0, Y = 0,
                OffsetX = math.floor(cx),
                OffsetY = math.floor(cy),
            }
            if U then U() end
        end
    end)

    Instance.new("UICorner", frame).CornerRadius = UDim.new(0, 10)

    local stroke = Instance.new("UIStroke", frame)
    stroke.Color = Color3.fromRGB(60, 60, 70)
    stroke.Thickness = 1.2
    stroke.Transparency = 0.2
    stroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    -- タイトル
    local title = Instance.new("TextLabel")
    title.Name = "Title"
    title.BackgroundTransparency = 1
    title.Size = UDim2.new(1, -20, 0, 18)
    title.Position = UDim2.new(0, 10, 0, 8)
    title.Font = Enum.Font.GothamBlack
    title.Text = "SERVER JOB ID"
    title.TextSize = 14
    title.TextColor3 = Color3.fromRGB(245, 235, 255)
    title.TextXAlignment = Enum.TextXAlignment.Center
    title.Parent = frame

    -- 下線
    local underline = Instance.new("Frame")
    underline.Size = UDim2.new(0, 80, 0, 1)
    underline.Position = UDim2.new(0.5, -40, 0, 28)
    underline.BackgroundColor3 = Color3.fromRGB(120, 120, 140)
    underline.BackgroundTransparency = 0.15
    underline.BorderSizePixel = 0
    underline.Parent = frame

    -- JobID表示ボックス
    local idBox = Instance.new("Frame")
    idBox.Name = "IDBox"
    idBox.Size = UDim2.new(1, -20, 0, 24)
    idBox.Position = UDim2.new(0, 10, 0, 36)
    idBox.BackgroundColor3 = Color3.fromRGB(22, 22, 26)
    idBox.BorderSizePixel = 0
    idBox.Parent = frame
    Instance.new("UICorner", idBox).CornerRadius = UDim.new(0, 6)

    local idBoxStroke = Instance.new("UIStroke", idBox)
    idBoxStroke.Color = Color3.fromRGB(60, 60, 70)
    idBoxStroke.Thickness = 1
    idBoxStroke.Transparency = 0.35

    local idLabel = Instance.new("TextLabel")
    idLabel.Name = "IDLabel"
    idLabel.BackgroundTransparency = 1
    idLabel.Size = UDim2.new(1, -12, 1, 0)
    idLabel.Position = UDim2.new(0, 6, 0, 0)
    idLabel.Font = Enum.Font.GothamMedium
    idLabel.Text = game.JobId ~= "" and game.JobId or "Studio (No JobID)"
    idLabel.TextSize = 10
    idLabel.TextColor3 = Color3.fromRGB(200, 180, 230)
    idLabel.TextXAlignment = Enum.TextXAlignment.Center
    idLabel.TextTruncate = Enum.TextTruncate.AtEnd
    idLabel.Parent = idBox

    -- COPY / HIDE ボタン
    local function makeButton(name, text, posX, posY, widthScale, bgColor)
        local btn = Instance.new("TextButton")
        btn.Name = name
        btn.AutoButtonColor = false
        btn.Size = UDim2.new(widthScale, -14, 0, 24)
        btn.Position = UDim2.new(posX, 0, 0, posY)
        btn.BackgroundColor3 = bgColor
        btn.BorderSizePixel = 0
        btn.Text = text
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 11
        btn.TextColor3 = Color3.fromRGB(245, 235, 255)
        btn.Parent = frame
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 6)
        local s = Instance.new("UIStroke", btn)
        s.Color = Color3.fromRGB(140, 70, 220)
        s.Thickness = 1
        s.Transparency = 0.35
        return btn
    end

    local copyBtn = makeButton("CopyBtn", "COPY", 0.02, 66, 0.5, Color3.fromRGB(40, 40, 50))
    local hideBtn = makeButton("HideBtn", "HIDE", 0.52, 66, 0.5, Color3.fromRGB(30, 30, 36))

    copyBtn.MouseEnter:Connect(function()
        copyBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    end)
    copyBtn.MouseLeave:Connect(function()
        copyBtn.BackgroundColor3 = Color3.fromRGB(40, 40, 50)
    end)
    copyBtn.MouseButton1Click:Connect(function()
        local jobId = game.JobId
        if jobId == "" then
            copyBtn.Text = "NO ID"
            task.delay(1.2, function()
                if copyBtn and copyBtn.Parent then copyBtn.Text = "COPY" end
            end)
            return
        end
        if setclipboard then
            pcall(setclipboard, jobId)
        elseif toclipboard then
            pcall(toclipboard, jobId)
        end
        copyBtn.Text = "COPIED!"
        task.delay(1.2, function()
            if copyBtn and copyBtn.Parent then copyBtn.Text = "COPY" end
        end)
    end)

    local hidden = false
    hideBtn.MouseEnter:Connect(function()
        hideBtn.BackgroundColor3 = Color3.fromRGB(60, 60, 70)
    end)
    hideBtn.MouseLeave:Connect(function()
        hideBtn.BackgroundColor3 = Color3.fromRGB(30, 30, 36)
    end)
    hideBtn.MouseButton1Click:Connect(function()
        hidden = not hidden
        if hidden then
            idLabel.Text = "●●●●●●●●-●●●●-●●●●-●●●●-●●●●●●●●●●●●"
            hideBtn.Text = "SHOW"
        else
            idLabel.Text = game.JobId ~= "" and game.JobId or "Studio (No JobID)"
            hideBtn.Text = "HIDE"
        end
    end)

    -- ============================================================
    -- ★ NEW PLAYER SERVER FINDER ボタン
    -- ============================================================
    local finderBtn = Instance.new("TextButton")
    finderBtn.Name = "ServerFinderBtn"
    finderBtn.AutoButtonColor = false
    finderBtn.Size = UDim2.new(1, -20, 0, 26)
    finderBtn.Position = UDim2.new(0, 10, 0, 96)
    finderBtn.BackgroundColor3 = Color3.fromRGB(60, 30, 110)
    finderBtn.BorderSizePixel = 0
    finderBtn.Text = "NEW PLAYER SERVER FINDER"
    finderBtn.Font = Enum.Font.GothamBold
    finderBtn.TextSize = 11
    finderBtn.TextColor3 = Color3.fromRGB(245, 235, 255)
    finderBtn.Parent = frame
    Instance.new("UICorner", finderBtn).CornerRadius = UDim.new(0, 6)

    local finderStroke = Instance.new("UIStroke", finderBtn)
    finderStroke.Color = Color3.fromRGB(160, 100, 255)
    finderStroke.Thickness = 1
    finderStroke.Transparency = 0.25
    finderStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    finderBtn.MouseEnter:Connect(function()
        finderBtn.BackgroundColor3 = Color3.fromRGB(90, 50, 160)
    end)
    finderBtn.MouseLeave:Connect(function()
        finderBtn.BackgroundColor3 = Color3.fromRGB(60, 30, 110)
    end)

    -- ★ Server Finder 本体（リトライ対応版）
    local finderBusy = false  -- ★ 二重起動防止 & リトライ用フラグ
    local finderTimeout = nil

    local function resetFinderBtn()
        if finderTimeout then
            task.cancel(finderTimeout)
            finderTimeout = nil
        end
        finderBusy = false
        if finderBtn and finderBtn.Parent then
            finderBtn.Text = "NEW PLAYER SERVER FINDER"
            finderBtn.BackgroundColor3 = Color3.fromRGB(60, 30, 110)
            finderBtn.Active = true
        end
    end

    finderBtn.MouseButton1Click:Connect(function()
        -- ★ 押せる状態かチェック
        if finderBusy then
            -- もう一度押されたら強制リセット
            resetFinderBtn()
            return
        end

        finderBusy = true
        finderBtn.Text = "SEARCHING..."
        finderBtn.BackgroundColor3 = Color3.fromRGB(40, 20, 80)

        -- ★ 8秒経ったら強制的にボタンを戻す（安全弁）
        finderTimeout = task.delay(8, function()
            if finderBusy then
                finderBtn.Text = "TIMEOUT - TAP TO RETRY"
                finderBtn.BackgroundColor3 = Color3.fromRGB(80, 30, 30)
                finderBusy = false
                finderTimeout = nil
            end
        end)

        task.spawn(function()
            local TeleportService = game:GetService("TeleportService")
            local HttpService = game:GetService("HttpService")
            local Players = game:GetService("Players")
            local PLACE_ID = 96342491571673

            local function getServers(cursor)
                local url = "https://games.roblox.com/v1/games/" .. PLACE_ID .. "/servers/Public?sortOrder=Asc&limit=100"
                if cursor and cursor ~= "" then
                    url = url .. "&cursor=" .. cursor
                end
                local ok, result = pcall(function()
                    return HttpService:JSONDecode(game:HttpGet(url))
                end)
                if not ok then return nil end
                return result
            end

            local function findServer()
                local best = nil
                local cursor = ""
                repeat
                    local data = getServers(cursor)
                    if not data or not data.data then break end
                    for _, server in ipairs(data.data) do
                        local n = server.playing
                        if n ~= nil and n <= 2 then
                            if n == 1 then
                                return server
                            end
                            if best == nil or n < best.playing then
                                best = server
                            end
                        end
                    end
                    cursor = data.nextPageCursor or ""
                until cursor == "" or cursor == nil
                return best
            end

            local server = findServer()

            -- ★ タイムアウトで既にリセット済みなら中断
            if not finderBusy then
                return
            end

            if server then
                finderBtn.Text = "JOINING..."
                finderBtn.BackgroundColor3 = Color3.fromRGB(40, 20, 80)
                print("[ServerFinder] Joining server with " .. server.playing .. " players")
                task.wait(0.3)

                local ok = pcall(function()
                    TeleportService:TeleportToPlaceInstance(PLACE_ID, server.id, Players.LocalPlayer)
                end)

                if not ok then
                    -- ★ テレポート失敗 → リトライ可能に
                    resetFinderBtn()
                    finderBtn.Text = "FAILED - TAP TO RETRY"
                    finderBtn.BackgroundColor3 = Color3.fromRGB(80, 30, 30)
                    finderBusy = false
                    if finderTimeout then task.cancel(finderTimeout) finderTimeout = nil end
                end
                -- 成功した場合はテレポートされるので何もしない
            else
                -- ★ サーバー見つからず → リトライ可能に
                resetFinderBtn()
                finderBtn.Text = "NO SERVER - TAP TO RETRY"
                finderBtn.BackgroundColor3 = Color3.fromRGB(80, 30, 30)
                finderBusy = false
                if finderTimeout then task.cancel(finderTimeout) finderTimeout = nil end
                print("[ServerFinder] No servers found under 2 players")
            end
        end)
    end)

    -- ドラッグ + 位置保存
    local dragging, dragStart, startPos = false, nil, nil
    frame.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = frame.Position
        end
    end)
    frame.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            if dragging and dragStart and startPos then
                local delta = input.Position - dragStart
                frame.Position = UDim2.new(
                    startPos.X.Scale,
                    startPos.X.Offset + delta.X,
                    startPos.Y.Scale,
                    startPos.Y.Offset + delta.Y
                )
            end
        end
    end)
    game:GetService("UserInputService").InputEnded:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            if dragging then
                dragging = false
                i.Positions = i.Positions or {}
                i.Positions.ServerJobID = {
                    X = frame.Position.X.Scale,
                    Y = frame.Position.Y.Scale,
                    OffsetX = frame.Position.X.Offset,
                    OffsetY = frame.Position.Y.Offset,
                }
                if U then U() end
            end
        end
    end)
end)
-- ============================================================
-- [追加] DROP + NEXT BASE + SLOT ESP + INFINITE JUMP
-- 中身は全部提供されたソースそのまま
-- UI: 紫テーマ・行スタイル・モバイル対応
-- ============================================================
task.spawn(function()
    -- ※ モバイルでも表示させるため `if d then return end` を削除

    --// Services
    local Players = game:GetService("Players")
    local RunService = game:GetService("RunService")
    local UserInputService = game:GetService("UserInputService")
    local TweenService = game:GetService("TweenService")
    local player = Players.LocalPlayer

    -- ============================================================
    -- [DROP] 元ソースそのまま
    -- ============================================================
    local dropEnabled = false
    local _wfConns = {}

    local function toggleDrop(state)
        dropEnabled = state
        if dropEnabled then
            local colConn = RunService.Stepped:Connect(function()
                if not dropEnabled then return end
                for _, p in ipairs(Players:GetPlayers()) do
                    if p ~= player and p.Character then
                        for _, part in ipairs(p.Character:GetChildren()) do
                            if part:IsA("BasePart") then
                                part.CanCollide = false
                            end
                        end
                    end
                end
            end)
            table.insert(_wfConns, colConn)
            task.spawn(function()
                while dropEnabled do
                    RunService.Heartbeat:Wait()
                    local c = player.Character
                    local root = c and c:FindFirstChild("HumanoidRootPart")
                    if not root then continue end
                    local vel = root.Velocity
                    root.Velocity = vel * 10000 + Vector3.new(0, 10000, 0)
                    RunService.RenderStepped:Wait()
                    if root and root.Parent then root.Velocity = vel end
                    RunService.Stepped:Wait()
                    if root and root.Parent then
                        root.Velocity = vel + Vector3.new(0, 0.1, 0)
                    end
                end
            end)
        else
            for _, c in ipairs(_wfConns) do
                if typeof(c) == "RBXScriptConnection" then c:Disconnect() end
            end
            _wfConns = {}
        end
    end

    -- ============================================================
    -- [Infinite Jump] 提供されたソースそのまま
    -- ============================================================
    if _G.__InfJumpCleanup then pcall(_G.__InfJumpCleanup) end
    local JUMP_POWER = 60
    local infJumpConnection = nil
    local infJumpEnabled = false

    local function infJumpStart()
        if infJumpConnection then return end
        infJumpConnection = UserInputService.JumpRequest:Connect(function()
            if not infJumpEnabled then return end
            local character = player.Character
            if character then
                local hrp = character:FindFirstChild("HumanoidRootPart")
                if hrp then
                    local currentVel = hrp.AssemblyLinearVelocity
                    hrp.AssemblyLinearVelocity = Vector3.new(currentVel.X, JUMP_POWER, currentVel.Z)
                end
            end
        end)
    end

    local function infJumpStop()
        if infJumpConnection then
            infJumpConnection:Disconnect()
            infJumpConnection = nil
        end
    end

    _G.__InfJumpSetActive = function(state)
        infJumpEnabled = state
        if state then
            infJumpStart()
        else
            infJumpStop()
        end
    end

    _G.__InfJumpCleanup = function()
        infJumpStop()
        _G.__InfJumpSetActive = nil
        _G.__InfJumpCleanup = nil
    end

    -- ============================================================
    -- [Next Base Checker] 提供されたソース + ON/OFF制御
    -- ============================================================
    if _G.__NextBaseCleanup then pcall(_G.__NextBaseCleanup) end
    local CoreGui = game:GetService("CoreGui")
    local Plots = workspace:WaitForChild("Plots")
    local BASE_POSITIONS = {
        Vector3.new(-342.439, 10.399, 113.107),
        Vector3.new(-342.439, 10.465,   6.107),
        Vector3.new(-476.752, 10.465, 114.107),
        Vector3.new(-476.752, 10.465,   7.107),
        Vector3.new(-342.440, 10.464, 220.107),
        Vector3.new(-476.752, 10.465, 221.107),
        Vector3.new(-342.439, 10.465,-100.893),
        Vector3.new(-476.752, 10.465, -99.893),
    }
    local MATCH_TOL = 6
    local EMPTY_TEXT = "Empty Base"
    local ARROW = utf8.char(0x2B07)
    local function baseIndexFor(model)
        local ok, cf = pcall(function() return (model:GetBoundingBox()) end)
        if not ok then return nil end
        local p, bestI, bestD = cf.Position
        for i, bp in ipairs(BASE_POSITIONS) do
            local dx, dz = p.X - bp.X, p.Z - bp.Z
            local d = math.sqrt(dx * dx + dz * dz)
            if not bestD or d < bestD then bestI, bestD = i, d end
        end
        return (bestD and bestD <= MATCH_TOL) and bestI or nil
    end
    local bases = {}
    local connected = {}
    local conns = {}
    local anchor = Instance.new("Part")
    anchor.Name = "__NextBaseAnchor"
    anchor.Anchored, anchor.CanCollide, anchor.CanQuery, anchor.CanTouch = true, false, false, false
    anchor.Transparency = 1
    anchor.Size = Vector3.new(1, 1, 1)
    anchor.Parent = CoreGui
    local bb = Instance.new("BillboardGui")
    bb.Name = "NextBaseBillboard"
    bb.Adornee = anchor
    bb.Size = UDim2.fromScale(32, 13)
    bb.StudsOffset = Vector3.new(0, 10, 0)
    bb.MaxDistance = math.huge
    bb.AlwaysOnTop = true
    bb.LightInfluence = 0
    bb.Enabled = false
    bb.Parent = anchor
    local top = Instance.new("TextLabel", bb)
    top.BackgroundTransparency = 1
    top.AnchorPoint = Vector2.new(0.5, 0.5)
    top.Position = UDim2.fromScale(0.5, 0.30)
    top.Size = UDim2.fromScale(0.95, 0.50)
    top.Font = Enum.Font.GothamBlack
    top.Text = ARROW .. "  NEXT  " .. ARROW
    top.TextScaled = true
    top.TextColor3 = Color3.fromRGB(170, 85, 255)
    top.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    top.TextStrokeTransparency = 0
    local bottom = Instance.new("TextLabel", bb)
    bottom.BackgroundTransparency = 1
    bottom.AnchorPoint = Vector2.new(0.5, 0.5)
    bottom.Position = UDim2.fromScale(0.5, 0.72)
    bottom.Size = UDim2.fromScale(0.95, 0.42)
    bottom.Font = Enum.Font.GothamBlack
    bottom.Text = "EMPTY BASE"
    bottom.TextScaled = true
    bottom.TextColor3 = Color3.fromRGB(255, 255, 255)
    bottom.TextStrokeColor3 = Color3.fromRGB(0, 0, 0)
    bottom.TextStrokeTransparency = 0

    local nextBaseActive = false

    local function isEmpty(label)
        return (label.Text:gsub("^%s+", ""):gsub("%s+$", "")) == EMPTY_TEXT
    end
    local function recompute()
        if not nextBaseActive then
            bb.Enabled = false
            return
        end
        local targetIdx
        for i = 1, #BASE_POSITIONS do
            local b = bases[i]
            if b and b.label and isEmpty(b.label) then targetIdx = i break end
        end
        if targetIdx then
            anchor.CFrame = bases[targetIdx].cf
            bb.Enabled = true
        else
            bb.Enabled = false
        end
    end
    local function connectLabel(label)
        if connected[label] then return end
        connected[label] = true
        table.insert(conns, label:GetPropertyChangedSignal("Text"):Connect(recompute))
    end
    local function scanNextBase()
        for _, plot in ipairs(Plots:GetChildren()) do
            local sign  = plot:FindFirstChild("PlotSign")
            local model = sign and sign:FindFirstChild("Model")
            local gui   = sign and sign:FindFirstChild("SurfaceGui")
            local fr    = gui and gui:FindFirstChild("Frame")
            local label = fr and fr:FindFirstChild("TextLabel")
            if model and label then
                local idx = baseIndexFor(model)
                if idx then
                    bases[idx] = { label = label, cf = (select(1, model:GetBoundingBox())) }
                    connectLabel(label)
                end
            end
        end
        recompute()
    end
    scanNextBase()
    table.insert(conns, Plots.DescendantAdded:Connect(function(d)
        if d:IsA("TextLabel") then task.defer(scanNextBase) end
    end))
    table.insert(conns, Plots.ChildAdded:Connect(function() task.defer(scanNextBase) end))
    _G.__NextBaseCleanup = function()
        for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
        if anchor then anchor:Destroy() end
        _G.__NextBaseCleanup = nil
    end

    _G.__NextBaseSetActive = function(state)
        nextBaseActive = state
        if state then
            scanNextBase()
            recompute()
        else
            bb.Enabled = false
        end
    end

    -- ============================================================
    -- [Slot ESP] startPodiumESP ロジック（スロット番号付き / BLACK）
    -- ============================================================
    if _G.__SlotESPCleanup then pcall(_G.__SlotESPCleanup) end

    local RS_Slot = game:GetService("RunService")
    local hui_Slot = (gethui and gethui()) or game:GetService("CoreGui")
    local SlotPlots = workspace:WaitForChild("Plots")

    local function cam_Slot() return workspace.CurrentCamera end

    -- ★ BLACK テーマ設定
    local MARK   = Color3.fromRGB(15, 15, 15)      -- 黒（ESP枠・塗り）
    local WHITE  = Color3.fromRGB(255, 255, 255)   -- スロット番号の文字色
    local LABEL_BG = Color3.fromRGB(245, 245, 245) -- ★ ラベル背景（白系で黒文字が映える）
    local LABEL_STROKE = Color3.fromRGB(0, 0, 0)   -- ★ ラベルの縁取り（黒）
    local SHOW_NUMBERS = true
    local COLLIDE = true
    local FILL_T, INNER_T, THICK = 0.55, 0.42, 0.05
    local PULSE_SPEED, PULSE_AMOUNT = 2, 0.12
    local OUTER = Vector3.new(6, 0.25, 6)
    local INNER_SZ = Vector3.new(4, 0.25, 4)
    local INNER_UP = 0.25

    -- スロット座標テンプレート
    local TEMPLATE = {
        { 18.500,  1.531, -14.476,  90}, { 18.500,  1.531,  -6.976,  90}, { 18.500,  1.531,   0.524,  90},
        { 18.500,  1.531,   8.024,  90}, { 18.500,  1.531,  15.524,  90},
        {-18.536,  1.531,  15.524, -90}, {-18.536,  1.531,   8.024, -90}, {-18.536,  1.531,   0.524, -90},
        {-18.536,  1.531,  -6.976, -90}, {-18.536,  1.531, -14.476, -90},
        { 18.500, 19.531, -14.476,  90}, { 18.500, 19.531,  -6.976,  90}, { 18.500, 19.531,   0.524,  90},
        { 18.500, 19.531,   8.024,  90}, { 18.500, 19.531,  15.524,  90},
        {-18.380, 19.531, -14.452, -90}, {-18.380, 19.531,  -6.952, -90}, {-18.380, 19.531,   0.548, -90},
        { 18.500, 36.531, -12.476,  90}, { 18.500, 36.531,  -4.976,  90}, { 18.500, 36.531,   2.524,  90},
        { 18.500, 36.531,  10.024,  90}, { 18.500, 36.531,  17.524,  90},
        {-18.472, 36.531, -12.501, -90}, {-18.471, 36.531,  -5.001, -90}, {-18.471, 36.531,   2.499, -90},
        {-18.471, 36.531,   9.999, -90}, {-18.471, 36.531,  17.499, -90},
    }

    local _rng = Random.new(os.clock() * 1e6)
    local _POOL = { "Part", "Mesh", "MeshPart", "Union", "Wedge", "Cylinder", "Model", "Frame", "Handle", "Body", "Root" }
    local function fakeName() return _POOL[_rng:NextInteger(1, #_POOL)] end

    local markers, fills, conns = {}, {}, {}
    local collideParts, labelAnchors, labelsByPlot = {}, {}, {}
    local currentPlot, alive, pending = nil, true, false

    local function keep(x) markers[#markers + 1] = x; x.Parent = hui_Slot; return x end

    local function clearAll()
        for _, m in ipairs(markers) do pcall(function() m:Destroy() end) end
        table.clear(markers); table.clear(fills)
        for _, p in ipairs(collideParts) do pcall(function() p:Destroy() end) end
        table.clear(collideParts)
        for _, p in ipairs(labelAnchors) do pcall(function() p:Destroy() end) end
        table.clear(labelAnchors); table.clear(labelsByPlot)
        currentPlot = nil
    end

    local function box(adornee, cf, size, color, trans, isFill)
        local a = Instance.new("BoxHandleAdornment")
        a.Adornee = adornee
        a.Size = size
        a.CFrame = cf
        a.Color3 = color
        a.Transparency = trans
        a.AlwaysOnTop = true
        a.ZIndex = 0
        keep(a)
        if isFill then fills[#fills + 1] = { a = a, base = trans } end
        return a
    end

    local function edges(root, cf, size, color)
        local t = THICK * 1.6
        local hx, hz, y = size.X * 0.5, size.Z * 0.5, size.Y * 0.5
        box(root, cf * CFrame.new(0, y,  hz), Vector3.new(size.X, t, t), color, 0)
        box(root, cf * CFrame.new(0, y, -hz), Vector3.new(size.X, t, t), color, 0)
        box(root, cf * CFrame.new( hx, y, 0), Vector3.new(t, t, size.Z), color, 0)
        box(root, cf * CFrame.new(-hx, y, 0), Vector3.new(t, t, size.Z), color, 0)
    end

    local function anchorAt(worldCF, collidable)
        local c = cam_Slot()
        if not c then return nil end
        local a = Instance.new("Part")
        a.Name = fakeName()
        a.Anchored = true
        a.CanCollide = collidable and true or false
        a.CanQuery = false
        a.CanTouch = false
        a.CastShadow = false
        a.Massless = true
        a.Transparency = 1
        a.Size = collidable and OUTER or Vector3.new(0.1, 0.1, 0.1)
        a.CFrame = worldCF
        a.Parent = c
        if collidable then
            collideParts[#collideParts + 1] = a
        else
            labelAnchors[#labelAnchors + 1] = a
        end
        return a
    end

    -- ★ スロット番号ラベル（BLACK 版：白背景＋黒文字）
    local function labelFor(plot, adornee, slotNum, color)
        if not SHOW_NUMBERS then return end
        local bg = Instance.new("BillboardGui")
        bg.Adornee = adornee
        bg.Size = UDim2.new(2.2, 20, 1.35, 12)
        bg.StudsOffset = Vector3.new(0, 3.2, 0)
        bg.AlwaysOnTop = true
        bg.LightInfluence = 0
        bg.MaxDistance = 400
        bg.Enabled = false

        local panel = Instance.new("Frame", bg)
        panel.Size = UDim2.fromScale(1, 1)
        -- ★ 背景を白系に
        panel.BackgroundColor3 = LABEL_BG
        panel.BackgroundTransparency = 0.15
        panel.BorderSizePixel = 0
        Instance.new("UICorner", panel).CornerRadius = UDim.new(0.3, 0)

        -- ★ 縁取りは黒
        local glow = Instance.new("UIStroke", panel)
        glow.Color = LABEL_STROKE
        glow.Thickness = 3
        glow.Transparency = 0.15
        glow.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

        -- ★ 文字は黒
        local num = Instance.new("TextLabel", panel)
        num.Size = UDim2.fromScale(1, 1)
        num.BackgroundTransparency = 1
        num.Text = tostring(slotNum)
        num.Font = Enum.Font.GothamBlack
        num.TextScaled = true
        num.TextColor3 = Color3.fromRGB(0, 0, 0)

        local pad = Instance.new("UIPadding", num)
        pad.PaddingLeft = UDim.new(0.1, 0)
        pad.PaddingRight = UDim.new(0.1, 0)
        pad.PaddingTop = UDim.new(0.08, 0)
        pad.PaddingBottom = UDim.new(0.08, 0)

        local cons = Instance.new("UITextSizeConstraint", num)
        cons.MaxTextSize = 500
        cons.MinTextSize = 6

        -- 数字の縁取り（白で黒文字を強調）
        local ns = Instance.new("UIStroke", num)
        ns.Color = Color3.fromRGB(255, 255, 255)
        ns.Thickness = 1.5
        ns.LineJoinMode = Enum.LineJoinMode.Round

        keep(bg)
        labelsByPlot[plot] = labelsByPlot[plot] or {}
        table.insert(labelsByPlot[plot], bg)
    end

    local function build()
        if not alive then return end
        clearAll()
        for _, plot in ipairs(SlotPlots:GetChildren()) do
            local root = plot:FindFirstChild("MainRoot")
            if root then
                for idx = 1, #TEMPLATE do
                    local e = TEMPLATE[idx]
                    local worldCF = root.CFrame * (
                        CFrame.new(e[1], e[2], e[3])
                        * CFrame.Angles(0, math.rad(e[4]), 0)
                    )
                    local a = anchorAt(worldCF, false)
                    if a then
                        box(a, CFrame.new(), OUTER, MARK, FILL_T, true)
                        box(a, CFrame.new(0, INNER_UP, 0), INNER_SZ, MARK, INNER_T, true)
                        edges(a, CFrame.new(), OUTER, MARK)
                        if COLLIDE then anchorAt(worldCF, true) end
                        labelFor(plot, a, idx, MARK)
                    end
                end
            end
        end
    end

    local function findCurrentPlot()
        local char = player.Character
        local hrp = char and char:FindFirstChild("HumanoidRootPart")
        if not hrp then return nil end
        local pos = hrp.Position
        local best, bestDist = nil, math.huge
        for _, plot in ipairs(SlotPlots:GetChildren()) do
            local root = plot:FindFirstChild("MainRoot")
            if root then
                local d = (root.Position - pos).Magnitude
                if d < bestDist then best, bestDist = plot, d end
            end
        end
        if bestDist > 100 then return nil end
        return best
    end

    local function updateVisibility()
        local newPlot = findCurrentPlot()
        if newPlot == currentPlot then return end
        currentPlot = newPlot
        for plot, list in pairs(labelsByPlot) do
            local show = (plot == currentPlot)
            for _, bg in ipairs(list) do
                if bg and bg.Parent then bg.Enabled = show end
            end
        end
    end

    local function rebuild()
        if pending or not alive then return end
        pending = true
        task.delay(0.4, function()
            pending = false
            if not alive then return end
            pcall(build)
            pcall(updateVisibility)
        end)
    end

    local function watch(plot)
        if not plot:FindFirstChild("MainRoot") then
            local root = plot:WaitForChild("MainRoot", 30)
            if root and alive then rebuild() end
        end
    end
    for _, plot in ipairs(SlotPlots:GetChildren()) do task.spawn(watch, plot) end

    table.insert(conns, SlotPlots.ChildAdded:Connect(function(plot)
        task.spawn(watch, plot)
        rebuild()
    end))
    table.insert(conns, workspace:GetPropertyChangedSignal("CurrentCamera"):Connect(function()
        if alive then rebuild() end
    end))

    local acc, visAcc = 0, 0
    table.insert(conns, RS_Slot.Heartbeat:Connect(function(dt)
        acc, visAcc = acc + dt, visAcc + dt
        if acc >= 0.05 then
            acc = 0
            local w = math.sin(os.clock() * PULSE_SPEED) * PULSE_AMOUNT
            for _, f in ipairs(fills) do
                if f.a.Parent then
                    f.a.Transparency = math.clamp(f.base + w, 0, 1)
                end
            end
        end
        if visAcc >= 0.5 then
            visAcc = 0
            updateVisibility()
        end
    end))

    _G.__SlotESPActive = false

    _G.__SlotESPSetActive = function(state)
        _G.__SlotESPActive = state
        if state then
            alive = true
            build()
            updateVisibility()
        else
            alive = false
            clearAll()
        end
    end

    _G.__SlotESPCleanup = function()
        alive = false
        for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
        table.clear(conns)
        clearAll()
        _G.__SlotESPCleanup = nil
        _G.__SlotESPSetActive = nil
    end

    -- ============================================================
    -- [UI] 連結パネル（紫テーマ・モバイル対応・キーバインド対応）
    -- ============================================================
    local coreGui = gethui and gethui() or game:GetService("CoreGui")
    local playerGui = player:FindFirstChild("PlayerGui")

    for _, container in ipairs({coreGui, playerGui}) do
        if container then
            local old = container:FindFirstChild("DropToggleGui")
            if old then old:Destroy() end
        end
    end

    local ScreenGui = Instance.new("ScreenGui")
    ScreenGui.Name = "DropToggleGui"
    ScreenGui.Parent = coreGui
    ScreenGui.ResetOnSpawn = false
    ScreenGui.IgnoreGuiInset = true
    ScreenGui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling
    ScreenGui.DisplayOrder = 999

    local C = {
        BG = Color3.fromRGB(10, 10, 12),
        SURF2 = Color3.fromRGB(22, 22, 26),
        TEXT = Color3.fromRGB(240, 240, 245),
        DIM = Color3.fromRGB(150, 150, 160),
        STROKE = Color3.fromRGB(60, 60, 70),
        GLOW = Color3.fromRGB(120, 120, 140),
        ACTIVE1 = Color3.fromRGB(40, 40, 50),
        GREEN1 = Color3.fromRGB(25, 25, 30),
        GREEN_STROKE = Color3.fromRGB(90, 90, 100),
        OFF_BG = Color3.fromRGB(30, 30, 36),
        OFF_TEXT = Color3.fromRGB(120, 120, 130),
    }

    -- ============================================================
    -- キーバインド管理
    -- ============================================================
    i.Keybinds = i.Keybinds or {}
    local keybindConfig = i.Keybinds  -- 永続化用

    -- キー名表示（見やすく）
    local function prettyKey(name)
        if not name or name == "" then return "—" end
        local map = {
            LeftAlt = "ALT", RightAlt = "RALT",
            LeftControl = "CTRL", RightControl = "RCTRL",
            LeftShift = "SHIFT", RightShift = "RSHIFT",
            LeftSuper = "WIN", RightSuper = "RWIN",
        }
        return map[name] or name
    end

    -- ============================================================
    -- ツール状態の永続化
    -- ============================================================
    i.ToolStates = i.ToolStates or {}

    local function saveToolState(name, state)
        i.ToolStates[name] = state
        if U then U() end
    end

    local function loadToolState(name, default)
        local v = i.ToolStates[name]
        if v == nil then return default end
        return v
    end

    -- ============================================================
    -- 自動装備フラグ
    -- ============================================================
    local autoEquipEnabled = false

    local TARGET_TOOLS = {
        ["Bat"] = true,
        ["Flying Carpet"] = true,
        ["Cupid's Wings"] = true,
        ["Santa's Sleigh"] = true,
        ["Witch's Broom"] = true,
    }

    local function autoEquipTool()
        if not autoEquipEnabled then return end
        local character = player.Character
        if not character then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid then return end

        local currentTool = character:FindFirstChildOfClass("Tool")
        if currentTool and TARGET_TOOLS[currentTool.Name] then
            return
        end

        local bat = player.Backpack:FindFirstChild("Bat") or character:FindFirstChild("Bat")
        if bat then
            humanoid:EquipTool(bat)
            return
        end

        local flyingTools = {
            "Flying Carpet",
            "Cupid's Wings",
            "Santa's Sleigh",
            "Witch's Broom",
        }
        for _, toolName in ipairs(flyingTools) do
            local tool = player.Backpack:FindFirstChild(toolName) or character:FindFirstChild(toolName)
            if tool then
                humanoid:EquipTool(tool)
                return
            end
        end
    end

    -- ============================================================
    -- メインフレーム
    -- ============================================================
    local savedPos = i.Positions and i.Positions.DropButton
    local mainFrame = Instance.new("Frame")
    mainFrame.Name = "MainFrame"
    mainFrame.Parent = ScreenGui
    mainFrame.BackgroundColor3 = C.BG
    mainFrame.BorderSizePixel = 0
    mainFrame.AutomaticSize = Enum.AutomaticSize.Y
    mainFrame.Size = UDim2.new(0, 240, 0, 0)
    if savedPos then
        mainFrame.Position = UDim2.new(savedPos.X, savedPos.OffsetX or 0, savedPos.Y, savedPos.OffsetY or 0)
    else
        mainFrame.Position = UDim2.new(0.5, -120, 0.3, 0)
    end

    w(mainFrame)

    Instance.new("UICorner", mainFrame).CornerRadius = UDim.new(0, 12)
    local mainStroke = Instance.new("UIStroke", mainFrame)
    mainStroke.Color = C.STROKE
    mainStroke.Thickness = 1.2
    mainStroke.Transparency = 0.25
    mainStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    local mainPadding = Instance.new("UIPadding", mainFrame)
    mainPadding.PaddingBottom = UDim.new(0, 8)

    local titleBar = Instance.new("Frame", mainFrame)
    titleBar.Name = "TitleBar"
    titleBar.Size = UDim2.new(1, 0, 0, 28)
    titleBar.BackgroundTransparency = 1
    titleBar.ZIndex = 2

    local titleLabel = Instance.new("TextLabel", titleBar)
    titleLabel.BackgroundTransparency = 1
    titleLabel.Size = UDim2.new(1, -16, 1, 0)
    titleLabel.Position = UDim2.new(0, 12, 0, 0)
    titleLabel.Font = Enum.Font.GothamBlack
    titleLabel.Text = "TOOLS"
    titleLabel.TextSize = 11
    titleLabel.TextColor3 = C.DIM
    titleLabel.TextXAlignment = Enum.TextXAlignment.Left
    titleLabel.ZIndex = 2

    local list = Instance.new("Frame", mainFrame)
    list.Name = "List"
    list.BackgroundTransparency = 1
    list.Position = UDim2.new(0, 8, 0, 30)
    list.Size = UDim2.new(1, -16, 0, 0)
    list.AutomaticSize = Enum.AutomaticSize.Y
    list.ZIndex = 2
    local listLayout = Instance.new("UIListLayout", list)
    listLayout.Padding = UDim.new(0, 6)
    listLayout.SortOrder = Enum.SortOrder.LayoutOrder

    -- ============================================================
    -- キーバインド設定ボタン生成
    -- ============================================================
    local keybindButtons = {}  -- name -> button

    local function makeKeyButton(name, row)
        local btn = Instance.new("TextButton", row)
        btn.Name = name .. "Key"
        btn.AutoButtonColor = false
        btn.Size = UDim2.new(0, 42, 0, 22)
        btn.Position = UDim2.new(1, -46, 0.5, -11)
        btn.BackgroundColor3 = C.OFF_BG
        btn.BorderSizePixel = 0
        btn.Text = prettyKey(keybindConfig[name])
        btn.Font = Enum.Font.GothamBold
        btn.TextSize = 9
        btn.TextColor3 = C.TEXT
        btn.ZIndex = 4
        btn.Active = true
        Instance.new("UICorner", btn).CornerRadius = UDim.new(0, 5)
        local s = Instance.new("UIStroke", btn)
        s.Color = C.STROKE
        s.Thickness = 1
        s.Transparency = 0.5
        s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

        -- ホバー
        btn.MouseEnter:Connect(function()
            TweenService:Create(btn, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(70, 40, 110)}):Play()
        end)
        btn.MouseLeave:Connect(function()
            TweenService:Create(btn, TweenInfo.new(0.14), {BackgroundColor3 = C.OFF_BG}):Play()
        end)

        -- クリック → キー入力待ち
        local listening = false
        local listenConn = nil
        btn.MouseButton1Click:Connect(function()
            if listening then
                -- キャンセル
                listening = false
                if listenConn then listenConn:Disconnect() listenConn = nil end
                btn.Text = prettyKey(keybindConfig[name])
                btn.TextColor3 = C.TEXT
                return
            end
            listening = true
            btn.Text = "..."
            btn.TextColor3 = C.GLOW

            listenConn = UserInputService.InputBegan:Connect(function(input, gameProcessed)
                if gameProcessed then return end
                if input.UserInputType ~= Enum.UserInputType.Keyboard then return end

                local keyName = input.KeyCode.Name
                -- Backspace で削除
                if keyName == "Backspace" or keyName == "Delete" then
                    keybindConfig[name] = nil
                    btn.Text = "—"
                else
                    keybindConfig[name] = keyName
                    btn.Text = prettyKey(keyName)
                end
                btn.TextColor3 = C.TEXT
                listening = false
                if listenConn then listenConn:Disconnect() listenConn = nil end
                if U then U() end  -- 保存
            end)
        end)

        keybindButtons[name] = btn
        return btn
    end

    -- ============================================================
    -- キー入力監視（グローバル）
    -- ============================================================
    local keyActions = {}  -- name -> function

    UserInputService.InputBegan:Connect(function(input, gameProcessed)
        if gameProcessed then return end
        if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
        local keyName = input.KeyCode.Name
        for name, btn in pairs(keybindButtons) do
            if keybindConfig[name] == keyName then
                -- キーが一致 → アクション実行
                local action = keyActions[name]
                if action then
                    task.spawn(action)
                end
            end
        end
    end)
    -- ============================================================
    -- 行生成関数（キーボタン付き）
    -- ============================================================
    local function makeRow(name, label, order)
        local row = Instance.new("Frame")
        row.Name = name .. "Row"
        row.Parent = list
        row.BackgroundColor3 = C.SURF2
        row.BackgroundTransparency = 0.02
        row.BorderSizePixel = 0
        row.Size = UDim2.new(1, 0, 0, 34)
        row.LayoutOrder = order
        row.ZIndex = 3
        Instance.new("UICorner", row).CornerRadius = UDim.new(0, 8)
        local rowStroke = Instance.new("UIStroke", row)
        rowStroke.Color = C.STROKE
        rowStroke.Thickness = 1
        rowStroke.Transparency = 0.45
        rowStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

        local textLabel = Instance.new("TextLabel", row)
        textLabel.BackgroundTransparency = 1
        textLabel.Position = UDim2.new(0, 10, 0, 0)
        textLabel.Size = UDim2.new(1, -120, 1, 0)
        textLabel.Font = Enum.Font.GothamBold
        textLabel.Text = label
        textLabel.TextSize = 12
        textLabel.TextColor3 = C.TEXT
        textLabel.TextXAlignment = Enum.TextXAlignment.Left
        textLabel.ZIndex = 4

        -- ★ DROP/ON-OFF ボタン（左側、右寄せ）
        local toggle = Instance.new("TextButton", row)
        toggle.Name = name .. "Toggle"
        toggle.AutoButtonColor = false
        toggle.Size = UDim2.new(0, 64, 0, 22)
        toggle.Position = UDim2.new(1, -118, 0.5, -11)
        toggle.BackgroundColor3 = C.OFF_BG
        toggle.BorderSizePixel = 0
        toggle.Text = ""
        toggle.ZIndex = 4
        toggle.Active = true
        Instance.new("UICorner", toggle).CornerRadius = UDim.new(0, 6)

        local toggleStroke = Instance.new("UIStroke", toggle)
        toggleStroke.Color = C.STROKE
        toggleStroke.Thickness = 1
        toggleStroke.Transparency = 0.5
        toggleStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

        local toggleLabel = Instance.new("TextLabel", toggle)
        toggleLabel.BackgroundTransparency = 1
        toggleLabel.Size = UDim2.new(1, 0, 1, 0)
        toggleLabel.Font = Enum.Font.GothamBold
        toggleLabel.Text = "OFF"
        toggleLabel.TextSize = 10
        toggleLabel.TextColor3 = C.OFF_TEXT
        toggleLabel.ZIndex = 5
        toggleLabel.Active = false

        -- ★ KEY ボタン（右側）
        makeKeyButton(name, row)

        row.MouseEnter:Connect(function()
            TweenService:Create(row, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(52, 28, 84)}):Play()
            TweenService:Create(rowStroke, TweenInfo.new(0.14), {Transparency = 0.3}):Play()
        end)
        row.MouseLeave:Connect(function()
            TweenService:Create(row, TweenInfo.new(0.14), {BackgroundColor3 = C.SURF2}):Play()
            TweenService:Create(rowStroke, TweenInfo.new(0.14), {Transparency = 0.45}):Play()
        end)

        local function setState(state)
            if state then
                toggle.BackgroundColor3 = C.GREEN1
                toggleLabel.Text = "ON"
                toggleLabel.TextColor3 = Color3.fromRGB(232, 255, 240)
                toggleStroke.Color = C.GREEN_STROKE
                toggleStroke.Transparency = 0.22
                rowStroke.Transparency = 0.3
            else
                toggle.BackgroundColor3 = C.OFF_BG
                toggleLabel.Text = "OFF"
                toggleLabel.TextColor3 = C.OFF_TEXT
                toggleStroke.Color = C.STROKE
                toggleStroke.Transparency = 0.5
                rowStroke.Transparency = 0.45
            end
        end

        return {
            row = row,
            label = textLabel,
            toggle = toggle,
            toggleStroke = toggleStroke,
            toggleLabel = toggleLabel,
            setState = setState,
        }
    end

    -- ============================================================
    -- DROP 行（ボタン）
    -- ============================================================
    local dropRow = makeRow("Drop", "DROP", 1)
    dropRow.toggle.BackgroundColor3 = C.ACTIVE1
    dropRow.toggleLabel.Text = "DROP"
    dropRow.toggleLabel.TextColor3 = C.TEXT
    dropRow.toggleStroke.Color = C.GLOW
    dropRow.toggleStroke.Transparency = 0.3

    local function fireDrop()
        task.spawn(function()
            dropRow.toggleLabel.Text = "..."
            dropRow.toggle.BackgroundColor3 = C.GLOW
            dropRow.toggleStroke.Color = Color3.fromRGB(255, 255, 255)
            dropRow.toggleStroke.Transparency = 0.1
            toggleDrop(true)
            task.wait(0.4)
            toggleDrop(false)
            if dropRow and dropRow.row and dropRow.row.Parent then
                dropRow.toggleLabel.Text = "DROP"
                dropRow.toggle.BackgroundColor3 = C.ACTIVE1
                dropRow.toggleStroke.Color = C.GLOW
                dropRow.toggleStroke.Transparency = 0.3
            end
        end)
    end
    keyActions["Drop"] = fireDrop

    dropRow.toggle.MouseButton1Click:Connect(function()
        fireDrop()
    end)

    dropRow.toggle.MouseEnter:Connect(function()
        TweenService:Create(dropRow.toggle, TweenInfo.new(0.14), {BackgroundColor3 = C.GLOW}):Play()
    end)
    dropRow.toggle.MouseLeave:Connect(function()
        TweenService:Create(dropRow.toggle, TweenInfo.new(0.14), {BackgroundColor3 = C.ACTIVE1}):Play()
    end)

    -- ============================================================
    -- NEXT BASE CHECKER 行（トグル）
    -- ============================================================
    local nextBaseRow = makeRow("NextBase", "Next Base ESP", 2)
    local nextBaseEnabled = loadToolState("NextBase", false)
    nextBaseRow.setState(nextBaseEnabled)
    if _G.__NextBaseSetActive then _G.__NextBaseSetActive(nextBaseEnabled) end

    local function toggleNextBase()
        nextBaseEnabled = not nextBaseEnabled
        nextBaseRow.setState(nextBaseEnabled)
        if _G.__NextBaseSetActive then
            _G.__NextBaseSetActive(nextBaseEnabled)
        end
        saveToolState("NextBase", nextBaseEnabled)
    end
    keyActions["NextBase"] = toggleNextBase
    nextBaseRow.toggle.MouseButton1Click:Connect(toggleNextBase)

    -- ============================================================
    -- SLOT ESP 行（トグル）
    -- ============================================================
    local slotEspRow = makeRow("SlotESP", "Slot ESP", 3)
    local slotEspEnabled = loadToolState("SlotESP", false)
    slotEspRow.setState(slotEspEnabled)
    if _G.__SlotESPSetActive then _G.__SlotESPSetActive(slotEspEnabled) end

    local function toggleSlotESP()
        slotEspEnabled = not slotEspEnabled
        slotEspRow.setState(slotEspEnabled)
        if _G.__SlotESPSetActive then
            _G.__SlotESPSetActive(slotEspEnabled)
        end
        saveToolState("SlotESP", slotEspEnabled)
    end
    keyActions["SlotESP"] = toggleSlotESP
    slotEspRow.toggle.MouseButton1Click:Connect(toggleSlotESP)

    -- ============================================================
    -- AUTO EQUIP 行（トグル）
    -- ============================================================
    local autoEquipRow = makeRow("AutoEquip", "Auto Equip", 4)
    autoEquipEnabled = loadToolState("AutoEquip", false)
    autoEquipRow.setState(autoEquipEnabled)

    local function toggleAutoEquip()
        autoEquipEnabled = not autoEquipEnabled
        autoEquipRow.setState(autoEquipEnabled)
        if autoEquipEnabled then
            task.spawn(function()
                task.wait(0.1)
                pcall(autoEquipTool)
            end)
        end
        saveToolState("AutoEquip", autoEquipEnabled)
    end
    keyActions["AutoEquip"] = toggleAutoEquip
    autoEquipRow.toggle.MouseButton1Click:Connect(toggleAutoEquip)

    task.spawn(function()
        while true do
            task.wait(0.1)
            if autoEquipEnabled and slotEspEnabled then
                pcall(autoEquipTool)
            end
        end
    end)

    player.CharacterAdded:Connect(function()
        if autoEquipEnabled and slotEspEnabled then
            task.wait(0.5)
            pcall(autoEquipTool)
        end
    end)

    -- ============================================================
    -- CARPET SPEED 行（トグル + Speed/Jump 入力付き・縦並び）
    -- ============================================================
    local carpetConfig = {
        Enabled = false,
        SpeedValue = 80,
        JumpValue = 35,
    }

    if isfile and isfile("RudesCarpetConfig.json") then
        local ok, decoded = pcall(function()
            return game:GetService("HttpService"):JSONDecode(readfile("RudesCarpetConfig.json"))
        end)
        if ok and decoded then
            carpetConfig.Enabled = decoded.Enabled or carpetConfig.Enabled
            carpetConfig.SpeedValue = decoded.SpeedValue or carpetConfig.SpeedValue
            carpetConfig.JumpValue = decoded.JumpValue or carpetConfig.JumpValue
        end
    end

    local function saveCarpetConfig()
        if writefile then
            pcall(function()
                writefile("RudesCarpetConfig.json", game:GetService("HttpService"):JSONEncode(carpetConfig))
            end)
        end
    end

    local function removeAccessories(character)
        if not character then return end
        for _, item in ipairs(character:GetChildren()) do
            if item:IsA("Accessory") then
                item:Destroy()
            end
        end
    end
    if player.Character then
        removeAccessories(player.Character)
    end
    player.CharacterAdded:Connect(removeAccessories)

    local function equipFlyingGear()
        local character = player.Character
        if not character then return end
        local humanoid = character:FindFirstChildOfClass("Humanoid")
        if not humanoid then return end

        local flyingTools = {
            "Flying Carpet",
            "Cupid's Wings",
            "Santa's Sleigh",
            "Witch's Broom",
        }
        for _, toolName in ipairs(flyingTools) do
            local tool = player.Backpack:FindFirstChild(toolName) or character:FindFirstChild(toolName)
            if tool then
                humanoid:EquipTool(tool)
                return
            end
        end
    end

    RunService.Heartbeat:Connect(function()
        if not carpetConfig.Enabled then return end
        local Character = player.Character
        local Humanoid = Character and Character:FindFirstChildOfClass("Humanoid")
        local RootPart = Character and Character:FindFirstChild("HumanoidRootPart")
        if Humanoid and RootPart then
            if Humanoid.MoveDirection.Magnitude > 0 then
                RootPart.Velocity = Vector3.new(
                    Humanoid.MoveDirection.X * carpetConfig.SpeedValue,
                    RootPart.Velocity.Y,
                    Humanoid.MoveDirection.Z * carpetConfig.SpeedValue
                )
            end
            Humanoid.UseJumpPower = true
            Humanoid.JumpPower = carpetConfig.JumpValue
            if Humanoid.Health > 0 then
                local CurrentTool = Character:FindFirstChildOfClass("Tool")
                if not CurrentTool or CurrentTool.Name ~= "Flying Carpet" then
                    local Backpack = player:FindFirstChildOfClass("Backpack")
                    local Carpet = Backpack and Backpack:FindFirstChild("Flying Carpet")
                    if Carpet then
                        Humanoid:EquipTool(Carpet)
                    end
                end
            end
        end
    end)

    -- ============================================================
    -- CARPET SPEED 行（カスタム、KEY ボタン付き）
    -- ============================================================
    local carpetRow = Instance.new("Frame")
    carpetRow.Name = "CarpetSpeedRow"
    carpetRow.Parent = list
    carpetRow.BackgroundColor3 = C.SURF2
    carpetRow.BackgroundTransparency = 0.02
    carpetRow.BorderSizePixel = 0
    carpetRow.Size = UDim2.new(1, 0, 0, 86)
    carpetRow.LayoutOrder = 5
    carpetRow.ZIndex = 3
    Instance.new("UICorner", carpetRow).CornerRadius = UDim.new(0, 8)
    local carpetRowStroke = Instance.new("UIStroke", carpetRow)
    carpetRowStroke.Color = C.STROKE
    carpetRowStroke.Thickness = 1
    carpetRowStroke.Transparency = 0.45
    carpetRowStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    -- ★ UIPadding を完全に削除（ボタン位置を他行と揃えるため）
    -- （パディングは各要素の Position で個別に調整）

    -- タイトルラベル（carpetRow に直接追加）
    local carpetLabel = Instance.new("TextLabel", carpetRow)
    carpetLabel.Name = "CarpetLabel"
    carpetLabel.BackgroundTransparency = 1
    carpetLabel.Position = UDim2.new(0, 10, 0, 6)
    carpetLabel.Size = UDim2.new(1, -120, 0, 22)
    carpetLabel.Font = Enum.Font.GothamBold
    carpetLabel.Text = "Carpet Speed"
    carpetLabel.TextSize = 12
    carpetLabel.TextColor3 = C.TEXT
    carpetLabel.TextXAlignment = Enum.TextXAlignment.Left
    carpetLabel.ZIndex = 4

    -- ★ トグルボタン（carpetRow に直接追加、他行と同じ座標）
    local carpetToggle = Instance.new("TextButton", carpetRow)
    carpetToggle.Name = "CarpetToggle"
    carpetToggle.AutoButtonColor = false
    carpetToggle.Size = UDim2.new(0, 64, 0, 22)
    carpetToggle.Position = UDim2.new(1, -118, 0, 6)
    carpetToggle.BackgroundColor3 = C.OFF_BG
    carpetToggle.BorderSizePixel = 0
    carpetToggle.Text = ""
    carpetToggle.ZIndex = 4
    carpetToggle.Active = true
    Instance.new("UICorner", carpetToggle).CornerRadius = UDim.new(0, 6)

    local carpetToggleStroke = Instance.new("UIStroke", carpetToggle)
    carpetToggleStroke.Color = C.STROKE
    carpetToggleStroke.Thickness = 1
    carpetToggleStroke.Transparency = 0.5
    carpetToggleStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    local carpetToggleLabel = Instance.new("TextLabel", carpetToggle)
    carpetToggleLabel.BackgroundTransparency = 1
    carpetToggleLabel.Size = UDim2.new(1, 0, 1, 0)
    carpetToggleLabel.Font = Enum.Font.GothamBold
    carpetToggleLabel.Text = "OFF"
    carpetToggleLabel.TextSize = 10
    carpetToggleLabel.TextColor3 = C.OFF_TEXT
    carpetToggleLabel.ZIndex = 5
    carpetToggleLabel.Active = false

    -- ★ KEY ボタン（carpetRow に直接追加、他行と同じ座標）
    local carpetKeyBtn = Instance.new("TextButton", carpetRow)
    carpetKeyBtn.Name = "CarpetSpeedKey"
    carpetKeyBtn.AutoButtonColor = false
    carpetKeyBtn.Size = UDim2.new(0, 42, 0, 22)
    carpetKeyBtn.Position = UDim2.new(1, -46, 0, 6)
    carpetKeyBtn.BackgroundColor3 = C.OFF_BG
    carpetKeyBtn.BorderSizePixel = 0
    carpetKeyBtn.Text = prettyKey(keybindConfig["CarpetSpeed"])
    carpetKeyBtn.Font = Enum.Font.GothamBold
    carpetKeyBtn.TextSize = 9
    carpetKeyBtn.TextColor3 = C.TEXT
    carpetKeyBtn.ZIndex = 4
    carpetKeyBtn.Active = true
    Instance.new("UICorner", carpetKeyBtn).CornerRadius = UDim.new(0, 5)
    local carpetKeyStroke = Instance.new("UIStroke", carpetKeyBtn)
    carpetKeyStroke.Color = C.STROKE
    carpetKeyStroke.Thickness = 1
    carpetKeyStroke.Transparency = 0.5
    carpetKeyStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    -- ホバー
    carpetKeyBtn.MouseEnter:Connect(function()
        TweenService:Create(carpetKeyBtn, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(70, 40, 110)}):Play()
    end)
    carpetKeyBtn.MouseLeave:Connect(function()
        TweenService:Create(carpetKeyBtn, TweenInfo.new(0.14), {BackgroundColor3 = C.OFF_BG}):Play()
    end)

    -- キー入力待ち
    local carpetListening = false
    local carpetListenConn = nil
    carpetKeyBtn.MouseButton1Click:Connect(function()
        if carpetListening then
            carpetListening = false
            if carpetListenConn then carpetListenConn:Disconnect() carpetListenConn = nil end
            carpetKeyBtn.Text = prettyKey(keybindConfig["CarpetSpeed"])
            carpetKeyBtn.TextColor3 = C.TEXT
            return
        end
        carpetListening = true
        carpetKeyBtn.Text = "..."
        carpetKeyBtn.TextColor3 = C.GLOW

        carpetListenConn = UserInputService.InputBegan:Connect(function(input, gameProcessed)
            if gameProcessed then return end
            if input.UserInputType ~= Enum.UserInputType.Keyboard then return end

            local keyName = input.KeyCode.Name
            if keyName == "Backspace" or keyName == "Delete" then
                keybindConfig["CarpetSpeed"] = nil
                carpetKeyBtn.Text = "—"
            else
                keybindConfig["CarpetSpeed"] = keyName
                carpetKeyBtn.Text = prettyKey(keyName)
            end
            carpetKeyBtn.TextColor3 = C.TEXT
            carpetListening = false
            if carpetListenConn then carpetListenConn:Disconnect() carpetListenConn = nil end
            if U then U() end
        end)
    end)

    keybindButtons["CarpetSpeed"] = carpetKeyBtn

    -- Speed ラベル
    local speedLabel = Instance.new("TextLabel", carpetRow)
    speedLabel.Name = "SpeedLabel"
    speedLabel.BackgroundTransparency = 1
    speedLabel.Position = UDim2.new(0, 10, 0, 32)
    speedLabel.Size = UDim2.new(0, 50, 0, 20)
    speedLabel.Font = Enum.Font.GothamBold
    speedLabel.Text = "Speed"
    speedLabel.TextSize = 11
    speedLabel.TextColor3 = C.DIM
    speedLabel.TextXAlignment = Enum.TextXAlignment.Left
    speedLabel.ZIndex = 4

    -- Speed 入力
    local speedInput = Instance.new("TextBox", carpetRow)
    speedInput.Name = "SpeedInput"
    speedInput.Size = UDim2.new(0, 60, 0, 20)
    speedInput.Position = UDim2.new(0, 55, 0, 32)
    speedInput.BackgroundColor3 = Color3.fromRGB(28, 18, 46)
    speedInput.BorderSizePixel = 0
    speedInput.Text = tostring(carpetConfig.SpeedValue)
    speedInput.TextColor3 = C.TEXT
    speedInput.Font = Enum.Font.Gotham
    speedInput.TextSize = 11
    speedInput.ClearTextOnFocus = false
    speedInput.ZIndex = 4
    Instance.new("UICorner", speedInput).CornerRadius = UDim.new(0, 5)

    -- Jump ラベル
    local jumpLabel = Instance.new("TextLabel", carpetRow)
    jumpLabel.Name = "JumpLabel"
    jumpLabel.BackgroundTransparency = 1
    jumpLabel.Position = UDim2.new(0, 10, 0, 58)
    jumpLabel.Size = UDim2.new(0, 50, 0, 20)
    jumpLabel.Font = Enum.Font.GothamBold
    jumpLabel.Text = "Jump"
    jumpLabel.TextSize = 11
    jumpLabel.TextColor3 = C.DIM
    jumpLabel.TextXAlignment = Enum.TextXAlignment.Left
    jumpLabel.ZIndex = 4

    -- Jump 入力
    local jumpInput = Instance.new("TextBox", carpetRow)
    jumpInput.Name = "JumpInput"
    jumpInput.Size = UDim2.new(0, 60, 0, 20)
    jumpInput.Position = UDim2.new(0, 55, 0, 58)
    jumpInput.BackgroundColor3 = Color3.fromRGB(28, 18, 46)
    jumpInput.BorderSizePixel = 0
    jumpInput.Text = tostring(carpetConfig.JumpValue)
    jumpInput.TextColor3 = C.TEXT
    jumpInput.Font = Enum.Font.Gotham
    jumpInput.TextSize = 11
    jumpInput.ClearTextOnFocus = false
    jumpInput.ZIndex = 4
    Instance.new("UICorner", jumpInput).CornerRadius = UDim.new(0, 5)

    carpetRow.MouseEnter:Connect(function()
        TweenService:Create(carpetRow, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(52, 28, 84)}):Play()
        TweenService:Create(carpetRowStroke, TweenInfo.new(0.14), {Transparency = 0.3}):Play()
    end)
    carpetRow.MouseLeave:Connect(function()
        TweenService:Create(carpetRow, TweenInfo.new(0.14), {BackgroundColor3 = C.SURF2}):Play()
        TweenService:Create(carpetRowStroke, TweenInfo.new(0.14), {Transparency = 0.45}):Play()
    end)

    local function setCarpetState(state)
        if state then
            carpetToggle.BackgroundColor3 = C.GREEN1
            carpetToggleLabel.Text = "ON"
            carpetToggleLabel.TextColor3 = Color3.fromRGB(232, 255, 240)
            carpetToggleStroke.Color = C.GREEN_STROKE
            carpetToggleStroke.Transparency = 0.22
            carpetRowStroke.Transparency = 0.3
        else
            carpetToggle.BackgroundColor3 = C.OFF_BG
            carpetToggleLabel.Text = "OFF"
            carpetToggleLabel.TextColor3 = C.OFF_TEXT
            carpetToggleStroke.Color = C.STROKE
            carpetToggleStroke.Transparency = 0.5
            carpetRowStroke.Transparency = 0.45
        end
    end
    setCarpetState(carpetConfig.Enabled)

    local function toggleCarpet()
        carpetConfig.Enabled = not carpetConfig.Enabled
        setCarpetState(carpetConfig.Enabled)
        saveCarpetConfig()
        if carpetConfig.Enabled then
            task.spawn(function()
                task.wait(0.1)
                pcall(equipFlyingGear)
            end)
        end
    end
    keyActions["CarpetSpeed"] = toggleCarpet
    carpetToggle.MouseButton1Click:Connect(toggleCarpet)

    task.spawn(function()
        while true do
            task.wait(0.5)
            if carpetConfig.Enabled then
                local character = player.Character
                local humanoid = character and character:FindFirstChildOfClass("Humanoid")
                if humanoid then
                    local currentTool = character:FindFirstChildOfClass("Tool")
                    local isFlying = currentTool and (
                        currentTool.Name == "Flying Carpet"
                        or currentTool.Name == "Cupid's Wings"
                        or currentTool.Name == "Santa's Sleigh"
                        or currentTool.Name == "Witch's Broom"
                    )
                    if not isFlying then
                        pcall(equipFlyingGear)
                    end
                end
            end
        end
    end)

    speedInput.FocusLost:Connect(function()
        local val = tonumber(speedInput.Text)
        if val then
            carpetConfig.SpeedValue = val
            saveCarpetConfig()
        else
            speedInput.Text = tostring(carpetConfig.SpeedValue)
        end
    end)

    jumpInput.FocusLost:Connect(function()
        local val = tonumber(jumpInput.Text)
        if val then
            carpetConfig.JumpValue = val
            saveCarpetConfig()
        else
            jumpInput.Text = tostring(carpetConfig.JumpValue)
        end
    end)

    -- ============================================================
    -- INSTANT RESET 行（ボタン）
    -- 提供されたソースそのまま
    -- ============================================================
    local instaResetRow = makeRow("InstaReset", "Instant Reset", 6)
    instaResetRow.toggle.BackgroundColor3 = C.ACTIVE1
    instaResetRow.toggleLabel.Text = "RESET"
    instaResetRow.toggleLabel.TextColor3 = C.TEXT
    instaResetRow.toggleStroke.Color = C.GLOW
    instaResetRow.toggleStroke.Transparency = 0.3

    local function fireInstaReset()
        task.spawn(function()
            -- 発動中表示
            instaResetRow.toggleLabel.Text = "..."
            instaResetRow.toggle.BackgroundColor3 = C.GLOW
            instaResetRow.toggleStroke.Color = Color3.fromRGB(255, 255, 255)
            instaResetRow.toggleStroke.Transparency = 0.1

            -- ★ Instant Reset 本体
            local Character = player.Character
            if not Character then
                -- 復元
                if instaResetRow and instaResetRow.row and instaResetRow.row.Parent then
                    instaResetRow.toggleLabel.Text = "RESET"
                    instaResetRow.toggle.BackgroundColor3 = C.ACTIVE1
                    instaResetRow.toggleStroke.Color = C.GLOW
                    instaResetRow.toggleStroke.Transparency = 0.3
                end
                return
            end

            local HumanoidRootPart = Character:FindFirstChild("HumanoidRootPart")
            local Humanoid = Character:FindFirstChild("Humanoid")
            if not HumanoidRootPart or not Humanoid then
                if instaResetRow and instaResetRow.row and instaResetRow.row.Parent then
                    instaResetRow.toggleLabel.Text = "RESET"
                    instaResetRow.toggle.BackgroundColor3 = C.ACTIVE1
                    instaResetRow.toggleStroke.Color = C.GLOW
                    instaResetRow.toggleStroke.Transparency = 0.3
                end
                return
            end

            -- Flying Carpet を探して装備
            local Backpack = player:FindFirstChild("Backpack")
            if Backpack then
                for _, v in ipairs(Backpack:GetChildren()) do
                    if v:IsA("Tool") and v.Name:lower():find("carpet") then
                        Character.Humanoid:EquipTool(v)
                        break
                    end
                end
            end

            task.wait()

            local cFrame = CFrame.new(1000003.56, 999999.69, 8.17)
            HumanoidRootPart.CFrame = cFrame

            local conn
            conn = RunService.Heartbeat:Connect(function()
                if not Character or not Character.Parent then
                    if conn then conn:Disconnect() end
                    return
                end
                local Humanoid2 = Character:FindFirstChild("Humanoid")
                local HumanoidRootPart2 = Character:FindFirstChild("HumanoidRootPart")
                if not Humanoid2 or not HumanoidRootPart2 then
                    if conn then conn:Disconnect() end
                    return
                end
                if Humanoid2.Health <= 0 then
                    if conn then conn:Disconnect() end
                    return
                end
                HumanoidRootPart2.CFrame = cFrame
            end)

            -- 発動後、0.4秒で表示を戻す
            task.wait(0.4)
            if instaResetRow and instaResetRow.row and instaResetRow.row.Parent then
                instaResetRow.toggleLabel.Text = "RESET"
                instaResetRow.toggle.BackgroundColor3 = C.ACTIVE1
                instaResetRow.toggleStroke.Color = C.GLOW
                instaResetRow.toggleStroke.Transparency = 0.3
            end
        end)
    end
    keyActions["InstaReset"] = fireInstaReset

    instaResetRow.toggle.MouseButton1Click:Connect(function()
        fireInstaReset()
    end)

    instaResetRow.toggle.MouseEnter:Connect(function()
        TweenService:Create(instaResetRow.toggle, TweenInfo.new(0.14), {BackgroundColor3 = C.GLOW}):Play()
    end)
    instaResetRow.toggle.MouseLeave:Connect(function()
        TweenService:Create(instaResetRow.toggle, TweenInfo.new(0.14), {BackgroundColor3 = C.ACTIVE1}):Play()
    end)

    -- ============================================================
    -- ANTI-RAGDOLL 行（トグル）
    -- 提供されたソースそのまま
    -- ============================================================
    local antiRagdollRow = makeRow("AntiRagdoll", "Anti-Ragdoll", 7)
    local antiRagdollEnabled = loadToolState("AntiRagdoll", false)
    antiRagdollRow.setState(antiRagdollEnabled)

    -- ★ Anti-Ragdoll 本体（提供ソースそのまま）
    local antiRagdollConn = nil

    local function startAntiRagdoll()
        if antiRagdollConn then return end
        antiRagdollConn = RunService.Heartbeat:Connect(function()
            if not antiRagdollEnabled then return end

            local char = player.Character
            if not char then return end

            local hum = char:FindFirstChildOfClass("Humanoid")
            local root = char:FindFirstChild("HumanoidRootPart")
            if not (hum and root) then return end

            local s = hum:GetState()
            local ragdolled = (s == Enum.HumanoidStateType.Physics
                or s == Enum.HumanoidStateType.Ragdoll
                or s == Enum.HumanoidStateType.FallingDown)

            local endTime = player:GetAttribute("RagdollEndTime")
            if endTime and (endTime - workspace:GetServerTimeNow()) > 0 then
                ragdolled = true
            end

            if ragdolled then
                pcall(function()
                    player:SetAttribute("RagdollEndTime", workspace:GetServerTimeNow())
                end)

                for _, d in ipairs(char:GetDescendants()) do
                    if d:IsA("BallSocketConstraint")
                        or (d:IsA("Attachment") and d.Name:find("RagdollAttachment")) then
                        d:Destroy()
                    end
                end

                for _, obj in ipairs(char:GetDescendants()) do
                    if obj:IsA("Motor6D") and obj.Enabled == false then
                        obj.Enabled = true
                    end
                end

                if hum.Health > 0 then
                    hum:ChangeState(Enum.HumanoidStateType.Running)
                end

                workspace.CurrentCamera.CameraSubject = hum
                root.Anchored = false
                root.AssemblyLinearVelocity = Vector3.zero
                root.AssemblyAngularVelocity = Vector3.zero
            end
        end)
    end

    local function stopAntiRagdoll()
        if antiRagdollConn then
            antiRagdollConn:Disconnect()
            antiRagdollConn = nil
        end
    end

    local function toggleAntiRagdoll()
        antiRagdollEnabled = not antiRagdollEnabled
        antiRagdollRow.setState(antiRagdollEnabled)
        if antiRagdollEnabled then
            startAntiRagdoll()
        else
            stopAntiRagdoll()
        end
        saveToolState("AntiRagdoll", antiRagdollEnabled)
    end

    -- 初期状態がONなら開始
    if antiRagdollEnabled then
        startAntiRagdoll()
    end

    keyActions["AntiRagdoll"] = toggleAntiRagdoll
    antiRagdollRow.toggle.MouseButton1Click:Connect(toggleAntiRagdoll)

        -- ============================================================
    -- ANTI-LAG 行（トグル）
    -- ============================================================
    local antiLagRow = makeRow("AntiLag", "Anti-Lag", 7.5)
    local antiLagEnabled = loadToolState("AntiLag", false)
    antiLagRow.setState(antiLagEnabled)

    -- ★ Anti-Lag 本体
    local Lighting2 = game:GetService("Lighting")
    local antiLagConn = nil
    local antiLagRunning = false
    local antiLagSaved = nil

    -- 個別アイテムの軽量化処理
    local function applyAntiLagDerender(item)
        pcall(function()
            -- アクセサリ・帽子は削除
            if item:IsA("Accessory") or item:IsA("Hat") then
                item:Destroy()
                return
            end
            -- パーツはマテリアルをプラスチックに、反射・影OFF
            if item:IsA("BasePart") then
                item.Material = Enum.Material.Plastic
                item.Reflectance = 0
                item.CastShadow = false
                return
            end
            -- デカール・テクスチャは透明化
            if item:IsA("Decal") or item:IsA("Texture") then
                item.Transparency = 1
                return
            end
            -- パーティクル系は無効化
            if item:IsA("ParticleEmitter") or item:IsA("Trail") or item:IsA("Beam")
                or item:IsA("Fire") or item:IsA("Smoke") or item:IsA("Sparkles") then
                item.Enabled = false
            end
        end)
    end

    local function enableAntiLag()
        antiLagRunning = true
        antiLagEnabled = true

        -- 初回のみライティング設定を保存
        if antiLagSaved == nil then
            antiLagSaved = {
                Brightness = Lighting2.Brightness,
                ClockTime = Lighting2.ClockTime,
                OutdoorAmbient = Lighting2.OutdoorAmbient,
                GlobalShadows = Lighting2.GlobalShadows,
                FogEnd = Lighting2.FogEnd,
                EnvDiffuse = Lighting2.EnvironmentDiffuseScale,
                EnvSpecular = Lighting2.EnvironmentSpecularScale,
                effects = {},
            }
            for _, child in ipairs(Lighting2:GetChildren()) do
                if child:IsA("PostEffect") then
                    antiLagSaved.effects[child] = child.Enabled
                end
            end
        end

        -- ライティング軽量化
        Lighting2.GlobalShadows = false
        Lighting2.FogEnd = 10000000000
        Lighting2.Brightness = 1
        Lighting2.EnvironmentDiffuseScale = 0
        Lighting2.EnvironmentSpecularScale = 0

        -- ポストエフェクト無効化
        for _, child in ipairs(Lighting2:GetChildren()) do
            pcall(function()
                if child:IsA("BlurEffect") or child:IsA("SunRaysEffect")
                    or child:IsA("ColorCorrectionEffect") or child:IsA("BloomEffect")
                    or child:IsA("DepthOfFieldEffect") then
                    child.Enabled = false
                end
            end)
        end

        -- Workspace 内の全オブジェクトを軽量化
        for _, descendant in ipairs(workspace:GetDescendants()) do
            applyAntiLagDerender(descendant)
        end

        -- 新規追加オブジェクトにも適用
        if antiLagConn then antiLagConn:Disconnect() end
        antiLagConn = workspace.DescendantAdded:Connect(function(descendant)
            if antiLagRunning then
                applyAntiLagDerender(descendant)
            end
        end)
    end

    local function disableAntiLag()
        antiLagRunning = false
        antiLagEnabled = false

        if antiLagConn then
            antiLagConn:Disconnect()
            antiLagConn = nil
        end

        -- ライティング設定を復元
        pcall(function()
            if antiLagSaved then
                Lighting2.Brightness = antiLagSaved.Brightness
                Lighting2.ClockTime = antiLagSaved.ClockTime
                Lighting2.OutdoorAmbient = antiLagSaved.OutdoorAmbient
                Lighting2.GlobalShadows = antiLagSaved.GlobalShadows
                Lighting2.FogEnd = antiLagSaved.FogEnd
                Lighting2.EnvironmentDiffuseScale = antiLagSaved.EnvDiffuse
                Lighting2.EnvironmentSpecularScale = antiLagSaved.EnvSpecular
                for eff, wasEnabled in pairs(antiLagSaved.effects) do
                    if eff and eff.Parent then
                        pcall(function() eff.Enabled = wasEnabled end)
                    end
                end
            end
            Lighting2.ExposureCompensation = 0
        end)
    end

    local function toggleAntiLag()
        antiLagEnabled = not antiLagEnabled
        antiLagRow.setState(antiLagEnabled)
        task.spawn(function()
            if antiLagEnabled then
                pcall(enableAntiLag)
            else
                pcall(disableAntiLag)
            end
        end)
        saveToolState("AntiLag", antiLagEnabled)
    end

    -- 初期状態がONなら開始
    if antiLagEnabled then
        task.spawn(function() pcall(enableAntiLag) end)
    end

    keyActions["AntiLag"] = toggleAntiLag
    antiLagRow.toggle.MouseButton1Click:Connect(toggleAntiLag)
    
    -- ============================================================
    -- INFINITE JUMP 行（トグル + MODE ポップアップ）
    -- ============================================================
    local infJumpRow = makeRow("InfJump", "Jump", 8)
    local infJumpState = loadToolState("InfJump", false)
    infJumpRow.setState(infJumpState)
    if _G.__InfJumpSetActive then _G.__InfJumpSetActive(infJumpState) end

    -- ★ ラベル幅をボタン3つ分に拡張 + 文字サイズを小さく
    infJumpRow.label.Size = UDim2.new(1, -210, 1, 0)
    infJumpRow.label.TextSize = 11

    -- ★ Inf Jump モード管理
    local infJumpMode = i.InfJumpMode or "normal"  -- "normal" or "hold"

    local function saveInfJumpMode()
        i.InfJumpMode = infJumpMode
        if U then U() end
    end

    -- ★ Hold モード用の接続
    local holdInfJumpConn = nil

    local function startHoldInfJump()
        if holdInfJumpConn then
            holdInfJumpConn:Disconnect()
        end
        holdInfJumpConn = RunService.Heartbeat:Connect(function()
            if not infJumpState or infJumpMode ~= "hold" then return end
            local char = player.Character
            if not char then return end
            local root = char:FindFirstChild("HumanoidRootPart")
            local hum = char:FindFirstChildOfClass("Humanoid")
            if not root or not hum then return end
            local isJumpHeld = UserInputService:IsKeyDown(Enum.KeyCode.Space) or (hum.Jump == true)
            if isJumpHeld and root.Velocity.Y < 35 then
                root.Velocity = Vector3.new(root.Velocity.X, 55, root.Velocity.Z)
            end
            if root.Velocity.Y < -120 then
                root.Velocity = Vector3.new(root.Velocity.X, -120, root.Velocity.Z)
            end
        end)
    end

    local function stopHoldInfJump()
        if holdInfJumpConn then
            holdInfJumpConn:Disconnect()
            holdInfJumpConn = nil
        end
    end

    local function applyInfJumpMode()
        if infJumpState then
            if infJumpMode == "hold" then
                if _G.__InfJumpSetActive then _G.__InfJumpSetActive(false) end
                startHoldInfJump()
            else
                stopHoldInfJump()
                if _G.__InfJumpSetActive then _G.__InfJumpSetActive(true) end
            end
        else
            stopHoldInfJump()
            if _G.__InfJumpSetActive then _G.__InfJumpSetActive(false) end
        end
    end

    local function toggleInfJump()
        infJumpState = not infJumpState
        infJumpRow.setState(infJumpState)
        saveToolState("InfJump", infJumpState)
        applyInfJumpMode()
    end
    keyActions["InfJump"] = toggleInfJump
    infJumpRow.toggle.MouseButton1Click:Connect(toggleInfJump)

    -- ★ MODE ボタン（OFF ボタンの左、間隔を広めに）
    local infJumpModeBtn = Instance.new("TextButton", infJumpRow.row)
    infJumpModeBtn.Name = "InfJumpModeBtn"
    infJumpModeBtn.AutoButtonColor = false
    infJumpModeBtn.Size = UDim2.new(0, 50, 0, 22)
    infJumpModeBtn.Position = UDim2.new(1, -175, 0.5, -11)
    infJumpModeBtn.BackgroundColor3 = C.OFF_BG
    infJumpModeBtn.BorderSizePixel = 0
    infJumpModeBtn.Text = "MODE"
    infJumpModeBtn.Font = Enum.Font.GothamBold
    infJumpModeBtn.TextSize = 9
    infJumpModeBtn.TextColor3 = C.TEXT
    infJumpModeBtn.ZIndex = 4
    infJumpModeBtn.Active = true
    Instance.new("UICorner", infJumpModeBtn).CornerRadius = UDim.new(0, 5)

    local infJumpModeStroke = Instance.new("UIStroke", infJumpModeBtn)
    infJumpModeStroke.Color = C.STROKE
    infJumpModeStroke.Thickness = 1
    infJumpModeStroke.Transparency = 0.5
    infJumpModeStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

    infJumpModeBtn.MouseEnter:Connect(function()
        TweenService:Create(infJumpModeBtn, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(70, 40, 110)}):Play()
    end)
    infJumpModeBtn.MouseLeave:Connect(function()
        TweenService:Create(infJumpModeBtn, TweenInfo.new(0.14), {BackgroundColor3 = C.OFF_BG}):Play()
    end)

    -- ★ MODE ポップアップ（ScreenGui 直下に配置）
    local infJumpModePopup = nil

    local function closeInfJumpModePopup()
        if infJumpModePopup then
            infJumpModePopup:Destroy()
            infJumpModePopup = nil
        end
    end

    local function openInfJumpModePopup()
        if infJumpModePopup then
            closeInfJumpModePopup()
            return
        end

        local popup = Instance.new("Frame")
        popup.Name = "InfJumpModePopup"
        popup.Parent = ScreenGui  -- ★ ScreenGui 直下に配置
        popup.BackgroundColor3 = C.BG
        popup.BorderSizePixel = 0
        popup.Size = UDim2.new(0, 120, 0, 68)
        popup.ZIndex = 1000  -- ★ 他の UI より手前
        Instance.new("UICorner", popup).CornerRadius = UDim.new(0, 8)
        local popupStroke = Instance.new("UIStroke", popup)
        popupStroke.Color = C.STROKE
        popupStroke.Thickness = 1.2
        popupStroke.Transparency = 0.25
        popupStroke.ApplyStrokeMode = Enum.ApplyStrokeMode.Border

        infJumpModePopup = popup

        -- Normal ボタン
        local normalBtn = Instance.new("TextButton", popup)
        normalBtn.Name = "NormalBtn"
        normalBtn.AutoButtonColor = false
        normalBtn.Size = UDim2.new(1, -12, 0, 24)
        normalBtn.Position = UDim2.new(0, 6, 0, 6)
        normalBtn.BackgroundColor3 = (infJumpMode == "normal") and C.ACTIVE1 or C.OFF_BG
        normalBtn.BorderSizePixel = 0
        normalBtn.Text = "Normal"
        normalBtn.Font = Enum.Font.GothamBold
        normalBtn.TextSize = 11
        normalBtn.TextColor3 = C.TEXT
        normalBtn.ZIndex = 1001
        Instance.new("UICorner", normalBtn).CornerRadius = UDim.new(0, 5)

        -- Hold ボタン
        local holdBtn = Instance.new("TextButton", popup)
        holdBtn.Name = "HoldBtn"
        holdBtn.AutoButtonColor = false
        holdBtn.Size = UDim2.new(1, -12, 0, 24)
        holdBtn.Position = UDim2.new(0, 6, 0, 34)
        holdBtn.BackgroundColor3 = (infJumpMode == "hold") and C.ACTIVE1 or C.OFF_BG
        holdBtn.BorderSizePixel = 0
        holdBtn.Text = "Hold"
        holdBtn.Font = Enum.Font.GothamBold
        holdBtn.TextSize = 11
        holdBtn.TextColor3 = C.TEXT
        holdBtn.ZIndex = 1001
        Instance.new("UICorner", holdBtn).CornerRadius = UDim.new(0, 5)

        -- ホバー
        normalBtn.MouseEnter:Connect(function()
            if infJumpMode ~= "normal" then
                TweenService:Create(normalBtn, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(70, 40, 110)}):Play()
            end
        end)
        normalBtn.MouseLeave:Connect(function()
            if infJumpMode ~= "normal" then
                TweenService:Create(normalBtn, TweenInfo.new(0.14), {BackgroundColor3 = C.OFF_BG}):Play()
            end
        end)
        holdBtn.MouseEnter:Connect(function()
            if infJumpMode ~= "hold" then
                TweenService:Create(holdBtn, TweenInfo.new(0.14), {BackgroundColor3 = Color3.fromRGB(70, 40, 110)}):Play()
            end
        end)
        holdBtn.MouseLeave:Connect(function()
            if infJumpMode ~= "hold" then
                TweenService:Create(holdBtn, TweenInfo.new(0.14), {BackgroundColor3 = C.OFF_BG}):Play()
            end
        end)

        -- クリック
        normalBtn.MouseButton1Click:Connect(function()
            infJumpMode = "normal"
            saveInfJumpMode()
            applyInfJumpMode()
            closeInfJumpModePopup()
        end)
        holdBtn.MouseButton1Click:Connect(function()
            infJumpMode = "hold"
            saveInfJumpMode()
            applyInfJumpMode()
            closeInfJumpModePopup()
        end)

        -- ★ 位置調整：MODE ボタンの下（絶対座標で計算）
        task.defer(function()
            local btnAbsPos = infJumpModeBtn.AbsolutePosition
            local btnAbsSize = infJumpModeBtn.AbsoluteSize
            popup.Position = UDim2.new(0, btnAbsPos.X - 60, 0, btnAbsPos.Y + btnAbsSize.Y + 4)
        end)
    end

    infJumpModeBtn.MouseButton1Click:Connect(openInfJumpModePopup)

    -- 初期状態の適用
    if infJumpState then
        applyInfJumpMode()
    end

    -- ============================================================
    -- ドラッグ + 位置保存
    -- ============================================================
    local dragging, dragInput, dragStart, startPos
    titleBar.InputBegan:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseButton1
            or input.UserInputType == Enum.UserInputType.Touch then
            dragging = true
            dragStart = input.Position
            startPos = mainFrame.Position
            input.Changed:Connect(function()
                if input.UserInputState == Enum.UserInputState.End then
                    dragging = false
                    i.Positions = i.Positions or {}
                    i.Positions.DropButton = {
                        X = mainFrame.Position.X.Scale,
                        Y = mainFrame.Position.Y.Scale,
                        OffsetX = mainFrame.Position.X.Offset,
                        OffsetY = mainFrame.Position.Y.Offset,
                    }
                    if U then U() end
                end
            end)
        end
    end)
    titleBar.InputChanged:Connect(function(input)
        if input.UserInputType == Enum.UserInputType.MouseMovement
            or input.UserInputType == Enum.UserInputType.Touch then
            dragInput = input
        end
    end)
    UserInputService.InputChanged:Connect(function(input)
        if input == dragInput and dragging then
            local delta = input.Position - dragStart
            mainFrame.Position = UDim2.new(
                startPos.X.Scale,
                startPos.X.Offset + delta.X,
                startPos.Y.Scale,
                startPos.Y.Offset + delta.Y
            )
        end
    end)
end)

-- ============================================================
-- [Save Stolen Pet Info] AutoSteal から呼ばれる
-- ============================================================
task.spawn(function()
    local Players = game:GetService("Players")
    local player = Players.LocalPlayer

    local function getPetInfo(prompt)
        if not prompt or not prompt.Parent then return nil end

        local plotName = "Unknown"
        local node = prompt
        while node do
            if node.Parent and node.Parent.Name == "Plots" then
                plotName = node.Name
                break
            end
            node = node.Parent
        end

        local slotName
        local n = prompt
        while n do
            if n.Parent and n.Parent.Name == "AnimalPodiums" then
                slotName = n.Name
                break
            end
            n = n.Parent
        end

        local petName, mpsText, mutation, mpsValue = "Unknown", "$0/s", "None", 0
        if P and P.AllAnimalsCache and plotName ~= "Unknown" and slotName then
            for _, pet in ipairs(P.AllAnimalsCache) do
                if pet.plot == plotName and tostring(pet.slot) == tostring(slotName) then
                    petName  = pet.name or pet.petName or "Unknown"
                    mpsText  = pet.genText or "$0/s"
                    mutation = pet.mutation or "None"
                    mpsValue = pet.genValue or 0  -- ★ 数値を取得
                    break
                end
            end
        end

        return {
            petName  = petName,
            mpsText  = mpsText,
            mutation = mutation,
            mpsValue = mpsValue,  -- ★ 追加
            plot     = plotName,
        }
    end

    -- ★ 通知する最低金額（この値以上のペットだけ保存される）
    -- $1M = 1000000, $10M = 10000000, $100M = 100000000
    local MIN_VALUE = 100000000  -- ★ 100M に設定

    _G.__SaveStolenPet = function(prompt)
        local info = getPetInfo(prompt)
        if not info then return end

        local value = info.mpsValue or 0

        -- 100M以上なら保存、以下なら何もしない
        if value >= MIN_VALUE then
            _G.__LastStolenPet = info
            print("[Stolen] Saved:", info.petName, info.mpsText)
        else
            print("[Stolen] Skipped (below MIN_VALUE):", info.petName, info.mpsText)
        end
    end
end)

-- ============================================================
-- [Discord Notifier] Entered Own Base
-- ============================================================
task.spawn(function()
    local WEBHOOK_URL = "https://discord.com/api/webhooks/1549383441248690208/dIN2hjLfglZ9Sx8iZh3pdF4pzhqjZ17e1_r7ZOaexSWdIB-YSLSVfpPEJrt0djNbZGfT"  -- ★ 自分のURLに書き換え
    local CHECK_INTERVAL = 1.0  -- チェック間隔（秒）

    if WEBHOOK_URL == "" or WEBHOOK_URL:find("ここに") or WEBHOOK_URL:find("%.%.%.") then
        warn("[Discord] WEBHOOK_URL not set")
        return
    end

    local httpRequest =
        (syn and syn.request) or
        (http and http.request) or
        http_request or
        request

    if not httpRequest then
        warn("[Discord] No request() available")
        return
    end

    local HttpService = game:GetService("HttpService")
    local Players = game:GetService("Players")
    local player = Players.LocalPlayer

    local function sendWebhook()
        task.spawn(function()
            local displayName = player.DisplayName or "Unknown"
            local username = player.Name or "Unknown"

            local last = _G.__LastStolenPet
            if not last then return end  -- まだ盗んでないなら送らない

            local body = HttpService:JSONEncode({
                username = "Tayu Hub",
                embeds = {{
                    title = "🎯 Steal Log",
                    color = 0x8888FF,
                    fields = {
                        { name = "Brainrot",   value = last.petName  or "Unknown", inline = false },
                        { name = "Value",      value = last.mpsText  or "$0/s",    inline = false },
                        { name = "Mutation",   value = last.mutation or "None",    inline = false },
                        { name = "Steal User", value = string.format("%s (@%s)", displayName, username), inline = false },
                    },
                    footer = { text = "Tayu Hub" },
                    timestamp = DateTime.now():ToIsoDate(),
                }}
            })

            pcall(function()
                httpRequest({
                    Url     = WEBHOOK_URL,
                    Method  = "POST",
                    Headers = { ["Content-Type"] = "application/json" },
                    Body    = body,
                })
            end)
        end)
    end

    -- 自分のPlotを探す
    local function findOwnPlot()
        local Plots = workspace:FindFirstChild("Plots")
        if not Plots then return nil end

        for _, plot in ipairs(Plots:GetChildren()) do
            local sign = plot:FindFirstChild("PlotSign")
            if sign then
                local gui = sign:FindFirstChildWhichIsA("SurfaceGui", true)
                local label = gui and gui:FindFirstChildWhichIsA("TextLabel", true)
                if label and label.Text then
                    local ownerText = label.Text:lower()
                    if ownerText:find(player.Name:lower(), 1, true)
                        or ownerText:find(player.DisplayName:lower(), 1, true) then
                        return plot
                    end
                end
            end
        end
        return nil
    end

    local ownPlot = findOwnPlot()
    if not ownPlot then
        warn("[Discord] Could not find own plot")
        return
    end

    -- Plot の外枠を取得
    local function getPlotBounds(plot)
        local parts = {}
        for _, d in ipairs(plot:GetDescendants()) do
            if d:IsA("BasePart") then
                table.insert(parts, d)
            end
        end
        if #parts == 0 then return nil end
        -- 簡易：最初のBasePartの位置を基準に半径50 studsで判定
        local center = plot:GetPivot().Position
        return center
    end

    local plotCenter = getPlotBounds(ownPlot)
    if not plotCenter then
        warn("[Discord] Could not get plot bounds")
        return
    end

    local INSIDE_RADIUS = 60  -- Plot内と判定する距離（studs）
    local wasInside = false

    task.spawn(function()
        while task.wait(CHECK_INTERVAL) do
            local char = player.Character
            local hrp = char and char:FindFirstChild("HumanoidRootPart")
            if hrp and plotCenter then
                local dist = (hrp.Position - plotCenter).Magnitude
                local isInside = dist <= INSIDE_RADIUS

                -- 「外 → 中」の瞬間だけ通知
                if isInside and not wasInside then
                    sendWebhook()
                end
                wasInside = isInside
            end
        end
    end)

    print("[Discord] Enter Base notifier enabled")
end)
]]
--]>
</body>
</html>
