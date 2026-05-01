<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Te Amo Maria</title>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300;1,400&family=Great+Vibes&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    html, body {
      width: 100%;
      height: 100%;
      overflow: hidden;
    }

    body {
      position: relative;
      display: flex;
      align-items: center;
      justify-content: center;
      background: #0a0510;
    }

    .bg {
      position: fixed;
      inset: 0;
      background-image: url('https://i.imgur.com/placeholder.jpg');
      background-size: cover;
      background-position: center bottom;
      filter: brightness(0.72) saturate(1.1);
      z-index: 0;
    }

    /* Use the uploaded image as background via inline style below */

    .overlay {
      position: fixed;
      inset: 0;
      background: linear-gradient(
        to top,
        rgba(10, 5, 20, 0.65) 0%,
        rgba(10, 5, 20, 0.15) 40%,
        rgba(10, 5, 20, 0.05) 70%,
        rgba(10, 5, 20, 0.3) 100%
      );
      z-index: 1;
    }

    .center {
      position: relative;
      z-index: 2;
      text-align: center;
      display: flex;
      flex-direction: column;
      align-items: center;
      gap: 12px;
      animation: fadeIn 2.4s ease forwards;
    }

    @keyframes fadeIn {
      from { opacity: 0; transform: translateY(18px); }
      to   { opacity: 1; transform: translateY(0); }
    }

    .eyebrow {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-weight: 300;
      font-size: clamp(0.85rem, 2vw, 1.05rem);
      letter-spacing: 0.35em;
      color: rgba(255, 210, 140, 0.75);
      text-transform: uppercase;
      opacity: 0;
      animation: fadeIn 2s ease 0.4s forwards;
    }

    .main-text {
      font-family: 'Great Vibes', cursive;
      font-size: clamp(4rem, 13vw, 9rem);
      line-height: 1.05;
      color: #fff;
      text-shadow:
        0 0 60px rgba(255, 160, 60, 0.55),
        0 0 120px rgba(255, 100, 30, 0.25),
        0 2px 8px rgba(0,0,0,0.6);
      opacity: 0;
      animation: fadeIn 2.2s ease 0.9s forwards;
    }

    .divider {
      width: 80px;
      height: 1px;
      background: linear-gradient(90deg, transparent, rgba(255, 200, 120, 0.7), transparent);
      margin: 4px 0;
      opacity: 0;
      animation: fadeIn 2s ease 1.6s forwards;
    }

    .sub {
      font-family: 'Cormorant Garamond', serif;
      font-style: italic;
      font-weight: 300;
      font-size: clamp(0.9rem, 2.2vw, 1.2rem);
      letter-spacing: 0.18em;
      color: rgba(255, 220, 160, 0.65);
      opacity: 0;
      animation: fadeIn 2s ease 2s forwards;
    }

    /* floating hearts */
    .hearts {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 2;
      overflow: hidden;
    }

    .heart {
      position: absolute;
      bottom: -40px;
      font-size: 1rem;
      opacity: 0;
      animation: floatHeart linear infinite;
    }

    @keyframes floatHeart {
      0%   { transform: translateY(0) scale(1);   opacity: 0; }
      10%  { opacity: 0.55; }
      80%  { opacity: 0.3; }
      100% { transform: translateY(-110vh) scale(0.6); opacity: 0; }
    }
  </style>
</head>
<body>

  <!-- Background image injected via JS so it uses the local uploaded path -->
  <div class="bg" id="bg"></div>
  <div class="overlay"></div>

  <div class="hearts" id="hearts"></div>

  <div class="center">
    <span class="eyebrow">para sempre</span>
    <h1 class="main-text">Te Amo Maria</h1>
    <div class="divider"></div>
    <span class="sub">agora &amp; sempre ✦</span>
  </div>

  <script>
    // Spawn floating hearts
    const heartsContainer = document.getElementById('hearts');
    const symbols = ['♥', '❤', '♡'];
    function spawnHeart() {
      const el = document.createElement('span');
      el.className = 'heart';
      el.textContent = symbols[Math.floor(Math.random() * symbols.length)];
      el.style.left = Math.random() * 100 + 'vw';
      el.style.fontSize = (0.6 + Math.random() * 1.2) + 'rem';
      const dur = 7 + Math.random() * 10;
      el.style.animationDuration = dur + 's';
      el.style.animationDelay = (Math.random() * 5) + 's';
      el.style.color = `hsl(${20 + Math.random()*30}, 90%, ${70 + Math.random()*20}%)`;
      heartsContainer.appendChild(el);
      setTimeout(() => el.remove(), (dur + 5) * 1000);
    }
    for (let i = 0; i < 18; i++) spawnHeart();
    setInterval(spawnHeart, 1800);
  </script>
</body>
</html>
