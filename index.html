<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no, viewport-fit=cover">
    <title>Mamá Marina: Misión Tarjeta</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&display=swap');

        /* RESET & BASE */
        body {
            background-color: #202020;
            margin: 0;
            padding: 0;
            overflow: hidden;
            font-family: 'Press Start 2P', cursive;
            touch-action: none;
            user-select: none;
            -webkit-user-select: none;
        }

        #game-container {
            position: relative;
            width: 100vw;
            height: 100vh;
            background: linear-gradient(to bottom, #6a89cc, #b8e994); 
            overflow: hidden;
        }

        canvas {
            display: block;
            width: 100%;
            height: 100%;
        }

        /* --- UI LAYER --- */
        .ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            pointer-events: none;
            display: flex;
            flex-direction: column;
            justify-content: space-between;
            z-index: 10;
        }

        .hud {
            padding: 15px;
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            color: #fff;
            text-shadow: 2px 2px 0px #000;
            font-size: 12px;
            pointer-events: auto;
        }

        .powerup-indicator {
            font-size: 10px;
            margin-top: 5px;
            color: #ffff00;
            display: none; /* Se muestra con JS */
        }

        /* --- CONTROLES MÓVILES --- */
        .mobile-controls {
            pointer-events: auto;
            width: 100%;
            height: 180px;
            display: flex;
            justify-content: space-between;
            align-items: flex-end;
            padding: 20px;
            box-sizing: border-box;
            padding-bottom: 40px;
            background: linear-gradient(to top, rgba(0,0,0,0.6), transparent);
        }

        @media (min-width: 1024px) {
            .mobile-controls { opacity: 0.2; }
        }

        .d-pad { display: flex; gap: 20px; }
        .action-pad { display: flex; }

        .touch-btn {
            background: rgba(255, 255, 255, 0.15);
            border: 2px solid rgba(255, 255, 255, 0.6);
            backdrop-filter: blur(2px);
            border-radius: 50%;
            width: 75px;
            height: 75px;
            display: flex;
            justify-content: center;
            align-items: center;
            font-size: 30px;
            color: white;
            touch-action: none;
            user-select: none;
            transition: all 0.1s;
            box-shadow: 0 4px 6px rgba(0,0,0,0.3);
        }

        .touch-btn:active, .touch-btn.pressed {
            background: rgba(255, 255, 255, 0.4);
            transform: scale(0.95) translateY(2px);
        }

        .btn-jump {
            width: 85px;
            height: 85px;
            background: rgba(255, 107, 107, 0.3);
            border-color: rgba(255, 107, 107, 0.8);
            font-size: 36px;
        }

        /* --- PANTALLAS --- */
        .overlay {
            position: absolute;
            top: 0; left: 0; width: 100%; height: 100%;
            background: rgba(0, 0, 0, 0.92);
            display: flex;
            flex-direction: column;
            justify-content: center;
            align-items: center;
            color: white;
            pointer-events: auto;
            z-index: 50;
            text-align: center;
            padding: 20px;
            box-sizing: border-box;
        }

        .hidden { display: none !important; }

        h1 { 
            font-size: 18px; 
            color: #74b9ff; 
            margin-bottom: 20px; 
            line-height: 1.6; 
            text-shadow: 3px 3px 0 #000; 
            max-width: 800px;
        }
        
        p { font-size: 13px; margin-bottom: 25px; line-height: 1.6; color: #dcdde1; max-width: 600px; }
        
        .action-btn {
            background: #0984e3;
            border: none;
            border-radius: 50px;
            color: white;
            padding: 18px 40px;
            font-family: inherit;
            font-size: 16px;
            cursor: pointer;
            text-transform: uppercase;
            box-shadow: 0 6px 0 #06528d;
            font-weight: bold;
            transition: transform 0.1s;
        }
        .action-btn:active {
            transform: translateY(6px);
            box-shadow: 0 0 0 #06528d;
        }

        #muteBtn {
            background: rgba(0,0,0,0.4);
            padding: 8px 12px;
            border-radius: 20px;
            border: 1px solid rgba(255,255,255,0.3);
            font-size: 10px;
        }

        /* Animación para mensaje de Valería */
        .float-msg {
            position: absolute;
            color: #fab1a0;
            font-weight: bold;
            font-size: 14px;
            text-shadow: 1px 1px 0 #000;
            pointer-events: none;
            animation: floatUp 1s forwards;
            z-index: 20;
        }

        @keyframes floatUp {
            0% { opacity: 1; transform: translateY(0); }
            100% { opacity: 0; transform: translateY(-50px); }
        }
    </style>
