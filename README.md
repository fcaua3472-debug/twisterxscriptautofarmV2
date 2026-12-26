-- ==============================================================================
-- AUTO FARM & UTILITY HUB (RAYFIELD OFICIAL + CONFIG SAVING + TOGGLE TECLA L)
-- ==============================================================================

local Rayfield = loadstring(game:HttpGet('https://sirius.menu/rayfield'))()

local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local ProximityPromptService = game:GetService("ProximityPromptService")
local VirtualInputManager = game:GetService("VirtualInputManager")
local UserInputService = game:GetService("UserInputService")
local ContextActionService = game:GetService("ContextActionService")
local Lighting = game:GetService("Lighting")

local player = Players.LocalPlayer

-- Variáveis de controle
local tpAtivo = false
local probeAtivo = false
local instantAtivo = false
local antiLagAtivo = false
local freecamAtiva = false
local descarregado = false

-- Configurações ajustáveis (salvas automaticamente na pasta do executor)
local WIND_MINIMO = 100
local velocidadeFreecamBase = 55

-- Cache leve dos objetos Car1
local listaCar1Cache = {}
local melhorCar1Atual = nil
local ultimaAtualizacaoCache = 0

local temposOriginaisPrompts = {}
local conexoesInstant = {}
local conexoesAntiLag = {}
local conexoesGerais = {}

-- ==============================================================================
-- CRIAÇÃO DA JANELA RAYFIELD COM SALVAMENTO DE CONFIG E TECLA L
-- ==============================================================================
local Window = Rayfield:CreateWindow({
	Name = "Auto Farm & Utility Hub | Private",
	Icon = 0,
	LoadingTitle = "Auto Farm Hub (Private)",
	LoadingSubtitle = "Tecla L para Abrir / Fechar",
	Theme = "Default",
	ToggleUIKeybind = "L", -- Tecla L abre e fecha a GUI do Rayfield
	DisableRayfieldPrompts = false,
	DisableBuildWarnings = false,

	ConfigurationSaving = {
		Enabled = true,
		FolderName = "AutoFarmPrivateHub",
		FileName = "ConfigSalva"
	},

	KeySystem = false
})

-- ==============================================================================
-- 1. CACHE INTELIGENTE DE CAR1 (ZERO LAG)
-- ==============================================================================
local function registrarSeForCar1(obj)
	if obj.Name == "Car1" and obj:IsA("BasePart") then
		listaCar1Cache[obj] = true
	end
end

for _, obj in ipairs(workspace:GetDescendants()) do
	registrarSeForCar1(obj)
end

table.insert(conexoesGerais, workspace.DescendantAdded:Connect(registrarSeForCar1))
table.insert(conexoesGerais, workspace.DescendantRemoving:Connect(function(obj)
	listaCar1Cache[obj] = nil
	if melhorCar1Atual == obj then
		melhorCar1Atual = nil
	end
end))

-- ==============================================================================
-- 2. NOCLIP AUTOMÁTICO QUANDO QUALQUER AUTO FARM ESTIVER ATIVO
-- ==============================================================================
local noclipEstavaAtivo = false

local function restaurarColisaoPersonagem()
	local char = player.Character
	if not char then return end
	for _, parte in ipairs(char:GetDescendants()) do
		if parte:IsA("BasePart") then
			parte.CanCollide = true
		end
	end
end

local conexaoNoclip = RunService.Stepped:Connect(function()
	if descarregado then return end
	local algumAutoFarmAtivo = tpAtivo or probeAtivo

	if algumAutoFarmAtivo then
		noclipEstavaAtivo = true
		local char = player.Character
		if char then
			for _, parte in ipairs(char:GetDescendants()) do
				if parte:IsA("BasePart") and parte.CanCollide then
					parte.CanCollide = false
				end
			end
		end
	elseif noclipEstavaAtivo then
		noclipEstavaAtivo = false
		restaurarColisaoPersonagem()
	end
end)

