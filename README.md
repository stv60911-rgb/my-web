<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
</head>
<body>
    <!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Happy Birthday — A Simple Animated Wish</title>

  <!-- Google font (nice & clean) -->
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;600;800&display=swap" rel="stylesheet">

  <style>
    :root{
      --bg1: #fff7ed;
      --bg2: #fff1ff;
      --accent: #ff6b6b;
      --accent2: #7c3aed;
      --soft: rgba(255,255,255,0.6);
      --card: rgba(255,255,255,0.85);
    }

    *{box-sizing:border-box}
    html,body{height:100%}
    body{
      margin:0;
      font-family: "Inter", system-ui, -apple-system, "Segoe UI", Roboto, "Helvetica Neue", Arial;
      background: radial-gradient(1200px 600px at 10% 10%, var(--bg1), transparent),
                  radial-gradient(900px 500px at 90% 90%, var(--bg2), transparent),
                  linear-gradient(180deg, #fefefe 0%, #fbfbff 100%);
      display:flex;
      align-items:center;
      justify-content:center;
      padding:32px;
      -webkit-font-smoothing:antialiased;
      -moz-osx-font-smoothing:grayscale;
    }

    .card{
      width:100%;
      max-width:820px;
      border-radius:20px;
      padding:36px;
      background:var(--card);
      box-shadow: 0 10px 30px rgba(20,20,40,0.07);
      display:grid;
      grid-template-columns: 1fr 320px;
      gap:28px;
      align-items:center;
      overflow:hidden;
      position:relative;
    }

    /* Left content */
    .left h1{
      margin:0 0 8px 0;
      font-size:40px;
      letter-spacing:-0.02em;
      background: linear-gradient(90deg,var(--accent),var(--accent2));
      -webkit-background-clip:text;
      background-clip:text;
      color:transparent;
      font-weight:800;
      transform-origin:center;
      animation: popIn 700ms cubic-bezier(.2,.9,.3,1) both;
    }

    @keyframes popIn{
      from{transform: translateY(12px) scale(.97); opacity:0}
      to{transform: translateY(0) scale(1); opacity:1}
    }

    .left p{
      margin:0 0 20px 0;
      color:#2b2b2b;
      opacity:.85;
      font-size:16px;
      line-height:1.45;
    }

    .wish{
      margin-top:8px;
      padding:18px;
      border-radius:14px;
      background: linear-gradient(180deg, rgba(255,255,255,0.9), rgba(255,255,255,0.75));
      box-shadow: 0 6px 18px rgba(30,30,60,0.04);
      transform-origin:center;
    }

    .wish .text{
      font-size:22px;
      font-weight:600;
      color:#222;
      margin-bottom:6px;
    }
    .wish .sub{
      font-size:14px;
      opacity:.7;
    }

    /* Button */
    .actions{display:flex; gap:12px; margin-top:18px}
    .btn{
      appearance:none;
      border:0;
      border-radius:12px;
      padding:12px 18px;
      font-weight:600;
      cursor:pointer;
      box-shadow:0 6px 18px rgba(30,30,60,0.06);
      transition: transform .15s ease, box-shadow .15s ease;
      background: linear-gradient(90deg,var(--accent),#ff8a8a);
      color:white;
    }
    .btn:active{transform:translateY(2px) scale(.995)}
    .btn.ghost{
      background:transparent;
      color:#444;
      border:1px solid rgba(0,0,0,0.06);
      box-shadow:none;
    }

    /* Right - illustration / animated circle */
    .right{
      display:flex;
      align-items:center;
      justify-content:center;
      flex-direction:column;
      gap:14px;
    }

    .orb{
      width:220px;
      height:220px;
      border-radius:50%;
      background: conic-gradient(from 0deg at 50% 50%, rgba(255,107,107,0.12), rgba(124,58,237,0.12) 40%, rgba(255,200,100,0.12) 70%, rgba(255,107,107,0.12));
      display:flex;
      align-items:center;
      justify-content:center;
      position:relative;
      overflow:visible;
      box-shadow: 0 20px 40px rgba(124,58,237,0.06);
      animation: float 6s ease-in-out infinite;
    }

    @keyframes float{
      0%{transform: translateY(0) rotate(-1deg)}
      50%{transform: translateY(-12px) rotate(2deg)}
      100%{transform: translateY(0) rotate(-1deg)}
    }

    .orb .cake{
      width:120px;
      height:120px;
      background: linear-gradient(180deg,#fff 0%, #fff8f6 100%);
      border-radius:18px;
      display:flex;
      align-items:center;
      justify-content:center;
      box-shadow: 0 8px 20px rgba(30,30,60,0.06);
      transform: translateY(0);
      animation: beat 1.6s infinite ease-in-out;
    }
    @keyframes beat{
      0%{transform: scale(1)}
      50%{transform: scale(1.03)}
      100%{transform: scale(1)}
    }

    .orb .candle{
      position:absolute;
      top:28%;
      left:50%;
      transform:translateX(-50%);
      font-size:20px;
      filter: drop-shadow(0 6px 8px rgba(0,0,0,0.08));
      animation: little-flicker 1.2s infinite;
    }
    @keyframes little-flicker{
      0%{opacity:1; transform:translateY(0)}
      50%{opacity:.9; transform:translateY(-2px)}
      100%{opacity:1; transform:translateY(0)}
    }

    /* confetti pieces (hidden until active) */
    .confetti-container{
      position:absolute;
      inset:0;
      pointer-events:none;
      overflow:visible;
      z-index:30;
    }
    .confetti{
      position:absolute;
      width:10px;
      height:16px;
      opacity:0;
      transform-origin:center;
      border-radius:2px;
    }

    /* small responsive */
    @media (max-width:860px){
      .card{grid-template-columns: 1fr; padding:26px}
      .right{order:-1; margin-bottom:8px}
      .left h1{font-size:30px}
    }
  </style>
</head>
<body>

  <div class="card" role="region" aria-label="Animated birthday wish">
    <div class="left">
      <h1>Happy Birthday, <span id="name">Toshi</span> 🎉</h1>
      <p>“Happy Birthday, you legend! 🎉 Another year older, but don’t worry—you still act like a child, so it evens out! May your cake be big, your wrinkles be small, and your ability to party never expire!” 🎂😂</p>

      <div class="wish" id="wishBox" aria-live="polite">
        <div class="text" id="wishText">May your health last forever, your money double, and your hair never fall out! 🎂😆”.</div>
        <div class="sub" id="wishFrom">— One of your Friend</div>
      </div>

      <div class="actions" style="gap:12px">
        <button class="btn" id="celebrateBtn" title="Celebrate">Celebrate 🎈</button>
      </div>
    </div>

    <div class="right" aria-hidden="false">
      <div class="orb" aria-hidden="true">
        <div class="cake" aria-hidden="true">🍰</div>
        <div class="candle" aria-hidden="true">🕯️</div>
      </div>

      <div style="text-align:center; font-size:13px; color:#333; opacity:.75">
        Click celebrate to pop confetti ✨
      </div>
    </div>

    <!-- confetti container -->
    <div class="confetti-container" id="confetti"></div>
  </div>

  <script>
    // Simple confetti generator (small, dependency-free)
    const confettiRoot = document.getElementById('confetti');
    const celebrateBtn = document.getElementById('celebrateBtn');
    const changeBtn = document.getElementById('changeBtn');
    const wishTextEl = document.getElementById('wishText');
    const wishFromEl = document.getElementById('wishFrom');

    function random(min, max){ return Math.random()*(max-min)+min }

    function createPiece(x){
      const el = document.createElement('div');
      el.className = 'confetti';
      el.style.left = x + 'px';
      el.style.top = '-10px';
      // random size & color
      const w = Math.floor(random(8,14));
      const h = Math.floor(random(10,20));
      el.style.width = w + 'px';
      el.style.height = h + 'px';
      const colors = ['#ff6b6b','#ffb86b','#ffd66b','#7c3aed','#6be7ff','#4ade80'];
      el.style.background = colors[Math.floor(random(0,colors.length))];
      el.style.opacity = '1';
      el.style.transform = 'rotate('+Math.floor(random(0,360))+'deg)';
      confettiRoot.appendChild(el);

      // animate via JS (so we can remove)
      const duration = random(1400, 2400);
      const endX = x + random(-200, 200);
      const endY = window.innerHeight + random(30, 250);
      const tilt = random(-360, 360);

      const start = performance.now();
      function frame(now){
        const t = Math.min(1, (now - start)/duration);
        // easing (ease out)
        const ease = (--t)*t*t+1;
        el.style.left = (x + (endX - x)*ease) + 'px';
        el.style.top = ( -10 + (endY + 10)*ease ) + 'px';
        el.style.transform = 'rotate('+ (tilt * ease) +'deg)';
        el.style.opacity = (1 - ease);
        if (ease < 1) requestAnimationFrame(frame);
        else el.remove();
      }
      requestAnimationFrame(frame);
    }

    function burstConfetti(count=36){
      const width = window.innerWidth;
      for(let i=0;i<count;i++){
        // spawn across the top-center area
        const spawnX = width/2 + random(-120,120);
        setTimeout(()=> createPiece(spawnX), i*8);
      }
    }

    celebrateBtn.addEventListener('click', ()=>{
      // small pop animation on button
      celebrateBtn.animate([{ transform: 'scale(1.02)' }, { transform:'scale(1)' }], { duration:160 });

      // enhance wish text briefly
      wishTextEl.animate([{ transform:'translateY(6px) scale(0.995)', opacity: 0.95 }, { transform:'translateY(0) scale(1)', opacity:1 }], { duration:380, easing:'cubic-bezier(.2,.9,.3,1)' })
      // confetti
      burstConfetti(56);
      // small second burst after a beat
      setTimeout(()=> burstConfetti(34), 420);
    });

    changeBtn.addEventListener('click', ()=>{
      const newText = prompt('Write a short wish:', wishTextEl.textContent) || wishTextEl.textContent;
      wishTextEl.textContent = newText;
      const from = prompt('Who is this from?', 'A friend') || 'A friend';
      wishFromEl.textContent = '— ' + from;
      // subtle highlight to show change
      wishTextEl.animate([{ background: 'rgba(255,255,0,0.12)' }, { background: 'transparent' }], { duration:900 })
    });

    // small accessibility: press space or enter on celebrateBtn triggers confetti
    celebrateBtn.addEventListener('keyup', (e)=>{ if(e.key === ' ' || e.key === 'Enter') celebrateBtn.click() });

    // optional: set name via URL param ?name=Someone
    (function setNameFromQuery(){
      const p = new URLSearchParams(location.search);
      const n = p.get('name');
      if(n) document.getElementById('name').textContent = decodeURIComponent(n);
    })();
  </script>
</body>
</html>

</body>
</html>
