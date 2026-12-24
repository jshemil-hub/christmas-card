<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Merry Christmas · 정진선 드림</title>
  <style>
    :root {
      --bg-1: #0b1628;
      --bg-2: #172a46;
      --accent: #f4c96b;
      --accent-2: #e05a67;
      --glass: rgba(255, 255, 255, 0.12);
      --border: rgba(255, 255, 255, 0.24);
      --text: #fff9ee;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      min-height: 100vh;
      font-family: -apple-system, BlinkMacSystemFont, "Apple SD Gothic Neo", "Noto Sans KR", sans-serif;
      color: var(--text);
      background: radial-gradient(circle at top, #243b63, var(--bg-1) 70%);
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 20px 14px 104px;
      overflow-x: hidden;
    }
    canvas#snow {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
    }
    .wrap {
      position: relative;
      z-index: 1;
      width: 100%;
      max-width: 460px;
    }
    .top-bar {
      display: flex;
      justify-content: space-between;
      gap: 8px;
      margin-bottom: 14px;
    }
    .tabs {
      display: flex;
      background: var(--glass);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 3px;
      backdrop-filter: blur(12px);
    }
    .tab {
      border: 0;
      background: transparent;
      color: var(--text);
      padding: 8px 14px;
      border-radius: 999px;
      font-size: 13px;
      cursor: pointer;
    }
    .tab.active {
      background: var(--accent);
      color: #1a1f2c;
      font-weight: 700;
    }
    .btn {
      border: 1px solid var(--border);
      background: var(--glass);
      color: var(--text);
      padding: 8px 12px;
      border-radius: 999px;
      font-size: 13px;
      cursor: pointer;
      backdrop-filter: blur(12px);
    }
    .card {
      background: var(--glass);
      border: 1px solid var(--border);
      border-radius: 26px;
      padding: 24px 20px;
      backdrop-filter: blur(16px);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
      text-align: center;
    }
    .tree {
      font-size: 15px;
      line-height: 1.5;
      margin: 10px 0 16px;
    }
    .ornaments {
      display: flex;
      justify-content: center;
      gap: 10px;
      margin-bottom: 12px;
    }
    .orn {
      border: 0;
      background: rgba(255, 255, 255, 0.16);
      color: #fff;
      width: 42px;
      height: 42px;
      border-radius: 50%;
      font-size: 18px;
      cursor: pointer;
    }
    .wish {
      min-height: 44px;
      font-size: 14px;
      color: #ffe8a3;
      margin-bottom: 14px;
    }
    .letter-box {
      background: rgba(255, 250, 240, 0.95);
      color: #243044;
      border-radius: 18px;
      padding: 20px 18px;
      text-align: left;
      line-height: 1.75;
      font-size: 15px;
      white-space: pre-line;
    }
    .sender {
      margin-top: 14px;
      text-align: right;
      font-weight: 700;
      color: #8f2d3b;
    }
    .editor {
      display: none;
      margin-top: 14px;
      background: rgba(12, 22, 39, 0.92);
      border: 1px solid var(--border);
      border-radius: 18px;
      padding: 16px;
      text-align: left;
    }
    .editor.open { display: block; }
    .editor label {
      display: block;
      font-size: 12px;
      margin-top: 10px;
      color: #d7e3f4;
    }
    .editor input, .editor textarea {
      width: 100%;
      margin-top: 4px;
      border-radius: 10px;
      border: 1px solid rgba(255, 255, 255, 0.25);
      background: rgba(255, 255, 255, 0.08);
      color: #fff;
      padding: 10px;
      font-family: inherit;
    }
    .player {
      position: fixed;
      left: 50%;
      bottom: 16px;
      transform: translateX(-50%);
      z-index: 5;
      width: min(92vw, 420px);
      background: rgba(13, 24, 43, 0.88);
      border: 1px solid var(--border);
      border-radius: 999px;
      padding: 10px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      backdrop-filter: blur(14px);
    }
    .play-btn {
      border: 0;
      background: var(--accent);
      color: #19202e;
      font-weight: 700;
      padding: 8px 14px;
      border-radius: 999px;
      cursor: pointer;
    }
  </style>