-- ==============================================================================
-- 3. PROTEÇÃO ANTI-PUXÃO LEVE (PLAYER NÃO É PUXADO PARA NADA)
-- ==============================================================================
local classesDeForca = {
	BodyVelocity = true, BodyForce = true, BodyPosition = true, BodyGyro = true,
	BodyThrust = true, RocketPropulsion = true, VectorForce = true, LinearVelocity = true,
	LineForce = true, AlignPosition = true, AlignOrientation = true, Torque = true, AngularVelocity = true
}

local conexaoForcaChar = nil

local function monitorarForcasNoPersonagem(char)
	if conexaoForcaChar then
		conexaoForcaChar:Disconnect()
		conexaoForcaChar = nil
	end
	if not char then return end

	conexaoForcaChar = char.DescendantAdded:Connect(function(desc)
		if descarregado then return end
		if classesDeForca[desc.ClassName] then
			task.defer(function()
				if desc and desc.Parent then
					desc:Destroy()
				end
			end)
		end
	end)
end

if player.Character then
	monitorarForcasNoPersonagem(player.Character)
end
table.insert(conexoesGerais, player.CharacterAdded:Connect(monitorarForcasNoPersonagem))

task.spawn(function()
	while not descarregado do
		local char = player.Character
		if char then
			local humanoid = char:FindFirstChildOfClass("Humanoid")
			if humanoid then
				if humanoid.PlatformStand then
					humanoid.PlatformStand = false
				end
				local estado = humanoid:GetState()
				if estado == Enum.HumanoidStateType.Physics or estado == Enum.HumanoidStateType.Ragdoll then
					humanoid:ChangeState(Enum.HumanoidStateType.GettingUp)
				end
			end

			local root = char:FindFirstChild("HumanoidRootPart")
			if root then
				if root.AssemblyLinearVelocity.Magnitude > 65 then
					root.AssemblyLinearVelocity = Vector3.zero
				end
				if root.AssemblyAngularVelocity.Magnitude > 20 then
					root.AssemblyAngularVelocity = Vector3.zero
				end
			end
		end
		task.wait(0.1)
	end
end)

-- ==============================================================================
-- 4. FUNÇÕES AUXILIARES (WIND >= 100 + PREVISÃO 4S + IGNORAR ROPE)
-- ==============================================================================
local function temRopeNoNome(nome)
	return string.find(string.lower(nome), "rope") ~= nil
end

local function estaNoFimDoMapa(parte)
	local pos = parte.Position
	if pos.Y < -250 or pos.Y > 4000 then return true end
	if math.abs(pos.X) > 15000 or math.abs(pos.Z) > 15000 then return true end
	return false
end

local function extrairNumeroDeTexto(texto)
	local numStr = string.match(tostring(texto), "%d+%.?%d*")
	return numStr and tonumber(numStr) or nil
end

local function obterValorWind(parte)
	local maiorWind = 0

	local alvos = {parte}
	if parte.Parent and parte.Parent ~= workspace then
		table.insert(alvos, parte.Parent)
	end

	for _, alvo in ipairs(alvos) do
		for attrNome, attrValor in pairs(alvo:GetAttributes()) do
			local n = string.lower(attrNome)
			if string.find(n, "wind") then
				local val = type(attrValor) == "number" and attrValor or extrairNumeroDeTexto(attrValor)
				if val and val > maiorWind then maiorWind = val end
			end
		end

		for _, filho in ipairs(alvo:GetChildren()) do
			local n = string.lower(filho.Name)
			if string.find(n, "wind") then
				if filho:IsA("NumberValue") or filho:IsA("IntValue") then
					if filho.Value > maiorWind then maiorWind = filho.Value end
				elseif filho:IsA("StringValue") then
					local val = extrairNumeroDeTexto(filho.Value)
					if val and val > maiorWind then maiorWind = val end
				end
			end
		end
	end

	for _, desc in ipairs(parte:GetDescendants()) do
		if desc:IsA("TextLabel") then
			local txt = string.lower(desc.Text)
			if string.find(txt, "wind") or string.find(txt, "mph") or string.find(txt, "km") then
				local val = extrairNumeroDeTexto(desc.Text)
				if val and val > maiorWind then maiorWind = val end
			end
		elseif (desc:IsA("NumberValue") or desc:IsA("IntValue")) and string.find(string.lower(desc.Name), "wind") then
			if desc.Value > maiorWind then maiorWind = desc.Value end
		end
	end

	if maiorWind == 0 then
		for _, obj in ipairs(workspace:GetChildren()) do
			if (obj:IsA("NumberValue") or obj:IsA("IntValue")) and string.find(string.lower(obj.Name), "wind") then
				if obj.Value > maiorWind then maiorWind = obj.Value end
			end
		end
	end

	return maiorWind
