
local player = game.Players.LocalPlayer
local folderName = "leaderstats" -- Nome padrão da pasta de stats
local moneyName = "Money" -- MUDAR SE O SEU DINHEIRO TIVER OUTRO NOME (ex: "Cash", "Coins", "SX")
local amount = 100000000000000000000000000000 -- 100 sx (representado como número longo)

if player:FindFirstChild(folderName) and player[folderName]:FindFirstChild(moneyName) then
    player[folderName][moneyName].Value = amount
    print("Dinheiro definido para 100 sx com sucesso!")
else
    -- Tenta procurar em subpastas ou nomes alternativos
    warn("Pasta ou moeda não encontrada com o nome padrão. Tentando método 2...")
    for _, child in pairs(player:GetChildren()) do
        if child:IsA("Folder") and child:FindFirstChild(moneyName) then
            child[moneyName].Value = amount
            print("Dinheiro definido via método 2!")
            return
        end
    end
    warn("Não foi possível encontrar o leaderstats automaticamente. Verifique os nomes.")
end
# Ggcfyc
