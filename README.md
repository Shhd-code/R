-- [[ K4 PRO INTRO - SHAHAD EDITION ]] --
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local LP = Players.LocalPlayer

local IMAGE_ID = "rbxassetid://74942978975090"
local SOUND_ID = "rbxassetid://81823049232197" 

local sg = Instance.new("ScreenGui", LP.PlayerGui)
sg.Name = "K4_Intro_Shahad"
sg.IgnoreGuiInset = true
sg.DisplayOrder = 10000

local bg = Instance.new("Frame", sg)
bg.Size = UDim2.new(1, 0, 1, 0)
bg.BackgroundColor3 = Color3.new(0, 0, 0)
bg.BorderSizePixel = 0

local img = Instance.new("ImageLabel", bg)
img.Size = UDim2.new(0, 350, 0, 350)
img.Position = UDim2.new(0.5, 0, 0.5, 0)
img.AnchorPoint = Vector2.new(0.5, 0.5)
img.BackgroundTransparency = 1
img.Image = IMAGE_ID
img.ImageTransparency = 1
img.ScaleType = Enum.ScaleType.Fit 

local info = Instance.new("TextLabel", bg)
info.Size = UDim2.new(0.8, 0, 0.5, 0)
info.Position = UDim2.new(0.5, 0, 0.5, 0)
info.AnchorPoint = Vector2.new(0.5, 0.5)
info.BackgroundTransparency = 1
info.TextColor3 = Color3.fromRGB(0, 255, 0)
info.Font = Enum.Font.GothamBold
info.TextSize = 24
info.TextWrapped = true
info.Text = "" -- يبدأ فارغاً
info.TextTransparency = 1 -- يبدأ مخفياً

local sound = Instance.new("Sound", bg)
sound.SoundId = SOUND_ID
sound.Volume = 10 

task.spawn(function()
    -- 1. ظهور الصورة وبدء الصوت (أول 7 ثوانٍ)
    sound:Play()
    TweenService:Create(img, TweenInfo.new(0.5), {ImageTransparency = 0}):Play()
    
    task.wait(7)
    
    -- 2. اختفاء الصوت والصورة فجأة كما طلبتِ
    sound:Stop()
    img.Visible = false
    
    -- 3. ظهور النص كاملاً دفعة واحدة
    info.Text = [[سلامم عليكم انا شهد مطورة السكربت حبيت اترك بصمتي في السكربت لان السكربت مايتقيم ومن كثر جمال السكربت صرت احسه ولدي وربيته على الخير وماحطيت فيه شي يخالف بس اشياء مزة مثلة ودحين السكربت لو فيه اخطاء قولولي وشكرا 
shhode320☺️👍 ~]]
    TweenService:Create(info, TweenInfo.new(0.5), {TextTransparency = 0}):Play()
    
    -- 4. البقاء حتى إكمال الـ 20 ثانية الإجمالية
    -- (7 ثوانٍ للصورة + 13 ثانية للنص)
    task.wait(12) 
    
    -- 5. التلاشي النهائي للإنترو بالثانية 20
    local fadeOut = TweenService:Create(bg, TweenInfo.new(1), {BackgroundTransparency = 1})
    TweenService:Create(info, TweenInfo.new(1), {TextTransparency = 1}):Play()
    fadeOut:Play()
    
    fadeOut.Completed:Connect(function()
        sg:Destroy()
    end)
end)