end

local function obterCar1MaisForte()
	local agora = os.clock()
	if melhorCar1Atual and melhorCar1Atual.Parent and not estaNoFimDoMapa(melhorCar1Atual) and (agora - ultimaAtualizacaoCache) < 0.4 then
		if obterValorWind(melhorCar1Atual) >= WIND_MINIMO then
			return melhorCar1Atual
		end
	end

	ultimaAtualizacaoCache = agora
	local melhor = nil
	local maiorWindEncontrado = -math.huge

	for parte in pairs(listaCar1Cache) do
		if parte and parte.Parent then
			if not estaNoFimDoMapa(parte) then
				local windAtual = obterValorWind(parte)
				if windAtual >= WIND_MINIMO and windAtual > maiorWindEncontrado then
					maiorWindEncontrado = windAtual
					melhor = parte
				end
			end
		else
			listaCar1Cache[parte] = nil
		end
	end

	melhorCar1Atual = melhor
	return melhor
end

local function calcularPosicaoFuturaCar1(destino, segundosAFrente)
	if not destino or not destino.Parent then return nil end

	local pos1 = destino.Position
	local vel = destino.AssemblyLinearVelocity

	if vel.Magnitude < 1 then
		task.wait(0.2)
		if not destino or not destino.Parent then
			return pos1 + Vector3.new(0, 3, 0)
		end
		vel = (destino.Position - pos1) / 0.2
	end

	if vel.Magnitude < 0.5 then
		return destino.Position + (destino.CFrame.LookVector * 30) + Vector3.new(0, 3, 0)
	end

	local posFutura = destino.Position + (vel * segundosAFrente)
	return Vector3.new(posFutura.X, destino.Position.Y + 3, posFutura.Z)
end

local function moverPlayerSemPuxao(character, cframeAlvo)
	local root = character:FindFirstChild("HumanoidRootPart")
	if root then
		root.AssemblyLinearVelocity = Vector3.zero
		root.AssemblyAngularVelocity = Vector3.zero
	end
	character:PivotTo(cframeAlvo)
end

local function teleportar()
	if descarregado then return end
	local destino = obterCar1MaisForte()
	if not destino then return end

	local character = player.Character
	if not character then return end

	local humanoid = character:FindFirstChildOfClass("Humanoid")
	local rootPart = character:FindFirstChild("HumanoidRootPart")
	if not humanoid or not rootPart then return end

	local cframeDestino = destino.CFrame + Vector3.new(0, 4, 0)
	local assento = humanoid.SeatPart

	if assento then
		local modeloVeiculo = assento:FindFirstAncestorOfClass("Model")
		if modeloVeiculo then
			local prim = modeloVeiculo.PrimaryPart or assento
			prim.AssemblyLinearVelocity = Vector3.zero
			prim.AssemblyAngularVelocity = Vector3.zero
			modeloVeiculo:PivotTo(cframeDestino)
		else
			assento.AssemblyLinearVelocity = Vector3.zero
			assento.CFrame = cframeDestino
		end
	else
		moverPlayerSemPuxao(character, cframeDestino)
	end
end

local function pressionarTeclaE(prompt)
	if prompt and prompt:IsA("ProximityPrompt") then
		prompt.HoldDuration = 0
		if fireproximityprompt then
			pcall(fireproximityprompt, prompt)
		end
	end

	pcall(function()
		VirtualInputManager:SendKeyEvent(true, Enum.KeyCode.E, false, game)
		task.wait(0.05)
		VirtualInputManager:SendKeyEvent(false, Enum.KeyCode.E, false, game)
	end)
