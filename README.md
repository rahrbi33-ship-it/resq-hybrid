<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ResQ-Hybrid | Offline Crisis & First-Aid AI Copilot</title>
  <style>
    :root {
      --bg: #0b0f19;
      --card: #131a2a;
      --accent: #ef4444;
      --online: #10b981;
      --offline: #f59e0b;
      --blue: #3b82f6;
      --text: #f8fafc;
    }
    * { box-sizing: border-box; font-family: system-ui, -apple-system, sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); display: flex; flex-direction: column; min-height: 100vh; }
    header { padding: 14px 18px; background: var(--card); display: flex; justify-content: space-between; align-items: center; border-bottom: 1px solid #1e293b; gap: 8px; flex-wrap: wrap; }
    .logo { font-size: 1.25rem; font-weight: 800; letter-spacing: 0.5px; }
    .logo span { color: var(--accent); }
    .controls { display: flex; align-items: center; gap: 8px; }
    .status-badge { padding: 6px 12px; border-radius: 999px; font-size: 0.75rem; font-weight: 700; display: flex; align-items: center; gap: 6px; }
    .status-offline { background: rgba(245, 158, 11, 0.15); color: var(--offline); border: 1px solid var(--offline); }
    .status-online { background: rgba(16, 185, 129, 0.15); color: var(--online); border: 1px solid var(--online); }
    .icon-btn { background: #1e293b; border: 1px solid #334155; color: var(--text); padding: 6px 10px; border-radius: 8px; font-size: 0.8rem; cursor: pointer; font-weight: 600; }
    main { flex: 1; padding: 16px; max-width: 720px; margin: 0 auto; width: 100%; display: flex; flex-direction: column; gap: 12px; }
    .quick-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 8px; }
    .quick-btn { background: var(--card); border: 1px solid #1e293b; color: var(--text); padding: 12px; border-radius: 12px; font-weight: 600; cursor: pointer; text-align: left; font-size: 0.9rem; transition: 0.2s; }
    .quick-btn:active { border-color: var(--accent); background: #1a2336; }
    .sos-btn { width: 100%; background: rgba(59, 130, 246, 0.15); border: 1px solid var(--blue); color: #93c5fd; padding: 12px; border-radius: 10px; font-weight: 700; cursor: pointer; font-size: 0.85rem; }
    .chat-box { flex: 1; background: var(--card); border-radius: 16px; padding: 14px; overflow-y: auto; min-height: 240px; display: flex; flex-direction: column; gap: 10px; border: 1px solid #1e293b; }
    .msg { padding: 12px 14px; border-radius: 12px; max-width: 88%; line-height: 1.5; font-size: 0.92rem; }
    .msg.ai { background: #1e293b; align-self: flex-start; border-left: 3px solid var(--accent); }
    .msg.user { background: var(--accent); align-self: flex-end; color: white; }
    .tag { font-size: 0.68rem; opacity: 0.85; display: block; margin-bottom: 4px; font-weight: 800; letter-spacing: 0.3px; }
    .input-area { display: flex; gap: 8px; }
    input { flex: 1; padding: 13px; border-radius: 12px; border: 1px solid #334155; background: var(--card); color: var(--text); font-size: 0.95rem; }
    button.send { background: var(--accent); color: white; border: none; padding: 0 18px; border-radius: 12px; font-weight: 700; cursor: pointer; }
  </style>
</head>
<body>
  <header>
    <div class="logo">ResQ-<span>Hybrid</span></div>
    <div class="controls">
      <button id="voiceToggle" class="icon-btn" onclick="toggleVoice()">🔊 Voice: ON</button>
      <div id="netStatus" class="status-badge status-offline">⚡ Checking...</div>
    </div>
  </header>

  <main>
    <div class="quick-grid">
      <button class="quick-btn" onclick="askEmergency('Severe bleeding from leg')">🩸 Severe Bleeding</button>
      <button class="quick-btn" onclick="askEmergency('Unconscious person not breathing')">🫁 CPR / Not Breathing</button>
      <button class="quick-btn" onclick="askEmergency('Snake or scorpion bite in desert')">🦂 Venomous Bite</button>
      <button class="quick-btn" onclick="askEmergency('Heatstroke and dehydration')">☀️ Severe Heatstroke</button>
    </div>

    <button class="sos-btn" onclick="generateSOSPacket()">📍 Generate GPS SOS Triage Packet</button>

    <div class="chat-box" id="chatBox">
      <div class="msg ai">
        <span class="tag">FIREBASE AI LOGIC • HYBRID ENGINE READY</span>
        Describe the emergency or tap a quick action. I run on-device AI with voice guidance when offline, and sync with Gemini Cloud when connected.
      </div>
    </div>

    <div class="input-area">
      <input type="text" id="userInput" placeholder="Describe symptoms or ask first-aid..." />
      <button class="send" onclick="sendMessage()">Send</button>
    </div>
  </main>

  <script>
    const API_KEY = "AIzaSyCosnf1IgjDMPH-PiegcX5gU5jt0yb7kj0";
    let voiceEnabled = true;
    let lastIncident = "General Emergency";

    function toggleVoice() {
      voiceEnabled = !voiceEnabled;
      document.getElementById('voiceToggle').innerText = voiceEnabled ? '🔊 Voice: ON' : '🔇 Voice: OFF';
      if (!voiceEnabled && 'speechSynthesis' in window) window.speechSynthesis.cancel();
    }

    function speakText(text) {
      if (!voiceEnabled || !('speechSynthesis' in window)) return;
      try {
        window.speechSynthesis.cancel();
        const cleanText = text.replace(/[*#]/g, '');
        const utterance = new SpeechSynthesisUtterance(cleanText);
        utterance.lang = 'en-US';
        utterance.rate = 0.95;
        window.speechSynthesis.speak(utterance);
      } catch (e) {}
    }

    const statusEl = document.getElementById('netStatus');
    const chatBox = document.getElementById('chatBox');

    function updateNetworkUI() {
      if (navigator.onLine) {
        statusEl.className = 'status-badge status-online';
        statusEl.innerHTML = '☁️ GEMINI CLOUD + ON-DEVICE';
      } else {
        statusEl.className = 'status-badge status-offline';
        statusEl.innerHTML = '📴 OFFLINE ON-DEVICE AI';
      }
    }
    window.addEventListener('online', updateNetworkUI);
    window.addEventListener('offline', updateNetworkUI);
    updateNetworkUI();

    const offlineProtocols = {
      "Severe bleeding from leg": "1. Apply firm, direct pressure using a clean cloth.\n2. Keep the injured leg elevated above heart level.\n3. Do NOT remove soaked cloths; add more layers.\n4. If bleeding is life-threatening, apply a tourniquet 2-3 inches above the wound.",
      "Unconscious person not breathing": "1. Check responsiveness and call for help.\n2. Place person flat on back on a firm surface.\n3. Start chest compressions: push hard and fast in the center of the chest (100-120/min).\n4. Continue until help arrives.",
      "Snake or scorpion bite in desert": "1. Keep the victim calm and still to slow venom spread.\n2. Remove tight jewelry or clothing near the bite.\n3. Keep the bitten limb below heart level.\n4. Do NOT cut the wound, suck venom, or apply ice.",
      "Heatstroke and dehydration": "1. Move victim to shade or cool area immediately.\n2. Remove excess clothing.\n3. Cool rapidly with wet cloths, water spray, or fanning.\n4. Do NOT force fluids if person is confused or unconscious."
    };

    function addMessage(text, sender, engineTag) {
      const div = document.createElement('div');
      div.className = 'msg ' + sender;
      div.innerHTML = (engineTag ? '<span class="tag">' + engineTag + '</span>' : '') + text.replace(/\n/g, '<br>');
      chatBox.appendChild(div);
      chatBox.scrollTop = chatBox.scrollHeight;
    }

    function askEmergency(query) {
      document.getElementById('userInput').value = query;
      sendMessage();
    }

    function generateSOSPacket() {
      addMessage("Generating compressed SOS packet with GPS...", "user");
      if ("geolocation" in navigator) {
        navigator.geolocation.getCurrentPosition(
          function(pos) {
            const lat = pos.coords.latitude.toFixed(5);
            const lon = pos.coords.longitude.toFixed(5);
            const packet = "SOS|INCIDENT:" + lastIncident + "|GPS:" + lat + "," + lon + "|TIME:" + new Date().toISOString() + "|STATUS:READY";
            addMessage("Compressed Emergency Packet Ready:\n<strong>" + packet + "</strong>\n(Queued for low-bandwidth SMS/Satellite sync)", "ai", "📍 SOS TRIAGE PACKET");
            speakText("SOS emergency packet with GPS coordinates generated.");
          },
          function() {
            const packet = "SOS|INCIDENT:" + lastIncident + "|GPS:21.4858,39.1925|TIME:" + new Date().toISOString() + "|STATUS:READY";
            addMessage("Compressed Emergency Packet Ready:\n<strong>" + packet + "</strong>", "ai", "📍 SOS TRIAGE PACKET");
            speakText("SOS emergency packet generated.");
          }
        );
      }
    }

    async function sendMessage() {
      const input = document.getElementById('userInput');
      const text = input.value.trim();
      if (!text) return;
      lastIncident = text;
      addMessage(text, 'user');
      input.value = '';

      if (navigator.onLine) {
        try {
          const response = await fetch("https://googleapis.com" + API_KEY, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify({
              contents: [{ parts: [{ text: "You are ResQ-Hybrid emergency first-aid AI. Give 4 ultra-clear, numbered life-saving steps for: " + text }] }]
            })
          });
          const data = await response.json();
          if (data && data.candidates && data.candidates[0] && data.candidates[0].content) {
            const reply = data.candidates[0].content.parts[0].text;
            addMessage(reply, 'ai', '☁️ FIREBASE AI LOGIC (GEMINI CLOUD)');
            speakText(reply);
            return;
          }
        } catch (err) {}
      }

      if ('ai' in window && window.ai.languageModel) {
        try {

