--==============================================================
--  JEFIN MENU v5.0
--  Abas: Combate, Silent, Trigger, Visual, Roubadas, Configs,
--        Movimento, Teleportes, Farm, Outros
--==============================================================

repeat task.wait() until game:IsLoaded() and game:GetService("Players").LocalPlayer

local Players          = game:GetService("Players")
local UserInputService = game:GetService("UserInputService")
local TweenService     = game:GetService("TweenService")
local GuiService       = game:GetService("GuiService")
local LocalPlayer      = Players.LocalPlayer
local MOBILE = UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled
local Hold = { aim = false, sobe = false, desce = false }

--==============================================================
--  TEMA
--==============================================================
local T = {
	Fundo        = Color3.fromRGB(16, 16, 18),
	Sidebar      = Color3.fromRGB(22, 22, 25),
	Conteudo     = Color3.fromRGB(19, 19, 22),
	Card         = Color3.fromRGB(30, 30, 34),
	CardHover    = Color3.fromRGB(40, 40, 46),
	CardAtivo    = Color3.fromRGB(45, 32, 34),
	Borda        = Color3.fromRGB(44, 44, 50),
	Accent       = Color3.fromRGB(229, 57, 53),
	AccentSuave  = Color3.fromRGB(255, 118, 112),
	Texto        = Color3.fromRGB(240, 240, 245),
	TextoFraco   = Color3.fromRGB(148, 148, 160),
	SwitchOff    = Color3.fromRGB(58, 58, 66),
	Verde        = Color3.fromRGB(76, 209, 122),
}

local FONTE      = Enum.Font.Gotham
local FONTE_BOLD = Enum.Font.GothamBold
local FONTE_MED  = Enum.Font.GothamMedium

--==============================================================
--  HELPERS
--==============================================================
local function new(class, props, children)
	local inst = Instance.new(class)
	local parent = nil
	if props then
		for k, v in pairs(props) do
			if k == "Parent" then parent = v else inst[k] = v end
		end
	end
	if children then
		for _, c in ipairs(children) do c.Parent = inst end
	end
	if parent then inst.Parent = parent end
	return inst
end

local function canto(inst, raio)
	return new("UICorner", { CornerRadius = UDim.new(0, raio), Parent = inst })
end

local function borda(inst, cor, espessura)
	return new("UIStroke", {
		Color = cor or T.Borda,
		Thickness = espessura or 1,
		ApplyStrokeMode = Enum.ApplyStrokeMode.Border,
		Parent = inst,
	})
end