end

local function procurarToolNoMapa(nomeTool)
	if temRopeNoNome(nomeTool) then return nil, nil end

	for _, obj in ipairs(workspace:GetChildren()) do
		if obj.Name == nomeTool and not temRopeNoNome(obj.Name) and (obj:IsA("Tool") or obj:IsA("Model") or obj:IsA("BasePart")) then
			local parteAlvo = obj:IsA("BasePart") and obj or obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart", true)
			local prompt = obj:FindFirstChildWhichIsA("ProximityPrompt", true)
			if parteAlvo and not estaNoFimDoMapa(parteAlvo) then
				return parteAlvo, prompt
			end
		end
	end

	for _, obj in ipairs(workspace:GetDescendants()) do
		if obj.Name == nomeTool and not temRopeNoNome(obj.Name) and (obj:IsA("Tool") or obj:IsA("Model") or obj:IsA("BasePart")) then
			local ehPersonagem = false
			for _, plr in ipairs(Players:GetPlayers()) do
				if plr.Character and obj:IsDescendantOf(plr.Character) then
					ehPersonagem = true
					break
				end
			end

			if not ehPersonagem then
				local parteAlvo = obj:IsA("BasePart") and obj or obj:FindFirstChild("Handle") or obj:FindFirstChildWhichIsA("BasePart", true)
				local prompt = obj:FindFirstChildWhichIsA("ProximityPrompt", true)
				if parteAlvo and not estaNoFimDoMapa(parteAlvo) then
					return parteAlvo, prompt
				end
			end
		end
	end

	return nil, nil
end

local function toolVoltouParaPlayer(nomeTool)
	local backpack = player:FindFirstChild("Backpack")
	local character = player.Character
	if backpack and backpack:FindFirstChild(nomeTool) then return true end
	if character and character:FindFirstChild(nomeTool) then return true end
	return false
end

-- ==============================================================================
-- 5. FUNÇÕES DA FREECAM
-- ==============================================================================
local camPos = Vector3.zero
local camRot = Vector2.zero
local velFreecam = Vector3.zero
local walkSpeedOriginal = 16
local jumpPowerOriginal = 50
local cameraTypeOriginal = Enum.CameraType.Custom
local mouseBehaviorOriginal = Enum.MouseBehavior.Default
local botaoDireitoPressionado = false

