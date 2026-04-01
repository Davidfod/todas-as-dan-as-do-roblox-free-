-- // 1. PREPARAÇÃO DO AMBIENTE //
getgenv().EmotesGUIRunning = false 


local function IniciarTudo()
    
    
    local mainEmoteScript = "https://raw.githubusercontent.com/Davidfod/Emotes_free_bycybernodry/refs/heads/main/CYBERNODRY.md"

    local function SafeLoad(url)
        local success, res = pcall(function()
            return loadstring(game:HttpGet(url))()
        end)
        return success, res
    end

    
    SafeLoad(notifyScript)
    
    
    local ok, err = SafeLoad(mainEmoteScript)
    
    
    if not ok then
        SafeLoad("https://raw.githubusercontent.com/Davidfod/openbutton_emote_bycybernodry/refs/heads/main/README.md")
    end
end


task.spawn(IniciarTudo)


print("Script criador por cybernodry_ofc")