local function tween(inst, tempo, props, estilo)
	local t = TweenService:Create(
		inst,
		TweenInfo.new(tempo, estilo or Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
		props
	)
	t:Play()
	return t
end

local function getGuiParent()
	if typeof(gethui) == "function" then
		local ok, h = pcall(gethui)
		if ok and h then return h end
	end
	local ok, cg = pcall(function() return game:GetService("CoreGui") end)
	if ok and cg then
		local teste = Instance.new("Folder")
		local escreveu = pcall(function() teste.Parent = cg end)
		teste:Destroy()
		if escreveu then return cg end
	end
	return LocalPlayer:WaitForChild("PlayerGui")
end

local GUI_PARENT = getGuiParent()
local genv = (getgenv and getgenv()) or _G

-- limpa execuções anteriores (inclusive de versões antigas)
if genv.JefinCleanup then pcall(genv.JefinCleanup) end
pcall(function()
	if genv.GodzillaCleanup then genv.GodzillaCleanup(); genv.GodzillaCleanup = nil end
	for _, nome in ipairs({ "GodzillaUI", "JefinMenu", "JefinFX", "JefinESP" }) do
		local velho = GUI_PARENT:FindFirstChild(nome)
		if velho then velho:Destroy() end
	end
end)

-- conexões da interface (desconectadas na limpeza)
local UIConns = {}
local function trackUI(c)
	UIConns[#UIConns + 1] = c
	return c
end

local VERSAO_HOOK = 5
local Motor = { Toggles = {}, Botoes = {}, encerrado = false }
local UI    = {}
do
--==============================================================
--  MOTOR — núcleo
--==============================================================
local cr = cloneref or function(x) return x end
local Workspace       = cr(game:GetService("Workspace"))
local RunService      = cr(game:GetService("RunService"))
local Lighting        = cr(game:GetService("Lighting"))
local TeleportService = cr(game:GetService("TeleportService"))
local VirtualUser     = cr(game:GetService("VirtualUser"))
local HttpService     = cr(game:GetService("HttpService"))
local Mouse           = LocalPlayer:GetMouse()

local Flags, conns, avisados = {}, {}, {}
local encerrado = false
local Passos = { hb = {}, render = {}, limpar = {} }

-- ajustes rápidos (também mexíveis pelos sliders da aba Configs)
local Cfg = {
	VelocidadeFly = 50, VelocidadeSpeed = 50, DistMax = 1500,
	CorESP = Color3.fromRGB(229, 57, 53),
	-- aimbot
	FOV = 160, Suavizacao = 0.28, ParteAlvo = "Head", PredAim = 0,
	TeamCheck = false, WallCheck = false, Hitbox = 12,
	-- silent
	FOVSilent = 120, SilentChance = 100, ParteSilent = "Head", ChanceCabeca = 60,
	DistSilent = 1500, PredSilent = 0,
	-- triggerbot
	TriggerDelay = 0.12, TrigReacao = 0, TrigJitter = 0, TriggerRaio = 14,
	TrigDist = 1000, TrigRajada = 1,
	-- movimento / extras
	VelocidadeFreecam = 80, KillAuraRaio = 15, TpAtrasDist = 4, PuloForca = 80,
	Gravidade = 80, CampoVisao = 90, SpinVel = 30, CPS = 15, RaioLoot = 40,
	RaioColeta = 18, RadarRange = 250,
}

local PAD = {
	pegar   = { "pegar", "coletar", "pick", "take", "collect", "loot", "grab", "apanhar" },
	emprego = { "emprego", "trabalh", "job", "work", "contrat", "profiss" },
	gari    = { "lixo", "lixeira", "trash", "garbage", "litter", "sujeira" },
	minera  = { "minerar", "minério", "minerio", "pedra", "rocha", "ore", "rock", "mining", "cristal" },
	revista = { "revistar", "search", "frisk", "saquear", "loot" },
	item    = { "pegar", "coletar", "pick", "take", "collect", "loot", "grab", "apanhar",
		"equip", "equipar", "abrir", "open", "item", "caixa", "container", "bau", "baú", "crate",
		"chest", "arma", "gun", "weapon", "ammo", "municao", "munição" },
	nome    = { "loot", "drop", "pickup", "item", "crate", "chest", "bag", "backpack",
		"corpse", "weapon", "gun", "ammo", "caixa", "bau", "baú", "arma", "mochila" },
}

--------------------------------------------------------------
--  utilitários
--------------------------------------------------------------
local function track(c)
	conns[#conns + 1] = c
	return c
end

local function toast(t)
	if UI.toast then UI.toast(t) end
end

local function hum(p)
	local c = p.Character
	return c and c:FindFirstChildOfClass("Humanoid")
end

local function raiz(p)
	local c = p.Character
	return c and c:FindFirstChild("HumanoidRootPart")
end

local function vivo(p)
	local h = hum(p)
	return h ~= nil and h.Health > 0
end

local function digitando()
	return UserInputService:GetFocusedTextBox() ~= nil
end

local function mesmoTime(p)
	return p.Team ~= nil and p.Team == LocalPlayer.Team
end

local function casa(txt, padroes)
	txt = string.lower(txt or "")
	for _, pt in ipairs(padroes) do
		if string.find(txt, pt, 1, true) then return true end
	end
	return false
end

local function jogadorDe(inst)
	local m = inst
	while m do
		local p = Players:GetPlayerFromCharacter(m)
		if p then return p end
		m = m.Parent
	end
	return nil
end

local function irPara(cf)
	local r = raiz(LocalPlayer)
	if r then r.CFrame = cf end
end

local function posDe(obj)
	if obj:IsA("ProximityPrompt") then obj = obj.Parent end
	if obj and obj:IsA("Attachment") then obj = obj.Parent end
	if not obj then return nil end
	if obj:IsA("BasePart") then return obj.Position end
	if obj:IsA("Model") then return obj:GetPivot().Position end
	return nil
end

local function textoPrompt(d)
	local pai = d.Parent
	return d.ActionText .. " " .. d.ObjectText .. " " .. (pai and pai.Name or "")
		.. " " .. ((pai and pai.Parent) and pai.Parent.Name or "")
end

local function seguro(nome, f)
	return function(...)
		local ok, err = pcall(f, ...)
		if not ok and not avisados[err] then
			avisados[err] = true
			warn("[Jefin] " .. nome .. ": " .. tostring(err))
		end
	end
end

local function addHB(nome, f)
	Passos.hb[#Passos.hb + 1] = seguro(nome, f)
end

local function addRender(nome, f)
	Passos.render[#Passos.render + 1] = seguro(nome, f)
end

local tokens = {}
local function iniciarLoop(nome, intervalo, passo)
	tokens[nome] = (tokens[nome] or 0) + 1
	local id = tokens[nome]
	task.spawn(function()
		while not encerrado and Flags[nome] and tokens[nome] == id do
			local ok, err = pcall(passo)
			if not ok and not avisados[err] then
				avisados[err] = true
				warn("[Jefin] " .. nome .. ": " .. tostring(err))
			end
			task.wait(intervalo)
		end
	end)
end

-- registra um toggle; fn pode devolver false para recusar a ativação
local function T_(nome, fn)
	Motor.Toggles[nome] = function(on)
		Flags[nome] = on
		if fn then
			local ok, res = pcall(fn, on)
			if not ok then
				Flags[nome] = false
				error(res, 0)
			end
			if res == false then
				Flags[nome] = false
				return false
			end
		end
	end
end

local function listaIgnorar()
	local l = {}
	if LocalPlayer.Character then l[1] = LocalPlayer.Character end
	return l
end

local function inimigoValido(p)
	return p ~= nil and p ~= LocalPlayer and vivo(p) and not (Cfg.TeamCheck and mesmoTime(p))
end

local function maisProximo(raio)
	local r = raiz(LocalPlayer)
	if not r then return nil end
	local melhor, md = nil, raio
	for _, p in ipairs(Players:GetPlayers()) do
		if inimigoValido(p) then
			local pr = raiz(p)
			if pr then
				local d = (pr.Position - r.Position).Magnitude
				if d <= md then melhor, md = p, d end
			end
		end
	end
	return melhor
end

--------------------------------------------------------------
--  cliques (triggerbot / auto clicker)
--------------------------------------------------------------
-- posição da mira: mouse no PC, centro da tela no celular
local function posMira()
	local cam = Workspace.CurrentCamera
	if MOBILE and cam then return cam.ViewportSize / 2 end
	return UserInputService:GetMouseLocation()
end

local VIM = nil
pcall(function() VIM = cr(game:GetService("VirtualInputManager")) end)

local function clicar()
	local mp = posMira()
	if UI.sobreJanela and UI.sobreJanela(mp) then return end
	if mouse1press and mouse1release then
		mouse1press()
		task.wait(0.03)
		mouse1release()
	elseif mouse1click then
		mouse1click()
	elseif VIM then
		VIM:SendMouseButtonEvent(mp.X, mp.Y, 0, true, game, 0)
		task.wait(0.03)
		VIM:SendMouseButtonEvent(mp.X, mp.Y, 0, false, game, 0)
	end
end

--------------------------------------------------------------
--  pasta de efeitos e tela de ESP
--------------------------------------------------------------
local pasta = new("Folder", { Name = "JefinFX", Parent = GUI_PARENT })
local telaESP = new("ScreenGui", {
	Name = "JefinESP",
	ResetOnSpawn = false,
	IgnoreGuiInset = true,
	DisplayOrder = 10,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	Parent = GUI_PARENT,
})

--------------------------------------------------------------
--  varredura do mundo (prompts, cliques, tools, nomeados)
--------------------------------------------------------------
local mundo = { t = -10, prompts = {}, tools = {}, cliques = {}, nomeados = {} }
local function varrer(forcar)
	if not forcar and os.clock() - mundo.t < 3 then return mundo end
	mundo.t = os.clock()
	local prompts, tools, cliques, nomeados = {}, {}, {}, {}
	for _, d in ipairs(Workspace:GetDescendants()) do
		if d:IsA("ProximityPrompt") then
			prompts[#prompts + 1] = d
		elseif d:IsA("ClickDetector") then
			cliques[#cliques + 1] = d
		elseif d:IsA("Tool") then
			local pai = d.Parent
			if pai and not Players:GetPlayerFromCharacter(pai)
				and not pai:FindFirstChildOfClass("Humanoid") and d:FindFirstChild("Handle") then
				tools[#tools + 1] = d
			end
		elseif (d:IsA("Model") or d:IsA("BasePart")) and #nomeados < 300 and casa(d.Name, PAD.nome) then
			if not jogadorDe(d) and not d:FindFirstChildOfClass("Humanoid") then
				nomeados[#nomeados + 1] = d
			end
		end
	end
	mundo.prompts, mundo.tools, mundo.cliques, mundo.nomeados = prompts, tools, cliques, nomeados
	return mundo
end

local function acionarPrompt(prompt, teleportar)
	if not fireproximityprompt then return false end
	if teleportar then
		local pos = posDe(prompt)
		if pos then
			irPara(CFrame.new(pos + Vector3.new(0, 3, 0)))
			task.wait(0.15)
		end
	end
	local hd = prompt.HoldDuration
	pcall(function() prompt.HoldDuration = 0 end)
	pcall(fireproximityprompt, prompt)
	pcall(function() prompt.HoldDuration = hd end)
	return true
end

local function baseDe(inst)
	if not inst then return nil end
	if inst:IsA("BasePart") then return inst end
	if inst:IsA("Attachment") then
		local p = inst.Parent
		return (p and p:IsA("BasePart")) and p or nil
	end
	if inst:IsA("Model") then
		return inst.PrimaryPart or inst:FindFirstChildWhichIsA("BasePart", true)
	end
	return nil
end

local function itemDe(inst)
	local pai = inst.Parent
	if pai and pai:IsA("Attachment") then pai = pai.Parent end
	if not pai then return nil end
	if not pai:IsA("Model") then
		local av = pai:FindFirstAncestorOfClass("Model")
		if av and av ~= workspace and not av:FindFirstChildOfClass("Humanoid")
			and av:GetExtentsSize().Magnitude <= 20 then
			return av
		end
	end
	return pai
end

--------------------------------------------------------------
--  seleção de alvo (aimbot / silent)
--------------------------------------------------------------
local cabecaRolada = true
local PARTES_PROX = { "Head", "UpperTorso", "Torso", "LowerTorso", "HumanoidRootPart",
	"LeftUpperArm", "RightUpperArm", "LeftUpperLeg", "RightUpperLeg" }

local function escolherParte(char, modo, mp, cam)
	if modo == "Aleatória" then
		modo = cabecaRolada and "Head" or "UpperTorso"
	elseif modo == "Mais Próxima" then
		local melhor, md = nil, math.huge
		for _, nome in ipairs(PARTES_PROX) do
			local pt = char:FindFirstChild(nome)
			if pt and pt:IsA("BasePart") then
				local sp, on = cam:WorldToViewportPoint(pt.Position)
				if on then
					local d = (Vector2.new(sp.X, sp.Y) - mp).Magnitude
					if d < md then melhor, md = pt, d end
				end
			end
		end
		return melhor or char:FindFirstChild("HumanoidRootPart")
	end
	return char:FindFirstChild(modo)
		or (modo == "UpperTorso" and char:FindFirstChild("Torso"))
		or char:FindFirstChild("HumanoidRootPart")
end

local function visivel(origem, parte, char)
	local params = RaycastParams.new()
	params.FilterType = Enum.RaycastFilterType.Exclude
	local ign = listaIgnorar()
	if char then ign[#ign + 1] = char end
	params.FilterDescendantsInstances = ign
	params.IgnoreWater = true
	return Workspace:Raycast(origem, parte.Position - origem, params) == nil
end

local function buscarAlvo(raio, modo, distMax, exigirVisivel)
	local cam = Workspace.CurrentCamera
	if not cam then return nil end
	local mp = posMira()
	local camPos = cam.CFrame.Position
	local melhor, melhorD, melhorP = nil, raio, nil
	for _, p in ipairs(Players:GetPlayers()) do
		if inimigoValido(p) then
			local char, r = p.Character, raiz(p)
			if char and r and (r.Position - camPos).Magnitude <= distMax then
				local parte = escolherParte(char, modo, mp, cam)
				if parte then
					local sp, on = cam:WorldToViewportPoint(parte.Position)
					if on then
						local d = (Vector2.new(sp.X, sp.Y) - mp).Magnitude
						if d < melhorD and (not exigirVisivel or visivel(camPos, parte, char)) then
							melhor, melhorD, melhorP = parte, d, p
						end
					end
				end
			end
		end
	end
	return melhor, melhorP
end

local function previsto(parte, k)
	if k <= 0 then return parte.Position end
	return parte.Position + parte.AssemblyLinearVelocity * k
end

--------------------------------------------------------------
--  HOOKS (silent aim / bala mágica / remote spy)
--  Os closures instalados só chamam Hook.IndexFn / Hook.NamecallFn,
--  então reexecutar o script atualiza a lógica sem reinstalar nada.
--------------------------------------------------------------
local Hook = genv.JefinHook
if not Hook then
	Hook = { Instalado = false }
	genv.JefinHook = Hook
end
local hookAntigo = Hook.Instalado and Hook.Versao ~= VERSAO_HOOK
Hook.Mouse = Mouse
Hook.Ativo, Hook.Alvo, Hook.Pos = false, nil, nil
Hook.Parede, Hook.ForcarCamera, Hook.SilentRay, Hook.Spy = false, false, false, false
Hook.Log = {}

do
	local metodosWS  = { Raycast = true, FindPartOnRay = true, FindPartOnRayWithIgnoreList = true, FindPartOnRayWithWhitelist = true }
	local metodosCam = { ScreenPointToRay = true, ViewportPointToRay = true }

	-- restaura o método de namecall antes de chamar o original (chamadas internas o sobrescrevem)
	local function chamar(self, metodo, ...)
		if setnamecallmethod then setnamecallmethod(metodo) end
		return Hook.oldNamecall(self, ...)
	end

	local function clonarParams(rp)
		local novo = RaycastParams.new()
		if typeof(rp) == "RaycastParams" then
			novo.FilterType = rp.FilterType
			novo.IgnoreWater = rp.IgnoreWater
			novo.CollisionGroup = rp.CollisionGroup
			novo.RespectCanCollide = rp.RespectCanCollide
			novo.FilterDescendantsInstances = rp.FilterDescendantsInstances
		end
		return novo
	end

	local function ehDoJogador(parte)
		return jogadorDe(parte) ~= nil
	end

	local function furarParede(metodo, args)
		if metodo ~= "Raycast" and metodo ~= "FindPartOnRayWithIgnoreList" then
			return chamar(workspace, metodo, table.unpack(args, 1, args.n))
		end
		local trabalho = table.clone(args)
		local ignorados, params = {}, nil
		if metodo == "Raycast" then
			if typeof(args[3]) == "RaycastParams" and args[3].FilterType == Enum.RaycastFilterType.Include then
				return chamar(workspace, metodo, table.unpack(args, 1, args.n))
			end
			params = clonarParams(args[3])
			for _, v in ipairs(params.FilterDescendantsInstances) do ignorados[#ignorados + 1] = v end
			trabalho[3] = params
			if trabalho.n < 3 then trabalho.n = 3 end
		else
			if typeof(args[2]) == "table" then
				for _, v in ipairs(args[2]) do ignorados[#ignorados + 1] = v end
			end
			if trabalho.n < 2 then trabalho.n = 2 end
		end
		for _ = 1, 8 do
			local a, b, c, d = chamar(workspace, metodo, table.unpack(trabalho, 1, trabalho.n))
			local parte = (metodo == "Raycast") and (a and a.Instance) or a
			if not parte or ehDoJogador(parte) then
				return a, b, c, d
			end
			ignorados[#ignorados + 1] = parte
			if params then
				params.FilterDescendantsInstances = ignorados
			else
				trabalho[2] = table.clone(ignorados)
			end
		end
		return chamar(workspace, metodo, table.unpack(trabalho, 1, trabalho.n))
	end

	-- silent aim via raycast: redireciona raios que saem da câmera/cabeça
	local function redirecionar(metodo, args)
		local cam = workspace.CurrentCamera
		local pos = Hook.Pos
		if not cam or not pos then return end
		local camPos = cam.CFrame.Position
		if metodo == "Raycast" then
			local o, d = args[1], args[2]
			if typeof(o) == "Vector3" and typeof(d) == "Vector3" and (o - camPos).Magnitude < 12 then
				args[2] = (pos - o).Unit * d.Magnitude
			end
		else
			local ray = args[1]
			if typeof(ray) == "Ray" and (ray.Origin - camPos).Magnitude < 12 then
				args[1] = Ray.new(ray.Origin, (pos - ray.Origin).Unit * ray.Direction.Magnitude)
			end
		end
	end

	local function registrarRemote(self, metodo, ...)
		local args = table.pack(...)
		task.defer(function()
			local ok, linha = pcall(function()
				local partes = {}
				for i = 1, math.min(args.n, 6) do
					local v = args[i]
					partes[i] = (typeof(v) == "Instance") and v.Name or tostring(v)
				end
				return string.format("%s  %s(%s)", self:GetFullName(), metodo, table.concat(partes, ", "))
			end)
			if ok then
				local log = Hook.Log
				log[#log + 1] = linha
				if #log > 200 then table.remove(log, 1) end
			end
		end)
	end

	Hook.IndexFn = function(self, chave)
		if (chave == "Hit" or chave == "Target" or chave == "UnitRay")
			and Hook.Ativo and Hook.Pos and self == Hook.Mouse and not checkcaller() then
			local pos = Hook.Pos
			if chave == "Hit" then
				return CFrame.new(pos)
			elseif chave == "Target" then
				return Hook.Alvo
			else
				local r = Hook.oldIndex(self, chave)
				return Ray.new(r.Origin, (pos - r.Origin).Unit)
			end
		end
		return Hook.oldIndex(self, chave)
	end

	Hook.NamecallFn = function(self, metodo, ...)
		if not checkcaller() then
			if metodosWS[metodo] and self == workspace then
				local args = nil
				if Hook.Ativo and Hook.SilentRay and Hook.Pos then
					args = table.pack(...)
					redirecionar(metodo, args)
				end
				if Hook.Parede then
					args = args or table.pack(...)
					return furarParede(metodo, args)
				end
				if args then
					return chamar(self, metodo, table.unpack(args, 1, args.n))
				end
			elseif metodosCam[metodo] and Hook.ForcarCamera and Hook.Ativo and Hook.Pos
				and self == workspace.CurrentCamera then
				local r = chamar(self, metodo, ...)
				return Ray.new(r.Origin, (Hook.Pos - r.Origin).Unit * r.Direction.Magnitude)
			elseif Hook.Spy and (metodo == "FireServer" or metodo == "InvokeServer")
				and typeof(self) == "Instance" then
				registrarRemote(self, metodo, ...)
			end
		end
		return chamar(self, metodo, ...)
	end

	function Hook.instalar()
		if Hook.Instalado then return true end
		if not (hookmetamethod and getnamecallmethod and checkcaller) then return false end
		local nc = newcclosure or function(f) return f end
		Hook.oldIndex = hookmetamethod(game, "__index", nc(function(self, chave)
			local fn = Hook.IndexFn
			if fn then return fn(self, chave) end
			return Hook.oldIndex(self, chave)
		end))
		Hook.oldNamecall = hookmetamethod(game, "__namecall", nc(function(self, ...)
			local metodo = getnamecallmethod()
			local fn = Hook.NamecallFn
			if fn then return fn(self, metodo, ...) end
			if setnamecallmethod then setnamecallmethod(metodo) end
			return Hook.oldNamecall(self, ...)
		end))
		Hook.Instalado = true
		Hook.Versao = VERSAO_HOOK
		return true
	end
end

-- retorna false (e avisa) se o executor não suporta; "novo" exige hooks desta versão
local function exigirHook(nome, on, novo)
	if not on then return nil end
	local ok, res = pcall(Hook.instalar)
	if not ok or not res then
		toast(nome .. ": executor sem hookmetamethod")
		return false
	end
	if novo and hookAntigo then
		toast(nome .. ": reentre no jogo p/ atualizar os hooks")
		return false
	end
	return nil
end

--==============================================================
--  MÓDULO: freecam (roda antes do resto no render)
--==============================================================
do
	local pos, yaw, pitch = Vector3.zero, 0, 0
	local ancoraOrig = nil

	T_("Freecam", function(on)
		local cam = Workspace.CurrentCamera
		if on then
			if not cam then return false end
			local look = cam.CFrame.LookVector
			pos = cam.CFrame.Position
			pitch = math.asin(math.clamp(look.Y, -1, 1))
			yaw = math.atan2(-look.X, -look.Z)
			cam.CameraType = Enum.CameraType.Scriptable
			local r = raiz(LocalPlayer)
			if r then
				ancoraOrig = r.Anchored
				r.Anchored = true
			end
		else
			if cam then
				cam.CameraType = Enum.CameraType.Custom
				local h = hum(LocalPlayer)
				if h then cam.CameraSubject = h end
			end
			UserInputService.MouseBehavior = Enum.MouseBehavior.Default
			local r = raiz(LocalPlayer)
			if r and ancoraOrig ~= nil then r.Anchored = ancoraOrig end
			ancoraOrig = nil
		end
	end)

	track(UserInputService.InputChanged:Connect(seguro("freecam_mouse", function(input, processado)
		if Flags["Freecam"] and ((input.UserInputType == Enum.UserInputType.MouseMovement
			and UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2))
			or (MOBILE and input.UserInputType == Enum.UserInputType.Touch and not processado)) then
			local sens = 0.0028
			yaw = yaw - input.Delta.X * sens
			pitch = math.clamp(pitch - input.Delta.Y * sens, -1.5, 1.5)
		end
	end)))

	addRender("freecam", function(cam, dt)
		if not Flags["Freecam"] then return end
		-- botão direito segurado gira a câmera; solto libera o mouse pro menu
		UserInputService.MouseBehavior = UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
			and Enum.MouseBehavior.LockCurrentPosition or Enum.MouseBehavior.Default
		local r = raiz(LocalPlayer)
		if r and not r.Anchored then
			if ancoraOrig == nil then ancoraOrig = false end
			r.Anchored = true
		end
		local rot = CFrame.Angles(0, yaw, 0) * CFrame.Angles(pitch, 0, 0)
		local dir = Vector3.zero
		if not digitando() then
			local ui = UserInputService
			if ui:IsKeyDown(Enum.KeyCode.W) then dir += rot.LookVector end
			if ui:IsKeyDown(Enum.KeyCode.S) then dir -= rot.LookVector end
			if ui:IsKeyDown(Enum.KeyCode.D) then dir += rot.RightVector end
			if ui:IsKeyDown(Enum.KeyCode.A) then dir -= rot.RightVector end
			if ui:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.yAxis end
			if ui:IsKeyDown(Enum.KeyCode.LeftControl) then dir -= Vector3.yAxis end
		end
		if MOBILE then
			local h = hum(LocalPlayer)
			local mv = h and h.MoveDirection or Vector3.zero
			if mv.Magnitude > 0 then
				local lv, rv = rot.LookVector, rot.RightVector
				local ff = Vector3.new(lv.X, 0, lv.Z)
				ff = ff.Magnitude > 0.01 and ff.Unit or ff
				local rr = Vector3.new(rv.X, 0, rv.Z).Unit
				dir += lv * mv:Dot(ff) + rr * mv:Dot(rr)
			end
			if Hold.sobe then dir += Vector3.yAxis end
			if Hold.desce then dir -= Vector3.yAxis end
		end
		if dir.Magnitude > 0 then dir = dir.Unit end
		pos = pos + dir * Cfg.VelocidadeFreecam * dt
		cam.CFrame = CFrame.new(pos) * rot
	end)
end

--==============================================================
--  MÓDULO: mira (aimbot + silent aim)
--==============================================================
do
	local fovCirculo = new("Frame", {
		Name = "FOV", AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1,
		Visible = false, ZIndex = 5, Parent = telaESP,
	})
	canto(fovCirculo, 9999)
	borda(fovCirculo, T.Accent, 1)

	local fovSilentCirculo = new("Frame", {
		Name = "FOVSilent", AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1,
		Visible = false, ZIndex = 5, Parent = telaESP,
	})
	canto(fovSilentCirculo, 9999)
	borda(fovSilentCirculo, T.AccentSuave, 1)

	local alvoPonto = new("Frame", {
		Name = "AlvoSilent", Size = UDim2.new(0, 8, 0, 8), AnchorPoint = Vector2.new(0.5, 0.5),
		BackgroundColor3 = Color3.fromRGB(255, 255, 80), BorderSizePixel = 0,
		Visible = false, ZIndex = 6, Parent = telaESP,
	})
	canto(alvoPonto, 4)

	local silentPlayer = nil
	local silentPermitido = true

	local function rolar()
		silentPermitido = math.random(1, 100) <= Cfg.SilentChance
		cabecaRolada = math.random(1, 100) <= Cfg.ChanceCabeca
	end
	track(UserInputService.InputBegan:Connect(seguro("roll_a", function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then rolar() end
	end)))
	track(UserInputService.InputEnded:Connect(seguro("roll_b", function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1 then rolar() end
	end)))

	local function alvoSilent(cam, mp)
		local camPos = cam.CFrame.Position
		local exigir = Flags["Silent: Só Visível"] == true
		if Flags["Silent: Travar Alvo"] and silentPlayer and inimigoValido(silentPlayer) and silentPlayer.Character then
			local char = silentPlayer.Character
			local r = raiz(silentPlayer)
			local parte = escolherParte(char, Cfg.ParteSilent, mp, cam)
			if r and parte and (r.Position - camPos).Magnitude <= Cfg.DistSilent then
				local _, on = cam:WorldToViewportPoint(parte.Position)
				if on and (not exigir or visivel(camPos, parte, char)) then return parte end
			end
			silentPlayer = nil
		end
		local parte, p = buscarAlvo(Cfg.FOVSilent, Cfg.ParteSilent, Cfg.DistSilent, exigir)
		silentPlayer = p
		return parte
	end

	addRender("mira", function(cam)
		local usaAim = Flags["Aimbot"] and true or false
		local usaSilent = Flags["Silent Aim"] and true or false
		local mp = posMira()

		fovCirculo.Visible = usaAim
		if usaAim then
			fovCirculo.Position = UDim2.new(0, mp.X, 0, mp.Y)
			fovCirculo.Size = UDim2.new(0, Cfg.FOV * 2, 0, Cfg.FOV * 2)
		end
		fovSilentCirculo.Visible = usaSilent
		if usaSilent then
			fovSilentCirculo.Position = UDim2.new(0, mp.X, 0, mp.Y)
			fovSilentCirculo.Size = UDim2.new(0, Cfg.FOVSilent * 2, 0, Cfg.FOVSilent * 2)
		end

		local parte = nil
		if usaSilent and Hook.Instalado then
			local liberado = silentPermitido and (MOBILE or not Flags["Silent: Só ao Atirar"]
				or UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1))
			if liberado then parte = alvoSilent(cam, mp) end
		end
		if parte then
			Hook.Alvo = parte
			Hook.Pos = previsto(parte, Cfg.PredSilent)
			Hook.Ativo = true
		else
			Hook.Alvo, Hook.Pos, Hook.Ativo = nil, nil, false
		end

		if usaSilent and Flags["Silent: Mostrar Alvo"] and Hook.Pos then
			local sp, on = cam:WorldToViewportPoint(Hook.Pos)
			alvoPonto.Visible = on
			alvoPonto.Position = UDim2.new(0, sp.X, 0, sp.Y)
		else
			alvoPonto.Visible = false
		end

		if usaAim and (Flags["Aimbot Sempre Ativo"] or Hold.aim
			or UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)) then
			local alvo = buscarAlvo(Cfg.FOV, Cfg.ParteAlvo, Cfg.DistMax, Cfg.WallCheck)
			if alvo then
				cam.CFrame = cam.CFrame:Lerp(
					CFrame.lookAt(cam.CFrame.Position, previsto(alvo, Cfg.PredAim)), Cfg.Suavizacao)
			end
		end
	end)

	T_("Aimbot")
	T_("Aimbot Sempre Ativo")
	T_("Silent Aim", function(on)
		if exigirHook("silent aim", on) == false then return false end
		if not on then Hook.Ativo, Hook.Alvo, Hook.Pos = false, nil, nil end
	end)
	T_("Silent via Raycast", function(on)
		if exigirHook("silent via raycast", on, true) == false then return false end
		Hook.SilentRay = on
	end)
	T_("Silent: Só Visível")
	T_("Silent: Travar Alvo", function() silentPlayer = nil end)
	T_("Silent: Só ao Atirar")
	T_("Silent: Mostrar Alvo")
	T_("Bala Mágica", function(on)
		if exigirHook("bala mágica", on) == false then return false end
		Hook.Parede = on
	end)
	T_("Forçar via Câmera", function(on)
		if exigirHook("forçar via câmera", on) == false then return false end
		Hook.ForcarCamera = on
	end)
	T_("Ignorar Time", function(on) Cfg.TeamCheck = on end)
	T_("Só Mirar Visível", function(on) Cfg.WallCheck = on end)
end

--==============================================================
--  MÓDULO: triggerbot
--==============================================================
do
	local ocupado, ultimoTiro, intervalo, primeiroVisto, segurando = false, 0, 0, nil, false
	local podeSegurar = (mouse1press and mouse1release) ~= nil or VIM ~= nil

	local function apertar()
		if segurando then return end
		segurando = true
		if mouse1press then
			pcall(mouse1press)
		elseif VIM then
			local mp = posMira()
			pcall(function() VIM:SendMouseButtonEvent(mp.X, mp.Y, 0, true, game, 0) end)
		end
	end

	local function soltar()
		if not segurando then return end
		segurando = false
		if mouse1release then
			pcall(mouse1release)
		elseif VIM then
			local mp = posMira()
			pcall(function() VIM:SendMouseButtonEvent(mp.X, mp.Y, 0, false, game, 0) end)
		end
	end

	local function alvoNaMira()
		local cam = Workspace.CurrentCamera
		if not cam then return false end
		local mp = posMira()
		local camPos = cam.CFrame.Position
		local soCabeca = Flags["Trigger Só Cabeça"] == true

		local ray = cam:ViewportPointToRay(mp.X, mp.Y)
		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		params.FilterDescendantsInstances = listaIgnorar()
		params.IgnoreWater = true
		local res = Workspace:Raycast(ray.Origin, ray.Direction * Cfg.TrigDist, params)
		if res and inimigoValido(jogadorDe(res.Instance)) then
			if not soCabeca or res.Instance.Name == "Head" then return true end
		end

		local nomes = soCabeca and { "Head" } or { "Head", "UpperTorso", "Torso", "HumanoidRootPart" }
		for _, p in ipairs(Players:GetPlayers()) do
			if inimigoValido(p) and p.Character then
				local r = raiz(p)
				if r and (r.Position - camPos).Magnitude <= Cfg.TrigDist then
					for _, nome in ipairs(nomes) do
						local parte = p.Character:FindFirstChild(nome)
						if parte then
							local sp, on = cam:WorldToViewportPoint(parte.Position)
							if on and (Vector2.new(sp.X, sp.Y) - mp).Magnitude <= Cfg.TriggerRaio
								and visivel(camPos, parte, p.Character) then
								return true
							end
						end
					end
				end
			end
		end
		return false
	end

	local function passoTrigger()
		if (isrbxactive and not isrbxactive()) or digitando()
			or (Flags["Trigger Só com ADS"] and not MOBILE and not UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)) then
			soltar()
			primeiroVisto = nil
			return
		end
		if not alvoNaMira() then
			soltar()
			primeiroVisto = nil
			return
		end
		local agora = os.clock()
		primeiroVisto = primeiroVisto or agora
		if agora - primeiroVisto < Cfg.TrigReacao then return end

		if Flags["Trigger Segurar Clique"] and podeSegurar then
			apertar()
			return
		end
		if ocupado or agora - ultimoTiro < intervalo then return end
		ocupado = true
		ultimoTiro = agora
		intervalo = Cfg.TriggerDelay + math.random() * Cfg.TrigJitter
		task.spawn(function()
			for i = 1, Cfg.TrigRajada do
				if not Flags["Triggerbot"] then break end
				pcall(clicar)
				if i < Cfg.TrigRajada then task.wait(0.05) end
			end
			ocupado = false
		end)
	end

	addHB("trigger", function()
		if Flags["Triggerbot"] then passoTrigger() end
	end)

	T_("Triggerbot", function(on)
		if on and not (mouse1click or mouse1press or VIM) then
			toast("executor sem função de clique")
			return false
		end
		if not on then
			soltar()
			primeiroVisto = nil
		end
	end)
	T_("Trigger Só Cabeça")
	T_("Trigger Só com ADS")
	T_("Trigger Segurar Clique", function(on)
		if on and not podeSegurar then
			toast("executor não segura clique")
			return false
		end
		if not on then soltar() end
	end)

	Passos.limpar[#Passos.limpar + 1] = soltar
end

--==============================================================
--  MÓDULO: ESP jogadores + radar
--==============================================================
do
	local esp = {}

	local function criarESP(p)
		if esp[p] or p == LocalPlayer then return end
		local o = {}
		o.caixa = new("Frame", {
			BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false, ZIndex = 1, Parent = telaESP,
		})
		o.caixaStroke = borda(o.caixa, Cfg.CorESP, 1)
		o.nome = new("TextLabel", {
			BackgroundTransparency = 1, Font = FONTE_BOLD, TextSize = 13, TextStrokeTransparency = 0,
			TextColor3 = Color3.new(1, 1, 1), Visible = false, ZIndex = 2, Parent = telaESP,
		})
		o.vidaFundo = new("Frame", {
			BackgroundColor3 = Color3.new(0, 0, 0), BorderSizePixel = 0, Visible = false, ZIndex = 1, Parent = telaESP,
		})
		o.vidaBarra = new("Frame", { BorderSizePixel = 0, Visible = false, ZIndex = 2, Parent = telaESP })
		o.tracer = new("Frame", {
			AnchorPoint = Vector2.new(0, 0.5), BorderSizePixel = 0, Visible = false, ZIndex = 1, Parent = telaESP,
		})
		o.chams = new("Highlight", {
			FillTransparency = 0.5, OutlineTransparency = 0, Enabled = false,
			DepthMode = Enum.HighlightDepthMode.AlwaysOnTop, Parent = pasta,
		})
		esp[p] = o
	end

	local function removerESP(p)
		local o = esp[p]
		if not o then return end
		for _, v in pairs(o) do
			pcall(function() v:Destroy() end)
		end
		esp[p] = nil
	end

	-- arma na mão: Tool, atributo/value de "item equipado", ou modelo/peça presa à mão
	local ATTR_ARMA = { "Equipped", "EquippedItem", "EquippedTool", "HeldItem", "CurrentItem",
		"CurrentWeapon", "ActiveItem", "Weapon", "Item", "Holding" }
	local armaCache = {}

	local function procurarArma(p)
		local c = p.Character
		if not c then return nil end
		local tool = c:FindFirstChildOfClass("Tool")
		if tool then return tool.Name end

		for _, dono in ipairs({ c, p }) do
			for _, nome in ipairs(ATTR_ARMA) do
				local a = dono:GetAttribute(nome)
				if a ~= nil and a ~= false and tostring(a) ~= "" and tostring(a) ~= "0" then
					return tostring(a)
				end
				local v = dono:FindFirstChild(nome)
				if v and v:IsA("ValueBase") and tostring(v.Value) ~= "" and tostring(v.Value) ~= "nil" then
					return tostring(v.Value)
				end
			end
		end

		local mao = c:FindFirstChild("RightHand") or c:FindFirstChild("Right Arm")
		if mao then
			for _, d in ipairs(mao:GetChildren()) do
				if d:IsA("Model") or d:IsA("Tool") or (d:IsA("BasePart") and not d:IsA("Attachment")) then
					return d.Name
				end
			end
		end
		for _, d in ipairs(c:GetChildren()) do
			if d:IsA("Model") and not d:IsA("Accoutrement") then return d.Name end
		end
		return nil
	end

	local function armaDe(p)
		local e = armaCache[p]
		local agora = os.clock()
		if e and agora - e.t < 0.5 then return e.nome end
		local ok, nome = pcall(procurarArma, p)
		if not ok then nome = nil end
		armaCache[p] = { t = agora, nome = nome }
		return nome
	end

	local function atualizarESP(cam)
		local vp = cam.ViewportSize
		local baseTracer = Vector2.new(vp.X / 2, vp.Y)
		local camPos = cam.CFrame.Position
		local espOn, trOn, chOn = Flags["ESP Jogadores"], Flags["Tracers"], Flags["Chams"]

		for p, o in pairs(esp) do
			local r, h = raiz(p), hum(p)
			local vivoP = r ~= nil and h ~= nil and h.Health > 0
			local dist = vivoP and (r.Position - camPos).Magnitude or math.huge
			local okBase = vivoP and dist <= Cfg.DistMax and not (Cfg.TeamCheck and mesmoTime(p))

			o.chams.Enabled = (chOn and okBase) and true or false
			if chOn and okBase then
				o.chams.Adornee = p.Character
				o.chams.FillColor = Cfg.CorESP
				o.chams.OutlineColor = Color3.new(1, 1, 1)
			end

			local pos, naTela = nil, false
			if okBase then
				local sp, on = cam:WorldToViewportPoint(r.Position)
				pos, naTela = Vector2.new(sp.X, sp.Y), on
			end
			local ok = okBase and naTela

			local mostrarCaixa = (espOn and ok) and true or false
			o.caixa.Visible = mostrarCaixa
			o.nome.Visible = mostrarCaixa
			o.vidaFundo.Visible = mostrarCaixa
			o.vidaBarra.Visible = mostrarCaixa
			if mostrarCaixa then
				local topo = cam:WorldToViewportPoint(r.Position + Vector3.new(0, 3, 0))
				local pe = cam:WorldToViewportPoint(r.Position - Vector3.new(0, 3.5, 0))
				local alt = math.max(math.abs(pe.Y - topo.Y), 4)
				local larg = alt * 0.55
				local x, y = pos.X - larg / 2, topo.Y
				o.caixa.Position = UDim2.new(0, x, 0, y)
				o.caixa.Size = UDim2.new(0, larg, 0, alt)
				o.caixaStroke.Color = Cfg.CorESP
				local extra = ""
				if Flags["ESP Arma"] then
					local nomeArma = armaDe(p)
					if nomeArma then extra = "  •  " .. nomeArma end
				end
				o.nome.Position = UDim2.new(0, pos.X - 110, 0, y - 16)
				o.nome.Size = UDim2.new(0, 220, 0, 14)
				o.nome.Text = p.DisplayName .. " [" .. math.floor(dist) .. "m]" .. extra
				local frac = math.clamp(h.Health / math.max(h.MaxHealth, 1), 0, 1)
				o.vidaFundo.Position = UDim2.new(0, x - 6, 0, y)
				o.vidaFundo.Size = UDim2.new(0, 3, 0, alt)
				o.vidaBarra.Position = UDim2.new(0, x - 6, 0, y + alt * (1 - frac))
				o.vidaBarra.Size = UDim2.new(0, 3, 0, alt * frac)
				o.vidaBarra.BackgroundColor3 = Color3.fromRGB(255 * (1 - frac), 255 * frac, 60)
			end

			local mostrarTracer = (trOn and ok) and true or false
			o.tracer.Visible = mostrarTracer
			if mostrarTracer then
				local delta = pos - baseTracer
				o.tracer.Position = UDim2.new(0, baseTracer.X, 0, baseTracer.Y)
				o.tracer.Size = UDim2.new(0, delta.Magnitude, 0, 1)
				o.tracer.Rotation = math.deg(math.atan2(delta.Y, delta.X))
				o.tracer.BackgroundColor3 = Cfg.CorESP
			end
		end
	end

	-- radar 2D
	local radar = new("Frame", {
		Name = "Radar", Size = UDim2.new(0, 150, 0, 150), Position = UDim2.new(1, -170, 0, 20),
		BackgroundColor3 = Color3.fromRGB(16, 16, 18), BackgroundTransparency = 0.25,
		BorderSizePixel = 0, Visible = false, ZIndex = 3, Parent = telaESP,
	})
	canto(radar, 75)
	borda(radar, T.Accent, 1)
	local centro = new("Frame", {
		Size = UDim2.new(0, 6, 0, 6), Position = UDim2.new(0.5, -3, 0.5, -3),
		BackgroundColor3 = Color3.new(1, 1, 1), BorderSizePixel = 0, ZIndex = 5, Parent = radar,
	})
	canto(centro, 3)
	local pontos = {}

	local function pontoDe(p)
		local d = pontos[p]
		if not d then
			d = new("Frame", { Size = UDim2.new(0, 6, 0, 6), BorderSizePixel = 0, ZIndex = 4, Parent = radar })
			canto(d, 3)
			pontos[p] = d
		end
		return d
	end

	local function atualizarRadar(cam)
		local ligado = Flags["Radar"] == true
		radar.Visible = ligado
		if not ligado then return end
		local r = raiz(LocalPlayer)
		if not r then return end
		local look = cam.CFrame.LookVector
		local giro = CFrame.Angles(0, math.atan2(-look.X, -look.Z), 0)
		local escala = 70 / Cfg.RadarRange
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer then
				local d = pontoDe(p)
				local pr = raiz(p)
				if pr and vivo(p) then
					local rel = giro:VectorToObjectSpace(pr.Position - r.Position)
					local x, y = rel.X * escala, rel.Z * escala
					local m = math.sqrt(x * x + y * y)
					if m > 70 then x, y = x * 70 / m, y * 70 / m end
					d.Position = UDim2.new(0.5, x - 3, 0.5, y - 3)
					d.BackgroundColor3 = mesmoTime(p) and T.Verde or Cfg.CorESP
					d.Visible = true
				else
					d.Visible = false
				end
			end
		end
	end

	for _, p in ipairs(Players:GetPlayers()) do criarESP(p) end
	track(Players.PlayerAdded:Connect(criarESP))
	track(Players.PlayerRemoving:Connect(function(p)
		removerESP(p)
		if pontos[p] then
			pontos[p]:Destroy()
			pontos[p] = nil
		end
	end))

	addRender("esp", function(cam)
		atualizarESP(cam)
		atualizarRadar(cam)
	end)

	Passos.limpar[#Passos.limpar + 1] = function()
		for p in pairs(esp) do removerESP(p) end
	end

	T_("ESP Jogadores")
	T_("ESP Arma")
	T_("Tracers")
	T_("Chams")
	T_("Radar")
end

--==============================================================
--  MÓDULO: ESP itens
--==============================================================
do
	local itensFX = {}

	local function limparItens()
		for _, fx in pairs(itensFX) do
			for _, o in pairs(fx) do pcall(function() o:Destroy() end) end
		end
		itensFX = {}
	end

	local function coletarCandidatos(cam)
		local m = varrer()
		local camPos = cam.CFrame.Position
		local lista, vistos = {}, {}

		local function add(alvo, nome)
			if not alvo or vistos[alvo] then return end
			local parte = baseDe(alvo)
			if not parte or not parte.Parent or jogadorDe(parte) then return end
			local d = (parte.Position - camPos).Magnitude
			if d > Cfg.DistMax then return end
			vistos[alvo] = true
			lista[#lista + 1] = { alvo = alvo, parte = parte, nome = nome, d = d }
		end

		for _, t in ipairs(m.tools) do
			add(t:FindFirstChild("Handle"), t.Name)
		end
		for _, p in ipairs(m.prompts) do
			if p.Enabled and casa(textoPrompt(p), PAD.item) then
				local alvo = itemDe(p)
				add(alvo, p.ObjectText ~= "" and p.ObjectText or (alvo and alvo.Name or "item"))
			end
		end

		if #lista == 0 then
			for _, p in ipairs(m.prompts) do
				if p.Enabled then
					local alvo = itemDe(p)
					add(alvo, p.ObjectText ~= "" and p.ObjectText or (alvo and alvo.Name or "item"))
				end
			end
			for _, c in ipairs(m.cliques) do
				local alvo = itemDe(c)
				add(alvo, alvo and alvo.Name or "item")
			end
			for _, n in ipairs(m.nomeados) do
				add(n, n.Name)
			end
		end

		table.sort(lista, function(a, b) return a.d < b.d end)
		return lista
	end

	local function desenharItens()
		local cam = Workspace.CurrentCamera
		if not cam then return end
		local lista = coletarCandidatos(cam)
		local manter = {}

		for i = 1, math.min(#lista, 60) do
			local c = lista[i]
			manter[c.alvo] = true
			local fx = itensFX[c.alvo]
			if not fx then
				fx = {}
				fx.bb = new("BillboardGui", {
					Adornee = c.parte, Size = UDim2.new(0, 160, 0, 18), StudsOffset = Vector3.new(0, 2, 0),
					AlwaysOnTop = true, Parent = pasta,
				})
				fx.txt = new("TextLabel", {
					Size = UDim2.new(1, 0, 1, 0), BackgroundTransparency = 1, Font = FONTE_BOLD,
					TextSize = 12, TextStrokeTransparency = 0, Parent = fx.bb,
				})
				itensFX[c.alvo] = fx
			end
			fx.txt.Text = c.nome .. " [" .. math.floor(c.d) .. "m]"
			fx.txt.TextColor3 = Cfg.CorESP
			if i <= 25 then
				if not fx.hl then
					fx.hl = new("Highlight", {
						Adornee = c.alvo:IsA("Model") and c.alvo or c.parte,
						OutlineColor = Color3.new(1, 1, 1), FillTransparency = 0.6,
						DepthMode = Enum.HighlightDepthMode.AlwaysOnTop, Parent = pasta,
					})
				end
				fx.hl.FillColor = Cfg.CorESP
			elseif fx.hl then
				fx.hl:Destroy()
				fx.hl = nil
			end
		end

		for alvo, fx in pairs(itensFX) do
			if not manter[alvo] then
				for _, o in pairs(fx) do pcall(function() o:Destroy() end) end
				itensFX[alvo] = nil
			end
		end
	end

	T_("ESP Itens", function(on)
		if on then
			iniciarLoop("ESP Itens", 1, desenharItens)
		else
			limparItens()
		end
	end)

	Passos.limpar[#Passos.limpar + 1] = limparItens
end

--==============================================================
--  MÓDULO: movimento
--==============================================================
do
	local UIS = UserInputService

	-- fly
	addHB("fly", function(r, h, cam)
		if not (Flags["Fly"] and r and h and cam) then return end
		local dir = Vector3.zero
		if not digitando() then
			local cf = cam.CFrame
			if UIS:IsKeyDown(Enum.KeyCode.W) then dir += cf.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.S) then dir -= cf.LookVector end
			if UIS:IsKeyDown(Enum.KeyCode.D) then dir += cf.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.A) then dir -= cf.RightVector end
			if UIS:IsKeyDown(Enum.KeyCode.Space) then dir += Vector3.yAxis end
			if UIS:IsKeyDown(Enum.KeyCode.LeftControl) or UIS:IsKeyDown(Enum.KeyCode.Q) then dir -= Vector3.yAxis end
		end
		if MOBILE then
			local mv = h.MoveDirection
			if mv.Magnitude > 0 then
				local look = cam.CFrame.LookVector
				local ff = Vector3.new(look.X, 0, look.Z)
				ff = ff.Magnitude > 0.01 and ff.Unit or ff
				local rv = cam.CFrame.RightVector
				local rr = Vector3.new(rv.X, 0, rv.Z).Unit
				dir += look * mv:Dot(ff) + rr * mv:Dot(rr)
			end
			if Hold.sobe then dir += Vector3.yAxis end
			if Hold.desce then dir -= Vector3.yAxis end
		end
		if dir.Magnitude > 0 then dir = dir.Unit end
		h.PlatformStand = true
		r.AssemblyLinearVelocity = dir * Cfg.VelocidadeFly
		r.AssemblyAngularVelocity = Vector3.zero
		local plano = Vector3.new(cam.CFrame.LookVector.X, 0, cam.CFrame.LookVector.Z)
		if plano.Magnitude > 0.01 then
			r.CFrame = CFrame.lookAt(r.Position, r.Position + plano)
		end
	end)
	T_("Fly", function(on)
		if not on then
			local h = hum(LocalPlayer)
			if h then h.PlatformStand = false end
		end
	end)

	-- speed / queda / bunny hop
	addHB("speed", function(r, h)
		if not (r and h) then return end
		if Flags["Speed Hack"] and not Flags["Fly"] and h.SeatPart == nil then
			local md = h.MoveDirection
			if md.Magnitude > 0 then
				local v = r.AssemblyLinearVelocity
				r.AssemblyLinearVelocity = Vector3.new(md.X * Cfg.VelocidadeSpeed, v.Y, md.Z * Cfg.VelocidadeSpeed)
			end
		end
		if Flags["Bypass de Queda"] then
			local v = r.AssemblyLinearVelocity
			if v.Y < -50 then r.AssemblyLinearVelocity = Vector3.new(v.X, -50, v.Z) end
		end
		if Flags["Bunny Hop"] and not digitando() and UIS:IsKeyDown(Enum.KeyCode.Space)
			and h.FloorMaterial ~= Enum.Material.Air then
			h:ChangeState(Enum.HumanoidStateType.Jumping)
		end
	end)
	T_("Speed Hack")
	T_("Bypass de Queda")
	T_("Bunny Hop")
	T_("Infinite Jump")

	track(UIS.JumpRequest:Connect(seguro("pulo", function()
		if Flags["Infinite Jump"] then
			local h = hum(LocalPlayer)
			if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
		end
	end)))

	-- noclip
	local ncOrig = setmetatable({}, { __mode = "k" })
	track(RunService.Stepped:Connect(seguro("noclip", function()
		if not Flags["Noclip"] then return end
		local c = LocalPlayer.Character
		if not c then return end
		for _, d in ipairs(c:GetDescendants()) do
			if d:IsA("BasePart") and d.CanCollide then
				ncOrig[d] = true
				d.CanCollide = false
			end
		end
	end)))
	T_("Noclip", function(on)
		if not on then
			for parte in pairs(ncOrig) do
				if parte.Parent then parte.CanCollide = true end
				ncOrig[parte] = nil
			end
		end
	end)

	-- hitbox
	local hitOrig = setmetatable({}, { __mode = "k" })
	addHB("hitbox", function()
		if not Flags["Hitbox Expander"] then return end
		for _, p in ipairs(Players:GetPlayers()) do
			if p ~= LocalPlayer then
				local r = raiz(p)
				if r and vivo(p) and not (Cfg.TeamCheck and mesmoTime(p)) then
					if not hitOrig[r] then hitOrig[r] = { r.Size, r.Transparency, r.CanCollide } end
					r.Size = Vector3.new(Cfg.Hitbox, Cfg.Hitbox, Cfg.Hitbox)
					r.Transparency = 0.75
					r.CanCollide = false
				elseif r and hitOrig[r] then
					r.Size, r.Transparency, r.CanCollide = hitOrig[r][1], hitOrig[r][2], hitOrig[r][3]
					hitOrig[r] = nil
				end
			end
		end
	end)
	T_("Hitbox Expander", function(on)
		if not on then
			for parte, d in pairs(hitOrig) do
				if parte.Parent then
					parte.Size, parte.Transparency, parte.CanCollide = d[1], d[2], d[3]
				end
				hitOrig[parte] = nil
			end
		end
	end)

	-- full bright
	local fbOrig = nil
	addHB("fullbright", function()
		if not Flags["Full Bright"] then return end
		Lighting.Brightness = 2
		Lighting.ClockTime = 14
		Lighting.FogEnd = 1e6
		Lighting.GlobalShadows = false
		Lighting.Ambient = Color3.fromRGB(178, 178, 178)
		Lighting.OutdoorAmbient = Color3.fromRGB(178, 178, 178)
	end)
	T_("Full Bright", function(on)
		if on then
			fbOrig = { Lighting.Brightness, Lighting.ClockTime, Lighting.FogEnd,
				Lighting.GlobalShadows, Lighting.Ambient, Lighting.OutdoorAmbient }
		elseif fbOrig then
			Lighting.Brightness, Lighting.ClockTime, Lighting.FogEnd,
				Lighting.GlobalShadows, Lighting.Ambient, Lighting.OutdoorAmbient = table.unpack(fbOrig)
			fbOrig = nil
		end
	end)

	-- FOV da câmera
	local fovOrig = nil
	addRender("fovcam", function(cam)
		if Flags["FOV Customizado"] then cam.FieldOfView = Cfg.CampoVisao end
	end)
	T_("FOV Customizado", function(on)
		local cam = Workspace.CurrentCamera
		if not cam then return false end
		if on then
			fovOrig = fovOrig or cam.FieldOfView
		elseif fovOrig then
			cam.FieldOfView = fovOrig
			fovOrig = nil
		end
	end)

	-- spinbot
	addHB("spin", function(r, h)
		if not (Flags["Spinbot"] and r and h) or Flags["Fly"] or Flags["Grudar no Alvo"] then return end
		h.AutoRotate = false
		r.CFrame = r.CFrame * CFrame.Angles(0, math.rad(Cfg.SpinVel), 0)
	end)
	T_("Spinbot", function(on)
		if not on then
			local h = hum(LocalPlayer)
			if h then h.AutoRotate = true end
		end
	end)

	-- super pulo
	local pulo = nil
	addHB("pulo", function(r, h)
		if not (Flags["Super Pulo"] and h) then return end
		if not pulo or pulo.h ~= h then
			pulo = { h = h, uso = h.UseJumpPower, forca = h.JumpPower }
		end
		h.UseJumpPower = true
		h.JumpPower = Cfg.PuloForca
	end)
	T_("Super Pulo", function(on)
		if not on and pulo then
			if pulo.h.Parent then
				pulo.h.UseJumpPower = pulo.uso
				pulo.h.JumpPower = pulo.forca
			end
			pulo = nil
		end
	end)

	-- gravidade
	local gravOrig = nil
	addHB("gravidade", function()
		if Flags["Gravidade Baixa"] and Workspace.Gravity ~= Cfg.Gravidade then
			Workspace.Gravity = Cfg.Gravidade
		end
	end)
	T_("Gravidade Baixa", function(on)
		if on then
			gravOrig = gravOrig or Workspace.Gravity
		elseif gravOrig then
			Workspace.Gravity = gravOrig
			gravOrig = nil
		end
	end)

	-- anti void
	local seguroCF = nil
	addHB("antivoid", function(r, h)
		if not (Flags["Anti Void"] and r and h) then return end
		local limite = Workspace.FallenPartsDestroyHeight
		if h.FloorMaterial ~= Enum.Material.Air and r.Position.Y > limite + 150 then
			seguroCF = r.CFrame
		elseif seguroCF and r.Position.Y < limite + 60 then
			r.AssemblyLinearVelocity = Vector3.zero
			r.CFrame = seguroCF + Vector3.new(0, 3, 0)
		end
	end)
	T_("Anti Void")

	-- click tp (CTRL + clique)
	track(UIS.InputBegan:Connect(seguro("clicktp", function(input, processado)
		if not Flags["Click TP"] or processado or digitando() then return end
		if input.UserInputType ~= Enum.UserInputType.MouseButton1 or not UIS:IsKeyDown(Enum.KeyCode.LeftControl) then return end
		local cam = Workspace.CurrentCamera
		if not cam then return end
		local mp = UIS:GetMouseLocation()
		local ray = cam:ViewportPointToRay(mp.X, mp.Y)
		local params = RaycastParams.new()
		params.FilterType = Enum.RaycastFilterType.Exclude
		params.FilterDescendantsInstances = listaIgnorar()
		local res = Workspace:Raycast(ray.Origin, ray.Direction * 5000, params)
		if res then irPara(CFrame.new(res.Position + Vector3.new(0, 4, 0))) end
	end)))
	T_("Click TP")

	-- anti afk / rejoin
	track(LocalPlayer.Idled:Connect(seguro("afk", function()
		if Flags["Anti AFK"] then
			VirtualUser:CaptureController()
			VirtualUser:ClickButton2(Vector2.new())
		end
	end)))
	track(GuiService.ErrorMessageChanged:Connect(seguro("rejoin", function(msg)
		if Flags["Auto Rejoin"] and msg and msg ~= "" then
			task.wait(2)
			TeleportService:Teleport(game.PlaceId, LocalPlayer)
		end
	end)))
	T_("Anti AFK")
	T_("Auto Rejoin")
end

--==============================================================
--  MÓDULO: armas (no recoil, no spread, tiro rápido, munição)
--==============================================================
do
	local CH_RECUO    = { "Recoil", "recoil", "RecoilX", "RecoilY", "VerticalRecoil", "HorizontalRecoil", "RecoilMax", "RecoilMin", "RecoilAmount" }
	local CH_SPREAD   = { "Spread", "spread", "BaseSpread", "MinSpread", "MaxSpread", "SpreadX", "SpreadY", "Inaccuracy", "Dispersion" }
	local CH_COOLDOWN = { "Cooldown", "FireDelay", "ShootDelay", "ShootCooldown", "FireCooldown", "TimeBetweenShots", "ReloadTime", "ReloadDuration", "EquipTime" }
	local CH_AMMO     = { "Ammo", "CurrentAmmo", "Clip", "CurrentClip", "StoredAmmo", "ReserveAmmo", "Bullets" }

	local ARMA = {
		{ flag = "No Recoil",        tipo = "recuo",   chaves = CH_RECUO,    valor = 0 },
		{ flag = "No Spread",        tipo = "spread",  chaves = CH_SPREAD,   valor = 0 },
		{ flag = "Tiro Rápido",      tipo = "rapido",  chaves = CH_COOLDOWN, valor = 0.02 },
		{ flag = "Munição Infinita", tipo = "ammo",    chaves = CH_AMMO,     valor = 999 },
	}

	-- guarda o valor original uma única vez por (objeto, chave)
	local orig = {}
	local function guardar(tipo, obj, chave, valor)
		local t = orig[tipo]
		if not t then
			t = setmetatable({}, { __mode = "k" })
			orig[tipo] = t
		end
		local e = t[obj]
		if not e then
			e = {}
			t[obj] = e
		end
		if e[chave] == nil then e[chave] = valor end
	end

	local function restaurar(tipo)
		local t = orig[tipo]
		if not t then return end
		for obj, e in pairs(t) do
			for chave, v in pairs(e) do
				pcall(function()
					if typeof(obj) == "Instance" then
						if chave == "Value" then obj.Value = v else obj:SetAttribute(string.sub(chave, 2), v) end
					else
						rawset(obj, chave, v)
					end
				end)
			end
			t[obj] = nil
		end
	end

	local function aplicar(tipo, chaves, novo)
		local set = {}
		for _, k in ipairs(chaves) do set[k] = true end
		local fontes = {}
		if LocalPlayer.Character then fontes[#fontes + 1] = LocalPlayer.Character end
		local bp = LocalPlayer:FindFirstChildOfClass("Backpack")
		if bp then fontes[#fontes + 1] = bp end
		for _, f in ipairs(fontes) do
			for _, d in ipairs(f:GetDescendants()) do
				if (d:IsA("NumberValue") or d:IsA("IntValue")) and set[d.Name] and d.Value ~= novo then
					guardar(tipo, d, "Value", d.Value)
					d.Value = novo
				end
				for k, v in pairs(d:GetAttributes()) do
					if set[k] and type(v) == "number" and v ~= novo then
						guardar(tipo, d, "@" .. k, v)
						d:SetAttribute(k, novo)
					end
				end
			end
		end
		if getgc then
			for i, t in ipairs(getgc(true)) do
				if type(t) == "table" and not (isreadonly and isreadonly(t)) then
					for _, k in ipairs(chaves) do
						local v = rawget(t, k)
						if type(v) == "number" and v ~= novo then
							if pcall(rawset, t, k, novo) then guardar(tipo, t, k, v) end
						end
					end
				end
				if i % 3000 == 0 then task.wait() end
			end
		end
	end

	local function algum()
		for _, a in ipairs(ARMA) do
			if Flags[a.flag] then return true end
		end
		return false
	end

	local rodando = false
	local function garantirLoop()
		if rodando then return end
		rodando = true
		task.spawn(function()
			while not encerrado and algum() do
				for _, a in ipairs(ARMA) do
					if Flags[a.flag] then
						pcall(aplicar, a.tipo, a.chaves, a.valor)
					else
						restaurar(a.tipo)
					end
				end
				for _ = 1, 12 do
					if encerrado or not algum() then break end
					task.wait(0.5)
				end
			end
			rodando = false
		end)
	end

	for _, a in ipairs(ARMA) do
		T_(a.flag, function(on)
			if on then garantirLoop() else restaurar(a.tipo) end
		end)
	end
end

--==============================================================
--  MÓDULO: farm / coleta / prompts
--==============================================================
do
	local function passoFarm(padroes)
		local r = raiz(LocalPlayer)
		if not r then return end
		local m = varrer()
		local melhor, md = nil, math.huge
		for _, d in ipairs(m.prompts) do
			if d.Parent and d.Enabled and casa(textoPrompt(d), padroes) then
				local pos = posDe(d)
				if pos then
					local dist = (pos - r.Position).Magnitude
					if dist < md then melhor, md = d, dist end
				end
			end
		end
		if melhor then acionarPrompt(melhor, md > 10) end
	end

	local function passoColetar()
		local r = raiz(LocalPlayer)
		if not r then return end
		local m = varrer()
		for _, d in ipairs(m.prompts) do
			if d.Parent and d.Enabled and casa(textoPrompt(d), PAD.pegar) then
				local pos = posDe(d)
				if pos and (pos - r.Position).Magnitude <= Cfg.RaioColeta then acionarPrompt(d, false) end
			end
		end
		if firetouchinterest then
			for _, t in ipairs(m.tools) do
				local hnd = t:FindFirstChild("Handle")
				if hnd and hnd:IsA("BasePart") and (hnd.Position - r.Position).Magnitude <= Cfg.RaioColeta + 2 then
					pcall(function()
						firetouchinterest(r, hnd, 0)
						firetouchinterest(r, hnd, 1)
					end)
				end
			end
		end
	end

	local function exigirPrompt(on)
		if on and not fireproximityprompt then
			toast("executor sem fireproximityprompt")
			return false
		end
	end

	T_("Farm Gari", function(on)
		if exigirPrompt(on) == false then return false end
		if on then iniciarLoop("Farm Gari", 0.6, function() passoFarm(PAD.gari) end) end
	end)
	T_("Farm Minerador", function(on)
		if exigirPrompt(on) == false then return false end
		if on then iniciarLoop("Farm Minerador", 0.6, function() passoFarm(PAD.minera) end) end
	end)
	T_("Auto Coletar", function(on)
		if on then iniciarLoop("Auto Coletar", 0.5, passoColetar) end
	end)

	-- prompts instantâneos / de longe
	local promptOrig = setmetatable({}, { __mode = "k" })
	local rodando = false
	local function passoPrompts()
		for _, d in ipairs(varrer().prompts) do
			if d.Parent then
				local o = promptOrig[d]
				if not o then
					o = { d.HoldDuration, d.MaxActivationDistance, d.RequiresLineOfSight }
					promptOrig[d] = o
				end
				if Flags["Interação Instantânea"] then d.HoldDuration = 0 end
				if Flags["Interação à Distância"] then
					d.MaxActivationDistance = math.max(o[2], 60)
					d.RequiresLineOfSight = false
				end
			end
		end
	end
	local function restaurarPrompts(hold, dist)
		for d, o in pairs(promptOrig) do
			if d.Parent then
				if hold then d.HoldDuration = o[1] end
				if dist then
					d.MaxActivationDistance = o[2]
					d.RequiresLineOfSight = o[3]
				end
			end
		end
	end
	local function garantirPrompts()
		if rodando then return end
		rodando = true
		task.spawn(function()
			while not encerrado and (Flags["Interação Instantânea"] or Flags["Interação à Distância"]) do
				pcall(passoPrompts)
				task.wait(1)
			end
			rodando = false
		end)
	end
	T_("Interação Instantânea", function(on)
		if on then garantirPrompts() else restaurarPrompts(true, false) end
	end)
	T_("Interação à Distância", function(on)
		if on then garantirPrompts() else restaurarPrompts(false, true) end
	end)
end

--==============================================================
--  MÓDULO: roubadas (kill aura, grudar, auto clicker, spy)
--==============================================================
do
	local ultimoAura = 0
	addHB("killaura", function(r, h)
		if not (Flags["Kill Aura"] and r and h) then return end
		local agora = os.clock()
		if agora - ultimoAura < 0.08 then return end
		local tool = LocalPlayer.Character and LocalPlayer.Character:FindFirstChildOfClass("Tool")
		if not tool then return end
		local alvo = maisProximo(Cfg.KillAuraRaio)
		local ar = alvo and raiz(alvo)
		if not ar then return end
		ultimoAura = agora
		r.CFrame = CFrame.lookAt(r.Position, Vector3.new(ar.Position.X, r.Position.Y, ar.Position.Z))
		pcall(function() tool:Activate() end)
	end)
	T_("Kill Aura")

	addHB("grudar", function(r, h)
		if not (Flags["Grudar no Alvo"] and r and h) then return end
		local alvo = maisProximo(Cfg.DistMax)
		local ar = alvo and raiz(alvo)
		if not ar then return end
		r.AssemblyLinearVelocity = Vector3.zero
		r.CFrame = CFrame.lookAt((ar.CFrame * CFrame.new(0, 0, Cfg.TpAtrasDist)).Position, ar.Position)
	end)
	T_("Grudar no Alvo")

	local ultimoClique = 0
	addHB("autoclick", function()
		if not Flags["Auto Clicker"] or digitando() then return end
		if not MOBILE and not UserInputService:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) then return end
		local agora = os.clock()
		if agora - ultimoClique < 1 / math.max(Cfg.CPS, 1) then return end
		ultimoClique = agora
		task.spawn(pcall, clicar)
	end)
	T_("Auto Clicker", function(on)
		if on and not (mouse1click or mouse1press or VIM) then
			toast("executor sem função de clique")
			return false
		end
	end)

	T_("Spy de Remotes", function(on)
		if exigirHook("spy de remotes", on, true) == false then return false end
		Hook.Spy = on
	end)
end

--==============================================================
--  BOTÕES
--==============================================================
local conv = {
	ms   = { para = function(x) return math.floor(x * 1000 + 0.5) end, de = function(v) return v / 1000 end },
	cent = { para = function(x) return math.floor(x * 100 + 0.5) end,  de = function(v) return v / 100 end },
}

-- cria um botão que abre um slider ligado a Cfg[chave]
local function slider(nome, titulo, minimo, maximo, chave, c)
	Motor.Botoes[nome] = function()
		local atual = c and c.para(Cfg[chave]) or Cfg[chave]
		UI.slider(titulo, minimo, maximo, atual, function(v)
			Cfg[chave] = c and c.de(v) or v
		end)
	end
end

slider("Distância Máxima",        "Distância Máxima",                  100, 5000, "DistMax")
slider("FOV do Aimbot",           "FOV do Aimbot",                      30,  500, "FOV")
slider("Suavização do Aimbot",    "Suavização (5=suave, 100=seco)",      5,  100, "Suavizacao", conv.cent)
slider("Predição do Aimbot",      "Predição do Aimbot (x0.01s)",         0,   40, "PredAim", conv.cent)
slider("FOV do Silent Aim",       "FOV do Silent Aim",                  10,  500, "FOVSilent")
slider("Chance do Silent Aim",    "Chance do Silent (%)",                1,  100, "SilentChance")
slider("Chance de Cabeça",        "Chance de Cabeça (%) — modo Aleatória", 0, 100, "ChanceCabeca")
slider("Distância do Silent",     "Distância do Silent",                50, 5000, "DistSilent")
slider("Predição do Silent",      "Predição do Silent (x0.01s)",         0,   40, "PredSilent", conv.cent)
slider("Delay do Triggerbot",     "Intervalo entre tiros (ms)",         30,  500, "TriggerDelay", conv.ms)
slider("Delay de Reação",         "Delay de reação (ms)",                0,  400, "TrigReacao", conv.ms)
slider("Variação do Delay",       "Variação aleatória (ms)",             0,  300, "TrigJitter", conv.ms)
slider("Raio do Triggerbot",      "Raio do Triggerbot (px)",             4,   60, "TriggerRaio")
slider("Distância do Trigger",    "Distância do Trigger",               20, 3000, "TrigDist")
slider("Rajada do Trigger",       "Tiros por disparo",                   1,    6, "TrigRajada")
slider("Tamanho da Hitbox",       "Tamanho da Hitbox",                   4,   30, "Hitbox")
slider("Velocidade da Freecam",   "Velocidade da Freecam",              20,  300, "VelocidadeFreecam")
slider("Velocidade do Fly",       "Velocidade do Fly",                  10,  190, "VelocidadeFly")
slider("Velocidade do Speed",     "Velocidade do Speed",                10,  190, "VelocidadeSpeed")
slider("Raio da Kill Aura",       "Raio da Kill Aura",                   5,   60, "KillAuraRaio")
slider("Distância do Grudar",     "Distância atrás do alvo",             2,   20, "TpAtrasDist")
slider("Força do Pulo",           "Força do Super Pulo",                30,  250, "PuloForca")
slider("Gravidade",               "Gravidade (196 = normal)",           20,  196, "Gravidade")
slider("FOV da Câmera",           "FOV da Câmera",                      30,  120, "CampoVisao")
slider("Velocidade do Spin",      "Velocidade do Spinbot",               5,   90, "SpinVel")
slider("CPS do Auto Clicker",     "Cliques por segundo",                 3,   40, "CPS")
slider("Raio do Saque",           "Raio do Roubar Inventário",          10,  150, "RaioLoot")
slider("Raio de Coleta",          "Raio do Auto Coletar",                5,   60, "RaioColeta")
slider("Raio do Radar",           "Alcance do Radar (studs)",           50, 1000, "RadarRange")

local function menuParte(titulo, chave)
	local opcoes = {
		{ "Cabeça (Head)", "Head" },
		{ "Tronco (UpperTorso)", "UpperTorso" },
		{ "Centro (HumanoidRootPart)", "HumanoidRootPart" },
		{ "Mais próxima do mouse", "Mais Próxima" },
		{ "Aleatória (cabeça/tronco)", "Aleatória" },
	}
	local ops = {}
	for _, o in ipairs(opcoes) do
		ops[#ops + 1] = {
			texto = (Cfg[chave] == o[2] and "• " or "") .. o[1],
			acao = function()
				Cfg[chave] = o[2]
				toast("mira: " .. o[1])
			end,
		}
	end
	UI.menu(titulo, ops)
end

Motor.Botoes["Parte do Corpo (Aimbot)"] = function() menuParte("Aimbot mira em", "ParteAlvo") end
Motor.Botoes["Parte do Silent"]         = function() menuParte("Silent mira em", "ParteSilent") end

Motor.Botoes["Cor do ESP"] = function()
	UI.cores(function(cor) Cfg.CorESP = cor end)
end

Motor.Botoes["Auto Revistar"] = function()
	if not fireproximityprompt then toast("executor sem fireproximityprompt"); return end
	local r = raiz(LocalPlayer)
	if not r then return end
	task.spawn(function()
		local n = 0
		for _, d in ipairs(Workspace:GetDescendants()) do
			if d:IsA("ProximityPrompt") and d.Enabled and casa(textoPrompt(d), PAD.revista) then
				local pos = posDe(d)
				if pos and (pos - r.Position).Magnitude <= 25 then
					acionarPrompt(d, false)
					n += 1
					task.wait(0.15)
				end
			end
		end
		toast(n > 0 and ("revistados: " .. n) or "nada para revistar por perto")
	end)
end

-- saqueia corpos, caixas e itens num raio e volta pro ponto de origem
Motor.Botoes["Roubar Inventário"] = function()
	if not fireproximityprompt then toast("executor sem fireproximityprompt"); return end
	local r = raiz(LocalPlayer)
	if not r then toast("sem personagem"); return end
	task.spawn(function()
		local origem = r.CFrame
		local alvos = {}
		for _, d in ipairs(varrer(true).prompts) do
			if d.Parent and d.Enabled then
				local txt = textoPrompt(d)
				if casa(txt, PAD.revista) or casa(txt, PAD.item) then
					local pos = posDe(d)
					if pos then
						local dist = (pos - r.Position).Magnitude
						if dist <= Cfg.RaioLoot then alvos[#alvos + 1] = { d = d, dist = dist } end
					end
				end
			end
		end
		table.sort(alvos, function(a, b) return a.dist < b.dist end)
		local n = 0
		for i = 1, math.min(#alvos, 40) do
			if encerrado then return end
			local a = alvos[i]
			if a.d.Parent and a.d.Enabled then
				acionarPrompt(a.d, a.dist > 12)
				n += 1
				task.wait(0.2)
			end
		end
		irPara(origem)
		toast(n > 0 and ("saqueados: " .. n) or "nada para saquear no raio")
	end)
end

Motor.Botoes["Log de Remotes"] = function()
	local log = Hook.Log
	if #log == 0 then toast("log vazio — ligue o Spy de Remotes"); return end
	if setclipboard then
		pcall(setclipboard, table.concat(log, "\n"))
		toast("log copiado (" .. #log .. ")")
	end
	local ops = {}
	for i = #log, math.max(#log - 24, 1), -1 do
		ops[#ops + 1] = { texto = log[i] }
	end
	UI.menu("Últimos remotes", ops)
end

Motor.Botoes["Diagnóstico de Itens"] = function()
	local r = raiz(LocalPlayer)
	if not r then toast("sem personagem"); return end
	local achados = {}
	for _, d in ipairs(Workspace:GetDescendants()) do
		local tipo = nil
		if d:IsA("ProximityPrompt") then
			tipo = "Prompt"
		elseif d:IsA("ClickDetector") then
			tipo = "Click"
		elseif d:IsA("Tool") and d.Parent and not Players:GetPlayerFromCharacter(d.Parent) then
			tipo = "Tool"
		end
		if tipo then
			local alvo = (tipo == "Tool") and d:FindFirstChild("Handle") or baseDe(itemDe(d))
			if alvo and alvo:IsA("BasePart") then
				achados[#achados + 1] = {
					tipo = tipo,
					d = math.floor((alvo.Position - r.Position).Magnitude),
					nome = d.Name,
					pai = d.Parent and d.Parent.Name or "?",
					caminho = d:GetFullName(),
					acao = tipo == "Prompt" and (d.ActionText .. " / " .. d.ObjectText) or "",
				}
			end
		end
	end
	table.sort(achados, function(a, b) return a.d < b.d end)
	if #achados == 0 then toast("nenhum prompt, clique ou tool no mapa"); return end

	local ops, linhas = {}, {}
	for i, a in ipairs(achados) do
		linhas[#linhas + 1] = string.format("%s | %dm | %s | %s", a.tipo, a.d, a.caminho, a.acao)
		if i <= 25 then
			ops[#ops + 1] = { texto = string.format("%s  %dm  %s < %s", a.tipo, a.d, a.nome, a.pai) }
		end
	end
	if setclipboard then
		pcall(setclipboard, table.concat(linhas, "\n"))
		toast("lista copiada (" .. #achados .. ")")
	end
	UI.menu("Itens por perto", ops)
end

local posSalva = nil
local rota, rotaAtiva = {}, false

Motor.Botoes["Ir para Base"] = function()
	local sp = LocalPlayer.RespawnLocation or Workspace:FindFirstChildWhichIsA("SpawnLocation", true)
	if sp then
		irPara(sp.CFrame + Vector3.new(0, 5, 0))
		toast("teleportado para a base")
	else
		toast("nenhum spawn encontrado")
	end
end

local function opcoesJogadores(acao)
	local lista = {}
	for _, p in ipairs(Players:GetPlayers()) do
		if p ~= LocalPlayer then lista[#lista + 1] = p end
	end
	table.sort(lista, function(a, b) return a.Name:lower() < b.Name:lower() end)
	local ops = {}
	for _, p in ipairs(lista) do
		ops[#ops + 1] = {
			texto = p.DisplayName .. "  (@" .. p.Name .. ")",
			acao = function() acao(p) end,
		}
	end
	return ops
end

Motor.Botoes["Diagnóstico de Jogador"] = function()
	UI.menu("Diagnosticar quem?", opcoesJogadores(function(p)
		local c = p.Character
		if not c then toast("alvo sem personagem"); return end
		local linhas = { "player: " .. p.Name .. "  team=" .. tostring(p.Team) }
		for k, v in pairs(p:GetAttributes()) do linhas[#linhas + 1] = "player attr " .. k .. " = " .. tostring(v) end
		for k, v in pairs(c:GetAttributes()) do linhas[#linhas + 1] = "char attr " .. k .. " = " .. tostring(v) end
		local base = #c:GetFullName() + 2
		local n = 0
		for _, d in ipairs(c:GetDescendants()) do
			n += 1
			if n > 250 then break end
			local linha = d.ClassName .. "  " .. string.sub(d:GetFullName(), base)
			if d:IsA("ValueBase") then linha = linha .. " = " .. tostring(d.Value) end
			for k, v in pairs(d:GetAttributes()) do linha = linha .. "  [" .. k .. "=" .. tostring(v) .. "]" end
			linhas[#linhas + 1] = linha
		end
		if setclipboard then
			pcall(setclipboard, table.concat(linhas, "\n"))
			toast("árvore copiada (" .. #linhas .. " linhas)")
		else
			toast("executor sem setclipboard")
		end
	end))
end

Motor.Botoes["Teleportar até Jogador"] = function()
	UI.menu("Teleportar até", opcoesJogadores(function(p)
		local r = raiz(p)
		if r then irPara(r.CFrame * CFrame.new(0, 0, 3)) else toast("alvo sem personagem") end
	end))
end

Motor.Botoes["Espectar Jogador"] = function()
	UI.menu("Espectar", opcoesJogadores(function(p)
		local h = hum(p)
		local cam = Workspace.CurrentCamera
		if h and cam then cam.CameraSubject = h else toast("alvo sem personagem") end
	end))
end

Motor.Botoes["Voltar Câmera"] = function()
	local h = hum(LocalPlayer)
	local cam = Workspace.CurrentCamera
	if h and cam then cam.CameraSubject = h end
end

Motor.Botoes["Salvar Posição"] = function()
	local r = raiz(LocalPlayer)
	if r then
		posSalva = r.CFrame
		toast("posição salva")
	end
end

Motor.Botoes["Ir para Salvo"] = function()
	if posSalva then irPara(posSalva) else toast("nenhuma posição salva") end
end

Motor.Botoes["Entrar em Emprego"] = function()
	local ops = {}
	for _, d in ipairs(Workspace:GetDescendants()) do
		if #ops >= 25 then break end
		if d:IsA("ProximityPrompt") and casa(textoPrompt(d), PAD.emprego) then
			local nome = d.ObjectText ~= "" and d.ObjectText or (d.Parent and d.Parent.Name or "?")
			ops[#ops + 1] = {
				texto = nome .. "  —  " .. d.ActionText,
				acao = function()
					if not acionarPrompt(d, true) then toast("executor sem fireproximityprompt") end
				end,
			}
		end
	end
	if #ops == 0 then toast("nenhum emprego encontrado"); return end
	UI.menu("Empregos", ops)
end

local function iniciarRota()
	if #rota < 2 then toast("adicione pelo menos 2 pontos"); return false end
	rotaAtiva = true
	task.spawn(function()
		local i = 1
		while rotaAtiva and not encerrado do
			local h, r = hum(LocalPlayer), raiz(LocalPlayer)
			if h and r then
				h:MoveTo(rota[i])
				local t0 = os.clock()
				while rotaAtiva and not encerrado and os.clock() - t0 < 8 do
					r = raiz(LocalPlayer)
					if not r or (r.Position - rota[i]).Magnitude <= 4 then break end
					task.wait(0.1)
				end
				i = i % #rota + 1
			else
				task.wait(0.5)
			end
		end
	end)
	return true
end

Motor.Botoes["Rota Personalizada"] = function()
	UI.menu("Rota Personalizada", {
		{
			texto = "Adicionar ponto atual  (" .. #rota .. ")",
			manter = true,
			acao = function()
				local r = raiz(LocalPlayer)
				if r then rota[#rota + 1] = r.Position end
				return "Adicionar ponto atual  (" .. #rota .. ")"
			end,
		},
		{
			texto = "Limpar pontos",
			manter = true,
			acao = function()
				rota = {}
				rotaAtiva = false
				return "Limpar pontos  (feito)"
			end,
		},
		{
			texto = rotaAtiva and "Parar rota" or "Iniciar rota",
			manter = true,
			acao = function()
				if rotaAtiva then
					rotaAtiva = false
					return "Iniciar rota"
				end
				return iniciarRota() and "Parar rota" or "Iniciar rota"
			end,
		},
	})
end

Motor.Botoes["Lista de Staffs"] = function()
	task.spawn(function()
		local grupo = (game.CreatorType == Enum.CreatorType.Group) and game.CreatorId or nil
		local ops = {}
		for _, p in ipairs(Players:GetPlayers()) do
			local cargo, rank = nil, nil
			if grupo then
				pcall(function()
					rank = p:GetRankInGroup(grupo)
					cargo = p:GetRoleInGroup(grupo)
				end)
			end
			local equipe = p.Team and p.Team.Name or ""
			local porCargo = rank ~= nil and rank > 1
			local porEquipe = casa(equipe, { "staff", "admin", "mod", "suporte", "equipe" })
			if porCargo or porEquipe then
				ops[#ops + 1] = { texto = p.DisplayName .. "  —  " .. (porCargo and cargo or equipe) }
			end
		end
		if #ops == 0 then toast("nenhum staff online detectado"); return end
		UI.menu("Staffs online", ops)
	end)
end

Motor.Botoes["Entrar em Carro"] = function()
	local r = raiz(LocalPlayer)
	if not r then return end
	local melhor, ms = nil, 150
	for _, d in ipairs(Workspace:GetDescendants()) do
		if (d:IsA("VehicleSeat") or d:IsA("Seat")) and not d.Disabled and d.Occupant == nil then
			local score = (d.Position - r.Position).Magnitude - (d:IsA("VehicleSeat") and 20 or 0)
			if score < ms then melhor, ms = d, score end
		end
	end
	if melhor then
		irPara(melhor.CFrame * CFrame.new(0, 2, 0))
	else
		toast("nenhum carro livre por perto")
	end
end

Motor.Botoes["Copiar Job ID"] = function()
	if setclipboard then
		setclipboard(game.JobId)
		toast("Job ID copiado")
	else
		toast("executor sem setclipboard")
	end
end

Motor.Botoes["Servidor Hop"] = function()
	local req = request or http_request or (type(syn) == "table" and syn.request) or nil
	if not req then toast("executor sem request"); return end
	task.spawn(function()
		toast("procurando servidor...")
		local ok, res = pcall(req, {
			Url = "https://games.roblox.com/v1/games/" .. tostring(game.PlaceId)
				.. "/servers/Public?sortOrder=Asc&limit=100",
			Method = "GET",
		})
		if not ok or not res or not res.Body then toast("falha ao listar servidores"); return end
		local okJ, dados = pcall(function() return HttpService:JSONDecode(res.Body) end)
		if not okJ or type(dados) ~= "table" or type(dados.data) ~= "table" then
			toast("resposta inválida da API")
			return
		end
		local livres = {}
		for _, s in ipairs(dados.data) do
			if s.id ~= game.JobId and s.playing < s.maxPlayers then livres[#livres + 1] = s.id end
		end
		if #livres == 0 then toast("nenhum servidor livre"); return end
		TeleportService:TeleportToPlaceInstance(game.PlaceId, livres[math.random(#livres)], LocalPlayer)
	end)
end

--------------------------------------------------------------
--  loops principais
--------------------------------------------------------------
track(RunService.Heartbeat:Connect(function(dt)
	if encerrado then return end
	local r, h = raiz(LocalPlayer), hum(LocalPlayer)
	local cam = Workspace.CurrentCamera
	for i = 1, #Passos.hb do
		Passos.hb[i](r, h, cam, dt)
	end
end))

pcall(function() RunService:UnbindFromRenderStep("JefinRender") end)
RunService:BindToRenderStep("JefinRender", Enum.RenderPriority.Camera.Value + 1, function(dt)
	if encerrado then return end
	local cam = Workspace.CurrentCamera
	if not cam then return end
	for i = 1, #Passos.render do
		Passos.render[i](cam, dt)
	end
end)

--------------------------------------------------------------
--  limpeza
--------------------------------------------------------------
local function limpar()
	encerrado = true
	Motor.encerrado = true
	rotaAtiva = false
	for nome, fn in pairs(Motor.Toggles) do
		if Flags[nome] then pcall(fn, false) end
	end
	Hook.Ativo, Hook.Alvo, Hook.Pos = false, nil, nil
	Hook.Parede, Hook.ForcarCamera, Hook.SilentRay, Hook.Spy = false, false, false, false
	pcall(function() RunService:UnbindFromRenderStep("JefinRender") end)
	for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
	for _, f in ipairs(Passos.limpar) do pcall(f) end
	pcall(function() telaESP:Destroy() end)
	pcall(function() pasta:Destroy() end)
	if UI.gui then pcall(function() UI.gui:Destroy() end) end
end
genv.JefinCleanup = limpar
end

--==============================================================
--  DADOS — abas e botões
--==============================================================
local ABAS = {
	{
		nome = "Combate",
		desc = "Mira, dano e vantagem em combate",
		itens = {
			{ tipo = "toggle", nome = "Aimbot",        desc = "Mira no alvo mais próximo (segure o botão direito)" },
			{ tipo = "toggle", nome = "Silent Aim",    desc = "Acerta sem mover a câmera — ajuste na aba Silent" },
			{ tipo = "toggle", nome = "Triggerbot",    desc = "Atira ao cruzar a mira — ajuste na aba Trigger" },
			{ tipo = "toggle", nome = "Bala Mágica",   desc = "Disparos atravessam paredes (depende do jogo)" },
			{ tipo = "toggle", nome = "Forçar via Câmera", desc = "Silent via câmera p/ jogos tipo Brisk — risco de bugar a câmera" },
			{ tipo = "toggle", nome = "No Recoil",     desc = "Remove o recuo das armas" },
			{ tipo = "toggle", nome = "No Spread",     desc = "Agrupa 100% dos disparos" },
			{ tipo = "toggle", nome = "Hitbox Expander", desc = "Aumenta a área de acerto" },
			{ tipo = "botao",  nome = "Auto Revistar",  desc = "Revista corpos próximos automaticamente" },
		},
	},
	{
		nome = "Silent",
		desc = "Regulagem completa do Silent Aim",
		itens = {
			{ tipo = "toggle", nome = "Silent Aim",     desc = "Liga o silent aim (via Mouse.Hit / Target)" },
			{ tipo = "toggle", nome = "Silent via Raycast", desc = "Redireciona raios de tiro — pra jogos que usam Raycast" },
			{ tipo = "toggle", nome = "Silent: Só Visível", desc = "Só corrige em alvos sem parede na frente" },
			{ tipo = "toggle", nome = "Silent: Travar Alvo", desc = "Mantém o mesmo alvo até morrer ou sair" },
			{ tipo = "toggle", nome = "Silent: Só ao Atirar", desc = "Só ativa enquanto o clique esquerdo está apertado" },
			{ tipo = "toggle", nome = "Silent: Mostrar Alvo", desc = "Ponto amarelo onde o tiro vai cair" },
			{ tipo = "botao",  nome = "FOV do Silent Aim", desc = "Raio do círculo do silent (pixels)" },
			{ tipo = "botao",  nome = "Chance do Silent Aim", desc = "Porcentagem de tiros que o silent corrige" },
			{ tipo = "botao",  nome = "Parte do Silent", desc = "Cabeça, tronco, centro, mais próxima ou aleatória" },
			{ tipo = "botao",  nome = "Chance de Cabeça", desc = "No modo Aleatória: chance de ser headshot" },
			{ tipo = "botao",  nome = "Distância do Silent", desc = "Alcance máximo do silent" },
			{ tipo = "botao",  nome = "Predição do Silent", desc = "Compensa o movimento do alvo" },
		},
	},
	{
		nome = "Trigger",
		desc = "Regulagem completa do Triggerbot",
		itens = {
			{ tipo = "toggle", nome = "Triggerbot",     desc = "Atira ao cruzar a mira no inimigo" },
			{ tipo = "toggle", nome = "Trigger Só Cabeça", desc = "Só atira quando a mira está na cabeça" },
			{ tipo = "toggle", nome = "Trigger Segurar Clique", desc = "Segura o clique enquanto houver alvo (automáticas)" },
			{ tipo = "toggle", nome = "Trigger Só com ADS", desc = "Só atira com o botão direito apertado" },
			{ tipo = "botao",  nome = "Delay do Triggerbot", desc = "Intervalo entre um disparo e outro (ms)" },
			{ tipo = "botao",  nome = "Delay de Reação", desc = "Espera antes do primeiro tiro (ms)" },
			{ tipo = "botao",  nome = "Variação do Delay", desc = "Aleatoriedade no intervalo (humaniza)" },
			{ tipo = "botao",  nome = "Raio do Triggerbot", desc = "Tolerância da mira em pixels" },
			{ tipo = "botao",  nome = "Distância do Trigger", desc = "Alcance máximo do trigger" },
			{ tipo = "botao",  nome = "Rajada do Trigger", desc = "Quantos tiros por disparo" },
		},
	},
	{
		nome = "Visual",
		desc = "ESP, marcações e ajustes de cena",
		itens = {
			{ tipo = "toggle", nome = "ESP Jogadores",  desc = "Caixa + nome + vida através das paredes" },
			{ tipo = "toggle", nome = "ESP Arma",       desc = "Mostra a arma que o jogador está segurando" },
			{ tipo = "botao",  nome = "Diagnóstico de Jogador", desc = "Copia a árvore do personagem (mostra onde a arma está)" },
			{ tipo = "toggle", nome = "ESP Itens",      desc = "Destaca armas e itens no mapa" },
			{ tipo = "toggle", nome = "Radar",          desc = "Mini-radar 2D com os jogadores ao redor" },
			{ tipo = "botao",  nome = "Diagnóstico de Itens", desc = "Lista e copia o que o mapa tem de interagível" },
			{ tipo = "toggle", nome = "Tracers",        desc = "Linhas ligando a tela ao alvo" },
			{ tipo = "toggle", nome = "Chams",          desc = "Coloriza o corpo dos jogadores" },
			{ tipo = "toggle", nome = "Full Bright",    desc = "Remove a escuridão do mapa" },
			{ tipo = "toggle", nome = "FOV Customizado", desc = "Muda o campo de visão da câmera" },
		},
	},
	{
		nome = "Roubadas",
		desc = "Funções pesadas — use com cuidado",
		itens = {
			{ tipo = "toggle", nome = "Kill Aura",      desc = "Ataca com a tool equipada quem chegar perto" },
			{ tipo = "toggle", nome = "Grudar no Alvo", desc = "Teleporta pra trás do inimigo mais próximo" },
			{ tipo = "toggle", nome = "Tiro Rápido",    desc = "Zera cooldown e tempo de recarga da arma" },
			{ tipo = "toggle", nome = "Munição Infinita", desc = "Trava a munição no máximo (lado do cliente)" },
			{ tipo = "toggle", nome = "Auto Clicker",   desc = "Clica rápido enquanto o botão esquerdo está apertado" },
			{ tipo = "toggle", nome = "Interação Instantânea", desc = "Prompts sem tempo de espera" },
			{ tipo = "toggle", nome = "Interação à Distância", desc = "Prompts ativam de longe e através de parede" },
			{ tipo = "botao",  nome = "Roubar Inventário", desc = "Saqueia corpos e caixas num raio e volta" },
			{ tipo = "toggle", nome = "Click TP",       desc = "CTRL + clique teleporta pro ponto" },
			{ tipo = "toggle", nome = "Anti Void",      desc = "Volta pro último chão seguro se cair do mapa" },
			{ tipo = "toggle", nome = "Spinbot",        desc = "Gira o personagem sem parar" },
			{ tipo = "toggle", nome = "Super Pulo",     desc = "Pulo com força ajustável" },
			{ tipo = "toggle", nome = "Gravidade Baixa", desc = "Gravidade ajustável (flutua)" },
			{ tipo = "toggle", nome = "Spy de Remotes", desc = "Registra os FireServer/InvokeServer do jogo" },
			{ tipo = "botao",  nome = "Log de Remotes", desc = "Mostra e copia o log do spy" },
		},
	},
	{
		nome = "Configs",
		desc = "Ajustes finos de mira, ESP e extras",
		itens = {
			{ tipo = "botao",  nome = "Cor do ESP",     desc = "Escolhe a cor usada nas marcações" },
			{ tipo = "botao",  nome = "Distância Máxima", desc = "Define o alcance do ESP e do aimbot" },
			{ tipo = "botao",  nome = "FOV do Aimbot",  desc = "Raio do círculo de mira (pixels)" },
			{ tipo = "botao",  nome = "Suavização do Aimbot", desc = "Quão seco ou suave o aimbot trava" },
			{ tipo = "botao",  nome = "Predição do Aimbot", desc = "Compensa o movimento do alvo" },
			{ tipo = "botao",  nome = "Parte do Corpo (Aimbot)", desc = "Onde o aimbot mira" },
			{ tipo = "toggle", nome = "Aimbot Sempre Ativo", desc = "Aimbot trava sem precisar do botão direito" },
			{ tipo = "toggle", nome = "Ignorar Time",   desc = "Mira/ESP/trigger não pegam quem é do seu time" },
			{ tipo = "toggle", nome = "Só Mirar Visível", desc = "Aimbot ignora quem está atrás de parede" },
			{ tipo = "botao",  nome = "Tamanho da Hitbox", desc = "Define o tamanho do Hitbox Expander" },
			{ tipo = "botao",  nome = "Raio da Kill Aura", desc = "Alcance da Kill Aura" },
			{ tipo = "botao",  nome = "Distância do Grudar", desc = "Distância atrás do alvo" },
			{ tipo = "botao",  nome = "CPS do Auto Clicker", desc = "Cliques por segundo" },
			{ tipo = "botao",  nome = "Raio do Saque",  desc = "Alcance do Roubar Inventário" },
			{ tipo = "botao",  nome = "Raio de Coleta", desc = "Alcance do Auto Coletar" },
			{ tipo = "botao",  nome = "Força do Pulo",  desc = "Força do Super Pulo" },
			{ tipo = "botao",  nome = "Gravidade",      desc = "Valor da Gravidade Baixa" },
			{ tipo = "botao",  nome = "FOV da Câmera",  desc = "Valor do FOV Customizado" },
			{ tipo = "botao",  nome = "Velocidade do Spin", desc = "Velocidade do Spinbot" },
			{ tipo = "botao",  nome = "Raio do Radar",  desc = "Alcance do radar em studs" },
			{ tipo = "botao",  nome = "Velocidade da Freecam", desc = "Slider de 20 a 300" },
		},
	},
	{
		nome = "Movimento",
		desc = "Deslocamento, voo e física",
		itens = {
			{ tipo = "toggle", nome = "Fly",            desc = "Voo livre com velocidade ajustável" },
			{ tipo = "toggle", nome = "Noclip",         desc = "Atravessa paredes e objetos" },
			{ tipo = "toggle", nome = "Bypass de Queda", desc = "Anula o dano de queda" },
			{ tipo = "toggle", nome = "Freecam",         desc = "WASD + botão direito gira a câmera, personagem fica parado" },
			{ tipo = "toggle", nome = "Speed Hack",     desc = "Aumenta a velocidade de caminhada" },
			{ tipo = "toggle", nome = "Infinite Jump",  desc = "Pulo ilimitado" },
			{ tipo = "toggle", nome = "Bunny Hop",      desc = "Pulo automático ao pousar" },
			{ tipo = "botao",  nome = "Velocidade do Fly", desc = "Slider de 10 a 190" },
			{ tipo = "botao",  nome = "Velocidade do Speed", desc = "Slider de 10 a 190" },
		},
	},
	{
		nome = "Teleportes",
		desc = "Locomoção rápida pelo mapa",
		itens = {
			{ tipo = "botao",  nome = "Ir para Base",   desc = "Teleporta para o SpawnLocation" },
			{ tipo = "botao",  nome = "Teleportar até Jogador", desc = "Vai até o alvo escolhido" },
			{ tipo = "botao",  nome = "Espectar Jogador", desc = "Assume a câmera do alvo" },
			{ tipo = "botao",  nome = "Voltar Câmera",  desc = "Retorna a câmera para você" },
			{ tipo = "botao",  nome = "Salvar Posição", desc = "Guarda o ponto atual" },
			{ tipo = "botao",  nome = "Ir para Salvo",  desc = "Volta ao ponto guardado" },
		},
	},
	{
		nome = "Farm",
		desc = "Rotinas automáticas e empregos",
		itens = {
			{ tipo = "botao",  nome = "Entrar em Emprego", desc = "Abre a lista de trabalhos" },
			{ tipo = "toggle", nome = "Farm Gari",      desc = "Recolhe os lixos da rota" },
			{ tipo = "toggle", nome = "Farm Minerador", desc = "Minera automaticamente" },
			{ tipo = "toggle", nome = "Auto Coletar",   desc = "Pega itens no chão por perto" },
			{ tipo = "botao",  nome = "Rota Personalizada", desc = "Define pontos do trajeto" },
		},
	},
	{
		nome = "Outros",
		desc = "Utilidades, servidor e informações",
		itens = {
			{ tipo = "botao",  nome = "Lista de Staffs", desc = "Mostra os staffs online" },
			{ tipo = "botao",  nome = "Entrar em Carro", desc = "Ocupa o veículo mais próximo" },
			{ tipo = "toggle", nome = "Auto Rejoin",    desc = "Reentra no servidor se cair" },
			{ tipo = "toggle", nome = "Anti AFK",       desc = "Impede a expulsão por inatividade" },
			{ tipo = "botao",  nome = "Copiar Job ID",  desc = "Copia o ID do servidor atual" },
			{ tipo = "botao",  nome = "Servidor Hop",   desc = "Troca para outro servidor" },
		},
	},
}

--==============================================================
--  SISTEMA DE BINDS
--==============================================================
local IndiceItens = {}
for _, aba in ipairs(ABAS) do
	for _, item in ipairs(aba.itens) do
		IndiceItens[item.nome] = item
	end
end

local Binds = genv.JefinBinds or {}
genv.JefinBinds = Binds
local BindBotoes = {}
local escutando = nil

local ALIAS_TECLA = {
	LeftAlt = "ALT", RightAlt = "ALT",
	LeftControl = "CTRL", RightControl = "CTRL",
	LeftShift = "SHIFT", RightShift = "SHIFT",
	Space = "SPACE", Return = "ENTER", Tab = "TAB",
	CapsLock = "CAPS", Backspace = "BKSP",
}
local function nomeTecla(kc)
	if not kc then return "bind" end
	return ALIAS_TECLA[kc.Name] or kc.Name:upper()
end

local function pararEscuta()
	if escutando and BindBotoes[escutando] and BindBotoes[escutando].Parent then
		local kc = Binds[escutando]
		BindBotoes[escutando].Text = nomeTecla(kc)
		BindBotoes[escutando].TextColor3 = kc and T.Accent or T.TextoFraco
	end
	escutando = nil
end

local function limparOutrosBinds(kc, exceto)
	for nome, k in pairs(Binds) do
		if k == kc and nome ~= exceto then
			Binds[nome] = nil
			if BindBotoes[nome] and BindBotoes[nome].Parent then
				BindBotoes[nome].Text = "bind"
				BindBotoes[nome].TextColor3 = T.TextoFraco
			end
		end
	end
end

local function iniciarEscutaBind(nome, botaoRef)
	if escutando == nome then pararEscuta(); return end
	pararEscuta()
	escutando = nome
	botaoRef.Text = "..."
	botaoRef.TextColor3 = T.Accent
end

local function limparBind(nome)
	Binds[nome] = nil
	if BindBotoes[nome] then
		BindBotoes[nome].Text = "bind"
		BindBotoes[nome].TextColor3 = T.TextoFraco
	end
end

trackUI(UserInputService.InputBegan:Connect(function(input, processado)
	if Motor.encerrado then return end
	if input.UserInputType ~= Enum.UserInputType.Keyboard then return end
	if input.KeyCode == Enum.KeyCode.Unknown then return end

	if escutando then
		if input.KeyCode == Enum.KeyCode.Escape then
			pararEscuta()
			return
		end
		limparOutrosBinds(input.KeyCode, escutando)
		Binds[escutando] = input.KeyCode
		pararEscuta()
		return
	end

	if processado or UserInputService:GetFocusedTextBox() ~= nil then return end
	for nome, kc in pairs(Binds) do
		if kc == input.KeyCode then
			local item = IndiceItens[nome]
			if item then
				if item.tipo == "toggle" then
					UI.alternar(nome)
				else
					local fn = Motor.Botoes[nome]
					if fn then
						local ok, err = pcall(fn)
						if not ok then
							warn("[Jefin] " .. nome .. ": " .. tostring(err))
							UI.toast(nome .. ": erro")
						end
					end
				end
			end
			break
		end
	end
end))

--==============================================================
--  JANELA PRINCIPAL
--==============================================================
local NOME_UI = "JefinMenu"

local vpIni = (workspace.CurrentCamera and workspace.CurrentCamera.ViewportSize) or Vector2.new(1280, 720)
local LARG = MOBILE and math.clamp(vpIni.X - 60, 420, 580) or 580
local ALT  = MOBILE and math.clamp(vpIni.Y - 40, 240, 430) or 430
local SIDEBAR_W  = 152
local TOPBAR_H   = 46

local gui = new("ScreenGui", {
	Name = NOME_UI,
	ResetOnSpawn = false,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling,
	Parent = GUI_PARENT,
})

local sombra = new("Frame", {
	Name = "Sombra",
	Size = UDim2.new(0, LARG + 10, 0, ALT + 10),
	Position = UDim2.new(0.5, -(LARG + 10) / 2, 0.5, -(ALT + 10) / 2 + 4),
	BackgroundColor3 = Color3.new(0, 0, 0),
	BackgroundTransparency = 0.55,
	BorderSizePixel = 0,
	ZIndex = 0,
	Parent = gui,
})
canto(sombra, 18)

local janela = new("Frame", {
	Name = "Janela",
	Size = UDim2.new(0, LARG, 0, ALT),
	Position = UDim2.new(0.5, -LARG / 2, 0.5, -ALT / 2),
	BackgroundColor3 = T.Fundo,
	BorderSizePixel = 0,
	ClipsDescendants = true,
	Active = true,
	ZIndex = 1,
	Parent = gui,
})
canto(janela, 14)
borda(janela, T.Borda, 1)

-- usado pelos cliques automáticos pra nunca clicarem dentro do próprio menu
function UI.sobreJanela(p)
	if not janela.Visible then return false end
	local a, s = janela.AbsolutePosition, janela.AbsoluteSize
	local ins = GuiService:GetGuiInset()
	local y = a.Y + ins.Y
	return p.X >= a.X and p.X <= a.X + s.X and p.Y >= y and p.Y <= y + s.Y
end

--==============================================================
--  DRAG
--==============================================================
local function tornarArrastavel(frame, alca)
	alca = alca or frame
	local arrastando, inicio, posBase = false, nil, nil

	alca.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = true
			inicio = input.Position
			posBase = frame.Position
		end
	end)
	trackUI(UserInputService.InputChanged:Connect(function(input)
		if not arrastando then return end
		if input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch then
			local d = input.Position - inicio
			frame.Position = UDim2.new(
				posBase.X.Scale, posBase.X.Offset + d.X,
				posBase.Y.Scale, posBase.Y.Offset + d.Y
			)
			if frame == janela then
				sombra.Position = UDim2.new(
					posBase.X.Scale, posBase.X.Offset + d.X - 5,
					posBase.Y.Scale, posBase.Y.Offset + d.Y + 4
				)
			end
		end
	end))
	trackUI(UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = false
		end
	end))
end

--==============================================================
--  TOPBAR
--==============================================================
local topbar = new("Frame", {
	Name = "Topbar",
	Size = UDim2.new(1, 0, 0, TOPBAR_H),
	BackgroundColor3 = Color3.fromRGB(21, 21, 24),
	BorderSizePixel = 0,
	ZIndex = 2,
	Parent = janela,
})
new("UIGradient", {
	Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, Color3.fromRGB(48, 20, 22)),
		ColorSequenceKeypoint.new(1, Color3.fromRGB(21, 21, 24)),
	}),
	Rotation = 0,
	Parent = topbar,
})
new("Frame", {
	Name = "LinhaAccent",
	Size = UDim2.new(1, 0, 0, 2),
	Position = UDim2.new(0, 0, 1, -2),
	BackgroundColor3 = T.Accent,
	BorderSizePixel = 0,
	ZIndex = 3,
	Parent = topbar,
})
new("UIGradient", {
	Transparency = NumberSequence.new({
		NumberSequenceKeypoint.new(0, 0),
		NumberSequenceKeypoint.new(0.55, 0.35),
		NumberSequenceKeypoint.new(1, 1),
	}),
	Parent = topbar.LinhaAccent,
})

local logo = new("Frame", {
	Name = "Logo",
	Size = UDim2.new(0, 28, 0, 28),
	Position = UDim2.new(0, 16, 0.5, -14),
	BackgroundColor3 = T.Accent,
	BorderSizePixel = 0,
	ZIndex = 3,
	Parent = topbar,
})
canto(logo, 8)
new("TextLabel", {
	Size = UDim2.new(1, 0, 1, 0),
	BackgroundTransparency = 1,
	Text = "J",
	Font = FONTE_BOLD,
	TextSize = 17,
	TextColor3 = Color3.new(1, 1, 1),
	ZIndex = 4,
	Parent = logo,
})

new("TextLabel", {
	Name = "Titulo",
	Size = UDim2.new(0, 260, 0, 18),
	Position = UDim2.new(0, 54, 0, 8),
	BackgroundTransparency = 1,
	Text = "JEFIN",
	Font = FONTE_BOLD,
	TextSize = 15,
	TextColor3 = T.Texto,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 3,
	Parent = topbar,
})

new("TextLabel", {
	Name = "Subtitulo",
	Size = UDim2.new(0, 260, 0, 14),
	Position = UDim2.new(0, 54, 0, 24),
	BackgroundTransparency = 1,
	Text = "painel de utilidades",
	Font = FONTE,
	TextSize = 11,
	TextColor3 = T.TextoFraco,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 3,
	Parent = topbar,
})

local statusBox = new("Frame", {
	Name = "Status",
	Size = UDim2.new(0, 96, 0, 24),
	Position = UDim2.new(1, -196, 0.5, -12),
	BackgroundColor3 = Color3.fromRGB(30, 30, 34),
	BorderSizePixel = 0,
	ZIndex = 3,
	Parent = topbar,
})
canto(statusBox, 7)

local statusDot = new("Frame", {
	Name = "Dot",
	Size = UDim2.new(0, 7, 0, 7),
	Position = UDim2.new(0, 9, 0.5, -3.5),
	BackgroundColor3 = T.Verde,
	BorderSizePixel = 0,
	ZIndex = 4,
	Parent = statusBox,
})
canto(statusDot, 4)
new("TextLabel", {
	Size = UDim2.new(1, -22, 1, 0),
	Position = UDim2.new(0, 22, 0, 0),
	BackgroundTransparency = 1,
	Text = "conectado",
	Font = FONTE_MED,
	TextSize = 11,
	TextColor3 = T.TextoFraco,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 4,
	Parent = statusBox,
})

local function botaoTopbar(texto, xOffset, hoverCor)
	local btn = new("TextButton", {
		Size = UDim2.new(0, 26, 0, 26),
		Position = UDim2.new(1, xOffset, 0.5, -13),
		BackgroundColor3 = Color3.fromRGB(32, 32, 37),
		Text = texto,
		Font = FONTE_BOLD,
		TextSize = 14,
		TextColor3 = T.TextoFraco,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		ZIndex = 3,
		Parent = topbar,
	})
	canto(btn, 7)
	btn.MouseEnter:Connect(function()
		tween(btn, 0.15, { BackgroundColor3 = hoverCor, TextColor3 = Color3.new(1, 1, 1) })
	end)
	btn.MouseLeave:Connect(function()
		tween(btn, 0.15, { BackgroundColor3 = Color3.fromRGB(32, 32, 37), TextColor3 = T.TextoFraco })
	end)
	return btn
end

local btnMinimizar = botaoTopbar("-", -74, Color3.fromRGB(52, 52, 60))
local btnFechar    = botaoTopbar("X", -42, T.Accent)

tornarArrastavel(janela, topbar)

--==============================================================
--  SIDEBAR
--==============================================================
local sidebar = new("Frame", {
	Name = "Sidebar",
	Size = UDim2.new(0, SIDEBAR_W, 1, -TOPBAR_H - 30),
	Position = UDim2.new(0, 0, 0, TOPBAR_H),
	BackgroundColor3 = T.Sidebar,
	BorderSizePixel = 0,
	ZIndex = 2,
	Parent = janela,
})

local listaAbas = new("ScrollingFrame", {
	Name = "ListaAbas",
	Size = UDim2.new(1, 0, 1, -10),
	Position = UDim2.new(0, 0, 0, 8),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 0,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y,
	ScrollingDirection = Enum.ScrollingDirection.Y,
	Parent = sidebar,
})
new("UIListLayout", {
	Padding = UDim.new(0, 3),
	SortOrder = Enum.SortOrder.LayoutOrder,
	Parent = listaAbas,
})
new("UIPadding", {
	PaddingLeft = UDim.new(0, 10),
	PaddingRight = UDim.new(0, 10),
	Parent = listaAbas,
})

--==============================================================
--  CONTEÚDO
--==============================================================
local conteudo = new("Frame", {
	Name = "Conteudo",
	Size = UDim2.new(1, -SIDEBAR_W, 1, -TOPBAR_H - 30),
	Position = UDim2.new(0, SIDEBAR_W, 0, TOPBAR_H),
	BackgroundColor3 = T.Conteudo,
	BorderSizePixel = 0,
	ZIndex = 2,
	Parent = janela,
})

local header = new("Frame", {
	Name = "Header",
	Size = UDim2.new(1, 0, 0, 58),
	BackgroundTransparency = 1,
	ZIndex = 3,
	Parent = conteudo,
})

local headerTitulo = new("TextLabel", {
	Size = UDim2.new(1, -32, 0, 20),
	Position = UDim2.new(0, 18, 0, 12),
	BackgroundTransparency = 1,
	Text = "",
	Font = FONTE_BOLD,
	TextSize = 16,
	TextColor3 = T.Texto,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 4,
	Parent = header,
})

local headerDesc = new("TextLabel", {
	Size = UDim2.new(1, -32, 0, 16),
	Position = UDim2.new(0, 18, 0, 33),
	BackgroundTransparency = 1,
	Text = "",
	Font = FONTE,
	TextSize = 12,
	TextColor3 = T.TextoFraco,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 4,
	Parent = header,
})

new("Frame", {
	Name = "Divisor",
	Size = UDim2.new(1, -36, 0, 1),
	Position = UDim2.new(0, 18, 0, 58),
	BackgroundColor3 = T.Borda,
	BorderSizePixel = 0,
	ZIndex = 3,
	Parent = conteudo,
})

local scroll = new("ScrollingFrame", {
	Name = "Scroll",
	Size = UDim2.new(1, 0, 1, -59),
	Position = UDim2.new(0, 0, 0, 59),
	BackgroundTransparency = 1,
	BorderSizePixel = 0,
	ScrollBarThickness = 3,
	ScrollBarImageColor3 = T.Accent,
	ScrollBarImageTransparency = 0.45,
	CanvasSize = UDim2.new(0, 0, 0, 0),
	AutomaticCanvasSize = Enum.AutomaticSize.Y,
	ScrollingDirection = Enum.ScrollingDirection.Y,
	ZIndex = 3,
	Parent = conteudo,
})
new("UIListLayout", {
	Padding = UDim.new(0, 7),
	SortOrder = Enum.SortOrder.LayoutOrder,
	Parent = scroll,
})
new("UIPadding", {
	PaddingTop = UDim.new(0, 12),
	PaddingLeft = UDim.new(0, 18),
	PaddingRight = UDim.new(0, 18),
	PaddingBottom = UDim.new(0, 14),
	Parent = scroll,
})

--==============================================================
--  RODAPÉ
--==============================================================
local rodape = new("Frame", {
	Name = "Rodape",
	Size = UDim2.new(1, 0, 0, 30),
	Position = UDim2.new(0, 0, 1, -30),
	BackgroundColor3 = Color3.fromRGB(21, 21, 24),
	BorderSizePixel = 0,
	ZIndex = 2,
	Parent = janela,
})
new("Frame", {
	Size = UDim2.new(1, 0, 0, 1),
	BackgroundColor3 = T.Borda,
	BorderSizePixel = 0,
	ZIndex = 3,
	Parent = rodape,
})
new("TextLabel", {
	Size = UDim2.new(0, 300, 1, 0),
	Position = UDim2.new(0, 16, 0, 0),
	BackgroundTransparency = 1,
	Text = "Jefin Menu  •  v5.1" .. (MOBILE and "  (mobile)" or ""),
	Font = FONTE,
	TextSize = 11,
	TextColor3 = T.TextoFraco,
	TextXAlignment = Enum.TextXAlignment.Left,
	ZIndex = 3,
	Parent = rodape,
})
new("TextLabel", {
	Size = UDim2.new(0, 200, 1, 0),
	Position = UDim2.new(1, -216, 0, 0),
	BackgroundTransparency = 1,
	Text = "clique em \"bind\" pra configurar atalhos",
	Font = FONTE,
	TextSize = 11,
	TextColor3 = Color3.fromRGB(96, 96, 106),
	TextXAlignment = Enum.TextXAlignment.Right,
	ZIndex = 3,
	Parent = rodape,
})

--==============================================================
--  TOAST / POPUPS
--==============================================================
UI.gui = gui

local toastId = 0
function UI.toast(texto)
	toastId += 1
	local id = toastId
	local antigoToast = gui:FindFirstChild("Toast")
	if antigoToast then antigoToast:Destroy() end
	local f = new("Frame", {
		Name = "Toast",
		Size = UDim2.new(0, 300, 0, 34),
		AnchorPoint = Vector2.new(0.5, 1),
		Position = UDim2.new(0.5, 0, 1, -30),
		BackgroundColor3 = T.Card,
		BorderSizePixel = 0,
		ZIndex = 50,
		Parent = gui,
	})
	canto(f, 9)
	borda(f, T.Accent, 1)
	new("TextLabel", {
		Size = UDim2.new(1, -16, 1, 0),
		Position = UDim2.new(0, 8, 0, 0),
		BackgroundTransparency = 1,
		Text = texto,
		Font = FONTE_MED,
		TextSize = 12,
		TextColor3 = T.Texto,
		TextTruncate = Enum.TextTruncate.AtEnd,
		ZIndex = 51,
		Parent = f,
	})
	task.delay(2.4, function()
		if id == toastId and f.Parent then f:Destroy() end
	end)
end

local popupAtual = nil

local function abrirPopup(titulo, altura)
	if popupAtual then popupAtual.fechar() end
	local conexoes = {}
	local H = altura + 52

	local fundoP = new("TextButton", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundColor3 = Color3.new(0, 0, 0),
		BackgroundTransparency = 0.45,
		BorderSizePixel = 0,
		Text = "",
		AutoButtonColor = false,
		ZIndex = 20,
		Parent = janela,
	})
	local caixa = new("Frame", {
		Size = UDim2.new(0, 310, 0, H),
		Position = UDim2.new(0.5, -155, 0.5, -H / 2),
		BackgroundColor3 = T.Fundo,
		BorderSizePixel = 0,
		Active = true,
		ZIndex = 21,
		Parent = fundoP,
	})
	canto(caixa, 12)
	borda(caixa, T.Borda, 1)
	new("TextLabel", {
		Size = UDim2.new(1, -56, 0, 22),
		Position = UDim2.new(0, 14, 0, 10),
		BackgroundTransparency = 1,
		Text = titulo,
		Font = FONTE_BOLD,
		TextSize = 14,
		TextColor3 = T.Texto,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 22,
		Parent = caixa,
	})
	local x = new("TextButton", {
		Size = UDim2.new(0, 24, 0, 24),
		Position = UDim2.new(1, -34, 0, 9),
		BackgroundColor3 = Color3.fromRGB(32, 32, 37),
		Text = "X",
		Font = FONTE_BOLD,
		TextSize = 12,
		TextColor3 = T.TextoFraco,
		BorderSizePixel = 0,
		AutoButtonColor = false,
		ZIndex = 22,
		Parent = caixa,
	})
	canto(x, 6)
	local corpo = new("Frame", {
		Size = UDim2.new(1, -28, 1, -52),
		Position = UDim2.new(0, 14, 0, 42),
		BackgroundTransparency = 1,
		ZIndex = 22,
		Parent = caixa,
	})

	local pop = {}
	function pop.fechar()
		for i = #conexoes, 1, -1 do
			conexoes[i]:Disconnect()
			conexoes[i] = nil
		end
		if fundoP.Parent then fundoP:Destroy() end
		if popupAtual == pop then popupAtual = nil end
	end
	fundoP.MouseButton1Click:Connect(pop.fechar)
	x.MouseButton1Click:Connect(pop.fechar)
	popupAtual = pop
	return corpo, pop, conexoes
end

function UI.menu(titulo, opcoes)
	local altura = math.clamp(#opcoes * 36, 40, 230)
	local corpo, pop = abrirPopup(titulo, altura)
	local lista = new("ScrollingFrame", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ScrollBarThickness = 3,
		ScrollBarImageColor3 = T.Accent,
		CanvasSize = UDim2.new(0, 0, 0, 0),
		AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ZIndex = 23,
		Parent = corpo,
	})
	new("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = lista })

	if #opcoes == 0 then
		new("TextLabel", {
			Size = UDim2.new(1, 0, 0, 30),
			BackgroundTransparency = 1,
			Text = "nada para mostrar",
			Font = FONTE,
			TextSize = 12,
			TextColor3 = T.TextoFraco,
			ZIndex = 24,
			Parent = lista,
		})
	end

	for i, op in ipairs(opcoes) do
		local b = new("TextButton", {
			Size = UDim2.new(1, -6, 0, 32),
			BackgroundColor3 = T.Card,
			Text = op.texto,
			Font = FONTE_MED,
			TextSize = 12,
			TextColor3 = op.acao and T.Texto or T.TextoFraco,
			TextXAlignment = Enum.TextXAlignment.Left,
			TextTruncate = Enum.TextTruncate.AtEnd,
			AutoButtonColor = false,
			BorderSizePixel = 0,
			LayoutOrder = i,
			ZIndex = 24,
			Parent = lista,
		})
		canto(b, 8)
		new("UIPadding", { PaddingLeft = UDim.new(0, 10), PaddingRight = UDim.new(0, 10), Parent = b })
		if op.acao then
			b.MouseEnter:Connect(function() tween(b, 0.12, { BackgroundColor3 = T.CardHover }) end)
			b.MouseLeave:Connect(function() tween(b, 0.12, { BackgroundColor3 = T.Card }) end)
			b.MouseButton1Click:Connect(function()
				if not op.manter then pop.fechar() end
				local ok, novo = pcall(op.acao)
				if not ok then
					warn("[Jefin] " .. tostring(novo))
					UI.toast("erro ao executar")
				elseif op.manter and type(novo) == "string" then
					b.Text = novo
				end
			end)
		end
	end
end

function UI.slider(titulo, minimo, maximo, atual, aoMudar)
	local corpo, _pop, conexoes = abrirPopup(titulo, 64)
	atual = math.clamp(atual, minimo, maximo)
	local valor = new("TextLabel", {
		Size = UDim2.new(1, 0, 0, 22),
		BackgroundTransparency = 1,
		Text = tostring(atual),
		Font = FONTE_BOLD,
		TextSize = 16,
		TextColor3 = T.Accent,
		ZIndex = 23,
		Parent = corpo,
	})
	local trilho = new("Frame", {
		Size = UDim2.new(1, 0, 0, 6),
		Position = UDim2.new(0, 0, 0, 40),
		BackgroundColor3 = T.SwitchOff,
		BorderSizePixel = 0,
		ZIndex = 23,
		Parent = corpo,
	})
	canto(trilho, 3)
	local rel0 = math.clamp((atual - minimo) / (maximo - minimo), 0, 1)
	local preench = new("Frame", {
		Size = UDim2.new(rel0, 0, 1, 0),
		BackgroundColor3 = T.Accent,
		BorderSizePixel = 0,
		ZIndex = 24,
		Parent = trilho,
	})
	canto(preench, 3)
	local knob = new("Frame", {
		Size = UDim2.new(0, 14, 0, 14),
		Position = UDim2.new(rel0, -7, 0.5, -7),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		ZIndex = 25,
		Parent = trilho,
	})
	canto(knob, 7)
	local area = new("TextButton", {
		Size = UDim2.new(1, 0, 0, 28),
		Position = UDim2.new(0, 0, 0, 29),
		BackgroundTransparency = 1,
		Text = "",
		ZIndex = 26,
		Parent = corpo,
	})

	local arrastando = false
	local function aplicar(px)
		local rel = math.clamp((px - trilho.AbsolutePosition.X) / math.max(trilho.AbsoluteSize.X, 1), 0, 1)
		local v = math.floor(minimo + (maximo - minimo) * rel + 0.5)
		local relV = (v - minimo) / (maximo - minimo)
		preench.Size = UDim2.new(relV, 0, 1, 0)
		knob.Position = UDim2.new(relV, -7, 0.5, -7)
		valor.Text = tostring(v)
		aoMudar(v)
	end

	area.InputBegan:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = true
			aplicar(input.Position.X)
		end
	end)
	conexoes[#conexoes + 1] = UserInputService.InputChanged:Connect(function(input)
		if arrastando and (input.UserInputType == Enum.UserInputType.MouseMovement
		or input.UserInputType == Enum.UserInputType.Touch) then
			aplicar(input.Position.X)
		end
	end)
	conexoes[#conexoes + 1] = UserInputService.InputEnded:Connect(function(input)
		if input.UserInputType == Enum.UserInputType.MouseButton1
		or input.UserInputType == Enum.UserInputType.Touch then
			arrastando = false
		end
	end)
end

local PALETA = {
	{ "vermelho", Color3.fromRGB(229, 57, 53) },
	{ "laranja",  Color3.fromRGB(255, 152, 0) },
	{ "amarelo",  Color3.fromRGB(255, 214, 10) },
	{ "verde",    Color3.fromRGB(76, 209, 122) },
	{ "ciano",    Color3.fromRGB(0, 200, 230) },
	{ "azul",     Color3.fromRGB(66, 133, 244) },
	{ "magenta",  Color3.fromRGB(224, 64, 251) },
	{ "branco",   Color3.fromRGB(240, 240, 245) },
}

function UI.cores(aoEscolher)
	local corpo, pop = abrirPopup("Cor do ESP", 78)
	local grade = new("Frame", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		ZIndex = 23,
		Parent = corpo,
	})
	new("UIGridLayout", {
		CellSize = UDim2.new(0, 30, 0, 30),
		CellPadding = UDim2.new(0, 8, 0, 8),
		Parent = grade,
	})
	for _, par in ipairs(PALETA) do
		local b = new("TextButton", {
			BackgroundColor3 = par[2],
			Text = "",
			AutoButtonColor = false,
			BorderSizePixel = 0,
			ZIndex = 24,
			Parent = grade,
		})
		canto(b, 8)
		borda(b, T.Borda, 1)
		b.MouseButton1Click:Connect(function()
			aoEscolher(par[2])
			UI.toast("cor: " .. par[1])
			pop.fechar()
		end)
	end
end

--==============================================================
--  FÁBRICA DE CARD
--==============================================================
local function criarSwitch(parent, estadoInicial)
	local trilho = new("Frame", {
		Name = "Switch",
		Size = UDim2.new(0, 38, 0, 20),
		Position = UDim2.new(1, -54, 0.5, -10),
		BackgroundColor3 = estadoInicial and T.Accent or T.SwitchOff,
		BorderSizePixel = 0,
		ZIndex = 5,
		Parent = parent,
	})
	canto(trilho, 10)

	local knob = new("Frame", {
		Name = "Knob",
		Size = UDim2.new(0, 14, 0, 14),
		Position = estadoInicial and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7),
		BackgroundColor3 = Color3.new(1, 1, 1),
		BorderSizePixel = 0,
		ZIndex = 6,
		Parent = trilho,
	})
	canto(knob, 7)

	return trilho, knob
end

local Estado, Visuais = {}, {}

local function pintarToggle(nome, on)
	local v = Visuais[nome]
	if not v or not v.card.Parent then return end
	tween(v.trilho, 0.18, { BackgroundColor3 = on and T.Accent or T.SwitchOff })
	tween(v.knob, 0.18, {
		Position = on and UDim2.new(1, -17, 0.5, -7) or UDim2.new(0, 3, 0.5, -7),
	})
	tween(v.card, 0.18, { BackgroundColor3 = on and T.CardAtivo or T.Card })
end

local function definirToggle(nome, on)
	local fn = Motor.Toggles[nome]
	if fn then
		local ok, res = pcall(fn, on)
		if not ok then
			warn("[Jefin] " .. nome .. ": " .. tostring(res))
			UI.toast(nome .. ": erro")
			on = false
		elseif res == false then
			on = false
		end
	end
	Estado[nome] = on
	pintarToggle(nome, on)
end

function UI.alternar(nome)
	definirToggle(nome, not Estado[nome])
end

local function criarCard(item, ordem)
	local card = new("Frame", {
		Name = item.nome,
		Size = UDim2.new(1, 0, 0, 52),
		BackgroundColor3 = T.Card,
		BorderSizePixel = 0,
		LayoutOrder = ordem,
		ZIndex = 4,
		Parent = scroll,
	})
	canto(card, 10)
	local stroke = borda(card, T.Borda, 1)

	new("TextLabel", {
		Size = UDim2.new(1, -132, 0, 17),
		Position = UDim2.new(0, 14, 0, 8),
		BackgroundTransparency = 1,
		Text = item.nome,
		Font = FONTE_BOLD,
		TextSize = 13,
		TextColor3 = T.Texto,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 5,
		Parent = card,
	})

	new("TextLabel", {
		Size = UDim2.new(1, -132, 0, 15),
		Position = UDim2.new(0, 14, 0, 27),
		BackgroundTransparency = 1,
		Text = item.desc or "",
		Font = FONTE,
		TextSize = 11,
		TextColor3 = T.TextoFraco,
		TextXAlignment = Enum.TextXAlignment.Left,
		TextTruncate = Enum.TextTruncate.AtEnd,
		ZIndex = 5,
		Parent = card,
	})

	local bindBtn = new("TextButton", {
		Size = UDim2.new(0, 46, 0, 18),
		Position = UDim2.new(1, -120, 0.5, -9),
		BackgroundColor3 = Color3.fromRGB(42, 42, 48),
		Text = nomeTecla(Binds[item.nome]),
		Font = FONTE_BOLD,
		TextSize = 10,
		TextColor3 = Binds[item.nome] and T.Accent or T.TextoFraco,
		AutoButtonColor = false,
		BorderSizePixel = 0,
		ZIndex = 8,
		Parent = card,
	})
	canto(bindBtn, 5)
	BindBotoes[item.nome] = bindBtn
	bindBtn.MouseButton1Click:Connect(function()
		iniciarEscutaBind(item.nome, bindBtn)
	end)
	bindBtn.MouseButton2Click:Connect(function()
		limparBind(item.nome)
	end)

	local botao = new("TextButton", {
		Size = UDim2.new(1, 0, 1, 0),
		BackgroundTransparency = 1,
		Text = "",
		AutoButtonColor = false,
		ZIndex = 7,
		Parent = card,
	})

	if item.tipo == "toggle" then
		local estado = Estado[item.nome] == true
		local trilho, knob = criarSwitch(card, estado)
		card.BackgroundColor3 = estado and T.CardAtivo or T.Card
		Visuais[item.nome] = { trilho = trilho, knob = knob, card = card }

		botao.MouseButton1Click:Connect(function()
			definirToggle(item.nome, not Estado[item.nome])
		end)
	else
		new("TextLabel", {
			Size = UDim2.new(0, 16, 0, 20),
			Position = UDim2.new(1, -34, 0.5, -10),
			BackgroundTransparency = 1,
			Text = ">",
			Font = FONTE_BOLD,
			TextSize = 14,
			TextColor3 = Color3.fromRGB(96, 96, 106),
			ZIndex = 5,
			Parent = card,
		})

		botao.MouseButton1Click:Connect(function()
			tween(card, 0.08, { BackgroundColor3 = T.CardHover })
			task.delay(0.12, function()
				tween(card, 0.2, { BackgroundColor3 = T.Card })
			end)
			local fn = Motor.Botoes[item.nome]
			if fn then
				local ok, err = pcall(fn)
				if not ok then
					warn("[Jefin] " .. item.nome .. ": " .. tostring(err))
					UI.toast(item.nome .. ": erro")
				end
			end
		end)
	end

	botao.MouseEnter:Connect(function()
		tween(card, 0.15, { BackgroundColor3 = T.CardHover })
		tween(stroke, 0.15, { Color = Color3.fromRGB(66, 66, 74) })
	end)
	botao.MouseLeave:Connect(function()
		local ativo = item.tipo == "toggle" and Estado[item.nome] == true
		tween(card, 0.15, { BackgroundColor3 = ativo and T.CardAtivo or T.Card })
		tween(stroke, 0.15, { Color = T.Borda })
	end)

	return card
end

--==============================================================
--  ABAS
--==============================================================
local botoesAba = {}
local abaAtual = nil

local function pintarAba(nome, ativo)
	local ref = botoesAba[nome]
	if not ref then return end
	tween(ref.fundo, 0.18, {
		BackgroundColor3 = ativo and Color3.fromRGB(38, 26, 28) or Color3.fromRGB(28, 28, 32),
	})
	tween(ref.barra, 0.18, {
		BackgroundTransparency = ativo and 0 or 1,
	})
	tween(ref.texto, 0.18, {
		TextColor3 = ativo and T.Texto or T.TextoFraco,
	})
end

local function mostrarAba(nome)
	if abaAtual == nome then return end
	abaAtual = nome
	pararEscuta()

	for _, c in ipairs(scroll:GetChildren()) do
		if c:IsA("Frame") then c:Destroy() end
	end

	for _, aba in ipairs(ABAS) do
		pintarAba(aba.nome, aba.nome == nome)
		if aba.nome == nome then
			headerTitulo.Text = aba.nome
			headerDesc.Text = aba.desc
			for i, item in ipairs(aba.itens) do
				criarCard(item, i)
			end
		end
	end

	scroll.CanvasPosition = Vector2.new(0, 0)
end

for i, aba in ipairs(ABAS) do
	local item = new("TextButton", {
		Name = aba.nome,
		Size = UDim2.new(1, 0, 0, 36),
		BackgroundColor3 = Color3.fromRGB(28, 28, 32),
		Text = "",
		AutoButtonColor = false,
		BorderSizePixel = 0,
		LayoutOrder = i,
		ZIndex = 3,
		Parent = listaAbas,
	})
	canto(item, 8)

	local barra = new("Frame", {
		Name = "Barra",
		Size = UDim2.new(0, 3, 0, 18),
		Position = UDim2.new(0, 0, 0.5, -9),
		BackgroundColor3 = T.Accent,
		BackgroundTransparency = 1,
		BorderSizePixel = 0,
		ZIndex = 4,
		Parent = item,
	})
	canto(barra, 2)

	local texto = new("TextLabel", {
		Name = "Texto",
		Size = UDim2.new(1, -22, 1, 0),
		Position = UDim2.new(0, 14, 0, 0),
		BackgroundTransparency = 1,
		Text = aba.nome,
		Font = FONTE_MED,
		TextSize = 13,
		TextColor3 = T.TextoFraco,
		TextXAlignment = Enum.TextXAlignment.Left,
		ZIndex = 4,
		Parent = item,
	})

	botoesAba[aba.nome] = { fundo = item, barra = barra, texto = texto }

	item.MouseEnter:Connect(function()
		if abaAtual ~= aba.nome then
			tween(item, 0.15, { BackgroundColor3 = Color3.fromRGB(34, 34, 39) })
			tween(texto, 0.15, { TextColor3 = Color3.fromRGB(200, 200, 210) })
		end
	end)

	item.MouseLeave:Connect(function()
		if abaAtual ~= aba.nome then
			tween(item, 0.15, { BackgroundColor3 = Color3.fromRGB(28, 28, 32) })
			tween(texto, 0.15, { TextColor3 = T.TextoFraco })
		end
	end)

	item.MouseButton1Click:Connect(function()
		mostrarAba(aba.nome)
	end)
end

--==============================================================
--  MINIMIZAR / FECHAR
--==============================================================
local minimizado = false

btnMinimizar.MouseButton1Click:Connect(function()
	minimizado = not minimizado
	local altura = minimizado and TOPBAR_H or ALT

	tween(janela, 0.22, { Size = UDim2.new(0, LARG, 0, altura) }, Enum.EasingStyle.Quart)
	tween(sombra, 0.22, { Size = UDim2.new(0, LARG + 10, 0, altura + 10) }, Enum.EasingStyle.Quart)

	sidebar.Visible = not minimizado
	conteudo.Visible = not minimizado
	rodape.Visible = not minimizado
	statusBox.Visible = not minimizado

	btnMinimizar.Text = minimizado and "+" or "-"
end)

local reabrir = new("TextButton", {
	Name = "Reabrir",
	Size = UDim2.new(0, 46, 0, 46),
	Position = UDim2.new(0, 20, 0.5, -23),
	BackgroundColor3 = T.Accent,
	Text = "J",
	Font = FONTE_BOLD,
	TextSize = 20,
	TextColor3 = Color3.new(1, 1, 1),
	BorderSizePixel = 0,
	AutoButtonColor = false,
	Visible = false,
	ZIndex = 10,
	Parent = gui,
})
canto(reabrir, 14)
borda(reabrir, Color3.fromRGB(255, 90, 85), 1)
tornarArrastavel(reabrir)

if MOBILE then
	local painel = new("Frame", {
		Name = "PainelMobile",
		Size = UDim2.new(0, 76, 0, 150),
		Position = UDim2.new(1, -96, 0.5, -75),
		BackgroundColor3 = T.Fundo,
		BackgroundTransparency = 0.15,
		BorderSizePixel = 0,
		ZIndex = 10,
		Parent = gui,
	})
	canto(painel, 12)
	borda(painel, T.Borda, 1)
	tornarArrastavel(painel)

	local function botaoHold(texto, chave, y)
		local b = new("TextButton", {
			Size = UDim2.new(1, -12, 0, 40), Position = UDim2.new(0, 6, 0, y),
			BackgroundColor3 = Color3.fromRGB(32, 32, 37), Text = texto, Font = FONTE_BOLD,
			TextSize = 13, TextColor3 = T.Texto, BorderSizePixel = 0, AutoButtonColor = false,
			ZIndex = 11, Parent = painel,
		})
		canto(b, 8)
		local function pressionado(i)
			return i.UserInputType == Enum.UserInputType.Touch or i.UserInputType == Enum.UserInputType.MouseButton1
		end
		b.InputBegan:Connect(function(i)
			if pressionado(i) then
				Hold[chave] = true
				b.BackgroundColor3 = T.Accent
			end
		end)
		b.InputEnded:Connect(function(i)
			if pressionado(i) then
				Hold[chave] = false
				b.BackgroundColor3 = Color3.fromRGB(32, 32, 37)
			end
		end)
	end
	botaoHold("AIM", "aim", 6)
	botaoHold("UP", "sobe", 54)
	botaoHold("DOWN", "desce", 102)
end

reabrir.MouseEnter:Connect(function() tween(reabrir, 0.15, { BackgroundColor3 = T.AccentSuave }) end)
reabrir.MouseLeave:Connect(function() tween(reabrir, 0.15, { BackgroundColor3 = T.Accent }) end)
reabrir.MouseButton1Click:Connect(function()
	reabrir.Visible = false
	janela.Visible = true
	sombra.Visible = true
end)

btnFechar.MouseButton1Click:Connect(function()
	janela.Visible = false
	sombra.Visible = false
	reabrir.Visible = true
end)

--==============================================================
--  LIMPEZA COMPLETA (motor + conexões da interface)
--==============================================================
do
	local limparMotor = genv.JefinCleanup
	genv.JefinCleanup = function()
		if limparMotor then pcall(limparMotor) end
		for _, c in ipairs(UIConns) do pcall(function() c:Disconnect() end) end
		UIConns = {}
		pcall(function() gui:Destroy() end)
	end
end

--==============================================================
--  INÍCIO
--==============================================================
mostrarAba(ABAS[1].nome)
print("[Jefin Menu] v5.0 carregado — clique em bind pra configurar os atalhos.")
