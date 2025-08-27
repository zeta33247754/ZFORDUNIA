<!DOCTYPE html>
<html lang="id">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Pesan Spesial</title>
  <style>
    /* === CSS aslimu (chat bubble, love bubble, glitter, heart, fireworks) tetap sama === */
    @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
    body {
      margin: 0;
      height: 100vh;
      background: url("https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEhSR9dKPNxYrNutUkmPov2ciuyLOP5DqSC9c3YyDNsNcy0cTnhPm7VgKYVt7QZwNFB6wrVfn734IhVZOv7V3VGNfwN96oSHOTgxkRx7d7UOvJpzCRq5qQ5RemwugsITC7snI3PxH1MYh8IJOelDvWebLBTO3TMEQKI6xfBJ4g9ob2BXzjuUBWQsTPsI_25B/s600/pngtree-a-wooden-bench-among-a-garden-of-blooming-flowers-on-madeira-image_15681398.jpg")
        no-repeat center center fixed;
      background-size: cover;
      display: flex;
      justify-content: center;
      align-items: center;
      overflow: hidden;
      font-family: 'Poppins', sans-serif;
    }
    /* ... semua CSS aslimu tetap ... */
  </style>
</head>
<body>
  <div class="chat-container" id="chatBox">
    <div class="messages">
      <div class="message" id="messageBox"></div>
    </div>
    <button class="btn" id="nextBtn">
      <div class="btn-overlay"></div>
      <span class="btn-text">NEXT</span>
    </button>
  </div>

  <canvas id="fireworks"></canvas>

  <!-- Musik sesuai file MP3 kamu -->
  <audio id="bgMusic" src="Virgoun - Orang Yang Sama (Official MV) The ....mp3" preload="auto" loop></audio>

  <script>
    const messages = [
      "Hai pendekkkkk 💕",
      "keknyaaa kemarin kamuu capek bangettt yaa 😔",
      "Tapi aku percaya kamu kuat 💪",
      "Jangan pernah nyerah yaaaaa 🫶",
      "Letsgo Zahra, keep strong 🤗",
      "Tunjukin ke semua orang kamu ituu kuatt, power puff girl 😘",
      "Dan, yaps, im always Support You 🥳",
      "Aku ada disini, aku selalu disiniiii",
      "Aku bakal selalu support kamu ❤️",
      "Letsgo main lagii, mabar, ngetroll lagii, 😘",
      "Tapii gabolee make irithel, Raul kematiann 😊"
    ];

    let index = 0;
    let isDisabled = false;
    const messageBox = document.getElementById("messageBox");
    const chatBox = document.getElementById("chatBox");
    const nextBtn = document.getElementById("nextBtn");

    // === Musik ===
    const bgMusic = document.getElementById("bgMusic");
    let musicStarted = false;

    function showNext() {
      // mulai musik di klik pertama
      if (!musicStarted) {
        bgMusic.play().catch(err => console.log("Autoplay dicegah browser:", err));
        musicStarted = true;
      }

      if (isDisabled) return;
      
      if (index < messages.length) {
        // hapus dekorasi lama
        const oldBubbles = messageBox.querySelectorAll('.love-bubble-top-right, .love-bubble-bottom-left');
        oldBubbles.forEach(bubble => bubble.remove());
        const oldGlitters = document.querySelectorAll('.glitter');
        oldGlitters.forEach(glitter => glitter.remove());
        
        messageBox.textContent = messages[index];
        
        // tambahkan bubble love
        const topRightBubble = document.createElement('span');
        topRightBubble.className = 'love-bubble-top-right';
        topRightBubble.textContent = '💖';
        messageBox.appendChild(topRightBubble);
        
        const bottomLeftBubble = document.createElement('span');
        bottomLeftBubble.className = 'love-bubble-bottom-left';
        bottomLeftBubble.textContent = '💕';
        messageBox.appendChild(bottomLeftBubble);
        
        // glitter
        for (let i = 0; i < 8; i++) {
          const glitter = document.createElement('div');
          glitter.className = 'glitter';
          glitter.style.left = (Math.random() * 100) + '%';
          glitter.style.top = (Math.random() * 100) + '%';
          glitter.style.animationDelay = (Math.random() * 2) + 's';
          messageBox.appendChild(glitter);
        }
        
        index++;
        
        // disable tombol sementara
        isDisabled = true;
        nextBtn.classList.add('disabled');
        nextBtn.querySelector('.btn-text').textContent = 'Tunggu...';
        
        setTimeout(() => {
          isDisabled = false;
          nextBtn.classList.remove('disabled');
          nextBtn.querySelector('.btn-text').textContent = 'NEXT';
        }, 3000);
        
      } else {
        chatBox.style.opacity = '0';
        chatBox.style.transform = 'scale(0.8)';
        
        setTimeout(() => {
          chatBox.remove();
          showPerfectHeart();
          startFireworks();
        }, 500);
      }
    }

    function showPerfectHeart() {
      const heartContainer = document.createElement("div");
      heartContainer.className = "heart-container";
      const heart = document.createElement("div");
      heart.className = "love-heart";
      const heartBase = document.createElement("div");
      heartBase.className = "heart-base";
      heart.appendChild(heartBase);
      for (let i = 0; i < 25; i++) {
        const sparkle = document.createElement("div");
        sparkle.className = "sparkle";
        sparkle.style.left = (Math.random() * 500 - 100) + "px";
        sparkle.style.top = (Math.random() * 400 - 100) + "px";
        sparkle.style.animationDelay = Math.random() * 3 + "s";
        heartContainer.appendChild(sparkle);
      }
      const loveText = document.createElement("div");
      loveText.className = "love-text";
      loveText.textContent = "💕 LOVE 💕";
      heartContainer.appendChild(heart);
      heartContainer.appendChild(loveText);
      document.body.appendChild(heartContainer);
    }

    nextBtn.addEventListener("click", showNext);
    showNext();

    // === Fireworks ===
    function startFireworks() {
      const canvas = document.getElementById("fireworks");
      const ctx = canvas.getContext("2d");
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      const fireworks = [];
      class Firework {
        constructor(x, y, color) {
          this.x = x; this.y = y; this.color = color; this.particles = [];
          for (let i = 0; i < 60; i++) {
            const angle = (Math.PI * 2 * i) / 60;
            const speed = Math.random() * 6 + 3;
            this.particles.push({x: this.x, y: this.y, dx: Math.cos(angle) * speed, dy: Math.sin(angle) * speed, life: 120, maxLife: 120});
          }
        }
        update() {
          this.particles.forEach(p => {p.x += p.dx; p.y += p.dy; p.dy += 0.03; p.dx *= 0.99; p.life -= 1;});
          this.particles = this.particles.filter(p => p.life > 0);
        }
        draw() {
          this.particles.forEach(p => {
            if (p.life > 0) {
              const alpha = p.life / p.maxLife;
              ctx.save(); ctx.globalAlpha = alpha;
              ctx.beginPath(); ctx.arc(p.x, p.y, 3, 0, Math.PI * 2);
              ctx.fillStyle = this.color; ctx.fill();
              ctx.restore();
            }
          });
        }
      }
      function animate() {
        ctx.fillStyle = "rgba(0,0,0,0.1)";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
        fireworks.forEach((fw, i) => {fw.update(); fw.draw(); if (fw.particles.length === 0) fireworks.splice(i, 1);});
        requestAnimationFrame(animate);
      }
      setInterval(() => {
        const x = Math.random() * canvas.width;
        const y = Math.random() * canvas.height * 0.6;
        const colors = ["#ff1744", "#e91e63", "#ff6b9d", "#ff758c", "#ff7eb3"];
        const color = colors[Math.floor(Math.random() * colors.length)];
        fireworks.push(new Firework(x, y, color));
      }, 600);
      animate();
    }
  </script>
</body>
</html>
