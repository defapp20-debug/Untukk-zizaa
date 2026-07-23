# Untukk-zizaa
Hehehhe
<!DOCTYPE html>  <html lang="id">  
<head>  
  <meta charset="UTF-8">  
  <meta name="viewport" content="width=device-width, initial-scale=1.0">  
  <title>Buat Zizaa 💐</title>  
  <style>  
    body {  
      margin: 0;  
      height: 100vh;  
      background: radial-gradient(circle at center, #e0b0ff, #d8a8ff, #c89cff);  
      display: flex;  
      justify-content: center;  
      align-items: center;  
      overflow: hidden;  
      font-family: system-ui, sans-serif;  
      touch-action: manipulation;  
    }  canvas {  
  filter: drop-shadow(0 25px 40px rgba(0,0,0,0.35));  
}  

.text {  
  position: absolute; bottom: 95px; left: 50%; transform: translateX(-50%);  
  color: white; font-size: 26px; font-weight: 700;  
  text-shadow: 0 4px 15px rgba(0,0,0,0.4);  
  text-align: center; z-index: 10;  
}  

.btn {  
  position: absolute;  
  padding: 14px 34px;  
  border-radius: 50px;  
  font-weight: 700;  
  font-size: 19px;  
  cursor: pointer;  
  z-index: 30;  
  box-shadow: 0 5px 18px rgba(0,0,0,0.25);  
}  

#bloomBtn {  
  bottom: 165px;  
  left: 50%;  
  transform: translateX(-50%);  
  background: rgba(255,255,255,0.4);  
  color: #fff;  
  backdrop-filter: blur(12px);  
}  

#musicBtn {  
  top: 20px;  
  left: 20px;  
  background: #fff;  
  color: #9f7aea;  
}

  </style>  
