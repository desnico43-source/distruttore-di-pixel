<!DOCTYPE html>
<html lang="it">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Distruttore di Pixel</title>
  <style>
    * { box-sizing: border-box; margin: 0; padding: 0; }
    body {
      background: #0f172a;
      color: #f8fafc;
      font-family: 'Segoe UI', system-ui, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      overflow: hidden;
    }
    h1 {
      font-size: 1.5rem;
      margin-bottom: 8px;
      letter-spacing: 1px;
      color: #f538f8;
    }
    .hud {
      display: flex;
      gap: 24px;
      margin-bottom: 12px;
      font-size: 1rem;
      font-weight: bold;
    }
    .hud span { color: #facc15; }
    canvas {
      background: #1e293b;
      border: 3px solid #38bdf8;
      border-radius: 8px;
      box-shadow: 0 0 25px rgba(56, 189, 248, 0.25);
      cursor: none;
      max-width: 95vw;
    }
    .controls {
      margin-top: 12px;
      font-size: 0.9rem;
      color: #94a3b8;
    }
    button {
      margin-top: 10px;
      padding: 8px 20px;
      background: #38bdf8;
      color: #0f172a;
      border: none;
      border-radius: 6px;
      font-weight: bold;
      cursor: pointer;
      display: none;
    }
    button:hover { background: #7dd3fc; }
  </style>
</head>
<body>

  <h1>DISTRUTTORE DI PIXEL</h1>
  <div class="hud">
    <div>Punteggio: <span id="score">0</span></div>
        <div>Livello: <span id="level">1</span></div>
    <div>Vite: <span id="lives">3</span></div>
  </div>

  <canvas id="game" width="560" height="440"></canvas>
  <div class="controls">Muovi il mouse (o le frecce) per controllare la barra • Clicca per far partire la pallina</div>
  <button id="restartBtn">Gioca di nuovo</button>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');
    const scoreEl = document.getElementById('score');
    const levelEl = document.getElementById('level');
    const livesEl = document.getElementById('lives');
    const restartBtn = document.getElementById('restartBtn');

    // Stato del gioco
    let score = 0;
    let level = 1;
    let livels = 3 ;
    let gameOver = false;
    let ballAttached = true;

    // Barra (paddle)
    const paddle = {
      w: 96,
      h: 14,
      x: canvas.width / 2 - 48,
      y: canvas.height - 28,
      speed: 7
    };

    // Pallina
    const ball = {
      r: 7,
      x: canvas.width / 2,
      y: paddle.y - 7,
      dx: 4,
      dy: -4
    };

    // Tasti
    let rightPressed = false;
    let leftPressed = false;

    // Particelle esplosione pixel
    let particles = [];

    // Forme in pixel per i livelli (1 = pixel attivo, 0 = vuoto)
    const levels = [
      // Livello 1: Cuore
      {
        color: '#f43f5e',
        grid: [
          "011000110",
          "111101111",
          "111111111",
          "011111110",
          "001111100",
          "000111000",
          "000010000",
        ]
      },
      // Livello 2: Smile
      {
        color: '#facc15',
        grid: [
          "001111100",
          "011111110",
          "110111011",
          "111111111",
          "110111011",
          "011000110",
          "001111100"
        ]
      },
      // Livello 3: Invasore spaziale
      {
        color: '#22c55e',
        grid: [
          "001000100",
          "000101000",
          "001111100",
          "011010110",
          "111111111",
          "101111101",
          "101000101"
        ]
      }
    ];

    let pixels = [];
    const pixelSize = 28;
    const pixelGap = 4;
    
    function loadLevel(lvl) {
      pixels = [];
       const data = levels[(lvl - 1) % levels.length];
      const rows = data.grid.length;
      const cols = data.grid[0].length;
      const totalW = cols * (pixelSize + pixelGap) - pixelGap;
      const startX = (canvas.width - totalW) / 2;
      const startY = 48;

       for (let r = 0; r < rows; r++) {
        for (let c = 0; c < cols; c++) {
          if (data.grid[r][c] === '1') {
            pixels.push({
              x: startX + c * (pixelSize + pixelGap),
              y: startY + r * (pixelSize + pixelGap),
              size: pixelSize,
              color: data.color,
              alive: true
            });
          }
        }
      }
      resetBall();
    }

    function resetBall() {
      ballAttached = true;
      ball.x = paddle.x + paddle.w / 2;
      ball.y = paddle.y - ball.r;
      const speed = 4 + (level - 1) * 0.6;
      ball.dx = (Math.random() > 0.5 ? 1 : -1) * speed;
      ball.dy = -speed;
    }

    function spawnExplosion(x, y, color) {
      for (let i = 0; i < 10; i++) {
        particles.push({
          x: x + pixelSize / 2,
          y: y + pixelSize / 2,
          dx: (Math.random() - 0.5) * 6,
          dy: (Math.random() - 0.5) * 6,
          size: Math.random() * 6 + 3,
          color: color,
          life: 1
        });
      }
    }

    function drawPaddle() {
      ctx.fillStyle = '#38bdf8';
      ctx.fillRect(paddle.x, paddle.y, paddle.w, paddle.h);
    }

    function drawBall() {
      ctx.beginPath();
      ctx.arc(ball.x, ball.y, ball.r, 0, Math.PI * 2);
      ctx.fillStyle = '#f8fafc';
      ctx.fill();
      ctx.closePath();
    }
    
    function drawPixels()  {
      for (let i = particles.length - 1; i >= 0; i--) {
        const pt = particles[i];
        pt.x += pt.dx;
        pt.y += pt.dy;
        pt.life -= 0.04;
        if (pt.life <= 0) {
          particles.splice(i, 1);
          continue;
        }
        ctx.globalAlpha = pt.life;
        ctx.fillStyle = pt.color;
        ctx.fillRect(pt.x, pt.y, pt.size, pt.size);
        ctx.globalAlpha = 1;
      }
    }

    function update() {
      // Movimento tastiera
      if (rightPressed && paddle.x < canvas.width - paddle.w) paddle.x += paddle.speed;
      if (leftPressed && paddle.x > 0) paddle.x -= paddle.speed;

      if (ballAttached) {
        ball.x = paddle.x + paddle.w / 2;
        ball.y = paddle.y - ball.r;
        return;
      }

      ball.x += ball.dx;
      ball.y += ball.dy;
      // Rimbalzo sui bordi 
      if (ball.x + ball.r > canvas.width || ball.x - ball.r < 0) ball.dx *= -1;
      if (ball.y - ball.r < 0) ball.dy *= -1;

      // Rimbalzo sulla barra
      if (
        ball.y + ball.r >= paddle.y &&
        ball.y - ball.r <= paddle.y + paddle.h &&
        ball.x >= paddle.x &&
        ball.x <= paddle.x + paddle.w
      ) {
         const hitPos = (ball.x - (paddle.x + paddle.w / 2)) / (paddle.w / 2);
        const speed = Math.hypot(ball.dx, ball.dy);
        ball.dx = hitPos * speed * 0.85;
        ball.dy = -Math.sqrt(Math.max(1, speed * speed - ball.dx * ball.dx));
      }

      // Caduta iin basso
      if (ball.y - ball.r > canvas.height) {
        livels--;
        livesEl.textContent = livels;
        if (livels <= 0) {
          gameOver = true;
          restartBtn.style.display = 'block';
        } else {
          resetBall();
        }
      }
      
      // Collisione con i pixel
      let remaningPixels = 0;
      for (const p of pixels) {
        if (!p.alive) continue;
        remaningPixels++;
        if (
          ball.x + ball.r > p.x &&
          ball.x - ball.r < p.x + p.size &&
          ball.y + ball.r > p.y &&
          ball.y - ball.r < p.y + p.size
        ) {
          p.alive = false;
          remaining--;
          ball.dy *= -1;
          score += 10;
          scoreEl.textContent = score;
          spawnExplosion(p.x, p.y, p.color);
          break;
        }
      }

      // Prossimo livello
      if (remaining === 0) {
        level++;
        levelEl.textContent = level;
        loadLevel(level);
      }
    }

    function draw() {
      ctx.clearReact(0, 0, canvas.width, canvas.height);
      drawpixels();
      drawPaddle();
      drawBall();
      drawParticles();

      if (gameOver) {
        ctx.fillStyle = 'rgba(15, 23, 42, 0.75)';
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        ctx.fillStyle = '#f8fafc';
        ctx.font = 'bold 32px sans-serif';
        ctx.textAlign = 'center';
        ctx.fillText('GAME OVER', canvas.width / 2, canvas.height / 2);
      }
    }

    function loop() {
      if (!gameOver) update();
      draw();
      requestAnimationFrame(loop);
    }

    // Eventi mouse
    canvas .addEventListener('mousemove', (e) => {
      const rect = canvas.getBoundingClientRect();
      const mouseX = e.clientX - rect.left;
      paddle.x = Math.min(Math.max(mouseX - paddle.w / 2, 0), canvas.width - paddle.w);
    });

    // Eventi tastiera
    document.addEventLinstener('keydown', (e) => {
      if (e.key === 'ArrowRight') rightPressed = true;
      if (e.key === 'ArrowLeft') leftPressed = true;
      if (e.key === ' ' && ballAttached) ballAttached = false;
    });
    document.addEventLinstener('keyup', (e) => {
      if (e.key === 'ArrowRight' || e.key === 'Right') rightPressed = false;
      if (e.key === 'ArrowLeft' || e.key === 'Left') leftPressed
    });
    restartBtn.addEventLinstener('click', () => {
      score = 0;
      level = 1;
      livels = 3;
      gameOver = false;
      restartBtn.style.display = 'none';
      scoreEl.textContent = score;
      levelEl.textContent = level;
      livesEl.textContent = livels;
      loadLevel(level);
    });

    loadLevel(level);
    loop();
  </script>
</body>
</html>
