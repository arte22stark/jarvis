# jarvis
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>J.A.R.V.I.S. Ultimate OS</title>
<style>
  body { background: #030712; color: #38bdf8; font-family: 'Segoe UI', sans-serif; display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; padding: 12px; }
  .hud { border: 1px solid #0284c7; background: #0a1122; border-radius: 16px; max-width: 740px; width: 100%; padding: 22px; box-shadow: 0 0 40px rgba(56,189,248,0.25); text-align: center; }
  .top { display: flex; justify-content: space-between; align-items: center; font-size: 12px; color: #7dd3fc; border-bottom: 1px solid #1e3a8a; padding-bottom: 8px; margin-bottom: 14px; letter-spacing: 1px; }
  .core { width: 95px; height: 95px; border-radius: 50%; margin: 5px auto 14px; border: 3px solid #38bdf8; box-shadow: 0 0 22px #38bdf8, inset 0 0 18px #38bdf8; display: flex; align-items: center; justify-content: center; font-weight: bold; font-size: 11px; letter-spacing: 1.5px; transition: 0.3s; }
  .speaking { transform: scale(1.1); border-color: #00ffcc; box-shadow: 0 0 40px #00ffcc, inset 0 0 25px #00ffcc; color: #00ffcc; }
  .listening { border-color: #ef4444; box-shadow: 0 0 40px #ef4444, inset 0 0 25px #ef4444; color: #ef4444; }
  #log { background: #020617; border: 1px solid #1e293b; border-radius: 10px; height: 220px; overflow-y: auto; padding: 14px; text-align: left; font-size: 14px; margin-bottom: 12px; line-height: 1.55; }
  .u { color: #facc15; margin-bottom: 6px; } .a { color: #e0f2fe; margin-bottom: 10px; }
  canvas { background: #020617; border: 1px solid #0284c7; border-radius: 8px; margin-bottom: 12px; display: none; width: 100%; max-width: 680px; height: 190px; }
  .row { display: flex; gap: 6px; flex-wrap: wrap; }
  input { flex: 1; min-width: 200px; padding: 11px; background: #0f172a; border: 1px solid #38bdf8; color: #fff; border-radius: 8px; font-size: 14px; }
  button { padding: 11px 14px; background: #38bdf8; color: #030712; border: none; border-radius: 8px; font-weight: bold; cursor: pointer; font-size: 13px; }
  button:hover { background: #7dd3fc; }
  .mic { background: #ef4444; color: #fff; }
  .mic.on { background: #22c55e; color: #030712; }
  .hl { background: #facc15; color: #030712; }
  .chips { display: flex; flex-wrap: wrap; gap: 6px; justify-content: center; margin-top: 12px; }
  .chip { background: #0f172a; border: 1px solid #1e3a8a; color: #7dd3fc; padding: 5px 11px; border-radius: 15px; font-size: 11.5px; cursor: pointer; }
</style>
</head>
<body>
<div class="hud">
  <div class="top"><span>J.A.R.V.I.S. ULTIMATE OS — ARTEMIS EDITION</span><span id="clk">ONLINE</span></div>
  <div id="core" class="core">J.A.R.V.I.S.</div>
  <div id="log"><div class="a"><strong>J.A.R.V.I.S.:</strong> Good evening, Artemis. All systems online. Click <strong>🎤 Voice Mode</strong> to speak in English, ask any question, or type <em>plot rsdl</em>.</div></div>
  <canvas id="graph" width="680" height="190"></canvas>
  <div class="row">
    <input type="text" id="cmd" placeholder="Say or type: 'Jarvis, explain quantum tunneling', 'plot sin(x)', 'open github'..." onkeydown="if(event.key==='Enter') run()">
    <button onclick="run()">Send</button>
    <button class="hl" onclick="explainHighlight()">📋 Explain Highlight</button>
    <button class="mic" id="micBtn" onclick="toggleVoice()">🎤 Voice Mode</button>
  </div>
  <div class="chips">
    <span class="chip" onclick="q('Jarvis, give me a status report')">📊 Status Report</span>
    <span class="chip" onclick="q('plot rsdl')">⚛️ Plot R.S.D.L. Core</span>
    <span class="chip" onclick="q('plot sin(x) * x')">📈 Plot x·sin(x)</span>
    <span class="chip" onclick="q('open github')">💻 Open GitHub</span>
    <span class="chip" onclick="q('open chess')">♟️ Open Chess</span>
  </div>
</div>

<script>
let continuousVoice = false, recognition = null;
let messages = [{ role: "system", content: "You are J.A.R.V.I.S., a superintelligent, witty AI assistant created for Artemis, a 14-year-old theoretical physics researcher and coder. Keep answers concise, smart, and conversational. Reply in English unless Artemis speaks Greek." }];
const log = document.getElementById('log'), core = document.getElementById('core'), cvs = document.getElementById('graph'), ctx = cvs.getContext('2d');
setInterval(() => { document.getElementById('clk').innerText = new Date().toLocaleTimeString(); }, 1000);

function say(txt, resumeMic = false) {
  log.innerHTML += `<div class="a"><strong>J.A.R.V.I.S.:</strong> ${txt}</div>`;
  log.scrollTop = log.scrollHeight;
  if ('speechSynthesis' in window) {
    window.speechSynthesis.cancel();
    const u = new SpeechSynthesisUtterance(txt.replace(/[*#`]/g, ''));
    u.lang = /[α-ωΑ-Ω]/.test(txt) ? 'el-GR' : 'en-US';
    u.pitch = 0.92; u.rate = 1.05;
    u.onstart = () => core.classList.add('speaking');
    u.onend = () => { core.classList.remove('speaking'); if (resumeMic && continuousVoice) startListening(); };
    window.speechSynthesis.speak(u);
  } else if (resumeMic && continuousVoice) startListening();
}

function q(t) { document.getElementById('cmd').value = t; run(); }

async function run(customText, fromVoice = false) {
  const inp = document.getElementById('cmd'), raw = (customText || inp.value).trim();
  if (!raw) return;
  log.innerHTML += `<div class="u"><strong>Artemis:</strong> ${raw}</div>`;
  log.scrollTop = log.scrollHeight;
  if (!customText) inp.value = '';
  const low = raw.toLowerCase();

  if (low.includes('stop listening') || low.includes('stop voice')) {
    continuousVoice = false; document.getElementById('micBtn').classList.remove('on');
    document.getElementById('micBtn').innerText = "🎤 Voice Mode"; say("Voice mode deactivated.", false); return;
  }
  if (low.startsWith('plot ')) { drawPlot(raw.slice(5).trim(), fromVoice); return; }
  if (low.startsWith('calc ')) {
    try {
      const expr = raw.slice(5).replace(/\^/g, '**').replace(/sqrt/g, 'Math.sqrt').replace(/sin/g, 'Math.sin').replace(/cos/g, 'Math.cos');
      say(`The result is ${Function('"use strict";return (' + expr + ')')()}.`, fromVoice);
    } catch { say("Invalid math expression.", fromVoice); }
    return;
  }
  if (low.includes('open github')) { window.open("https://github.com", "_blank"); say("Opening GitHub.", fromVoice); return; }
  if (low.includes('open chess')) { window.open("https://chess.com", "_blank"); say("Launching Chess.com.", fromVoice); return; }

  core.innerText = "THINKING...";
  messages.push({ role: "user", content: raw });
  if (messages.length > 10) messages = [messages[0], ...messages.slice(-8)];

  try {
    const res = await fetch('https://pollinations.ai', {
      method: 'POST', headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ messages: messages, model: 'openai' })
    });
    if (!res.ok) throw new Error();
    const reply = await res.text();
    core.innerText = "J.A.R.V.I.S."; messages.push({ role: "assistant", content: reply });
    say(reply, fromVoice);
  } catch (e) {
    core.innerText = "J.A.R.V.I.S."; say("Network interruption. Please try again.", fromVoice);
  }
}

async function explainHighlight() {
  let sel = window.getSelection().toString().trim();
  if (!sel && navigator.clipboard) { try { sel = (await navigator.clipboard.readText()).trim(); } catch {} }
  if (!sel) sel = prompt("Paste the highlighted text (Ctrl+V) for J.A.R.V.I.S. to explain:");
  if (sel) run(`Explain clearly and concisely what this highlighted text means: "${sel}"`);
}

function drawPlot(fnStr, fromVoice = false) {
  cvs.style.display = 'block'; ctx.clearRect(0, 0, cvs.width, cvs.height);
  const w = cvs.width, h = cvs.height, midX = w / 2, midY = h / 2, scale = 35;
  ctx.strokeStyle = '#1e293b'; ctx.beginPath(); ctx.moveTo(0, midY); ctx.lineTo(w, midY); ctx.moveTo(midX, 0); ctx.lineTo(midX, h); ctx.stroke();
  const isRSDL = fnStr.toLowerCase().includes('rsdl');
  const jsExpr = isRSDL ? '1 - (x*x)/(Math.pow(Math.abs(x),3) + 0.15)' :
    fnStr.replace(/\^/g, '**').replace(/sin/g, 'Math.sin').replace(/cos/g, 'Math.cos').replace(/tan/g, 'Math.tan').replace(/exp/g, 'Math.exp').replace(/sqrt/g, 'Math.sqrt');
  ctx.strokeStyle = '#00ffcc'; ctx.lineWidth = 2.5; ctx.beginPath();
  let first = true;
  for (let px = 0; px < w; px++) {
    const x = (px - midX) / scale;
    try {
      const y = Function('x', `"use strict";return (${jsExpr})`)(x);
      if (isFinite(y)) { const py = midY - y * scale; if (first) { ctx.moveTo(px, py); first = false; } else ctx.lineTo(px, py); }
    } catch { say("Unable to plot function.", fromVoice); return; }
  }
  ctx.stroke();
  say(`Plotted graph for ${isRSDL ? 'the R.S.D.L. core metric' : fnStr}.`, fromVoice);
}

function toggleVoice() {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  if (!SR) { say("Voice recognition not supported in this browser."); return; }
  continuousVoice = !continuousVoice; const btn = document.getElementById('micBtn');
  if (continuousVoice) { btn.classList.add('on'); btn.innerText = "🟢 Listening..."; startListening(); }
  else { btn.classList.remove('on'); btn.innerText = "🎤 Voice Mode"; if (recognition) recognition.stop(); core.classList.remove('listening'); core.innerText = "J.A.R.V.I.S."; }
}

function startListening() {
  const SR = window.SpeechRecognition || window.webkitSpeechRecognition;
  recognition = new SR(); recognition.lang = 'en-US';
  core.classList.add('listening'); core.innerText = "LISTENING";
  recognition.onresult = (e) => { core.classList.remove('listening'); core.innerText = "J.A.R.V.I.S."; run(e.results[0][0].transcript, true); };
  recognition.onerror = () => { core.classList.remove('listening'); core.innerText = "J.A.R.V.I.S."; if (continuousVoice) setTimeout(startListening, 800); };
}
</script>
</body>
</html>

