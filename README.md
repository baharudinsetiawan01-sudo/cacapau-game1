<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Cacapau Game</title>
<style>
body {
  margin: 0;
  overflow: hidden;
  background: linear-gradient(#87ceeb, #dff6ff);
  font-family: Arial, sans-serif;
}
#info {
  position: fixed;
  top: 10px;
  left: 10px;
  color: white;
  text-shadow: 1px 1px 2px black;
}
#game {
  position: relative;
  width: 100vw;
  height: 100vh;
}
.platform {
  position: absolute;
  width: 120px;
  height: 30px;
  background: linear-gradient(#2ecc71, #27ae60);
  border-radius: 5px;
}
#player {
  position: absolute;
  width: 40px;
  height: 40px;
  background: pink;
  border-radius: 50%;
  left: 50%;
  transform: translateX(-50%);
}
</style>
</head>
<body>

<div id="info">
  Nama: Cacapau<br>
  Tinggi: <span id="height">0</span> m
</div>

<div id="game">
  <div id="player"></div>
</div>

<script>
const game = document.getElementById("game");
const player = document.getElementById("player");
const heightText = document.getElementById("height");

let y = window.innerHeight - 80;
let velocity = 0;
let gravity = 0.6;
let height = 0;
let platforms = [];

function createPlatform(yPos) {
  const p = document.createElement("div");
  p.className = "platform";
  p.style.left = Math.random() * (window.innerWidth - 120) + "px";
  p.style.top = yPos + "px";
  game.appendChild(p);
  platforms.push(p);
}

for (let i = 0; i < 20; i++) {
  createPlatform(window.innerHeight - i * 120);
}

function resetGame() {
  y = window.innerHeight - 80;
  velocity = 0;
  height = 0;
}

function loop() {
  velocity += gravity;
  y += velocity;

  platforms.forEach(p => {
    const py = p.offsetTop;
    const px = p.offsetLeft;
    if (
      y + 40 > py &&
      y + 40 < py + 20 &&
      player.offsetLeft + 40 > px &&
      player.offsetLeft < px + 120 &&
      velocity > 0
    ) {
      velocity = -15;
    }
  });

  if (y < window.innerHeight / 2) {
    const diff = window.innerHeight / 2 - y;
    y = window.innerHeight / 2;
    height += Math.floor(diff / 10);
    heightText.textContent = height;

    platforms.forEach(p => {
      p.style.top = p.offsetTop + diff + "px";
      if (p.offsetTop > window.innerHeight) {
        p.remove();
        platforms.splice(platforms.indexOf(p), 1);
        createPlatform(-30);
      }
    });
  }

  if (y > window.innerHeight) {
    resetGame();
  }

  player.style.top = y + "px";
  requestAnimationFrame(loop);
}

loop();
</script>

</body>
</html>
