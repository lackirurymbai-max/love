# love
m....
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<title>For You 🤍</title>
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<script src="https://cdnjs.cloudflare.com/ajax/libs/qrcodejs/1.0.0/qrcode.min.js"></script>
<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  font-family: 'Georgia', serif;
  background: url('https://images.unsplash.com/photo-1526045478516-99145907023c') center/cover fixed no-repeat;
  overflow-x: hidden;
}
.overlay {
  background: rgba(255,255,255,0.9);
  min-height: 100vh;
  padding: 20px;
}
h1 {
  text-align: center;
  font-size: 2.4em;
}
.letter {
  max-width: 720px;
  margin: 20px auto;
  background: white;
  padding: 25px;
  border-radius: 16px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.15);
  line-height: 1.7;
}
.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(140px, 1fr));
  gap: 12px;
  max-width: 720px;
  margin: 30px auto;
}
.gallery img {
  width: 100%;
  border-radius: 14px;
}
.music {
  text-align: center;
  margin: 30px 0;
}
button {
  background: #b30059;
  color: white;
  border: none;
  padding: 12px 20px;
  border-radius: 10px;
  cursor: pointer;
}
.qr {
  text-align: center;
  margin-top: 40px;
}
input {
  padding: 10px;
  width: 85%;
  max-width: 320px;
}
/* Falling petals */
.petal {
  position: fixed;
  top: -10px;
  color: #fff;
  animation: fall linear infinite;
}
@keyframes fall {
  to { transform: translateY(110vh) rotate(360deg); }
}
</style>
</head>
<body>
<div class="overlay">
  <h1>🤍 For You 🤍</h1>

  <div class="letter">
    <h2 id="dayTitle">🤍 A Special Message 🤍</h2>
    <p id="dayMessage">
      Come back each day to unlock a new part of my heart.
    </p>
  </div>

  <div class="letter" id="sections"></div>

  <div class="gallery">
    <img src="https://picsum.photos/400/400?1" />
    <img src="https://picsum.photos/400/400?2" />
    <img src="https://picsum.photos/400/400?3" />
    <img src="https://picsum.photos/400/400?4" />
    <img src="https://picsum.photos/400/400?5" />
    <img src="https://picsum.photos/400/400?6" />
  </div>

  <div class="music">
    <h3>🎵 River Flows in You</h3>
    <button onclick="playMusic()">Tap to Play Music</button>
    <div id="player" style="display:none; margin-top:15px;">
      <iframe width="300" height="170" src="https://www.youtube.com/embed/7maJOI3QMu0?autoplay=1" allow="autoplay; encrypted-media" allowfullscreen></iframe>
    </div>
  </div>

  <div class="qr">
    <h3>📱 Generate QR Code</h3>
    <p>Paste your website link:</p>
    <input id="link" placeholder="https://your-site-link" />
    <br><br>
    <button onclick="makeQR()">Generate QR</button>
    <div id="qrcode" style="margin-top:20px;"></div>
  </div>
</div>

<script>
function playMusic() {
  document.getElementById('player').style.display = 'block';
}
function makeQR() {
  document.getElementById('qrcode').innerHTML = '';
  new QRCode(document.getElementById('qrcode'), {
    text: document.getElementById('link').value,
    width: 180,
    height: 180
  });
}

// Date-based love sections (7–14)
const messages = {
  7: "Day 1 🤍
The first thing I want you to know is how special you are to me.",
  8: "Day 2 🤍
Your smile has the power to turn my worst days into peace.",
  9: "Day 3 🤍
Every memory with you is something I hold close to my heart.",
 10: "Day 4 🤍
You make ordinary moments feel magical.",
 11: "Day 5 🤍
With you, even silence feels comfortable.",
 12: "Day 6 🤍
You are not just someone I love — you are someone I choose.",
 13: "Day 7 🤍
No matter where life goes, my heart always finds you."
};

const today = new Date().getDate();
const container = document.getElementById('sections');

for (let day = 7; day <= 13; day++) {
  const box = document.createElement('div');
  box.className = 'letter';

  if (today >= day) {
    box.innerText = messages[day];
  } else {
    box.innerText = "🔒 This message will unlock on " + day;
  }
  container.appendChild(box);
}

// petals
for (let i = 0; i < 25; i++) {
  let petal = document.createElement('div');
  petal.className = 'petal';
  petal.innerHTML = '❀';
  petal.style.left = Math.random() * 100 + 'vw';
  petal.style.animationDuration = 5 + Math.random() * 5 + 's';
  petal.style.fontSize = 12 + Math.random() * 16 + 'px';
  document.body.appendChild(petal);
}
</script>
</body>
</html>
