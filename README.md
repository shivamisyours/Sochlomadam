<!DOCTYPE html><html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Will You Be My Valentine?</title>
  <style>
    body {
      margin: 0;
      height: 100vh;
      display: flex;
      justify-content: center;
      align-items: center;
      background: linear-gradient(135deg, #ff9a9e, #fad0c4);
      font-family: 'Segoe UI', sans-serif;
      text-align: center;
      color: #fff;
    }
    .card {
      backdrop-filter: blur(6px);
      animation: glow 2.5s infinite alternate;background: rgba(255, 255, 255, 0.15);
  padding: 40px 30px;
  border-radius: 20px;
  box-shadow: 0 10px 30px rgba(0,0,0,0.2);
  max-width: 400px;
  width: 90%;
}
h1 {
  font-size: 2rem;
  margin-bottom: 10px;
}
p {
  font-size: 1.1rem;
  margin-bottom: 25px;
}
.buttons {
  display: flex;
  gap: 15px;
  justify-content: center;
  flex-wrap: wrap;
}
button {
  border: none;
  padding: 12px 20px;
  font-size: 1rem;
  border-radius: 30px;
  cursor: pointer;
  transition: transform 0.2s, box-shadow 0.2s;
}
button:hover {
  transform: scale(1.05);
  box-shadow: 0 6px 15px rgba(0,0,0,0.25);
}
.yes {
  background: #ff4d6d;
  color: #fff;
}
.hell-yes {
  background: #c9184a;
  color: #fff;
}
.love {
  display: none;
  font-size: 2rem;
  font-weight: bold;
  animation: pop 0.6s ease-out forwards;
}
@keyframes glow {
  from { box-shadow: 0 0 15px rgba(255,77,109,0.6); }
  to { box-shadow: 0 0 35px rgba(255,24,95,0.9); }
}
@keyframes pop {
  0% { transform: scale(0.5); opacity: 0; }
  100% { transform: scale(1); opacity: 1; }
}
.heart {
  position: fixed;
  bottom: -20px;
  font-size: 20px;
  animation: floatUp linear forwards;
  opacity: 0.8;
}
@keyframes floatUp {
  from {
    transform: translateY(0) scale(1);
    opacity: 1;
  }
  to {
    transform: translateY(-110vh) scale(1.5);
    opacity: 0;
  }
}
 
  </style>
</head>
<body>
  <audio id="bgMusic" loop>
    <source src="https://cdn.pixabay.com/download/audio/2022/02/23/audio_6c2d7f2e45.mp3" type="audio/mpeg">
  </audio>
  <div class="card">
    <div id="question">
      <h1>Hey Nitu ❤️</h1>
      <p>Will you be my Valentine?</p>
      <div class="buttons">
        <button class="yes" onclick="accept()">Yes</button>
        <button class="hell-yes" onclick="accept()">Hell Yes 😍</button>
      </div>
    </div>
    <div id="love" class="love">💖 Shivam loves Nitu 💖</div>
  </div>  <script>
    function accept() {
      document.getElementById('question').style.display = 'none';
      document.getElementById('love').style.display = 'block';
      document.getElementById('love').innerHTML = "💖 I knew you'd say yes 😌💖<br><br>Shivam loves Nitu 💕";
      startCelebration();
      document.getElementById('bgMusic').play();
    }
 
    function startCelebration() {
      for (let i = 0; i < 20; i++) {
        setTimeout(createHeart, i * 150);
      }
    }
  </script>  <script>
    function createHeart() {
      const heart = document.createElement('div');
      heart.className = 'heart';
      heart.innerText = '❤️';
      heart.style.left = Math.random() * 100 + 'vw';
      heart.style.animationDuration = (3 + Math.random() * 3) + 's';
      document.body.appendChild(heart);
      setTimeout(() => heart.remove(), 6000);
    }
    setInterval(createHeart, 400);
  </script></body>
</html>
