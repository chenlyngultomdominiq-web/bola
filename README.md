<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>Game Bola - Block Breaker</title>
    <style>
        * {
            user-select: none;
            -webkit-tap-highlight-color: transparent;
        }

        body {
            background: linear-gradient(145deg, #0a0f1e 0%, #0c1222 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            font-family: 'Segoe UI', 'Poppins', 'Courier New', monospace;
            margin: 0;
            padding: 20px;
        }

        .game-container {
            background: rgba(0, 0, 0, 0.35);
            border-radius: 48px;
            padding: 20px 25px 25px 25px;
            box-shadow: 0 25px 40px rgba(0, 0, 0, 0.5), inset 0 1px 1px rgba(255, 255, 255, 0.1);
        }

        canvas {
            display: block;
            margin: 0 auto;
            border-radius: 24px;
            box-shadow: 0 12px 28px black, 0 0 0 3px rgba(255, 215, 0, 0.4);
            cursor: none;
            background-color: #010314;
        }

        .info-panel {
            display: flex;
            justify-content: space-between;
            align-items: baseline;
            margin-top: 18px;
            margin-bottom: 12px;
            gap: 20px;
            flex-wrap: wrap;
            justify-content: center;
        }

        .stats {
            background: #11161fcc;
            backdrop-filter: blur(4px);
            padding: 8px 20px;
            border-radius: 60px;
            font-weight: bold;
            letter-spacing: 1px;
            display: flex;
            gap: 32px;
            color: #f2e9c7;
            text-shadow: 0 2px 3px black;
            font-size: 1.3rem;
        }

        .stats span {
            color: #ffd966;
            font-size: 1.7rem;
            font-weight: 800;
            margin-left: 8px;
        }

        button {
            background: #ffb347;
            border: none;
            font-weight: bold;
            font-size: 1.1rem;
            padding: 6px 22px;
            border-radius: 40px;
            color: #1e2a2e;
            font-family: inherit;
            cursor: pointer;
            transition: 0.2s;
            box-shadow: 0 4px 0 #8b5a2b;
            letter-spacing: 1px;
        }

        button:active {
            transform: translateY(2px);
            box-shadow: 0 1px 0 #8b5a2b;
        }

        .controls-tip {
            background: #00000066;
            border-radius: 30px;
            padding: 6px 14px;
            font-size: 0.8rem;
            color: #bbbca7;
            font-weight: 500;
            backdrop-filter: blur(2px);
        }

        .status {
            background: #0b0f16;
            padding: 6px 18px;
            border-radius: 32px;
            font-size: 0.9rem;
            font-weight: bold;
            color: #e0e0d0;
        }

        @media (max-width: 780px) {
            .stats span { font-size: 1.3rem; }
            .stats { font-size: 1rem; gap: 16px; }
            button { padding: 5px 18px; font-size: 1rem; }
            .game-container { padding: 15px 18px 20px 18px; }
        }
    </style>
</head>
<body>
<div>
    <div class="game-container">
        <canvas id="gameCanvas" width="800" height="550"></canvas>
        <div class="info-panel">
            <div class="stats">
                <div>🎯 SKOR <span id="scoreValue">0</span></div>
                <div>❤️ NYAWA <span id="livesValue">3</span></div>
                <div>🧱 TERSISA <span id="blocksLeft">0</span></div>
            </div>
            <button id="resetButton">🔄 MAIN LAGI</button>
        </div>
        <div style="display: flex; justify-content: space-between; align-items: center; margin-top: 8px;">
            <div class="controls-tip">🎮 <strong>←  →</strong>  atau geser mouse/layar</div>
            <div class="status" id="gameStatusText">▶️ BERMAIN</div>
        </div>
    </div>
</div>

<script>
    (function(){
        // ----- KANVAS & KONTEKS -----
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');

        // ----- DIMENSI -----
        const CANVAS_W = 800;
        const CANVAS_H = 550;

        // ----- ELEMEN UI -----
        const scoreSpan = document.getElementById('scoreValue');
        const livesSpan = document.getElementById('livesValue');
        const blocksLeftSpan = document.getElementById('blocksLeft');
        const resetBtn = document.getElementById('resetButton');
        const gameStatusSpan = document.getElementById('gameStatusText');

        // ----- PARAMETER GAME -----
        let score = 0;
        let lives = 3;
        let gameRunning = true;     // jika false, game over / menang (tidak update gerak)
        let gameWinFlag = false;    // flag khusus menang
        
        // ----- PADDLE -----
        const PADDLE_W = 110;
        const PADDLE_H = 16;
        let paddleX = (CANVAS_W - PADDLE_W) / 2;
        const PADDLE_Y = CANVAS_H - PADDLE_H - 12;
        const PADDLE_SPEED = 7.8;
        
        // kontrol (keyboard & mouse)
        let leftPressed = false;
        let rightPressed = false;
        
        // ----- BOLA -----
        let ball = {
            x: CANVAS_W/2,
            y: CANVAS_H - 60,
            radius: 7,
            dx: 2.9,
            dy: -3.8,
        };
        
        const BALL_SPEED_BASE = 3.2;
        
        // ----- BRICK (BLOK) -----
        const BRICK_ROWS = 5;
        const BRICK_COLS = 9;
        const BRICK_GAP = 2;
        let brickWidth = (CANVAS_W - (BRICK_COLS+1) * BRICK_GAP) / BRICK_COLS;
        let brickHeight = 18;
        let bricks = [];
        
        // efek visual partikel sederhana (ledakan kecil)
        let particles = [];
        
        // ----- FUNGSI INISIALISASI BRICK -----
        function initBricks() {
            bricks = [];
            // hitung ulang lebar brick agar responsif terhadap canvas (tetap)
            brickWidth = (CANVAS_W - (BRICK_COLS+1) * BRICK_GAP) / BRICK_COLS;
            brickHeight = 18;
            for(let row = 0; row < BRICK_ROWS; row++) {
                bricks[row] = [];
                for(let col = 0; col < BRICK_COLS; col++) {
                    // tiap baris punya warna berbeda & ketahanan = 1 (standar)
                    // nilai health bisa disimpan jika ingin sistem multi-hit, tapi klasik: sekali hancur
                    let brickX = BRICK_GAP + col * (brickWidth + BRICK_GAP);
                    let brickY = BRICK_GAP + 45 + row * (brickHeight + BRICK_GAP);
                    bricks[row][col] = {
                        x: brickX,
                        y: brickY,
                        w: brickWidth,
                        h: brickHeight,
                        active: true,
                        row: row,
                        col: col
                    };
                }
            }
            updateBlocksLeftDisplay();
        }
        
        // hitung jumlah blok aktif
        function countActiveBlocks() {
            let count = 0;
            for(let row=0; row<BRICK_ROWS; row++) {
                for(let col=0; col<BRICK_COLS; col++) {
                    if(bricks[row][col].active) count++;
                }
            }
            return count;
        }
        
        function updateBlocksLeftDisplay() {
            let left = countActiveBlocks();
            blocksLeftSpan.innerText = left;
            // jika tidak ada blok aktif dan game masih running => menang
            if(left === 0 && gameRunning === true && !gameWinFlag && lives>0) {
                gameWin();
            }
        }
        
        // ----- RESET FULL GAME -----
        function fullReset() {
            // reset skor & nyawa
            score = 0;
            lives = 3;
            gameRunning = true;
            gameWinFlag = false;
            updateScoreUI();
            updateLivesUI();
            gameStatusSpan.innerText = "▶️ BERMAIN";
            gameStatusSpan.style.color = "#d4ff9f";
            
            // reset paddle posisi
            paddleX = (CANVAS_W - PADDLE_W) / 2;
            // reset bola
            resetBallAfterLifeLoss(false); // false = bukan karena mati (reset penuh)
            // reset bricks
            initBricks();
            
            // clear partikel
            particles = [];
            
            // reset kontrol
            leftPressed = false;
            rightPressed = false;
        }
        
        // reset bola saat kehilangan nyawa atau start (dengan kecepatan default)
        function resetBallAfterLifeLoss(lostLife = true) {
            ball.x = CANVAS_W/2;
            ball.y = CANVAS_H - 60;
            // arah random tapi condong ke atas (tidak horizontal murni)
            let baseSpeed = BALL_SPEED_BASE;
            let angle = (Math.random() * Math.PI / 2.2) - Math.PI / 4; // antara -45° s/d +45° dari arah atas
            let dirX = Math.sin(angle);
            let dirY = -Math.cos(angle);
            ball.dx = dirX * baseSpeed;
            ball.dy = dirY * baseSpeed;
            // kecepatan minimal agar tidak terlalu landai
            if(Math.abs(ball.dx) < 1.5) ball.dx = ball.dx > 0 ? 1.8 : -1.8;
            if(ball.dy > -1.2) ball.dy = -2.5;
        }
        
        // update tampilan score
        function updateScoreUI() {
            scoreSpan.innerText = score;
        }
        
        function updateLivesUI() {
            livesSpan.innerText = lives;
            if(lives <= 0) {
                gameOver();
            }
        }
        
        // game over karena nyawa habis
        function gameOver() {
            if(!gameRunning) return;
            gameRunning = false;
            gameWinFlag = false;
            gameStatusSpan.innerText = "💀 GAME OVER 💀";
            gameStatusSpan.style.color = "#ffaa88";
        }
        
        // kondisi menang
        function gameWin() {
            if(!gameRunning) return;
            gameRunning = false;
            gameWinFlag = true;
            gameStatusSpan.innerText = "🏆 KAMU MENANG! 🏆";
            gameStatusSpan.style.color = "#ffd966";
        }
        
        // kehilangan nyawa (bola jatuh)
        function loseLife() {
            if(!gameRunning) return;
            lives--;
            updateLivesUI();
            if(lives <= 0) {
                gameOver();
            } else {
                // reset bola, tapi game tetap berjalan
                resetBallAfterLifeLoss(true);
                // paddle tetap di posisi sebelumnya tidak direset total
                // sedikit efek partikel sedih
                for(let i=0;i<8;i++){
                    particles.push({
                        x: ball.x,
                        y: ball.y,
                        vx: (Math.random() - 0.5)*3,
                        vy: (Math.random() - 0.5)*3 - 1,
                        life: 0.7,
                        size: 3,
                        color: `hsl(${Math.random() * 40 + 300}, 70%, 60%)`
                    });
                }
                // pastikan game masih running true (masih ada lives)
                gameRunning = true;
                gameWinFlag = false;
                gameStatusSpan.innerText = "❤️ NYAWA HILANG! LANJUTKAN";
                setTimeout(()=>{
                    if(gameRunning && !gameWinFlag && lives>0)
                        gameStatusSpan.innerText = "▶️ BERMAIN";
                },900);
            }
        }
        
        // ----- LOGIKA TUMBUKAN BOLA DENGAN BLOK -----
        function handleCollisionWithBlocks() {
            let anyHit = false;
            for(let row=0; row<BRICK_ROWS; row++) {
                for(let col=0; col<BRICK_COLS; col++) {
                    const brick = bricks[row][col];
                    if(!brick.active) continue;
                    
                    // AABB collision
                    const ballLeft = ball.x - ball.radius;
                    const ballRight = ball.x + ball.radius;
                    const ballTop = ball.y - ball.radius;
                    const ballBottom = ball.y + ball.radius;
                    
                    const brickLeft = brick.x;
                    const brickRight = brick.x + brick.w;
                    const brickTop = brick.y;
                    const brickBottom = brick.y + brick.h;
                    
                    if(ballRight > brickLeft && ballLeft < brickRight && ballBottom > brickTop && ballTop < brickBottom) {
                        // HIT brick!
                        anyHit = true;
                        brick.active = false;
                        score += 10;
                        updateScoreUI();
                        updateBlocksLeftDisplay();
                        
                        // hitung titik impact untuk pantulan lebih realistis
                        let overlapLeft = ballRight - brickLeft;
                        let overlapRight = brickRight - ballLeft;
                        let overlapTop = ballBottom - brickTop;
                        let overlapBottom = brickBottom - ballTop;
                        
                        // cari overlap terkecil
                        let minOverlap = Math.min(overlapLeft, overlapRight, overlapTop, overlapBottom);
                        
                        // pantulkan berdasarkan sisi
                        if(minOverlap === overlapLeft || minOverlap === overlapRight) {
                            // pantul horizontal
                            ball.dx = -ball.dx;
                        } else {
                            ball.dy = -ball.dy;
                        }
                        
                        // tambahkan partikel seru
                        for(let p=0;p<12;p++) {
                            particles.push({
                                x: brick.x + brick.w/2,
                                y: brick.y + brick.h/2,
                                vx: (Math.random() - 0.5)*4.5,
                                vy: (Math.random() - 0.5)*3 - 1.2,
                                life: 0.85,
                                size: Math.random()*4 + 2,
                                color: `hsl(${40 + row * 25}, 75%, 65%)`
                            });
                        }
                        break; // keluar dari loop dalam karena satu frame hanya hancurkan 1 blok (agar pantulan akurat)
                    }
                }
                if(anyHit) break; // jika sudah hit, keluar total loop frame ini
            }
            
            // sedikit percepatan setiap 5 brick? tidak diperlukan, biar asyik
            // tambahan bonus efek jika tidak ada hit tetap
        }
        
        // ----- PANTULAN DINDING + PADDLE & NYAWA -----
        function updateBallAndCollision() {
            if(!gameRunning) return;
            
            // gerakan bola
            ball.x += ball.dx;
            ball.y += ball.dy;
            
            // pantulan dinding kiri/kanan
            if(ball.x + ball.radius >= CANVAS_W) {
                ball.x = CANVAS_W - ball.radius;
                ball.dx = -ball.dx;
            } else if(ball.x - ball.radius <= 0) {
                ball.x = ball.radius;
                ball.dx = -ball.dx;
            }
            
            // pantulan atas
            if(ball.y - ball.radius <= 0) {
                ball.y = ball.radius;
                ball.dy = -ball.dy;
            }
            
            // CEK BAWAH (kehilangan nyawa)
            if(ball.y + ball.radius >= CANVAS_H) {
                if(gameRunning) {
                    loseLife();
                }
                // setelah loseLife, posisi bola akan direset di fungsi loseLife / resetBall
                // tetapi agar tidak terjadi double fall, kita return dulu
                return;
            }
            
            // PANTULAN DENGAN PADDLE (lebih halus)
            const ballBottomEdge = ball.y + ball.radius;
            const paddleTop = PADDLE_Y;
            const paddleLeft = paddleX;
            const paddleRight = paddleX + PADDLE_W;
            
            if(ballBottomEdge >= paddleTop && ball.y - ball.radius <= paddleTop + PADDLE_H &&
                ball.x + ball.radius >= paddleLeft && ball.x - ball.radius <= paddleRight) {
                
                // hitung posisi relatif terhadap paddle untuk sudut pantul
                let hitPos = (ball.x - paddleLeft) / PADDLE_W; // 0..1
                let angle = (hitPos - 0.5) * 1.4;  // range sekitar -0.7 sd 0.7 radian -> -40° s/d 40°
                let speed = Math.hypot(ball.dx, ball.dy);
                let newDirX = Math.sin(angle);
                let newDirY = -Math.cos(angle);
                // normalisasi + pertahankan kecepatan minimal
                let newSpeed = Math.min(7.2, Math.max(BALL_SPEED_BASE, speed * 1.01));
                ball.dx = newDirX * newSpeed;
                ball.dy = newDirY * newSpeed;
                // sedikit dorong agar tidak terjebak
                ball.y = paddleTop - ball.radius;
                // efek partikel paddle
                for(let i=0;i<5;i++){
                    particles.push({
                        x: ball.x,
                        y: ball.y + 4,
                        vx: (Math.random()-0.5)*2.2,
                        vy: (Math.random()-0.5)*1.5 -1,
                        life: 0.4,
                        size: 2.5,
                        color: `#f9c74f`
                    });
                }
            }
            
            // ----- TUMBUKAN BLOK (setelah gerak & paddle, biar sinkron)
            handleCollisionWithBlocks();
        }
        
        // ----- UPDATE PADDLE DARI INPUT -----
        function updatePaddle() {
            if(!gameRunning) return;
            if(leftPressed && paddleX > 0) {
                paddleX = Math.max(0, paddleX - PADDLE_SPEED);
            }
            if(rightPressed && paddleX < CANVAS_W - PADDLE_W) {
                paddleX = Math.min(CANVAS_W - PADDLE_W, paddleX + PADDLE_SPEED);
            }
        }
        
        // ----- PARTIKEL UPDATE -----
        function updateParticles() {
            for(let i=0; i<particles.length; i++) {
                particles[i].x += particles[i].vx;
                particles[i].y += particles[i].vy;
                particles[i].life -= 0.022;
                if(particles[i].life <= 0 || particles[i].y > CANVAS_H+50 || particles[i].x < -50 || particles[i].x > CANVAS_W+50) {
                    particles.splice(i,1);
                    i--;
                }
            }
        }
        
        // ----- GAMBAR SEMUA ELEMEN (graphics keren)-----
        function draw() {
            ctx.clearRect(0, 0, CANVAS_W, CANVAS_H);
            
            // gradien background ruang angkasa
            let grad = ctx.createLinearGradient(0, 0, 0, CANVAS_H);
            grad.addColorStop(0, "#03051a");
            grad.addColorStop(1, "#0a1030");
            ctx.fillStyle = grad;
            ctx.fillRect(0, 0, CANVAS_W, CANVAS_H);
            
            // grid bintang dinamis
            ctx.fillStyle = "white";
            for(let i=0;i<180;i++) {
                if(i%2 === 0) continue;
                ctx.globalAlpha = 0.5 + Math.sin(Date.now() * 0.001 + i) * 0.2;
                ctx.fillRect( (i*131)%CANVAS_W, (i*57)%CANVAS_H, 1.5, 1.5);
            }
            ctx.globalAlpha = 1;
            
            // ---------- GAMBAR BLOK dengan efek gradien ----------
            for(let row=0; row<BRICK_ROWS; row++) {
                for(let col=0; col<BRICK_COLS; col++) {
                    const b = bricks[row][col];
                    if(b && b.active) {
                        let hue = 30 + row * 12 + col * 4;
                     