</head>
<body>

<div id="game-container">
    <canvas id="gameCanvas"></canvas>

    <div class="ui-layer">
        <div class="hud">
            <div>
                <div id="scoreDisplay" style="margin-bottom:5px; color:#f1c40f;">💸 $0</div>
                <div id="levelDisplay">📍 Buenos Aires</div>
                <div id="shieldDisplay" class="powerup-indicator">🧘‍♀️ ESCUDO VALERIA ACTIVADO</div>
                <div id="speedDisplay" class="powerup-indicator">☕ CAFEINA ACTIVADA</div>
            </div>
            <div id="muteBtn" onclick="toggleMute()">🔊 SONIDO: ON</div>
        </div>

        <!-- CONTROLES MÓVILES -->
        <div class="mobile-controls">
            <div class="d-pad">
                <div class="touch-btn" id="btnLeft">⬅️</div>
                <div class="touch-btn" id="btnRight">➡️</div>
            </div>
            <div class="action-pad">
                <div class="touch-btn btn-jump" id="btnJump">⬆️</div>
            </div>
        </div>
    </div>

    <!-- PANTALLAS -->
    <div id="startScreen" class="overlay">
        <h1>🏥 MAMÁ MARINA<br><span style="color:#ff7675; font-size: 0.9em; display:block; margin-top:10px;">MISIÓN: PAGAR LA TARJETA 💳</span></h1>
        <p>¡Marina! El cierre es mañana.</p>
        <p>Junta pesos y busca a <b>Valeria 🧘‍♀️</b> para blindar tu economía.</p>
        <p style="color:#a29bfe; font-size:10px;">TIP: Usa los botones en pantalla</p>
        <button class="action-btn" id="startBtn">¡A PAGAR!</button>
    </div>

    <div id="gameOverScreen" class="overlay hidden">
        <h1 style="color: #ff7675;">¡TARJETA RECHAZADA! 📉</h1>
        <p id="deathReason">...</p>
        <button class="action-btn" onclick="resetGame()">REINTENTAR</button>
    </div>

    <div id="winScreen" class="overlay hidden">
        <h1 style="color: #55efc4;">¡TARJETA PAGADA! ✅</h1>
        <p>¡Marina, sobró plata! Valeria estaría orgullosa. ✈️</p>
        <div id="finalScore" style="margin-bottom: 20px; color: gold;"></div>
        <button class="action-btn" onclick="resetGame()">OTRO MES</button>
    </div>
</div>

