# Flowers-for-mamies-
⁺‧₊˚ ཐི⋆ִ໋❀ 春陰' ⋆ཋྀ ˚₊‧⁺ 

<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Skeleton Animation</title>

<style>
  * { margin: 0; padding: 0; }
  body {
    background: #050505;
    overflow: hidden;
  }
  canvas {
    display: block;
    width: 100vw;
    height: 100vh;
  }
</style>
</head>

<body>
<canvas id="canvas"></canvas>

<script>
const canvas = document.getElementById("canvas");
const ctx = canvas.getContext("2d");

let width, height;

function resize() {
  width = canvas.width = window.innerWidth;
  height = canvas.height = window.innerHeight;
}
window.addEventListener("resize", resize);
resize();

// Position du curseur
let mouse = {
  x: width / 2,
  y: height / 2
};

window.addEventListener("pointermove", e => {
  mouse.x = e.clientX;
  mouse.y = e.clientY;
});

// Création des segments
const nodes = [];

for (let i = 0; i < 35; i++) {
  nodes.push({
    x: mouse.x,
    y: mouse.y + i * 10,
    size: 9
  });
}

// Animation
function animate() {
  ctx.fillStyle = "#050505";
  ctx.fillRect(0, 0, width, height);

  // Le premier segment suit la souris
  nodes[0].x += (mouse.x - nodes[0].x) * 0.2;
  nodes[0].y += (mouse.y - nodes[0].y) * 0.2;

  // Les autres suivent le précédent
  for (let i = 1; i < nodes.length; i++) {
    const a = nodes[i - 1];
    const b = nodes[i];

    const angle = Math.atan2(b.y - a.y, b.x - a.x);
    const distance = 11;

    b.x = a.x + Math.cos(angle) * distance;
    b.y = a.y + Math.sin(angle) * distance;
  }

  // Dessin des os
  ctx.strokeStyle = "#dedede";
  ctx.fillStyle = "#dedede";
  ctx.lineWidth = 1.5;

  for (let i = 1; i < nodes.length; i++) {
    const a = nodes[i - 1];
    const b = nodes[i];

    // Colonne vertébrale
    ctx.beginPath();
    ctx.moveTo(a.x, a.y);
    ctx.lineTo(b.x, b.y);
    ctx.stroke();

    // Vertèbres
    ctx.beginPath();
    ctx.arc(b.x, b.y, 3, 0, Math.PI * 2);
    ctx.fill();

    // Côtes
    if (i % 2 === 0 && i < 25) {
      const angle = Math.atan2(b.y - a.y, b.x - a.x);
      const side = angle + Math.PI / 2;
      const length = 18;

      ctx.beginPath();
      ctx.moveTo(b.x, b.y);
      ctx.quadraticCurveTo(
        b.x + Math.cos(side) * 10,
        b.y + Math.sin(side) * 10,
        b.x + Math.cos(side) * length,
        b.y + Math.sin(side) * length
      );
      ctx.stroke();
    }
  }

  requestAnimationFrame(animate);
}

animate();
</script>
</body>
</html>
