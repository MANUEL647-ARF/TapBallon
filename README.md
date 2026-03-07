display.setStatusBar(display.HiddenStatusBar)

-- variables 
local puntuacion=0
local velocidad=2
local direccionX=1
local direccionY=1
local tiempo=30
local juegoActivo=true
local temporizador
local grupoGameOver

-- Record 
local highScore=0
local ruta=system.pathForFile("highscore.txt",system.DocumentsDirectory)

local archivo=io.open(ruta,"r")
if archivo then
    highScore=tonumber(archivo:read("*a")) or 0
    io.close(archivo)
end

-- fondo
local fondo=display.newImageRect("r.jpg",display.contentWidth,display.contentHeight)
fondo.x=display.contentCenterX
fondo.y=display.contentCenterY

local marcador=display.newText("Puntos: 0",display.contentCenterX,450,native.systemFontBold,25)
marcador:setFillColor(1)

local textoTiempo=display.newText("Tiempo 30",display.contentCenterX,50,display.contentCenterY,50,native.systemFontBold,26)
textoTiempo:setFillColor(1)

local textoHigh=display.newText("Record: ".. highScore,display.contentCenterX,75,display.contentCenterY,45,native.systemFontBold,24)
textoHigh:setFillColor(1)

-- circulo
local circulo=display.newImageRect("Circulo.png",80,80)
circulo.x=math.random(80,display.contentWidth-80)
circulo.y=math.random(150,display.contentHeight-80)

-- moviemiento del circulo
local function moverCirculo()
    if not juegoActivo then return end

    circulo.x=circulo.x+velocidad*direccionX
    circulo.y=circulo.y+velocidad*direccionY

    if circulo.x>=display.contentWidth-40 or circulo.x<=40 then
        direccionX=-direccionX
    end

    if circulo.y>=display.contentHeight-40 or circulo.y<=150 then
        direccionY=-direccionY
    end
end

-- Tocar circulo
local function tocarCirculo(event)
    if event.phase=="began" and juegoActivo then
        puntuacion=puntuacion+1
        marcador.text="Puntos: ".. puntuacion

        circulo.x=math.random(80,display.contentWidth-80)
        circulo.y=math.random(150,display.contentHeight-80)

        if puntuacion%5==0 then
            velocidad=velocidad+2
        end
    end
end
--reinicio de juego 
local function reiniciarJuego()
    if grupoGameOver then
        grupoGameOver:removeSelf()
        grupoGameOver=nil
    end

    puntuacion=0
    tiempo=30
    velocidad=2
    direccionX=2
    direccionY=2
    juegoActivo=true

    marcador.text="Puntos: 0"
    textoTiempo.text="Tiempo: 30"

    circulo.x=math.random(80, display.contentWidth-80)
    circulo.y=math.random(150, display.contentHeight-80)

    Runtime:addEventListener("enterFrame", moverCirculo)
    circulo:addEventListener("touch", tocarCirculo)

    temporizador = timer.performWithDelay(1000, cuentaRegresiva, 0)
end
--game over 
function gameOver()
    juegoActivo=false

    Runtime:removeEventListener("enterFrame",moverCirculo)
    circulo:removeEventListener("touch",tocarCirculo)

    if puntuacion>highScore then
        highScore=puntuacion
        local file=io.open(ruta,"w")
        if file then
            file:write(highScore)
            io.close(file)
        end
        textoHigh.text="Nuevo Record: "..highScore
    end

    grupoGameOver=display.newGroup()

    local fondoGO=display.newRect(grupoGameOver,display.contentCenterX,display.contentCenterY,display.contentWidth,display.contentHeight)
    fondoGO:setFillColor(0, 0, 0, 0.7)

    local textoGO=display.newText(grupoGameOver,"Perdiste",display.contentCenterX,display.contentCenterY-80,native.systemFontBold,48)
    textoGO:setFillColor(191/255, 6/255, 6/255)

    local textoFinal=display.newText(grupoGameOver,"Conseguiste: "..puntuacion.."\nRecord: "..highScore,display.contentCenterX,display.contentCenterY-10,native.systemFontBold,28)

    local boton=display.newRoundedRect(grupoGameOver,display.contentCenterX,display.contentCenterY +80,240,60,12)
    boton:setFillColor(171/255, 169/255, 169/255)

    local textoBoton=display.newText(grupoGameOver,"De Nuevo",display.contentCenterX,display.contentCenterY +80,native.systemFontBold,20)
    textoBoton:setFillColor(0,0,0)
    boton:addEventListener("tap",reiniciarJuego)
end
--cuenta regresiva
function cuentaRegresiva()
    if tiempo>0 then
        tiempo=tiempo-1
        textoTiempo.text="Tiempo:"..tiempo
    else
        timer.cancel(temporizador)
        gameOver()
    end
end
temporizador=timer.performWithDelay(1000,cuentaRegresiva,0)

Runtime:addEventListener("enterFrame",moverCirculo)
circulo:addEventListener("touch",tocarCirculo)
hola