local function ativarFreecam()
	if freecamAtiva then return end
	freecamAtiva = true

	local camera = workspace.CurrentCamera
	cameraTypeOriginal = camera.CameraType
	mouseBehaviorOriginal = UserInputService.MouseBehavior

	camPos = camera.CFrame.Position
	local rx, ry, _ = camera.CFrame:ToEulerAnglesYXZ()
	camRot = Vector2.new(rx, ry)
	velFreecam = Vector3.zero

	camera.CameraType = Enum.CameraType.Scriptable

	local char = player.Character
	if char then
		local humanoid = char:FindFirstChildOfClass("Humanoid")
		if humanoid then
			walkSpeedOriginal = humanoid.WalkSpeed
			jumpPowerOriginal = humanoid.JumpPower
			humanoid.WalkSpeed = 0
			humanoid.JumpPower = 0
		end
	end

	ContextActionService:BindActionAtPriority("BloquearMovimentoFreecam", function()
		return Enum.ContextActionResult.Sink
	end, false, 3000,
		Enum.KeyCode.W, Enum.KeyCode.A, Enum.KeyCode.S, Enum.KeyCode.D,
		Enum.KeyCode.Up, Enum.KeyCode.Down, Enum.KeyCode.Left, Enum.KeyCode.Right,
		Enum.KeyCode.Space
	)

	RunService:BindToRenderStep("FreecamLoop", Enum.RenderPriority.Camera.Value + 1, function(dt)
		if not freecamAtiva or descarregado then return end

		if botaoDireitoPressionado then
			UserInputService.MouseBehavior = Enum.MouseBehavior.LockCurrentPosition
			local delta = UserInputService:GetMouseDelta()
			camRot = Vector2.new(
				math.clamp(camRot.X - delta.Y * 0.004, -math.rad(89), math.rad(89)),
				camRot.Y - delta.X * 0.004
			)
		else
			UserInputService.MouseBehavior = Enum.MouseBehavior.Default
		end

		local rotTeclado = Vector2.zero
		if UserInputService:IsKeyDown(Enum.KeyCode.Up) then rotTeclado += Vector2.new(1, 0) end
		if UserInputService:IsKeyDown(Enum.KeyCode.Down) then rotTeclado += Vector2.new(-1, 0) end
		if UserInputService:IsKeyDown(Enum.KeyCode.Left) then rotTeclado += Vector2.new(0, 1) end
		if UserInputService:IsKeyDown(Enum.KeyCode.Right) then rotTeclado += Vector2.new(0, -1) end

		if rotTeclado.Magnitude > 0 then
			camRot = Vector2.new(
				math.clamp(camRot.X + rotTeclado.X * 1.8 * dt, -math.rad(89), math.rad(89)),
				camRot.Y + rotTeclado.Y * 1.8 * dt
			)
		end

		local cfRot = CFrame.fromEulerAnglesYXZ(camRot.X, camRot.Y, 0)

		local direcao = Vector3.zero
		if UserInputService:IsKeyDown(Enum.KeyCode.W) then direcao += cfRot.LookVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.S) then direcao -= cfRot.LookVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.D) then direcao += cfRot.RightVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.A) then direcao -= cfRot.RightVector end
		if UserInputService:IsKeyDown(Enum.KeyCode.E) or UserInputService:IsKeyDown(Enum.KeyCode.Space) then
			direcao += Vector3.new(0, 1, 0)
		end
		if UserInputService:IsKeyDown(Enum.KeyCode.Q) or UserInputService:IsKeyDown(Enum.KeyCode.LeftControl) then
			direcao -= Vector3.new(0, 1, 0)
		end

		if direcao.Magnitude > 0 then
			direcao = direcao.Unit
		end

		local velocidade = UserInputService:IsKeyDown(Enum.KeyCode.LeftShift) and (velocidadeFreecamBase * 2) or velocidadeFreecamBase
		velFreecam = velFreecam:Lerp(direcao * velocidade, math.clamp(dt * 10, 0, 1))
		camPos += velFreecam * dt

		workspace.CurrentCamera.CFrame = CFrame.new(camPos) * cfRot
	end)
end

local function desativarFreecam()
	if not freecamAtiva then return end
	freecamAtiva = false
	botaoDireitoPressionado = false

	RunService:UnbindFromRenderStep("FreecamLoop")
	ContextActionService:UnbindAction("BloquearMovimentoFreecam")
	UserInputService.MouseBehavior = mouseBehaviorOriginal

	local camera = workspace.CurrentCamera
	camera.CameraType = cameraTypeOriginal

	local char = player.Character
	if char then
		local humanoid = char:FindFirstChildOfClass("Humanoid")
		if humanoid then
			humanoid.WalkSpeed = walkSpeedOriginal
			humanoid.JumpPower = jumpPowerOriginal
			camera.CameraSubject = humanoid
		end
	end
end

table.insert(conexoesGerais, UserInputService.InputBegan:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		botaoDireitoPressionado = true
	end
end))

table.insert(conexoesGerais, UserInputService.InputEnded:Connect(function(input)
	if input.UserInputType == Enum.UserInputType.MouseButton2 then
		botaoDireitoPressionado = false
	end
end))

-- ==============================================================================
-- 6. FUNÇÕES INSTANT INTERACT & ANTI LAG
-- ==============================================================================
local function aplicarInstantPrompt(prompt)
	if not prompt:IsA("ProximityPrompt") then return end
	if temposOriginaisPrompts[prompt] == nil then
		temposOriginaisPrompts[prompt] = prompt.HoldDuration
	end
	prompt.HoldDuration = 0
end