</head>
<body>
  <canvas id="snow"></canvas>
  <div class="wrap">
    <div class="top-bar">
      <div class="tabs">
        <button class="tab active" id="tabVip" onclick="setMode('vip')">고마운 분들께</button>
        <button class="tab" id="tabKids" onclick="setMode('kids')">학생들에게</button>
      </div>
      <button class="btn" onclick="toggleEditor()">내용 수정</button>
    </div>

    <div class="card">
      <div style="font-size:13px; letter-spacing:2px; color:#ffd985;">MERRY CHRISTMAS</div>
      <h1 id="toTitle" style="margin:6px 0 10px; font-size:24px;">소중한 분들께</h1>

      <div class="ornaments">
        <button class="orn" onclick="showWish(0)">🔔</button>
        <button class="orn" onclick="showWish(1)">⭐</button>
        <button class="orn" onclick="showWish(2)">🎁</button>
        <button class="orn" onclick="showWish(3)">🕯️</button>
      </div>
      <div class="wish" id="wishText">위의 오너먼트를 눌러 오늘의 성탄 덕담을 확인해 보세요.</div>

      <div class="letter-box">
        <div id="letterBody"></div>
        <div class="sender" id="senderName">정진선 드림</div>
      </div>

      <div class="editor" id="editor">
        <label>받는 분 제목</label>
        <input id="inTo" value="소중한 분들께" />
        <label>편지 내용</label>
        <textarea id="inBody" rows="6"></textarea>
        <label>보내는 분</label>
        <input id="inSender" value="정진선 드림" />
        <div style="margin-top:12px; text-align:right;">
          <button class="btn" onclick="applyEditor()">적용하기</button>
        </div>
      </div>
    </div>
  </div>

  <div class="player">
    <div style="font-size:13px;">🎶 고요한 밤 거룩한 밤 · Classic</div>
    <button class="play-btn" id="playBtn" onclick="toggleMusic()">재생</button>
  </div>

  <script>
    const presets = {
      vip: {
        to: "소중한 분들께",
        body: "올 한 해 따뜻한 마음과 아낌없는 격려로 함께해 주셔서 진심으로 감사드립니다.\n다가오는 성탄절, 사랑하는 분들과 함께 온기 가득하고 평안한 연말 보내시길 바랍니다.",
        sender: "정진선 드림"
      },
      kids: {
        to: "사랑하는 친구들에게",
        body: "올 한 해 반짝이는 눈으로 재미있게 배우고 함께해 줘서 정말 고마워요.\n기쁨 가득한 선물 같은 크리스마스 보내고, 새해에도 건강하고 씩씩하게 만나요!",
        sender: "정진선 드림"
      }
    };
    const wishes = [
      "✨ 올겨울 가장 따뜻한 기적이 찾아오길 바라요.",
      "🌟 걸음걸음마다 배움과 기쁨이 반짝이길 응원합니다.",
      "🎁 건강과 평안이 가정 가득 넘치는 성탄 되세요.",
      "🕯️ 고요한 밤, 마음의 짐은 내려놓고 포근히 쉬어가세요."
    ];
    let currentMode = "vip";

    function setMode(mode) {
      currentMode = mode;
      document.getElementById("tabVip").classList.toggle("active", mode === "vip");
      document.getElementById("tabKids").classList.toggle("active", mode === "kids");
      const p = presets[mode];
      document.getElementById("toTitle").textContent = p.to;
      document.getElementById("letterBody").textContent = p.body;
      document.getElementById("senderName").textContent = p.sender;
      document.getElementById("inTo").value = p.to;
      document.getElementById("inBody").value = p.body;
      document.getElementById("inSender").value = p.sender;
    }
    function showWish(i) {
      document.getElementById("wishText").textContent = wishes[i];
    }
    function toggleEditor() {
      document.getElementById("editor").classList.toggle("open");
    }
    function applyEditor() {
      document.getElementById("toTitle").textContent = document.getElementById("inTo").value;
      document.getElementById("letterBody").textContent = document.getElementById("inBody").value;
      document.getElementById("senderName").textContent = document.getElementById("inSender").value;
      toggleEditor();
    }

    // Web Audio API 클래식 화음 패드 + 멜로디 루프
    let audioCtx = null, timer = null, playing = false, step = 0;
    const notes = [
      [392.00, 196.00, 293.66], [440.00, 196.00, 293.66], [392.00, 196.00, 293.66], [329.63, 164.81, 246.94],
      [392.00, 196.00, 293.66], [440.00, 196.00, 293.66], [392.00, 196.00, 293.66], [329.63, 164.81, 246.94],
      [587.33, 220.00, 329.63], [587.33, 220.00, 329.63], [493.88, 185.00, 293.66], [523.25, 196.00, 329.63],
      [523.25, 196.00, 329.63], [392.00, 146.83, 261.63], [440.00, 164.81, 293.66], [440.00, 164.81, 293.66]
    ];
    function playChord(freqs) {
      const now = audioCtx.currentTime;
      freqs.forEach((f, idx) => {
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = idx === 0 ? "triangle" : "sine";
        osc.frequency.setValueAtTime(f, now);
        gain.gain.setValueAtTime(0.001, now);
        gain.gain.exponentialRampToValueAtTime(idx === 0 ? 0.08 : 0.04, now + 0.12);
        gain.gain.exponentialRampToValueAtTime(0.0008, now + 1.5);
        osc.connect(gain).connect(audioCtx.destination);
        osc.start(now);
        osc.stop(now + 1.6);
      });
    }
    function toggleMusic() {
      if (!playing) {
        audioCtx = audioCtx || new (window.AudioContext || window.webkitAudioContext)();
        playing = true;
        document.getElementById("playBtn").textContent = "정지";
        const tick = () => {
          if (!playing) return;
          playChord(notes[step % notes.length]);
          step++;
          timer = setTimeout(tick, 950);
        };
        tick();
      } else {
        playing = false;
        clearTimeout(timer);
        document.getElementById("playBtn").textContent = "재생";
      }
    }

    // 눈 내리는 캔버스
    const canvas = document.getElementById("snow");
    const ctx = canvas.getContext("2d");
    let flakes = [];
    function resize() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      flakes = Array.from({ length: 55 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: 1.5 + Math.random() * 2.5,
        s: 0.6 + Math.random() * 1.2
      }));
    }
    function drawSnow() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      ctx.fillStyle = "rgba(255,255,255,0.8)";
      flakes.forEach(f => {
        ctx.beginPath();
        ctx.arc(f.x, f.y, f.r, 0, Math.PI * 2);
        ctx.fill();
        f.y += f.s;
        if (f.y > canvas.height) { f.y = -5; f.x = Math.random() * canvas.width; }
      });
      requestAnimationFrame(drawSnow);
    }
    window.addEventListener("resize", resize);
    resize();
    drawSnow();
    setMode("vip");
  </script>
</body>
