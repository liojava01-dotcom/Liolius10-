# Liolius10
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Game Tembak Tembakan</title>
<style>
body {
  margin: 0;
  overflow: hidden;
  font-family: Arial;
  text-align: center;
  background: black;
  color: white;
}

#menu {
  position: absolute;
  width: 100%;
  height: 100%;
  background: black;
  display: flex;
  flex-direction: column;
  justify-content: center;
  align-items: center;
}

button {
  padding: 10px 20px;
  font-size: 18px;
  margin: 10px;
  cursor: pointer;
}

canvas {
  display: none;
  background: #111;
}
</style>
</head>
<body>

<div id="menu">
  <h1>GAME TEMBAK-TEMBAKAN</h1>
  <button onclick="startGame()">PLAY</button>
</div>

<canvas id="gameCanvas" width="400" height="600"></canvas>

<script>
let canvas = document.getElementById("gameCanvas");
let ctx = canvas.getContext("2d");

let player = { x: 180, y: 550, width: 40, height: 40 };
let bullets = [];
let enemies = [];
let score = 0;
let gameOver = false;

function startGame() {
  document.getElementById("menu").style.display = "none";
  canvas.style.display = "block";
  score = 0;
  gameOver = false;
  bullets = [];
  enemies = [];
  gameLoop();
}

function drawPlayer() {
  ctx.fillStyle = "cyan";
  ctx.fillRect(player.x, player.y, player.width, player.height);
}

function drawBullets() {
  ctx.fillStyle = "yellow";
  bullets.forEach((b, i) => {
    b.y -= 7;
    ctx.fillRect(b.x, b.y, 5, 10);
  });
}

function drawEnemies() {
  ctx.fillStyle = "red";
  enemies.forEach((e, i) => {
    e.y += 2;
    ctx.fillRect(e.x, e.y, 40, 40);

    if (e.y > canvas.height) {
      gameOver = true;
    }
  });
}

function spawnEnemy() {
  let x = Math.random() * 360;
  enemies.push({ x: x, y: 0 });
}

function collision() {
  bullets.forEach((b, bi) => {
    enemies.forEach((e, ei) => {
      if (b.x < e.x + 40 &&
          b.x + 5 > e.x &&
          b.y < e.y + 40 &&
          b.y + 10 > e.y) {

        enemies.splice(ei, 1);
        bullets.splice(bi, 1);
        score += 10;
      }
    });
  });
}

function drawScore() {
  ctx.fillStyle = "white";
  ctx.fillText("Score: " + score, 10, 20);
}

function gameLoop() {
  if (gameOver) {
    ctx.fillStyle = "white";
    ctx.fillText("GAME OVER", 150, 300);
    ctx.fillText("Klik untuk ulang", 130, 330);
    canvas.onclick = () => location.reload();
    return;
  }

  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawPlayer();
  drawBullets();
  drawEnemies();
  collision();
  drawScore();

  requestAnimationFrame(gameLoop);
}

setInterval(spawnEnemy, 1500);

document.addEventListener("keydown", (e) => {
  if (e.key === "ArrowLeft" && player.x > 0) {
    player.x -= 20;
  }
  if (e.key === "ArrowRight" && player.x < 360) {
    player.x += 20;
  }
  if (e.key === " ") {
    bullets.push({ x: player.x + 17, y: player.y });
  }
});
</script>

</body>
</html>