local function restaurarPrompts()
	for prompt, tempoOriginal in pairs(temposOriginaisPrompts) do
		if prompt and prompt.Parent then
			prompt.HoldDuration = tempoOriginal
		end
	end
	table.clear(temposOriginaisPrompts)
end

local function limparObjetoPesado(obj)
	if not antiLagAtivo or descarregado then return end

	if obj:IsA("Clouds") or obj:IsA("ParticleEmitter") or obj:IsA("Trail") or obj:IsA("Smoke") or obj:IsA("Fire") or obj:IsA("Sparkles") or obj:IsA("Beam") or obj:IsA("Explosion") then
		pcall(function() obj.Enabled = false end)
		pcall(function() obj:Destroy() end)
	elseif obj:IsA("Decal") or obj:IsA("Texture") then
		pcall(function() obj.Transparency = 1 end)
	elseif obj:IsA("BasePart") then
		pcall(function()
			obj.CastShadow = false
			obj.Material = Enum.Material.SmoothPlastic
		end)
	elseif obj:IsA("PostEffect") or obj:IsA("Atmosphere") then
		pcall(function() obj.Enabled = false end)
	end
end

-- ==============================================================================
-- ABAS E CONTROLES ORGANIZADOS NA RAYFIELD
-- ==============================================================================

-- ABA 1: AUTO FARM
local TabFarm = Window:CreateTab("Auto Farm", 4483362458)

TabFarm:CreateSection("Modos de Auto Farm (Wind >= 100 + Noclip)")

local ToggleNoProbe = TabFarm:CreateToggle({
	Name = "START AUTO FARM (no probe needed)",
	CurrentValue = false,
	Flag = "ToggleNoProbe",
	Callback = function(Value)
		tpAtivo = Value
		if tpAtivo then
			task.spawn(function()
				while tpAtivo and not descarregado do
					teleportar()
					task.wait(0.05)
				end
			end)
		end
	end
})

local ToggleProbe = TabFarm:CreateToggle({
	Name = "START AUTO FARM (probe needed)",
	CurrentValue = false,
	Flag = "ToggleProbe",
	Callback = function(Value)
		probeAtivo = Value
		if probeAtivo then
			task.spawn(function()
				while probeAtivo and not descarregado do
					local character = player.Character
					local backpack = player:FindFirstChild("Backpack")
					local destino = obterCar1MaisForte()

					if character and backpack and destino then
						local humanoid = character:FindFirstChildOfClass("Humanoid")
						local rootPart = character:FindFirstChild("HumanoidRootPart")

						local listaTools = {}
						for _, item in ipairs(backpack:GetChildren()) do
							if item:IsA("Tool") and not temRopeNoNome(item.Name) then
								table.insert(listaTools, item)
							end
						end
						for _, item in ipairs(character:GetChildren()) do
							if item:IsA("Tool") and not temRopeNoNome(item.Name) then
								table.insert(listaTools, item)
							end
						end

						for _, tool in ipairs(listaTools) do
							if not probeAtivo or descarregado then break end

							local nomeDaTool = tool.Name
							destino = obterCar1MaisForte()
							if not destino or not rootPart then break end

							-- 1. Teleporta onde Car1 vai passar daqui a 4s
							local posFutura4s = calcularPosicaoFuturaCar1(destino, 4)
							if not posFutura4s or not probeAtivo or descarregado then break end
							moverPlayerSemPuxao(character, CFrame.lookAt(posFutura4s, destino.Position))

							-- 2. Equipa e clica para colocar a Tool
							if humanoid and tool.Parent == backpack then
								humanoid:EquipTool(tool)
							end
							task.wait(0.1)
							tool:Activate()

							-- 3. Espera 10 segundos antes de pegar de volta
							local tempoEspera = 0
							while tempoEspera < 10 and probeAtivo and not descarregado do
								task.wait(0.15)
								tempoEspera += 0.15
							end
							if not probeAtivo or descarregado then break end

							-- 4. Teleporta para a tool, aperta E e pega de volta
							local tentativas = 0
							while tentativas < 15 and probeAtivo and not descarregado do
								local parteTool, prompt = procurarToolNoMapa(nomeDaTool)
								if parteTool then
									moverPlayerSemPuxao(character, parteTool.CFrame + Vector3.new(0, 3, 0))
									task.wait(0.08)
									pressionarTeclaE(prompt)
								end

								if toolVoltouParaPlayer(nomeDaTool) then
									break
								end

								tentativas += 1
								task.wait(0.15)
							end

							-- 5. Volta para a frente do Car1
							destino = obterCar1MaisForte()
							if destino and probeAtivo and not descarregado then
								local frenteCar1 = destino.Position + (destino.CFrame.LookVector * 10) + Vector3.new(0, 3, 0)
								moverPlayerSemPuxao(character, CFrame.lookAt(frenteCar1, destino.Position))
							end

							task.wait(0.25)
						end
					end

					task.wait(0.25)
				end
			end)
		end
	end
})

