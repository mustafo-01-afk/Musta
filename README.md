<!DOCTYPE html>
<html lang="ky">
<head>
  <meta charset="UTF-8" />
  <title>Чыныгы жашоодогудай арена оюну</title>
  <style>
    body {
      margin: 0;
      background: #0f172a;
      color: #f8fafc;
      font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      height: 100vh;
      overflow: hidden;
    }
    .ui {
      display: flex;
      gap: 24px;
      margin-bottom: 12px;
      font-size: 16px;
      font-weight: 600;
      background: #1e293b;
      padding: 10px 24px;
      border-radius: 12px;
      border: 1px solid #334155;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.3);
    }
    .stat span { color: #38bdf8; }
    .hp span { color: #4ade80; }
    canvas {
      border-radius: 12px;
      border: 2px solid #334155;
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.6);
      background: #1e293b;
    }
    .hint {
      margin-top: 10px;
      font-size: 13px;
      color: #94a3b8;
    }
  </style>
</head>
<body>
  <div class="ui">
    <div class="stat">Упай: <span id="score">0</span></div>
    <div class="hp">Ден соолук: <span id="hp">100</span>%</div>
    <div class="stat">Зона: <span id="zone">100</span>%</div>
  </div>
  <canvas id="game" width="700" height="450"></canvas>
  <div class="hint">WASD же Жебелер менен кыймылдаңыз | Кайра баштоо: 'R'</div>

  <script>
    const canvas = document.getElementById("game");
    const ctx = canvas.getContext("2d");
    const scoreEl = document.getElementById("score");
    const hpEl = document.getElementById("hp");
    const zoneEl = document.getElementById("zone");

    // Оюнчу (инерция жана сүрүлүү физикасы менен)
    const player = {
      x: 350, y: 225,
      vx: 0, vy: 0,
      radius: 14,
      accel: 0.55,
      friction: 0.88,
      hp: 100,
      maxHp: 100,
      hitCooldown: 0
    };

    const keys = {};
    let score = 0;
    let gameOver = false;

    // Коопсуз зона (акырындап кичирейет)
    const safeZone = {
      x: 350, y: 225,
      radius: 420,
      minRadius: 110,
      shrinkSpeed: 0.08
    };

    // Бөлүкчөлөр (эффекттер үчүн)
    let particles = [];

    // Тоскоолдуктар (ар кандай көлөмдө жана ылдамдыкта)
    let obstacles = [];
    function spawnObstacle() {
      const side = Math.floor(Math.random() * 4);
      let x, y;
      if (side === 0) { x = 30; y = Math.random() * canvas.height; }
      else if (side === 1) { x = canvas.width - 30; y = Math.random() * canvas.height; }
      else if (side === 2) { x = Math.random() * canvas.width; y = 30; }
      else { x = Math.random() * canvas.width; y = canvas.height - 30; }

      obstacles.push({
        x, y,
        vx: (Math.random() - 0.5) * 4.5,
        vy: (Math.random() - 0.5) * 4.5,
        radius: Math.random() * 8 + 14
      });
    }

    for (let i = 0; i < 4; i++) spawnObstacle();

    // Тыйын/энергия бонусу
    let coin = { x: 200, y: 150, radius: 10, pulse: 0 };

    function createParticles(x, y, color, count) {
      for (let i = 0; i < count; i++) {
        particles.push({
          x, y,
          vx: (Math.random() - 0.5) * 6,
          vy: (Math.random() - 0.5) * 6,
          life: 1,
          color
        });
      }
    }

    function moveCoin() {
      const angle = Math.random() * Math.PI * 2;
      const dist = Math.random() * (Math.max(safeZone.radius - 30, 40));
      coin.x = safeZone.x + Math.cos(angle) * dist;
      coin.y = safeZone.y + Math.sin(angle) * dist;
    }

    window.addEventListener("keydown", (e) => {
      keys[e.key.toLowerCase()] = true;
      if (gameOver && e.key.toLowerCase() === "r") restartGame();
    });
    window.addEventListener("keyup", (e) => keys[e.key.toLowerCase()] = false);

    function restartGame() {
      player.x = 350; player.y = 225;
      player.vx = 0; player.vy = 0;
      player.hp = 100; player.hitCooldown = 0;
      safeZone.radius = 420;
      score = 0;
      obstacles = [];
      for (let i = 0; i < 4; i++) spawnObstacle();
      particles = [];
      moveCoin();
      gameOver = false;
      loop();
    }

    function update() {
      // Оюнчунун кыймылы (инерция менен)
      if (keys["w"] || keys["arrowup"]) player.vy -= player.accel;
      if (keys["s"] || keys["arrowdown"]) player.vy += player.accel;
      if (keys["a"] || keys["arrowleft"]) player.vx -= player.accel;
      if (keys["d"] || keys["arrowright"]) player.vx += player.accel;

      player.vx *= player.friction;
      player.vy *= player.friction;
      player.x += player.vx;
      player.y += player.vy;

      // Чек арадан чыгып кетпөө
      if (player.x < player.radius) { player.
