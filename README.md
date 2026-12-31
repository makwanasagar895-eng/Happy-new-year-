
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#120810">
  <title>Happy New Year 2027, My Dearest Sonuu</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Great+Vibes&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
  <style>
    :root {
      color-scheme: dark;
      --midnight: #120810;
      --rosegold: #e8b4b8;
      --champagne: #f7d9c4;
      --gold: #d4af37;
      --gold-light: #f3e5ab;
      --text-light: #fdf8f5;
    }

    *, *::before, *::after { box-sizing: border-box; }
    html { min-height: 100%; background: var(--midnight); }
    body {
      min-height: 100vh;
      margin: 0;
      padding: 24px 16px;
      display: grid;
      place-items: center;
      overflow-x: hidden;
      color: var(--text-light);
      background: radial-gradient(circle at top, #3b0f21 0, #1d0a16 48%, #0d050b 100%);
      font-family: Poppins, sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    button { font: inherit; }
    button:focus-visible, input:focus-visible + label, .gift-icon:focus-visible {
      outline: 3px solid var(--gold-light);
      outline-offset: 4px;
    }
    #bgCanvas, #confettiCanvas {
      position: fixed;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }
    #bgCanvas { z-index: 0; }
    #confettiCanvas { z-index: 5; }
    .app { position: relative; z-index: 1; width: min(100%, 540px); }
    .progress {
      display: flex;
      justify-content: center;
      align-items: center;
      gap: 10px;
      margin: 0 0 16px;
    }
    .progress[hidden] { display: none; }
    .dot { width: 10px; height: 10px; border-radius: 50%; background: #e8b4b84d; }
    .dot.active { background: var(--gold); box-shadow: 0 0 12px #d4af37cc; }
    .progress-line { width: 34px; height: 1px; background: #e8b4b859; }
    .card {
      position: relative;
      overflow: hidden;
      padding: 34px 24px;
      text-align: center;
      border: 1px solid #e8b4b847;
      border-radius: 28px;
      background: #ffffff0e;
      box-shadow: 0 22px 55px #0009, 0 0 35px #d4af3714, inset 0 1px #ffffff24;
      -webkit-backdrop-filter: blur(18px);
      backdrop-filter: blur(18px);
    }
    .corner {
      position: absolute;
      width: 36px;
      height: 36px;
      border-color: #e8b4b859;
      border-style: solid;
      pointer-events: none;
    }
    .tl { top: 0; left: 0; border-width: 2px 0 0 2px; border-radius: 28px 0 0; }
    .tr { top: 0; right: 0; border-width: 2px 2px 0 0; border-radius: 0 28px 0 0; }
    .bl { bottom: 0; left: 0; border-width: 0 0 2px 2px; border-radius: 0 0 0 28px; }
    .br { bottom: 0; right: 0; border-width: 0 2px 2px 0; border-radius: 0 0 28px; }
    .step[hidden] { display: none; }
    .step.active { animation: appear .55s ease-out both; }
    @keyframes appear { from { opacity: 0; transform: translateY(12px) scale(.985); } to { opacity: 1; transform: none; } }
    .float { display: inline-block; animation: float 4.5s ease-in-out infinite; }
    @keyframes float { 50% { transform: translateY(-8px); } }
    .eyebrow {
      margin: 0 0 10px;
      color: var(--rosegold);
      font-size: .72rem;
      font-weight: 500;
      letter-spacing: .2em;
      text-transform: uppercase;
    }
    .script {
      margin: 0 0 10px;
      color: var(--gold-light);
      background: linear-gradient(90deg, #f7d9c4, #d4af37, #e8b4b8, #d4af37);
      background-clip: text;
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      background-size: 220% auto;
      animation: shimmer 5s linear infinite;
      font: 3.15rem/1.14 "Great Vibes", cursive;
    }
    @keyframes shimmer { to { background-position: 220% center; } }
    .serif { margin: 0 0 14px; color: var(--champagne); font: 600 1.55rem/1.35 "Playfair Display", serif; }
    .italic { margin: 0 0 14px; color: var(--rosegold); font: italic 1.05rem "Playfair Display", serif; }
    .divider { width: 84px; height: 1px; margin: 18px auto; background: linear-gradient(90deg, transparent, var(--gold), transparent); }
    .body-copy { margin: 0 0 22px; color: #f7d9c4eb; font-size: .94rem; line-height: 1.75; }
    .tease { min-height: 1.6em; margin: 0 0 14px; color: var(--rosegold); font-size: .88rem; font-style: italic; }
    .buttons { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; }
    .btn {
      min-width: 180px;
      min-height: 48px;
      padding: 12px 22px;
      border: 0;
      border-radius: 999px;
      cursor: pointer;
      font-size: .92rem;
      font-weight: 600;
      touch-action: manipulation;
      transition: transform .2s ease, box-shadow .2s ease, background .2s ease;
    }
    .btn:hover { transform: translateY(-2px); }
    .yes { color: #1a0913; background: linear-gradient(135deg, #e5c158, #d4af37 48%, #c88a91); box-shadow: 0 6px 22px #d4af376b; }
    .yes:hover { box-shadow: 0 8px 28px #e8b4b8a6; }
    .no, .subtle {
      color: var(--champagne);
      border: 1px solid #e8b4b859;
      background: #ffffff12;
    }
    .pulse { animation: pulse 2.4s ease-in-out infinite; }
    @keyframes pulse { 50% { box-shadow: 0 8px 34px #e8b4b8c7; } }
    .gift-icon { border: 0; padding: 0; color: inherit; background: transparent; font-size: 4.4rem; cursor: pointer; }
    .letter {
      max-height: 52vh;
      overflow-y: auto;
      margin: 0 0 20px;
      padding: 20px 18px;
      border: 1px solid #e8b4b840;
      border-radius: 20px;
      background: #0c050a70;
      box-shadow: inset 0 2px 16px #0008;
      color: var(--champagne);
      text-align: left;
      font-size: .9rem;
      line-height: 1.75;
      letter-spacing: .01em;
      scrollbar-color: #d4af3780 transparent;
      scrollbar-width: thin;
    }
    .letter p { margin: 0 0 14px; white-space: pre-line; }
    .letter p:last-child { margin-bottom: 0; }
    .highlight { color: var(--gold-light); font-weight: 600; text-align: center; }
    .photo-frame {
      display: grid;
      place-items: center;
      width: min(100%, 260px);
      aspect-ratio: 3 / 4;
      overflow: hidden;
      margin: 0 auto 12px;
      border: 2px solid #d4af37a6;
      border-radius: 22px;
      background: #0c050aa6;
      box-shadow: 0 12px 35px #0009, 0 0 28px #e8b4b859;
    }
    .photo-frame img { display: none; width: 100%; height: 100%; object-fit: cover; }
    .photo-frame img.ready { display: block; }
    .photo-placeholder { padding: 24px; color: #f7d9c4b3; font-size: .9rem; line-height: 1.6; }
    .photo-frame.has-photo .photo-placeholder { display: none; }
    .photo-controls { display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; margin: 12px 0 8px; }
    .small-btn { min-width: 0; min-height: 40px; padding: 8px 16px; color: var(--gold-light); border: 1px solid #d4af3773; border-radius: 999px; background: #ffffff12; cursor: pointer; font-size: .82rem; }
    .upload-input { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0, 0, 0, 0); white-space: nowrap; clip-path: inset(50%); }
    .hint, .footer { color: #f7d9c4b3; font-size: .75rem; }
    .footer { margin: 18px 0 0; text-align: center; letter-spacing: .08em; }
    .error { min-height: 1.3em; margin: 8px 0 0; color: #ffd1d1; font-size: .82rem; }
    @media (min-width: 480px) {
      .card { padding: 42px 34px; }
      .script { font-size: 3.6rem; }
      .serif { font-size: 1.75rem; }
    }
    @media (max-width: 370px) {
      .card { padding: 30px 18px; }
      .script { font-size: 2.75rem; }
      .buttons { flex-direction: column; align-items: stretch; }
      .btn { width: 100%; }
    }
    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
    }
  </style>
</head>
<body>
  <canvas id="bgCanvas" aria-hidden="true"></canvas>
  <canvas id="confettiCanvas" aria-hidden="true"></canvas>
  <main class="app">
    <nav class="progress" id="progress" aria-label="Surprise progress" hidden>
      <span class="dot active" id="dot1"></span><span class="progress-line" aria-hidden="true"></span>
      <span class="dot" id="dot2"></span><span class="progress-line" aria-hidden="true"></span>
      <span class="dot" id="dot3"></span>
    </nav>
    <div class="card">
      <span class="corner tl" aria-hidden="true"></span><span class="corner tr" aria-hidden="true"></span>
      <span class="corner bl" aria-hidden="true"></span><span class="corner br" aria-hidden="true"></span>

      <section class="step active" id="welcome" aria-labelledby="welcome-title">
        <div class="float" style="font-size:3.2rem;margin-bottom:10px" aria-hidden="true">✨🥂✨</div>
        <p class="eyebrow">A Special Wish For You</p>
        <h1 class="script" id="welcome-title">Happy New Year 2027, My Dearest Wife ✨</h1>
        <p class="italic">My Love, Sonuu • From Your Radhee ❤️</p>
        <div class="divider"></div>
        <p class="body-copy">As we step into a brand-new year together, I just want to remind you how blessed I am to have you in my life. Before you open your special New Year gift, I have two little questions for you...</p>
        <button class="btn yes pulse" id="begin">Begin Your Surprise 💌</button>
      </section>

      <section class="step" id="question1" aria-labelledby="q1-title" hidden>
        <div class="float" style="font-size:2.8rem;margin-bottom:12px" aria-hidden="true">💍</div>
        <p class="eyebrow">Question 1 of 2</p>
        <h2 class="serif" id="q1-title">Would you like to live your life with me, dear wife?</h2>
        <p class="tease" id="msg1" aria-live="polite"></p>
        <div class="buttons">
          <button class="btn yes" id="yes1">Yes, Forever! ❤️</button>
          <button class="btn no" id="no1">No</button>
        </div>
      </section>

      <section class="step" id="question2" aria-labelledby="q2-title" hidden>
        <div class="float" style="font-size:2.8rem;margin-bottom:12px" aria-hidden="true">💖</div>
        <p class="eyebrow">Question 2 of 2</p>
        <h2 class="serif" id="q2-title">Would you like to spend your future with me?</h2>
        <p class="tease" id="msg2" aria-live="polite"></p>
        <div class="buttons">
          <button class="btn yes" id="yes2">Yes, Always! 💍</button>
          <button class="btn no" id="no2">No</button>
        </div>
      </section>

      <section class="step" id="gift" aria-labelledby="gift-title" hidden>
        <button class="gift-icon float" id="giftIcon" aria-label="Open your first surprise gift">🎁</button>
        <p class="eyebrow" style="margin-top:10px">You Said Yes To Forever!</p>
        <h2 class="script" id="gift-title">I Have A Surprise For You</h2>
        <div class="divider"></div>
        <p class="body-copy">Thank you for making my 2027 so special, my dearest Sonuu. A heartfelt message from Radhee is waiting inside...</p>
        <button class="btn yes pulse" id="openGift">Tap to Open Your First Surprise Gift 🎁</button>
      </section>

      <section class="step" id="letterStep" aria-labelledby="letter-title" hidden>
        <div class="float" style="font-size:2.6rem;margin-bottom:6px" aria-hidden="true">🎆💑🎆</div>
        <h2 class="script" id="letter-title">For My Dearest Sonuu</h2>
        <div class="divider"></div>
        <div class="letter">
          <p>HU HAMESHA TMARO J BANI NE RAHIS 🤌🏻❤️🧿 2027 NI NAVI SARUAAT THI TMARA JODE AAKHI JINDAGI JIV VI CHE✨🪐🌍🎀 TMARI SATHE HAR EK PAL NE JIV VA MANGU CHU 🥹💐🧬 AA NAVA VARS THI LAI NE HU AAKHI JINDAGI TMARI SATH RAIS ☺️💜 ANE HAA 2027 NI SURUAT MARE TMARA SATHE KARVI CHE 🫶🏻👀🎀 DEAREST ONE'S MY LOVE MY WIFEY 🪐✨💗 AAKHI JINDAGI MA BSS TME J CHOO BIJUU KOI J NTHI MARE ❤️🤌🏻💐 AND HAMESH TMNE MARA NANA CHOKRA JEM RAKHIS 🌍🎀 BETAA 🧿👀🪐 GAME ATLU THAU JAY PAN TMARO SATH NAI CHORUU 🤌🏻❤️ 2027 NI SURUAT TMARA SATHEE...! 🧬💐💗 DEAREST SONUU....✨🌍🤍🎀🧿❤️ MY EVERYTHING 🌍✨🫶🏻💐</p>
          <p class="highlight">ANE HAAA</p>
          <p>HAPPY NEW YEAR 🤌🏻🪐✨💗🌍 DEAR ☺️✨
TMARI BADHIII J ICHHAO PURI THAY 💜🤍 TME HAMESHA KHSU RAHOO 🎀🧿✨ HU HAMESHA TMARI SATH CHU 🪐🧬 TMARA PADCHAYA NI JEM 👤🤍 NAVA VARS NA SATH SATH NEW SMILE ANE NEW HAPPINESS 😊 🫶🏻 👰🏻 SATHE TMARU NAVU VARS CHALU THAY 🧿🤌🏻💗 ANE HAA HAMESHA NANA CHIKRA JEM J REJOO 🌍🪐🧬☺️ BETAAA ☺️ 🤍</p>
          <p>I ADORE YOU SO MUCH 🤌🏻✨💗🌍🪐🧬
MY EVERYTHING 🫶🏻✨🌍💗 MY DEAREST ONE PERSON ☺️🤌🏻🤍👰🏻✨</p>
          <p class="highlight">MAA CHAMUNDA ALWAYS BLESS YOU 👀💜🚩</p>
          <p>TMARA CHEHRA NI KHUSSI HAMESHA RAHE 🫶🏻🪐😊💗 TMARI AAKH MA KOI DIVAS AAKHU NU EK TIPUU PAN NAA AAVE 🥹✨🧬🧿 TMARA BADHAAA J DUKH AAJ THI MARA 🧒🏻🤍🤌🏻🪐</p>
          <p class="highlight">TMARO RADHEE....✨🤌🏻❤️🎀🧿💗</p>
          <p class="highlight">WISHH YOUUUUU HAPPY NEW YEAR TO MY GREAT PERSON 🎀🫶🏻❤️ MY DEAREST ONE SONUUU BETAA 👀✨🤍❤️🫶🏻🧿</p>
        </div>
        <div class="buttons"><button class="btn yes" id="toPhoto">One More Surprise 📸</button></div>
      </section>

      <section class="step" id="photoStep" aria-labelledby="photo-title" hidden>
        <div class="float" style="font-size:2.4rem;margin-bottom:6px" aria-hidden="true">📸✨</div>
        <p class="eyebrow">A Little Keepsake</p>
        <h2 class="serif" id="photo-title">Our Favorite Memory</h2>
        <p class="body-copy">Add a favorite photo of the two of you to make this surprise your own.</p>
        <div class="photo-frame" id="photoFrame">
          <img id="photo" alt="Your selected photo">
          <p class="photo-placeholder" id="photoPlaceholder">Your photo will appear here 💕</p>
        </div>
        <div class="photo-controls">
          <input class="upload-input" type="file" id="photoUpload" accept="image/*">
          <label class="small-btn" for="photoUpload">Choose a photo</label>
          <button class="small-btn" id="rotatePhoto" type="button" disabled>Rotate photo ↻</button>
        </div>
        <p class="hint">Your photo stays on this device and is not uploaded anywhere.</p>
        <p class="error" id="uploadError" role="status" aria-live="polite"></p>
        <div class="divider"></div>
        <p class="italic">My favorite place is beside you. Happy New Year, Sonuu! ❤️</p>
        <div class="buttons"><button class="btn yes" id="startOver">See it again ✨</button></div>
      </section>
    </div>
    <p class="footer">MADE WITH LOVE • RADHEE ❤️ SONUU</p>
  </main>

  <script>
    (() => {
      const steps = ["welcome", "question1", "question2", "gift", "letterStep", "photoStep"];
      const progress = document.getElementById("progress");
      const reduceMotion = window.matchMedia("(prefers-reduced-motion: reduce)").matches;
      let currentStep = "welcome";
      let photoUrl = null;
      let photoRotation = 0;

      function showStep(id) {
        currentStep = id;
        for (const step of steps) {
          const element = document.getElementById(step);
          const active = step === id;
          element.hidden = !active;
          element.classList.toggle("active", active);
        }
        const showProgress = ["question1", "question2", "gift"].includes(id);
        progress.hidden = !showProgress;
        if (showProgress) {
          document.getElementById("dot1").classList.toggle("active", id === "question1");
          document.getElementById("dot2").classList.toggle("active", id === "question2");
          document.getElementById("dot3").classList.toggle("active", id === "gift");
        }
        const firstControl = document.querySelector(`#${id} button`);
        if (firstControl) firstControl.focus({ preventScroll: true });
      }

      document.getElementById("begin").addEventListener("click", () => showStep("question1"));
      document.getElementById("yes1").addEventListener("click", () => showStep("question2"));
      document.getElementById("yes2").addEventListener("click", () => {
        showStep("gift");
        launchConfetti();
      });
      document.getElementById("openGift").addEventListener("click", () => showStep("letterStep"));
      document.getElementById("giftIcon").addEventListener("click", () => showStep("letterStep"));
      document.getElementById("toPhoto").addEventListener("click", () => showStep("photoStep"));
      document.getElementById("startOver").addEventListener("click", () => showStep("welcome"));

      const playfulMessages = [
        "I'll be right here, whenever you're ready 💕",
        "No rush, my love. Take your time ✨",
        "My wish is to make you smile, always ❤️"
      ];
      let noCount = 0;
      for (const [buttonId, messageId] of [["no1", "msg1"], ["no2", "msg2"]]) {
        document.getElementById(buttonId).addEventListener("click", () => {
          document.getElementById(messageId).textContent = playfulMessages[noCount++ % playfulMessages.length];
        });
      }

      const fileInput = document.getElementById("photoUpload");
      const image = document.getElementById("photo");
      const frame = document.getElementById("photoFrame");
      const rotateButton = document.getElementById("rotatePhoto");
      const uploadError = document.getElementById("uploadError");
      fileInput.addEventListener("change", () => {
        uploadError.textContent = "";
        const file = fileInput.files && fileInput.files[0];
        if (!file) return;
        if (!file.type.startsWith("image/")) {
          uploadError.textContent = "Please choose an image file.";
          fileInput.value = "";
          return;
        }
        if (photoUrl) URL.revokeObjectURL(photoUrl);
        photoUrl = URL.createObjectURL(file);
        photoRotation = 0;
        image.src = photoUrl;
        image.style.transform = "rotate(0deg)";
        image.classList.add("ready");
        frame.classList.add("has-photo");
        rotateButton.disabled = false;
      });
      rotateButton.addEventListener("click", () => {
        photoRotation = (photoRotation + 90) % 360;
        image.style.transform = `rotate(${photoRotation}deg)`;
      });
      window.addEventListener("pagehide", () => {
        if (photoUrl) URL.revokeObjectURL(photoUrl);
      });

      const bg = document.getElementById("bgCanvas");
      const bgContext = bg.getContext("2d");
      const confetti = document.getElementById("confettiCanvas");
      const confettiContext = confetti.getContext("2d");
      let width = 0;
      let height = 0;
      let sparkles = [];
      let pieces = [];

      function resizeCanvases() {
        const ratio = Math.min(window.devicePixelRatio || 1, 2);
        width = window.innerWidth;
        height = window.innerHeight;
        for (const canvas of [bg, confetti]) {
          canvas.width = Math.round(width * ratio);
          canvas.height = Math.round(height * ratio);
          canvas.getContext("2d").setTransform(ratio, 0, 0, ratio, 0, 0);
        }
        sparkles = Array.from({ length: Math.min(75, Math.floor(width / 8)) }, () => ({
          x: Math.random() * width, y: Math.random() * height, size: Math.random() * 1.8 + .4,
          alpha: Math.random() * .55 + .15, phase: Math.random() * Math.PI * 2
        }));
      }
      function drawSparkles(time) {
        bgContext.clearRect(0, 0, width, height);
        for (const point of sparkles) {
          const glow = reduceMotion ? point.alpha : point.alpha * (.7 + .3 * Math.sin(time / 900 + point.phase));
          bgContext.beginPath();
          bgContext.arc(point.x, point.y, point.size, 0, Math.PI * 2);
          bgContext.fillStyle = `rgba(247,217,196,${glow})`;
          bgContext.fill();
        }
        if (!reduceMotion) requestAnimationFrame(drawSparkles);
      }
      function launchConfetti() {
        if (reduceMotion) return;
        const colors = ["#d4af37", "#f7d9c4", "#e8b4b8", "#f3e5ab"];
        pieces = Array.from({ length: 110 }, () => ({
          x: Math.random() * width, y: -Math.random() * height * .7,
          size: Math.random() * 6 + 3, speed: Math.random() * 3 + 2,
          angle: Math.random() * Math.PI, color: colors[Math.floor(Math.random() * colors.length)]
        }));
        requestAnimationFrame(drawConfetti);
      }
      function drawConfetti() {
        confettiContext.clearRect(0, 0, width, height);
        pieces = pieces.filter(piece => piece.y < height + 20);
        for (const piece of pieces) {
          piece.y += piece.speed;
          piece.x += Math.sin(piece.angle += .02) * 1.3;
          confettiContext.fillStyle = piece.color;
          confettiContext.fillRect(piece.x, piece.y, piece.size, piece.size * .65);
        }
        if (pieces.length) requestAnimationFrame(drawConfetti);
        else confettiContext.clearRect(0, 0, width, height);
      }
      window.addEventListener("resize", resizeCanvases, { passive: true });
      resizeCanvases();
      requestAnimationFrame(drawSparkles);
    })();
  </script>
</body>
</html>