TabFarm:CreateSection("Filtro de Vento")

local SliderWind = TabFarm:CreateSlider({
	Name = "Wind Mínimo para Teleportar",
	Range = {0, 300},
	Increment = 5,
	Suffix = " Wind",
	CurrentValue = 100,
	Flag = "SliderWindMinimo",
	Callback = function(Value)
		WIND_MINIMO = Value
		melhorCar1Atual = nil
	end
})

-- ABA 2: FREECAM
local TabFreecam = Window:CreateTab("Freecam", 4483362458)

TabFreecam:CreateSection("Câmera Livre")

local ToggleFreecam = TabFreecam:CreateToggle({
	Name = "Ativar / Sair da Freecam",
	CurrentValue = false,
	Flag = "ToggleFreecam",
	Callback = function(Value)
		if Value then
			ativarFreecam()
		else
			desativarFreecam()
		end
	end
})

local SliderVelFreecam = TabFreecam:CreateSlider({
	Name = "Velocidade da Freecam",
	Range = {10, 400},
	Increment = 5,
	Suffix = " Speed",
	CurrentValue = 55,
	Flag = "SliderVelFreecam",
	Callback = function(Value)
		velocidadeFreecamBase = Value
	end
})

TabFreecam:CreateParagraph({
	Title = "Controles da Freecam",
	Content = "WASD: Mover | E ou Espaço: Subir | Q ou Ctrl: Descer | Botão Direito do Mouse: Girar | Shift: Dobrar | Tecla L: Abrir/Fechar Menu"
})

-- ABA 3: UTILIDADES
local TabUtils = Window:CreateTab("Utilidades", 4483362458)

TabUtils:CreateSection("Interação e FPS")

local ToggleInstant = TabUtils:CreateToggle({
	Name = "Instant Interact (Tecla E Instantânea)",
	CurrentValue = false,
	Flag = "ToggleInstantInteract",
	Callback = function(Value)
		instantAtivo = Value
		if instantAtivo then
			for _, obj in ipairs(workspace:GetDescendants()) do
				if obj:IsA("ProximityPrompt") then
					aplicarInstantPrompt(obj)
				end
			end

			local cNovo = workspace.DescendantAdded:Connect(function(obj)
				if instantAtivo and not descarregado and obj:IsA("ProximityPrompt") then
					aplicarInstantPrompt(obj)
				end
			end)
			table.insert(conexoesInstant, cNovo)

			local cSegurar = ProximityPromptService.PromptButtonHoldBegan:Connect(function(prompt)
				if instantAtivo and not descarregado then
					aplicarInstantPrompt(prompt)
					if fireproximityprompt then
						pcall(fireproximityprompt, prompt)
					end
				end
			end)
			table.insert(conexoesInstant, cSegurar)
		else
			for _, con in ipairs(conexoesInstant) do
				con:Disconnect()
			end
			table.clear(conexoesInstant)
			restaurarPrompts()
		end
	end
})