<script>
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    
    // --- SISTEMA DE AUDIO V3.0 (Inicialización diferida para Móvil) ---
    let audioCtx = null;
    let isMuted = false;
    let nextNoteTime = 0;
    let melodyIndex = 0;
    let musicRunning = false;
    let schedulerTimer = null;
    
    const N = { C4: 261.63, E4: 329.63, G4: 392.00, A4: 440.00, B4: 493.88, C5: 523.25, E5: 659.25, G5: 783.99, A5: 880.00 };
    
    const melody = [
        {f: N.E5, d: 0.15}, {f: N.E5, d: 0.15}, {f: 0, d: 0.15}, {f: N.E5, d: 0.15}, 
        {f: 0, d: 0.15}, {f: N.C5, d: 0.15}, {f: N.E5, d: 0.15}, {f: 0, d: 0.15},
        {f: N.G5, d: 0.3}, {f: 0, d: 0.3}, {f: N.G4, d: 0.3}, {f: 0, d: 0.3},
        {f: N.C5, d: 0.3}, {f: N.G4, d: 0.3}, {f: N.E4, d: 0.3}, {f: 0, d: 0.1},
        {f: N.A4, d: 0.2}, {f: N.B4, d: 0.2}, {f: N.A4, d: 0.2}, {f: N.A4, d: 0.2}
    ];

    // Esta función DEBE llamarse dentro de un evento de usuario (click/touch)
    function initAudio() {
        if (!audioCtx) {
            audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtx.state === 'suspended') {
            audioCtx.resume();
        }
        // Reproducir buffer silencioso para desbloquear iOS
        const buffer = audioCtx.createBuffer(1, 1, 22050);
        const source = audioCtx.createBufferSource();
        source.buffer = buffer;
        source.connect(audioCtx.destination);
        source.start(0);
    }

    function playTone(freq, dur, type = 'square', vol = 0.05) {
        if (isMuted || !audioCtx) return;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.01, audioCtx.currentTime + dur);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + dur);
    }

    function startMusic() {
        if (isMuted || musicRunning || !audioCtx) return;
        musicRunning = true;
        nextNoteTime = audioCtx.currentTime + 0.1;
        melodyIndex = 0;
        scheduler();
    }

    function scheduler() {
        if (!musicRunning) return;
        while (nextNoteTime < audioCtx.currentTime + 0.1) {
            const note = melody[melodyIndex];
            if (note.f > 0) {
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = 'square';
                osc.frequency.value = note.f;
                gain.gain.setValueAtTime(0.03, nextNoteTime);
                gain.gain.exponentialRampToValueAtTime(0.001, nextNoteTime + note.d * 0.8);
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start(nextNoteTime);
                osc.stop(nextNoteTime + note.d);
            }
            nextNoteTime += note.d;
            melodyIndex++;
            if (melodyIndex >= melody.length) melodyIndex = 0;
        }
        schedulerTimer = setTimeout(scheduler, 25);
    }

    function stopMusic() {
        musicRunning = false;
        clearTimeout(schedulerTimer);
    }

    function toggleMute() {
        isMuted = !isMuted;
        document.getElementById('muteBtn').innerText = isMuted ? "🔇 SILENCIO" : "🔊 SONIDO: ON";
        if(!isMuted && gameState === 'PLAYING') {
            initAudio();
            startMusic();
        } else {
            stopMusic();
        }
    }

    // --- LÓGICA DEL JUEGO ---
    
    function resize() {
        canvas.width = window.innerWidth;
        canvas.height = window.innerHeight;
    }
    window.addEventListener('resize', resize);
    resize();

    let gameState = 'START';
    let score = 0;
    let cameraX = 0;
    let frame = 0;

    const inputs = { right: false, left: false, jump: false };

    // PLAYER con estados de PowerUp
    const player = {
        x: 50, y: 100, width: 40, height: 40,
        vx: 0, vy: 0, 
        baseSpeed: 0.9, speed: 0.9, maxSpeed: 7,
        jumpPower: -14, grounded: false, facingRight: true,
        emoji: '👩‍⚕️',
        hasShield: false, // Valeria
        hasCoffee: false, // Velocidad
        shieldTimer: 0,
        coffeeTimer: 0
    };

    const physics = { gravity: 0.7, friction: 0.85 };
    
    let platforms = [], enemies = [], coins = [], buildings = [], powerups = [];
    let goal = { x: 0, reached: false };
    let obeliskX = 400;

    const enemyTypes = [
        { name: "Pañales", emoji: "👶", category: 'child', speed: 1.2, yOffset: 0 },
        { name: "Juguete Importado", emoji: "🤖", category: 'child', speed: 1.5, yOffset: 0 },
        { name: "Vestido Gala", emoji: "👗", category: 'mom', speed: 1.3, yOffset: 0 },
        { name: "Viaje Miami", emoji: "✈️", category: 'mom', speed: 2.0, yOffset: -60 },
        { name: "Spa", emoji: "💆‍♀️", category: 'mom', speed: 1.0, yOffset: 0 }
    ];

    function initLevel() {
        score = 0; cameraX = 0; frame = 0;
        player.x = 50; player.y = 100; player.vx = 0; player.vy = 0;
        player.hasShield = false; player.hasCoffee = false;
        goal.reached = false;
        platforms = []; enemies = []; coins = []; buildings = []; powerups = [];

        // Fondo
        for(let i=0; i<30; i++) {
            buildings.push({
                x: i * 150 + Math.random() * 50,
                y: canvas.height - (100 + Math.random() * 300),
                w: 70 + Math.random() * 60, h: 800,
                color: Math.random() > 0.5 ? '#353b48' : '#2f3640'
            });
        }

        let currentX = 0;
        const groundBase = canvas.height - 180; 

        // Plataforma inicial
        platforms.push({ x: 0, y: groundBase, width: 600, height: 300, type: 'floor' });
        currentX = 600;

        // Generación
        for (let i = 0; i < 45; i++) {
            let gap = 50 + Math.random() * 40; 
            if (i > 10) gap += 30;
            let width = 150 + Math.random() * 150;
            let yPos = groundBase;
            
            // Colinas
            if (i % 3 === 0) yPos -= 60; 
            if (i % 4 === 0) yPos += 40; 
            if (yPos > canvas.height - 200) yPos = canvas.height - 220;
            if (yPos < 300) yPos = 300;

            platforms.push({ x: currentX, y: yPos, width: width, height: 50, type: 'floor' });

            // Bloques Flotantes y PowerUps
            if (i > 3 && Math.random() > 0.4) {
                let floatY = yPos - 130;
                let floatW = 80 + Math.random() * 60;
                let floatX = currentX + (width - floatW) / 2;
                platforms.push({ x: floatX, y: floatY, width: floatW, height: 25, type: 'block' });
                
                // POWER-UP O MONEDA EN BLOQUE FLOTANTE
                let rand = Math.random();
                if (rand > 0.9) {
                    // 10% probabilidad de VALERIA (Escudo)
                    powerups.push({ x: floatX + floatW/2 - 20, y: floatY - 50, width: 40, height: 40, type: 'valeria', emoji: '🧘‍♀️' });
                } else if (rand > 0.8) {
                    // 10% probabilidad de CAFE (Velocidad)
                    powerups.push({ x: floatX + floatW/2 - 20, y: floatY - 50, width: 40, height: 40, type: 'coffee', emoji: '☕' });
                } else if (rand > 0.4) {
                    // Moneda valiosa
                    coins.push({ x: floatX + floatW/2, y: floatY - 50, width: 35, height: 35, collected: false, val: 2000 });
                }
            } else {
                if (Math.random() > 0.4) {
                    coins.push({ x: currentX + width/2, y: yPos - 50, width: 35, height: 35, collected: false, val: 1000 });
                }
            }

            // Enemigos
            if (i > 2 && Math.random() > 0.45) {
                const type = enemyTypes[Math.floor(Math.random() * enemyTypes.length)];
                enemies.push({
                    x: currentX + 40, y: yPos - 60 + type.yOffset,
                    width: 55, height: 55,
                    minX: currentX, maxX: currentX + width - 40,
                    speed: type.speed, direction: 1, type: type,
                    active: true
                });
            }
            
            currentX += width + gap;
        }

        goal.x = currentX;
        platforms.push({ x: currentX - 50, y: groundBase, width: 500, height: 300, type: 'floor' });
        updateHUD();
    }

    // --- INPUTS ---
    function handleInput(action, active) {
        if (action === 'left') inputs.left = active;
        if (action === 'right') inputs.right = active;
        if (action === 'jump') {
            inputs.jump = active;
            if (active && player.grounded) {
                player.vy = player.jumpPower;
                player.grounded = false;
                playTone(300, 0.1, 'square');
                playTone(450, 0.1, 'square');
            }
        }
    }

    window.addEventListener('keydown', (e) => {
        if(['ArrowLeft','KeyA'].includes(e.code)) handleInput('left', true);
        if(['ArrowRight','KeyD'].includes(e.code)) handleInput('right', true);
        if(['ArrowUp','Space','KeyW'].includes(e.code)) handleInput('jump', true);
    });
    window.addEventListener('keyup', (e) => {
        if(['ArrowLeft','KeyA'].includes(e.code)) handleInput('left', false);
        if(['ArrowRight','KeyD'].includes(e.code)) handleInput('right', false);
        if(['ArrowUp','Space','KeyW'].includes(e.code)) handleInput('jump', false);
    });

    const btnLeft = document.getElementById('btnLeft');
    const btnRight = document.getElementById('btnRight');
    const btnJump = document.getElementById('btnJump');

    function setupTouch(elem, action) {
        elem.addEventListener('touchstart', (e) => { 
            e.preventDefault();
            handleInput(action, true); 
            elem.classList.add('pressed');
            initAudio(); // Intento extra de desbloqueo
        }, {passive: false});
        elem.addEventListener('touchend', (e) => { 
            e.preventDefault(); 
            handleInput(action, false); 
            elem.classList.remove('pressed');
        }, {passive: false});
    }

    setupTouch(btnLeft, 'left');
    setupTouch(btnRight, 'right');
    setupTouch(btnJump, 'jump');

    // --- GAME LOOP ---

    function startGame() {
        initAudio(); // CRÍTICO: Inicializar audio en click de usuario
        document.getElementById('startScreen').classList.add('hidden');
        document.getElementById('gameOverScreen').classList.add('hidden');
        document.getElementById('winScreen').classList.add('hidden');
        gameState = 'PLAYING';
        initLevel();
        startMusic();
        loop();
    }
    
    const startBtn = document.getElementById('startBtn');
    startBtn.addEventListener('click', startGame);
    startBtn.addEventListener('touchstart', (e) => { e.preventDefault(); startGame(); });

    function resetGame() { startGame(); }

    function showFloatMsg(text, x, y) {
        const msg = document.createElement('div');
        msg.className = 'float-msg';
        msg.innerText = text;
        msg.style.left = (x - cameraX) + 'px'; // Ajuste simple
        msg.style.top = y + 'px';
        // Mejor ajuste para que aparezca relativo al viewport
        const canvasRect = canvas.getBoundingClientRect();
        // Convertir coordenadas de juego a pantalla es complejo sin una capa dedicada, 
        // pero usaremos una aproximación visual simple en el hud o dibujado en canvas.
        // Por simplicidad en este loop, dibujaremos el mensaje en el canvas draw().
        // Para este ejemplo, usaré una variable global temporal para mensajes
        floatingMessages.push({text, x, y, life: 60});
    }
    let floatingMessages = [];

    function update() {
        if (gameState !== 'PLAYING') return;

        // Gestión de Powerups
        if (player.hasShield) {
            player.shieldTimer--;
            if (player.shieldTimer <= 0) {
                player.hasShield = false;
                document.getElementById('shieldDisplay').style.display = 'none';
            }
        }
        if (player.hasCoffee) {
            player.coffeeTimer--;
            if (player.coffeeTimer <= 0) {
                player.hasCoffee = false;
                player.speed = player.baseSpeed;
                document.getElementById('speedDisplay').style.display = 'none';
            }
        }

        // Movimiento
        if (inputs.right) { player.vx += player.speed; player.facingRight = true; }
        if (inputs.left) { player.vx -= player.speed; player.facingRight = false; }
        
        let maxSpd = player.hasCoffee ? player.maxSpeed * 1.5 : player.maxSpeed;

        if(player.vx > maxSpd) player.vx = maxSpd;
        if(player.vx < -maxSpd) player.vx = -maxSpd;

        player.vx *= physics.friction;
        player.vy += physics.gravity;
        player.x += player.vx;
        player.y += player.vy;

        if (player.y > canvas.height + 200) gameOver("¡Caíste en la grieta, Marina!");

        player.grounded = false;
        platforms.forEach(plat => {
            if (player.x + 10 < plat.x + plat.width &&
                player.x + player.width - 10 > plat.x &&
                player.y < plat.y + plat.height &&
                player.y + player.height > plat.y) {
                
                if (player.vy > 0 && player.y + player.height - player.vy <= plat.y + 25) {
                    player.grounded = true;
                    player.vy = 0;
                    player.y = plat.y - player.height;
                }
            }
        });

        // Colisiones Items
        coins.forEach(coin => {
            if (!coin.collected && checkOverlap(player, coin)) {
                coin.collected = true;
                score += coin.val;
                playTone(N.E5, 0.1, 'sine');
                updateHUD();
            }
        });

        for(let i = powerups.length - 1; i >= 0; i--) {
            let p = powerups[i];
            if (checkOverlap(player, p)) {
                if (p.type === 'valeria') {
                    player.hasShield = true;
                    player.shieldTimer = 600; // 10 segundos
                    document.getElementById('shieldDisplay').style.display = 'block';
                    floatingMessages.push({text: "¡Hola Valeria!", x: player.x, y: player.y - 50, life: 60});
                    playTone(600, 0.5, 'sine');
                } else if (p.type === 'coffee') {
                    player.hasCoffee = true;
                    player.speed = player.baseSpeed * 2.0;
                    player.coffeeTimer = 300; // 5 segundos
                    document.getElementById('speedDisplay').style.display = 'block';
                    floatingMessages.push({text: "¡Acelera!", x: player.x, y: player.y - 50, life: 60});
                    playTone(800, 0.2, 'square');
                }
                powerups.splice(i, 1);
            }
        }

        // Colisiones Enemigos
        enemies.forEach(enemy => {
            if (!enemy.active) return;
            enemy.x += enemy.speed * enemy.direction;
            if (enemy.x > enemy.maxX || enemy.x < enemy.minX) enemy.direction *= -1;

            const buffer = 15;
            if (player.x + buffer < enemy.x + enemy.width - buffer &&
                player.x + player.width - buffer > enemy.x + buffer &&
                player.y + buffer < enemy.y + enemy.height - buffer &&
                player.y + player.height - buffer > enemy.y + buffer) {
                
                if (player.hasShield) {
                    // ESCUDO DE VALERIA
                    enemy.active = false; // Eliminar enemigo
                    floatingMessages.push({text: "¡Lo hablé con Valeria!", x: player.x, y: player.y - 50, life: 60, color: '#ffff00'});
                    playTone(500, 0.1, 'sine');
                } else {
                    playTone(100, 0.3, 'sawtooth');
                    gameOver(`¡Ay Marina! Pagaste: ${enemy.type.name}`);
                }
            }
        });

        if (player.x > goal.x && !goal.reached) {
            goal.reached = true;
            winGame();
        }

        const targetCamX = player.x - canvas.width / 3;
        cameraX += (targetCamX - cameraX) * 0.1;
        if (cameraX < 0) cameraX = 0;

        frame++;
    }

    function checkOverlap(rect1, rect2) {
        return (rect1.x < rect2.x + rect2.width &&
                rect1.x + rect1.width > rect2.x &&
                rect1.y < rect2.y + rect2.height &&
                rect1.y + rect1.height > rect2.y);
    }

    function draw() {
        let grad = ctx.createLinearGradient(0, 0, 0, canvas.height);
        grad.addColorStop(0, "#6a89cc");
        grad.addColorStop(1, "#b8e994");
        ctx.fillStyle = grad;
        ctx.fillRect(0, 0, canvas.width, canvas.height);

        ctx.save();
        ctx.translate(-cameraX, 0);

        // Fondo
        ctx.save();
        ctx.translate(cameraX * 0.5, 0);
            ctx.fillStyle = "#dfe6e9";
            ctx.beginPath();
            let obX = obeliskX;
            ctx.moveTo(obX, canvas.height - 100);
            ctx.lineTo(obX + 40, canvas.height - 100);
            ctx.lineTo(obX + 20, canvas.height - 500);
            ctx.fill();
            
            buildings.forEach(b => {
                ctx.fillStyle = b.color;
                ctx.fillRect(b.x, b.y, b.w, b.h);
                ctx.fillStyle = "#fbc531"; 
                for(let wy = b.y + 40; wy < canvas.height; wy += 60) {
                     if (Math.sin(wy * b.x) > 0.3) ctx.fillRect(b.x + 10, wy, b.w - 20, 20);
                }
            });
        ctx.restore();

        // Plataformas
        platforms.forEach(plat => {
            if (plat.type === 'block') {
                ctx.fillStyle = "#e67e22";
                ctx.fillRect(plat.x, plat.y, plat.width, plat.height);
                ctx.strokeStyle = "#d35400";
                ctx.strokeRect(plat.x, plat.y, plat.width, plat.height);
            } else {
                ctx.fillStyle = "#636e72";
                ctx.fillRect(plat.x, plat.y, plat.width, plat.height);
                ctx.fillStyle = "#b2bec3";
                ctx.fillRect(plat.x, plat.y, plat.width, 10);
            }
        });

        // Items
        ctx.font = "30px Arial";
        ctx.textAlign = "center";
        coins.forEach(coin => {
            if (!coin.collected) {
                const floatY = Math.sin(frame * 0.1) * 5;
                ctx.fillText("💵", coin.x + coin.width/2, coin.y + coin.height/2 + floatY + 10);
            }
        });

        powerups.forEach(p => {
            const floatY = Math.sin(frame * 0.15) * 8;
            ctx.font = "35px Arial";
            ctx.fillText(p.emoji, p.x + p.width/2, p.y + p.height/2 + floatY + 10);
            // Brillo
            ctx.beginPath();
            ctx.strokeStyle = "white";
            ctx.arc(p.x + p.width/2, p.y + p.height/2 + floatY, 25, 0, Math.PI * 2);
            ctx.stroke();
        });

        // Enemigos
        ctx.font = "45px Arial";
        enemies.forEach(enemy => {
            if (!enemy.active) return;
            ctx.save();
            ctx.shadowColor = enemy.type.category === 'mom' ? "#e056fd" : "#ff3838";
            ctx.shadowBlur = 20;
            
            let drawX = enemy.x + enemy.width/2;
            let drawY = enemy.y + 40;

            if (enemy.direction < 0) {
                ctx.translate(enemy.x + enemy.width, enemy.y);
                ctx.scale(-1, 1);
                ctx.fillText(enemy.type.emoji, -enemy.width/2, 40);
            } else {
                ctx.fillText(enemy.type.emoji, drawX, drawY);
            }
            ctx.restore();
        });

        // Meta
        ctx.font = "60px Arial";
        ctx.shadowColor = "white"; ctx.shadowBlur = 10;
        ctx.fillText("🏪", goal.x + 60, canvas.height - 250);
        ctx.shadowBlur = 0;

        // Jugador
        ctx.save();
        ctx.translate(player.x + player.width/2, player.y + player.height/2);
        
        // Dibujar Escudo de Valeria
        if (player.hasShield) {
            ctx.beginPath();
            ctx.fillStyle = "rgba(255, 255, 255, 0.4)";
            ctx.strokeStyle = "#fff";
            ctx.lineWidth = 3;
            // Efecto pulsante
            let shieldSize = 35 + Math.sin(frame * 0.2) * 3;
            ctx.arc(0, 0, shieldSize, 0, Math.PI * 2);
            ctx.fill();
            ctx.stroke();
        }

        if (!player.grounded) ctx.rotate(player.vx * 0.1);
        if (!player.facingRight) ctx.scale(-1, 1);
        ctx.font = "40px Arial";
        ctx.textBaseline = "middle";
        ctx.textAlign = "center";
        ctx.fillText(player.emoji, 0, 0);
        ctx.restore();

        // Mensajes Flotantes
        for(let i=floatingMessages.length-1; i>=0; i--) {
            let m = floatingMessages[i];
            ctx.font = "bold 16px Arial";
            ctx.fillStyle = m.color || "white";
            ctx.strokeStyle = "black";
            ctx.lineWidth = 3;
            ctx.strokeText(m.text, m.x, m.y);
            ctx.fillText(m.text, m.x, m.y);
            m.y -= 1;
            m.life--;
            if(m.life <= 0) floatingMessages.splice(i, 1);
        }

        ctx.restore();
    }

    function loop() {
        update();
        draw();
        if (gameState === 'PLAYING') requestAnimationFrame(loop);
    }

    function updateHUD() {
        document.getElementById('scoreDisplay').innerText = `💸 $${score}`;
    }

    function gameOver(reason) {
        stopMusic();
        gameState = 'GAMEOVER';
        document.getElementById('deathReason').innerText = reason;
        document.getElementById('gameOverScreen').classList.remove('hidden');
    }

    function winGame() {
        stopMusic();
        playTone(523, 0.1, 'square'); 
        setTimeout(() => playTone(659, 0.1, 'square'), 100);
        setTimeout(() => playTone(783, 0.4, 'square'), 200);
        gameState = 'WIN';
        document.getElementById('finalScore').innerText = `Ahorro Total: $${score}`;
        document.getElementById('winScreen').classList.remove('hidden');
    }

    function idleLoop() {
        if(gameState === 'START') {
            draw();
            cameraX += 0.5;
            requestAnimationFrame(idleLoop);
        }
    }
    initLevel();
    idleLoop();

</script>
</body>
</html>