</head>  
<body>  <canvas id="canvas" width="420" height="420"></canvas>

  <div class="text"> <br> 𝘾𝙖𝙣𝙘𝙞𝙣𝙮𝙤𝙤  
 💕 </div>  
  <div class="btn" id="bloomBtn">Sentuh Aku Sayang 💕</div>  
  <div class="btn" id="musicBtn">Pencet ga sii </div>    <audio id="bgMusic" loop preload="auto">  
    <source src="https://files.catbox.moe/6ori0f.mp3" type="audio/mpeg">  
  </audio>    <script>  
    const canvas = document.getElementById('canvas');  
    const ctx = canvas.getContext('2d');  
    const music = document.getElementById('bgMusic');  
    let hasMusicStarted = false;  
    let bloomProgress = 0;  
    let swayAngle = 0;  
    let ducks = [];  
  
    // ================== PENGATUR GOYANG ==================  
    const SWAY_SPEED = 1500;     // Lebih lambat  
    const SWAY_AMOUNT = 3.6;     // Goyang lebih lebar  
    // ====================================================  
  
    class Duck {  
      constructor() {  
        this.x = Math.random() * canvas.width;  
        this.y = -60;  
        this.speed = Math.random() * 1.5 + 1.9;  
        this.sway = Math.random() * 1.3 - 0.65;  
        this.angle = Math.random() * 360;  
        this.emoji = ['🐥','🦆','🐤'][Math.floor(Math.random()*3)];  
      }  
      update() {  
        this.y += this.speed;  
        this.x += Math.sin(this.y / 48) * this.sway;  
        this.angle += 4;  
      }  
      draw() {  
        ctx.save();  
        ctx.translate(this.x, this.y);  
        ctx.rotate(this.angle * Math.PI / 180);  
        ctx.font = '35px serif';  
        ctx.fillText(this.emoji, -17, 17);  
        ctx.restore();  
      }  
    }  
  
    function drawFlower() {  
      const cx = canvas.width / 2;  
      const cy = canvas.height / 2 - 20;  
  
      ctx.save();  
      ctx.translate(cx, cy);  
      ctx.rotate(swayAngle * Math.PI / 180);  
  
      const outerScale = Math.max(0.1, bloomProgress * 1.1);  
      const middleScale = Math.max(0.1, (bloomProgress - 0.22) * 1.25);  
      const innerScale = Math.max(0.1, (bloomProgress - 0.45) * 1.35);  
  
      // Outer petals  
      for (let i = 0; i < 12; i++) {  
        ctx.save();  
        ctx.rotate(i * 30 * Math.PI / 180);  
        ctx.scale(outerScale, outerScale * 1.08);  
        ctx.beginPath();  
        ctx.ellipse(0, -10, 76, 162, 0, 0, Math.PI * 2);  
        ctx.fillStyle = i % 2 === 0 ? '#e07acc' : '#c26bb3';  
        ctx.globalAlpha = 0.94;  
        ctx.fill();  
        ctx.restore();  
      }  
  
      // Middle petals  
      for (let i = 0; i < 9; i++) {  
        ctx.save();  
        ctx.rotate(i * 40 * Math.PI / 180 + 18);  
        ctx.scale(middleScale, middleScale * 1.05);  
        ctx.beginPath();  
        ctx.ellipse(0, -6, 53, 128, 0, 0, Math.PI * 2);  
        ctx.fillStyle = '#d89ee6';  
        ctx.globalAlpha = 0.96;  
        ctx.fill();  
        ctx.restore();  
      }  
  
      // Inner petals  
      for (let i = 0; i < 6; i++) {  
        ctx.save();  
        ctx.rotate(i * 60 * Math.PI / 180);  
        ctx.scale(innerScale, innerScale);  
        ctx.beginPath();  
        ctx.ellipse(0, 0, 35, 90, 0, 0, Math.PI * 2);  
        ctx.fillStyle = '#f0c4ff';  
        ctx.globalAlpha = 0.93;  
        ctx.fill();  
        ctx.restore();  
      }  
  
      // Center  
      ctx.beginPath();  
      ctx.arc(0, 0, 39, 0, Math.PI * 2);  
      const grad = ctx.createRadialGradient(-6, -8, 12, 6, 6, 46);  
      grad.addColorStop(0, '#fff9d4');  
      grad.addColorStop(1, '#ffbb66');  
      ctx.fillStyle = grad;  
      ctx.fill();  
  
      ctx.restore();  
    }  
  
    function animate() {  
      ctx.clearRect(0, 0, canvas.width, canvas.height);  
      drawFlower();  
  
      for (let i = ducks.length - 1; i >= 0; i--) {  
        ducks[i].update();  
        ducks[i].draw();  
        if (ducks[i].y > canvas.height + 60) ducks.splice(i, 1);  
      }  
  
      if (bloomProgress > 0.75) {  
        swayAngle = Math.sin(Date.now() / SWAY_SPEED) * SWAY_AMOUNT;  
      }  
  
      requestAnimationFrame(animate);  
    }  
  
    function startBloom() {  
      let progress = 0;  
      const interval = setInterval(() => {  
        progress += 0.015;  
        bloomProgress = Math.min(1, progress);  
        if (bloomProgress >= 1) clearInterval(interval);  
      }, 42);  
  
      if (!hasMusicStarted) {  
        music.play().catch(() => {});  
        hasMusicStarted = true;  
      }  
    }  
  
    // Event  
    document.getElementById('bloomBtn').addEventListener('click', startBloom);  
    document.getElementById('bloomBtn').addEventListener('touchstart', (e) => {  
      e.preventDefault();  
      startBloom();  
    });  
  
    document.getElementById('musicBtn').addEventListener('click', () => {  
      if (music.paused) {  
        music.play();  
        document.getElementById('musicBtn').textContent = '⏸ Pause';  
      } else {  
        music.pause();  
        document.getElementById('musicBtn').textContent = '▶ Putar Lagu';  
      }  
    });  
  
    window.onload = () => {  
      animate();  
      for (let i = 0; i < 6; i++) ducks.push(new Duck());  
      setInterval(() => {  
        if (ducks.length < 13) ducks.push(new Duck());  
      }, 280);  
    };  
  </script>  </body>  
</html>
