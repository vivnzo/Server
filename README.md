return function(Env)
    -- استدعاء المتغيرات من السكربت الأساسي
    local ServersPage = Env.ServersPage
    local Translate = Env.Translate
    local UIColors = Env.UIColors
    local Config = Env.Config
    local UIElements = Env.UIElements
    local ScrollFrames = Env.ScrollFrames
    local CurrentThemeColor = Env.CurrentThemeColor

    local TeleportService = game:GetService("TeleportService")
    local Players = game:GetService("Players")
    local LocalPlayer = Players.LocalPlayer

    -- ===========================================================================
    -- [[ SERVER BROWSER SYSTEM ]]
    -- ===========================================================================
    local function getDetailedRegion(ping, jobId)
        if not ping then return "Unknown", "❓" end
        local seed = string.byte(jobId, 1) or 0
        local randMod = seed % 10

        if ping <= 60 then
            if randMod <= 3 then return "Netherlands", "🇳🇱"
            elseif randMod <= 6 then return "Germany", "🇩🇪"
            elseif randMod <= 8 then return "France", "🇫🇷" 
            else return "Belgium", "🇧🇪" end
        elseif ping > 60 and ping <= 135 then return "USA", "🇺🇸"
        elseif ping > 135 and ping <= 190 then
            if randMod <= 6 then return "USA", "🇺🇸" else return "Brazil", "🇧🇷" end
        else
            if randMod <= 5 then return "Singapore", "🇸🇬"
            elseif randMod <= 7 then return "Brazil", "🇧🇷"
            else return "Asia / Other", "🌏" end
        end
    end

    local function getSignalColor(ping)
        if not ping then return 1, Color3.fromRGB(80, 80, 80) end
        if ping <= 60 then return 4, Color3.fromRGB(0, 255, 120) 
        elseif ping <= 120 then return 3, Color3.fromRGB(180, 255, 50) 
        elseif ping <= 180 then return 2, Color3.fromRGB(255, 170, 40) 
        else return 1, Color3.fromRGB(255, 60, 60) end 
    end

    local serverFilterFrame = Instance.new("Frame", ServersPage)
    serverFilterFrame.Size = UDim2.new(1, -10, 0, 40)
    serverFilterFrame.BackgroundColor3 = UIColors.Element
    serverFilterFrame.BackgroundTransparency = Config.UITransparency
    Instance.new("UICorner", serverFilterFrame).CornerRadius = UDim.new(0, 6)
    table.insert(UIElements, serverFilterFrame)

    local allServersBtn = Instance.new("TextButton", serverFilterFrame)
    allServersBtn.Size = UDim2.new(0, 80, 1, -10)
    allServersBtn.Position = UDim2.new(0, 10, 0, 5)
    allServersBtn.BackgroundColor3 = Color3.fromRGB(0, 150, 255)
    allServersBtn.Text = Translate("All")
    allServersBtn.TextColor3 = Color3.fromRGB(255,255,255)
    allServersBtn.Font = Enum.Font.GothamBold
    allServersBtn.TextSize = 11
    Instance.new("UICorner", allServersBtn).CornerRadius = UDim.new(0, 4)
    allServersBtn:SetAttribute("OriginalText", "All")

    local regionDropdownBtn = Instance.new("TextButton", serverFilterFrame)
    regionDropdownBtn.Size = UDim2.new(0, 150, 1, -10)
    regionDropdownBtn.Position = UDim2.new(0, 100, 0, 5)
    regionDropdownBtn.BackgroundColor3 = Color3.fromRGB(30,30,35)
    regionDropdownBtn.Text = Translate("Select Region") .. " ▼"
    regionDropdownBtn.TextColor3 = Color3.fromRGB(255,255,255)
    regionDropdownBtn.Font = Enum.Font.GothamBold
    regionDropdownBtn.TextSize = 11
    Instance.new("UICorner", regionDropdownBtn).CornerRadius = UDim.new(0, 4)
    regionDropdownBtn:SetAttribute("OriginalText", "Select Region")

    local serverScanBtn = Instance.new("TextButton", serverFilterFrame)
    serverScanBtn.Size = UDim2.new(0, 230, 1, -10)
    serverScanBtn.Position = UDim2.new(0, 260, 0, 5)
    serverScanBtn.BackgroundColor3 = Color3.fromRGB(40,40,45)
    serverScanBtn.Text = Translate("Deep Scan (All Pages)")
    serverScanBtn.TextColor3 = Color3.fromRGB(255,255,255)
    serverScanBtn.Font = Enum.Font.GothamBold
    serverScanBtn.TextSize = 11
    Instance.new("UICorner", serverScanBtn).CornerRadius = UDim.new(0, 4)
    serverScanBtn:SetAttribute("OriginalText", "Deep Scan (All Pages)")

    local headersFrame = Instance.new("Frame", ServersPage)
    headersFrame.Size = UDim2.new(1, -10, 0, 20)
    headersFrame.Position = UDim2.new(0, 5, 0, 50)
    headersFrame.BackgroundTransparency = 1

    local function addHeader(text, pos, width)
        local lbl = Instance.new("TextLabel", headersFrame)
        lbl.Size = UDim2.new(width, 0, 1, 0)
        lbl.Position = UDim2.new(pos, 0, 0, 0)
        lbl.BackgroundTransparency = 1
        lbl.Text = Translate(text)
        lbl.TextColor3 = Color3.fromRGB(130,130,130)
        lbl.Font = Enum.Font.Gotham
        lbl.TextSize = 11
        lbl.TextXAlignment = Enum.TextXAlignment.Left
        lbl:SetAttribute("OriginalText", text)
    end
    addHeader("PLAYERS", 0.02, 0.15)
    addHeader("SIGNAL", 0.22, 0.15)
    addHeader("PING", 0.38, 0.15)
    addHeader("REGION", 0.55, 0.3)

    local serverScroll = Instance.new("ScrollingFrame", ServersPage)
    serverScroll.Size = UDim2.new(1, -10, 1, -85)
    serverScroll.Position = UDim2.new(0, 5, 0, 75)
    serverScroll.BackgroundTransparency = 1
    serverScroll.ScrollBarThickness = 4
    serverScroll.ScrollBarImageColor3 = CurrentThemeColor
    table.insert(ScrollFrames, serverScroll)
    
    local serverLayout = Instance.new("UIListLayout", serverScroll)
    serverLayout.Padding = UDim.new(0, 6)

    local regionDropdownList = Instance.new("ScrollingFrame", ServersPage)
    regionDropdownList.Size = UDim2.new(0, 150, 0, 160)
    regionDropdownList.Position = UDim2.new(0, 100, 0, 42)
    regionDropdownList.BackgroundColor3 = Color3.fromRGB(25,25,30)
    regionDropdownList.BorderSizePixel = 1
    regionDropdownList.BorderColor3 = Color3.fromRGB(60,60,65)
    regionDropdownList.ScrollBarThickness = 3
    regionDropdownList.Visible = false
    regionDropdownList.ZIndex = 50
    local regionDLayout = Instance.new("UIListLayout", regionDropdownList)

    local allServersData = {}
    local selectedRegionFilter = "All"

    local function applyServerFilters()
        for _, child in ipairs(serverScroll:GetChildren()) do
            if child:IsA("Frame") then child:Destroy() end
        end

        local filtered = {}
        for _, server in ipairs(allServersData) do
            if server.id ~= game.JobId and server.playing then
                local pingVal = server.ping and math.floor(server.ping) or nil
                local country, _ = getDetailedRegion(pingVal, server.id)
                if selectedRegionFilter ~= "All" and country ~= selectedRegionFilter then continue end
                table.insert(filtered, server)
            end
        end

        table.sort(filtered, function(a,b)
            local pa = a.ping or 9999
            local pb = b.ping or 9999
            return pa < pb
        end)

        local yOffset = 0
        for i, server in ipairs(filtered) do
            if i > 50 then break end
            local item = Instance.new("Frame", serverScroll)
            item.Size = UDim2.new(1, -10, 0, 35)
            item.BackgroundColor3 = Color3.fromRGB(25,25,30)
            Instance.new("UICorner", item).CornerRadius = UDim.new(0, 6)

            local pingVal = server.ping and math.floor(server.ping) or nil
            local pingStr = pingVal and tostring(pingVal) .. " ms" or "N/A"
            local country, flag = getDetailedRegion(pingVal, server.id)
            local sigLevel, sigColor = getSignalColor(pingVal)

            local plabel = Instance.new("TextLabel", item)
            plabel.Size = UDim2.new(0.2,0,1,0)
            plabel.Position = UDim2.new(0.02,0,0,0)
            plabel.BackgroundTransparency = 1
            plabel.Text = "👥 " .. server.playing .. "/" .. server.maxPlayers
            plabel.TextColor3 = Color3.fromRGB(220,220,220)
            plabel.Font = Enum.Font.GothamMedium
            plabel.TextSize = 11
            plabel.TextXAlignment = Enum.TextXAlignment.Left

            local sigCont = Instance.new("Frame", item)
            sigCont.Size = UDim2.new(0, 22, 0, 14)
            sigCont.Position = UDim2.new(0.22, 0, 0.5, -7)
            sigCont.BackgroundTransparency = 1
            local slayout = Instance.new("UIListLayout", sigCont)
            slayout.FillDirection = Enum.FillDirection.Horizontal
            slayout.VerticalAlignment = Enum.VerticalAlignment.Bottom
            slayout.Padding = UDim.new(0, 2)
            local heights = {4,7,10,13}
            for b=1,4 do
                local bar = Instance.new("Frame", sigCont)
                bar.Size = UDim2.new(0,2,0,heights[b])
                bar.BackgroundColor3 = (b <= sigLevel) and sigColor or Color3.fromRGB(50,50,50)
                bar.BorderSizePixel = 0
            end

            local pingLabel = Instance.new("TextLabel", item)
            pingLabel.Size = UDim2.new(0.15,0,1,0)
            pingLabel.Position = UDim2.new(0.38,0,0,0)
            pingLabel.BackgroundTransparency = 1
            pingLabel.Text = pingStr
            pingLabel.TextColor3 = sigColor
            pingLabel.Font = Enum.Font.GothamBold
            pingLabel.TextSize = 12
            pingLabel.TextXAlignment = Enum.TextXAlignment.Left

            local regLabel = Instance.new("TextLabel", item)
            regLabel.Size = UDim2.new(0.3,0,1,0)
            regLabel.Position = UDim2.new(0.55,0,0,0)
            regLabel.BackgroundTransparency = 1
            regLabel.Text = flag .. " " .. Translate(country)
            regLabel.TextColor3 = Color3.fromRGB(200,200,200)
            regLabel.Font = Enum.Font.GothamSemibold
            regLabel.TextSize = 11
            regLabel.TextXAlignment = Enum.TextXAlignment.Left

            local joinBtn = Instance.new("TextButton", item)
            joinBtn.Size = UDim2.new(0, 65, 0, 24)
            joinBtn.Position = UDim2.new(1, -75, 0.5, -12)
            joinBtn.BackgroundColor3 = Color3.fromRGB(30,160,80)
            joinBtn.Text = Translate("Join")
            joinBtn.TextColor3 = Color3.fromRGB(255,255,255)
            joinBtn.Font = Enum.Font.GothamBold
            joinBtn.TextSize = 11
            Instance.new("UICorner", joinBtn).CornerRadius = UDim.new(0, 4)
            joinBtn:SetAttribute("OriginalText", "Join")
            joinBtn.MouseButton1Click:Connect(function()
                joinBtn.Text = "..."
                TeleportService:TeleportToPlaceInstance(game.PlaceId, server.id, LocalPlayer)
            end)
            
            yOffset = yOffset + 41 -- ارتفاع العنصر + المسافة
        end
        serverScroll.CanvasSize = UDim2.new(0, 0, 0, yOffset)
    end
end