local ToggleAntiLag = TabUtils:CreateToggle({
	Name = "Anti Lag (Remover Partículas e Sombras)",
	CurrentValue = false,
	Flag = "ToggleAntiLag",
	Callback = function(Value)
		antiLagAtivo = Value
		if antiLagAtivo then
			pcall(function()
				Lighting.GlobalShadows = false
				Lighting.FogEnd = 9e9
				settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
			end)

			local terrain = workspace:FindFirstChildOfClass("Terrain")
			if terrain then
				pcall(function()
					terrain.WaterWaveSize = 0
					terrain.WaterWaveSpeed = 0
					terrain.WaterReflectance = 0
					terrain.WaterTransparency = 0
				end)
			end

			for _, obj in ipairs(workspace:GetDescendants()) do
				limparObjetoPesado(obj)
			end
			for _, obj in ipairs(Lighting:GetDescendants()) do
				limparObjetoPesado(obj)
			end

			local cWs = workspace.DescendantAdded:Connect(limparObjetoPesado)
			local cLt = Lighting.DescendantAdded:Connect(limparObjetoPesado)
			table.insert(conexoesAntiLag, cWs)
			table.insert(conexoesAntiLag, cLt)
		else
			for _, con in ipairs(conexoesAntiLag) do
				con:Disconnect()
			end
			table.clear(conexoesAntiLag)
			pcall(function()
				Lighting.GlobalShadows = true
			end)
		end
	end
})

-- ABA 4: CONFIGURAÇÕES (SALVAR / CARREGAR / RESETAR / UNLOAD)
local TabConfig = Window:CreateTab("Configurações", 4483362458)

TabConfig:CreateSection("Atalho da Interface")

TabConfig:CreateKeybind({
	Name = "Abrir / Fechar GUI (Padrão: L)",
	CurrentKeybind = "L",
	HoldToInteract = false,
	Flag = "KeybindAbrirFechar",
	Callback = function(Keybind)
		-- Controlado nativamente pelo Rayfield via ToggleUIKeybind
	end
})

TabConfig:CreateSection("Gerenciar Configurações Salvas")

TabConfig:CreateButton({
	Name = "Salvar Configuração Agora",
	Callback = function()
		Rayfield:SaveConfiguration()
		Rayfield:Notify({
			Title = "Configuração Salva",
			Content = "Suas opções foram salvas em AutoFarmPrivateHub/ConfigSalva!",
			Duration = 3,
			Image = 4483362458
		})
	end
})

TabConfig:CreateButton({
	Name = "Carregar Configuração Salva",
	Callback = function()
		Rayfield:LoadConfiguration()
		Rayfield:Notify({
			Title = "Configuração Carregada",
			Content = "Suas opções salvas foram restauradas!",
			Duration = 3,
			Image = 4483362458
		})
	end
})

TabConfig:CreateSection("Desligamento")

TabConfig:CreateButton({
	Name = "UNload (Desligar Tudo e Fechar GUI)",
	Callback = function()
		descarregado = true
		tpAtivo = false
		probeAtivo = false
		instantAtivo = false
		antiLagAtivo = false

		if conexaoNoclip then
			conexaoNoclip:Disconnect()
			conexaoNoclip = nil
		end
		restaurarColisaoPersonagem()

		if freecamAtiva then
			desativarFreecam()
		end

		if conexaoForcaChar then
			conexaoForcaChar:Disconnect()
			conexaoForcaChar = nil
		end

		for _, con in ipairs(conexoesGerais) do
			con:Disconnect()
		end
		table.clear(conexoesGerais)

		for _, con in ipairs(conexoesInstant) do
			con:Disconnect()
		end
		table.clear(conexoesInstant)
		restaurarPrompts()

		for _, con in ipairs(conexoesAntiLag) do
			con:Disconnect()
		end
		table.clear(conexoesAntiLag)

		table.clear(listaCar1Cache)

		local character = player.Character
		if character then
			local humanoid = character:FindFirstChildOfClass("Humanoid")
			if humanoid then
				humanoid:UnequipTools()
			end
		end

		Rayfield:Destroy()
	end
})

-- Carrega automaticamente as configurações salvas ao iniciar
Rayfield:LoadConfiguration()
