<!DOCTYPE html>
<html lang="uz">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>MTCNA Study Platform</title>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&family=Sora:wght@300;400;600;800&display=swap" rel="stylesheet">
<style>
  :root {
    --bg: #0a0e1a;
    --surface: #111827;
    --surface2: #1a2234;
    --border: #1e2d47;
    --accent: #00d4ff;
    --accent2: #7c3aed;
    --success: #10b981;
    --danger: #ef4444;
    --warning: #f59e0b;
    --text: #e2e8f0;
    --text-dim: #64748b;
    --text-mid: #94a3b8;
    --glow: 0 0 20px rgba(0,212,255,0.15);
  }
  * { margin:0; padding:0; box-sizing:border-box; }
  body {
    font-family: 'Sora', sans-serif;
    background: var(--bg);
    color: var(--text);
    min-height: 100vh;
    overflow-x: hidden;
  }
  body::before {
    content:'';
    position:fixed; top:0; left:0; right:0; bottom:0;
    background: radial-gradient(ellipse at 20% 20%, rgba(0,212,255,0.04) 0%, transparent 60%),
                radial-gradient(ellipse at 80% 80%, rgba(124,58,237,0.04) 0%, transparent 60%);
    pointer-events:none; z-index:0;
  }

  /* ── HEADER ── */
  .header {
    position: sticky; top:0; z-index:100;
    background: rgba(10,14,26,0.9);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid var(--border);
    padding: 14px 28px;
    display: flex; align-items:center; gap:16px;
  }
  .logo { font-family:'JetBrains Mono',monospace; font-size:1.1rem; color:var(--accent); font-weight:700; }
  .logo span { color:var(--text-dim); }
  .header-right { margin-left:auto; display:flex; align-items:center; gap:12px; }
  .streak-badge {
    background: linear-gradient(135deg,#7c3aed22,#00d4ff22);
    border:1px solid var(--border);
    border-radius:8px; padding:6px 14px;
    font-size:.8rem; color:var(--accent);
    font-family:'JetBrains Mono',monospace;
  }

  /* ── LAYOUT ── */
  .app { position:relative; z-index:1; max-width:1200px; margin:0 auto; padding:28px 20px; }

  /* ── DASHBOARD ── */
  .stats-row { display:grid; grid-template-columns:repeat(4,1fr); gap:14px; margin-bottom:28px; }
  .stat-card {
    background:var(--surface); border:1px solid var(--border);
    border-radius:14px; padding:18px;
    position:relative; overflow:hidden;
    transition: transform .2s, box-shadow .2s;
  }
  .stat-card:hover { transform:translateY(-2px); box-shadow:var(--glow); }
  .stat-card::before {
    content:''; position:absolute; top:0; left:0; right:0; height:2px;
    background:linear-gradient(90deg,var(--accent),var(--accent2));
  }
  .stat-num { font-size:2rem; font-weight:800; font-family:'JetBrains Mono',monospace; }
  .stat-label { font-size:.75rem; color:var(--text-dim); margin-top:4px; letter-spacing:.05em; text-transform:uppercase; }

  /* ── DAYS GRID ── */
  .section-title {
    font-size:.7rem; letter-spacing:.15em; text-transform:uppercase;
    color:var(--text-dim); margin-bottom:14px; font-family:'JetBrains Mono',monospace;
  }
  .days-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(340px,1fr)); gap:14px; margin-bottom:32px; }
  .day-card {
    background:var(--surface); border:1px solid var(--border);
    border-radius:16px; padding:20px; cursor:pointer;
    transition: all .25s; position:relative; overflow:hidden;
  }
  .day-card.locked { opacity:.45; cursor:not-allowed; }
  .day-card.completed { border-color: rgba(16,185,129,.35); }
  .day-card.completed::before {
    content:''; position:absolute; inset:0;
    background:linear-gradient(135deg,rgba(16,185,129,.05),transparent);
    pointer-events:none;
  }
  .day-card.active { border-color:rgba(0,212,255,.4); box-shadow:var(--glow); }
  .day-card:not(.locked):hover { transform:translateY(-3px); box-shadow:0 8px 32px rgba(0,0,0,.4); }
  .day-header { display:flex; align-items:center; gap:10px; margin-bottom:12px; }
  .day-num {
    width:34px; height:34px; border-radius:10px;
    display:flex; align-items:center; justify-content:center;
    font-family:'JetBrains Mono',monospace; font-size:.85rem; font-weight:700;
  }
  .day-num.done { background:rgba(16,185,129,.15); color:var(--success); }
  .day-num.current { background:rgba(0,212,255,.15); color:var(--accent); }
  .day-num.lock { background:rgba(100,116,139,.1); color:var(--text-dim); }
  .day-title { font-weight:600; font-size:.95rem; }
  .day-topics { display:flex; flex-wrap:wrap; gap:6px; margin-bottom:12px; }
  .topic-tag {
    background:rgba(124,58,237,.12); border:1px solid rgba(124,58,237,.2);
    color:#a78bfa; font-size:.7rem; padding:3px 8px; border-radius:6px;
    font-family:'JetBrains Mono',monospace;
  }
  .day-progress { display:flex; align-items:center; gap:8px; }
  .prog-bar { flex:1; height:4px; background:var(--border); border-radius:2px; overflow:hidden; }
  .prog-fill { height:100%; border-radius:2px; transition:width .5s; }
  .prog-fill.done { background:var(--success); }
  .prog-fill.active { background:var(--accent); }
  .prog-fill.locked { background:var(--text-dim); }
  .prog-pct { font-size:.72rem; font-family:'JetBrains Mono',monospace; color:var(--text-dim); min-width:32px; text-align:right; }
  .status-icon { margin-left:auto; font-size:1.1rem; }

  /* ── STUDY VIEW ── */
  .study-view { display:none; }
  .back-btn {
    display:inline-flex; align-items:center; gap:8px;
    color:var(--text-dim); font-size:.85rem; cursor:pointer;
    margin-bottom:24px; transition:color .2s;
    background:none; border:none; font-family:'Sora',sans-serif;
  }
  .back-btn:hover { color:var(--accent); }

  .topics-panel {
    background:var(--surface); border:1px solid var(--border);
    border-radius:16px; padding:24px; margin-bottom:24px;
  }
  .topics-panel h2 { font-size:1.3rem; font-weight:800; margin-bottom:6px; }
  .topics-panel .subtitle { color:var(--text-mid); font-size:.85rem; margin-bottom:20px; }

  .topic-list { list-style:none; }
  .topic-item {
    display:flex; align-items:flex-start; gap:12px;
    padding:12px 0; border-bottom:1px solid var(--border);
  }
  .topic-item:last-child { border-bottom:none; }
  .topic-cb {
    width:20px; height:20px; border-radius:6px;
    border:2px solid var(--border); cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    flex-shrink:0; margin-top:2px;
    transition: all .2s; background:transparent;
  }
  .topic-cb.checked { background:var(--success); border-color:var(--success); }
  .topic-content { flex:1; }
  .topic-name { font-weight:600; font-size:.95rem; }
  .topic-detail { font-size:.8rem; color:var(--text-dim); margin-top:4px; line-height:1.5; }
  .subtopics { margin-top:8px; list-style:none; }
  .subtopic { font-size:.78rem; color:var(--text-mid); padding:3px 0 3px 12px;
    border-left:2px solid var(--border); margin-left:4px; }

  .start-test-btn {
    width:100%; padding:14px; border-radius:12px;
    background:linear-gradient(135deg,var(--accent),var(--accent2));
    border:none; color:#fff; font-size:1rem; font-weight:700;
    cursor:pointer; margin-top:20px; font-family:'Sora',sans-serif;
    transition: opacity .2s, transform .2s;
  }
  .start-test-btn:hover { opacity:.9; transform:scale(1.01); }
  .start-test-btn:disabled { opacity:.4; cursor:not-allowed; transform:none; }

  /* ── TEST VIEW ── */
  .test-view { display:none; }
  .test-header { display:flex; align-items:center; justify-content:space-between; margin-bottom:24px; }
  .test-progress-text { font-family:'JetBrains Mono',monospace; font-size:.85rem; color:var(--text-dim); }
  .test-score-live { font-family:'JetBrains Mono',monospace; font-size:.85rem; color:var(--accent); }

  .question-card {
    background:var(--surface); border:1px solid var(--border);
    border-radius:16px; padding:28px; margin-bottom:16px;
  }
  .question-num { font-size:.72rem; color:var(--text-dim); font-family:'JetBrains Mono',monospace;
    text-transform:uppercase; letter-spacing:.1em; margin-bottom:10px; }
  .question-text { font-size:1.05rem; font-weight:600; line-height:1.6; margin-bottom:20px; }
  .options { display:grid; gap:10px; }
  .option-btn {
    padding:14px 18px; border-radius:10px;
    border:1px solid var(--border); background:var(--surface2);
    color:var(--text); text-align:left; cursor:pointer;
    font-size:.9rem; font-family:'Sora',sans-serif;
    transition: all .15s;
  }
  .option-btn:hover:not(:disabled) { border-color:rgba(0,212,255,.4); background:rgba(0,212,255,.05); }
  .option-btn.correct { border-color:var(--success); background:rgba(16,185,129,.1); color:var(--success); }
  .option-btn.wrong { border-color:var(--danger); background:rgba(239,68,68,.1); color:var(--danger); }
  .option-btn.selected { border-color:var(--accent); background:rgba(0,212,255,.08); }
  .option-btn:disabled { cursor:default; }

  .explain-box {
    background:rgba(124,58,237,.08); border:1px solid rgba(124,58,237,.2);
    border-radius:10px; padding:14px 16px; margin-top:14px;
    font-size:.85rem; color:#c4b5fd; line-height:1.6; display:none;
  }
  .next-btn {
    margin-top:14px; padding:12px 28px; border-radius:10px;
    background:var(--accent); border:none; color:#0a0e1a;
    font-weight:700; cursor:pointer; font-family:'Sora',sans-serif;
    display:none; font-size:.9rem; transition:opacity .2s;
  }
  .next-btn:hover { opacity:.85; }

  /* ── RESULT VIEW ── */
  .result-view { display:none; text-align:center; }
  .result-circle {
    width:160px; height:160px; border-radius:50%;
    margin:0 auto 24px; display:flex; align-items:center; justify-content:center;
    flex-direction:column; position:relative;
  }
  .result-circle.pass { 
    background:radial-gradient(circle,rgba(16,185,129,.2),transparent);
    border:3px solid var(--success); box-shadow:0 0 40px rgba(16,185,129,.3);
  }
  .result-circle.fail { 
    background:radial-gradient(circle,rgba(239,68,68,.2),transparent);
    border:3px solid var(--danger); box-shadow:0 0 40px rgba(239,68,68,.3);
  }
  .result-pct { font-size:2.8rem; font-weight:800; font-family:'JetBrains Mono',monospace; }
  .result-pct.pass { color:var(--success); }
  .result-pct.fail { color:var(--danger); }
  .result-sub { font-size:.8rem; color:var(--text-dim); margin-top:4px; }
  .result-msg { font-size:1.4rem; font-weight:700; margin-bottom:8px; }
  .result-detail { color:var(--text-mid); font-size:.9rem; margin-bottom:28px; }
  .result-actions { display:flex; gap:12px; justify-content:center; flex-wrap:wrap; }
  .btn-primary {
    padding:12px 28px; border-radius:10px;
    background:linear-gradient(135deg,var(--accent),var(--accent2));
    border:none; color:#fff; font-weight:700; cursor:pointer;
    font-family:'Sora',sans-serif; font-size:.95rem; transition:opacity .2s;
  }
  .btn-primary:hover { opacity:.85; }
  .btn-secondary {
    padding:12px 28px; border-radius:10px;
    background:var(--surface); border:1px solid var(--border);
    color:var(--text); font-weight:600; cursor:pointer;
    font-family:'Sora',sans-serif; font-size:.95rem; transition:all .2s;
  }
  .btn-secondary:hover { border-color:var(--accent); color:var(--accent); }

  /* ── AI CHAT ── */
  .ai-fab {
    position:fixed; bottom:28px; right:28px; z-index:200;
    width:56px; height:56px; border-radius:50%;
    background:linear-gradient(135deg,var(--accent),var(--accent2));
    border:none; cursor:pointer; display:flex; align-items:center; justify-content:center;
    box-shadow:0 4px 24px rgba(0,212,255,.4); transition:transform .2s;
    font-size:1.3rem;
  }
  .ai-fab:hover { transform:scale(1.1); }

  .ai-panel {
    position:fixed; bottom:96px; right:28px; z-index:200;
    width:380px; max-width:calc(100vw - 40px);
    background:var(--surface); border:1px solid var(--border);
    border-radius:20px; overflow:hidden;
    box-shadow:0 20px 60px rgba(0,0,0,.6);
    display:none; flex-direction:column;
    max-height:520px;
    animation: slideUp .25s ease;
  }
  @keyframes slideUp { from{opacity:0;transform:translateY(20px)} to{opacity:1;transform:translateY(0)} }
  .ai-panel.open { display:flex; }
  .ai-header {
    padding:16px 18px; border-bottom:1px solid var(--border);
    display:flex; align-items:center; gap:10px;
  }
  .ai-dot { width:8px; height:8px; border-radius:50%; background:var(--success);
    box-shadow:0 0 6px var(--success); animation:pulse 2s infinite; }
  @keyframes pulse { 0%,100%{opacity:1} 50%{opacity:.4} }
  .ai-title { font-weight:700; font-size:.9rem; }
  .ai-sub { font-size:.72rem; color:var(--text-dim); margin-top:1px; }
  .close-ai { margin-left:auto; background:none; border:none; color:var(--text-dim);
    cursor:pointer; font-size:1.1rem; transition:color .2s; }
  .close-ai:hover { color:var(--text); }

  .ai-msgs { flex:1; overflow-y:auto; padding:14px; display:flex; flex-direction:column; gap:10px; }
  .ai-msgs::-webkit-scrollbar { width:4px; }
  .ai-msgs::-webkit-scrollbar-thumb { background:var(--border); border-radius:2px; }

  .msg { max-width:88%; }
  .msg.user { align-self:flex-end; }
  .msg.ai { align-self:flex-start; }
  .msg-bubble {
    padding:10px 14px; border-radius:14px; font-size:.85rem; line-height:1.55;
  }
  .msg.user .msg-bubble { background:rgba(0,212,255,.15); border:1px solid rgba(0,212,255,.2); color:var(--text); }
  .msg.ai .msg-bubble { background:var(--surface2); border:1px solid var(--border); color:var(--text); }
  .msg-time { font-size:.65rem; color:var(--text-dim); margin-top:4px; text-align:right; }

  .ai-input-row {
    padding:12px 14px; border-top:1px solid var(--border);
    display:flex; gap:8px; align-items:center;
  }
  .ai-input {
    flex:1; background:var(--surface2); border:1px solid var(--border);
    border-radius:10px; padding:10px 14px; color:var(--text);
    font-family:'Sora',sans-serif; font-size:.85rem; outline:none;
    transition:border-color .2s;
  }
  .ai-input:focus { border-color:rgba(0,212,255,.4); }
  .ai-input::placeholder { color:var(--text-dim); }
  .ai-send {
    width:36px; height:36px; border-radius:8px;
    background:var(--accent); border:none; cursor:pointer;
    display:flex; align-items:center; justify-content:center;
    color:#0a0e1a; font-size:1rem; transition:opacity .2s;
  }
  .ai-send:hover { opacity:.8; }
  .ai-send:disabled { opacity:.4; cursor:not-allowed; }

  .typing-indicator { display:flex; gap:4px; padding:10px 14px; }
  .typing-dot { width:6px; height:6px; background:var(--text-dim); border-radius:50%; animation:typing 1.4s infinite; }
  .typing-dot:nth-child(2) { animation-delay:.2s; }
  .typing-dot:nth-child(3) { animation-delay:.4s; }
  @keyframes typing { 0%,60%,100%{transform:translateY(0)} 30%{transform:translateY(-6px)} }

  /* responsive */
  @media(max-width:640px) {
    .stats-row { grid-template-columns:repeat(2,1fr); }
    .days-grid { grid-template-columns:1fr; }
    .ai-panel { width:calc(100vw - 40px); right:20px; }
  }
</style>
</head>
<body>

<div class="header">
  <div class="logo">MTCNA<span>/study</span></div>
  <div id="headerDay" style="font-size:.82rem;color:var(--text-dim)"></div>
  <div class="header-right">
    <div class="streak-badge" id="streakBadge">🔥 0 kun streak</div>
  </div>
</div>

<!-- DASHBOARD -->
<div class="app" id="dashView">
  <div class="stats-row">
    <div class="stat-card">
      <div class="stat-num" id="statDays">0/21</div>
      <div class="stat-label">Kunlar bajarildi</div>
    </div>
    <div class="stat-card">
      <div class="stat-num" id="statTopics">0</div>
      <div class="stat-label">Mavzular o'rganildi</div>
    </div>
    <div class="stat-card">
      <div class="stat-num" id="statTests">0</div>
      <div class="stat-label">Testlar o'tildi</div>
    </div>
    <div class="stat-card">
      <div class="stat-num" id="statAvg">—</div>
      <div class="stat-label">O'rtacha ball</div>
    </div>
  </div>
  <div class="section-title">// MTCNA — 21 KUNLIK DASTUR</div>
  <div class="days-grid" id="daysGrid"></div>
</div>

<!-- STUDY VIEW -->
<div class="app study-view" id="studyView">
  <button class="back-btn" onclick="showDash()">← Asosiy sahifa</button>
  <div class="topics-panel" id="topicsPanel"></div>
</div>

<!-- TEST VIEW -->
<div class="app test-view" id="testView">
  <button class="back-btn" onclick="showStudy()">← Mavzularga qaytish</button>
  <div class="test-header">
    <span class="test-progress-text" id="testProgressText">Savol 1/25</span>
    <span class="test-score-live" id="testScoreLive">✓ 0</span>
  </div>
  <div id="questionContainer"></div>
</div>

<!-- RESULT VIEW -->
<div class="app result-view" id="resultView">
  <div id="resultContent"></div>
</div>

<!-- AI FAB -->
<button class="ai-fab" onclick="toggleAI()" title="AI Yordamchi">🤖</button>

<div class="ai-panel" id="aiPanel">
  <div class="ai-header">
    <div>
      <div style="display:flex;align-items:center;gap:8px">
        <div class="ai-dot"></div>
        <div class="ai-title">MTCNA AI Yordamchi</div>
      </div>
      <div class="ai-sub">MikroTik bo'yicha savollar bering</div>
    </div>
    <button class="close-ai" onclick="toggleAI()">✕</button>
  </div>
  <div class="ai-msgs" id="aiMsgs">
    <div class="msg ai">
      <div class="msg-bubble">Salom! Men MTCNA bo'yicha AI yordamchiman. MikroTik, RouterOS, tarmoq protokollari haqida istalgan savolingizni bering. 🚀</div>
    </div>
  </div>
  <div class="ai-input-row">
    <input class="ai-input" id="aiInput" placeholder="Savolingizni yozing..." onkeydown="if(event.key==='Enter')sendAI()">
    <button class="ai-send" id="aiSendBtn" onclick="sendAI()">➤</button>
  </div>
</div>

<script>
// ═══════════════════════════════════════════════════════
// DATA
// ═══════════════════════════════════════════════════════

const DAYS = [
  {
    day:1,
    title:"MikroTik & RouterOS Asoslari",
    topics:[
      {
        name:"MikroTik tarixi va mahsulotlari",
        detail:"RouterOS versiyalari, litsenziya darajalari (L0-L6), hardware arxitekturasi",
        subs:["CHR (Cloud Hosted Router)","RouterBOARD turlari","CCR, CRS, hAP, RB seriyalari"]
      },
      {
        name:"RouterOS ga kirish usullari",
        detail:"Winbox, WebFig, SSH/Telnet, console, MAC-Telnet",
        subs:["Winbox yuklab olish va ulash","IP va MAC orqali ulanish","Default login: admin/blank"]
      },
      {
        name:"RouterOS interfeysi",
        detail:"Menu tuzilishi, toolbar, Quick Set",
        subs:["Winbox layout","Safe mode","Terminal buyruqlari"]
      },
      {
        name:"Litsenziya tizimi",
        detail:"Trial, L0-L6 farqlari, sotib olish va faollashtirish",
        subs:["MikroTik account","License key import","CHR pay-as-you-go"]
      }
    ]
  },
  {
    day:2,
    title:"DHCP va IP Manzillash",
    topics:[
      {
        name:"IP manzil asoslari",
        detail:"IPv4 tuzilishi, subnet mask, CIDR notation, private IP rangelari",
        subs:["Class A/B/C tarmoqlar","Subnet hisoblash","/24, /25, /26 va boshqalar"]
      },
      {
        name:"IP Address konfiguratsiya",
        detail:"Interface ga IP berish, IP Pool yaratish",
        subs:["ip address add","ip address print","Interface tanlash"]
      },
      {
        name:"DHCP Server",
        detail:"DHCP server yaratish, pool, lease time, options",
        subs:["ip dhcp-server setup","DHCP Network","Static lease (binding)","DHCP options (DNS, gateway)"]
      },
      {
        name:"DHCP Client",
        detail:"WAN ga DHCP client ulash, release/renew",
        subs:["ip dhcp-client add","Status monitoring","Override DNS"]
      }
    ]
  },
  {
    day:3,
    title:"NAT va Routing Asoslari",
    topics:[
      {
        name:"Static Routing",
        detail:"Routing table, default gateway, static route qo'shish",
        subs:["ip route add","Route distance","Check-gateway","Route monitoring"]
      },
      {
        name:"NAT (Network Address Translation)",
        detail:"Srcnat, Dstnat, Masquerade farqlari",
        subs:["ip firewall nat","Masquerade (dynamic IP uchun)","src-nat (static IP uchun)","Port forwarding (dstnat)"]
      },
      {
        name:"NAT amaliyot",
        detail:"Internet ulash sxemasi, LAN dan WAN ga chiqish",
        subs:["Out-interface tanlash","NAT chain","Action: masquerade vs src-nat","Hairpin NAT"]
      }
    ]
  },
  {
    day:4,
    title:"Firewall Filter",
    topics:[
      {
        name:"Firewall asoslari",
        detail:"Stateful firewall, packet flow diagrammasi",
        subs:["INPUT, OUTPUT, FORWARD chains","Connection tracking","Conntrack states: new, established, related, invalid"]
      },
      {
        name:"Firewall qoidalar",
        detail:"Rule yaratish, tartib, action turlari",
        subs:["Accept, Drop, Reject, Jump","Rule order muhimligi","Src/dst address, port","Protocol: TCP, UDP, ICMP"]
      },
      {
        name:"Asosiy himoya sxemalari",
        detail:"Router himoyasi, LAN himoyasi, bog'liq connection qabul qilish",
        subs:["Drop invalid","Accept established,related","Input chain - router himoyasi","Forward chain - LAN himoyasi"]
      }
    ]
  },
  {
    day:5,
    title:"Wireless Asoslari",
    topics:[
      {
        name:"Wi-Fi standartlari",
        detail:"802.11 a/b/g/n/ac/ax, chastotalar, kanal kengliklar",
        subs:["2.4 GHz vs 5 GHz","Kanal tanlov","Channel width: 20/40/80 MHz","MIMO, beam forming"]
      },
      {
        name:"MikroTik Wireless konfiguratsiya",
        detail:"Wireless interface sozlash, SSID, security profile",
        subs:["interface wireless","Security profile yaratish","WPA2 PSK sozlash","Band va country sozlash"]
      },
      {
        name:"Wireless Bridge va AP",
        detail:"Access Point rejimi, bridge port, wireless client",
        subs:["AP bridge mode","Station mode","WDS","Nstreme va NV2 protokollari"]
      }
    ]
  },
  {
    day:6,
    title:"Bridge va Switching",
    topics:[
      {
        name:"Bridge asoslari",
        detail:"L2 va L3 farqi, bridge table, MAC learning",
        subs:["bridge add","bridge port add","STP/RSTP","Bridge settings: ageing, priority"]
      },
      {
        name:"VLAN asoslari",
        detail:"VLAN nima, 802.1Q taging, trunk va access portlar",
        subs:["VLAN ID (1-4094)","Tagged vs untagged","VLAN on bridge","Interface VLAN"]
      },
      {
        name:"CRS/CSS switching",
        detail:"Hardware switching, switch chip, port isolation",
        subs:["Switch chip qoidalari","VLAN table","Port VLAN ID","Ingress/Egress filtering"]
      }
    ]
  },
  {
    day:7,
    title:"Tunneling — PPP, PPPoE, L2TP",
    topics:[
      {
        name:"PPP Asoslari",
        detail:"PPP protokoli, authentication (PAP/CHAP/MSCHAPv2)",
        subs:["PPP profiles","Secrets","IP pool for PPP","Compression va encryption"]
      },
      {
        name:"PPPoE",
        detail:"PPPoE server va client konfiguratsiya",
        subs:["pppoe-server sozlash","pppoe-client (WAN)","Service name","AC name"]
      },
      {
        name:"L2TP va PPTP",
        detail:"VPN tunnel yaratish, client va server",
        subs:["L2TP server","L2TP client","PPTP (eskirgan)","IPsec bilan L2TP"]
      }
    ]
  },
  {
    day:8,
    title:"Tunneling — SSTP, OpenVPN, EoIP",
    topics:[
      {
        name:"SSTP (Secure Socket Tunneling Protocol)",
        detail:"SSL/TLS asosida VPN, 443 port",
        subs:["Certificate yaratish","SSTP server","SSTP client","Windows bilan ulash"]
      },
      {
        name:"OpenVPN",
        detail:"MikroTik da OpenVPN sozlash",
        subs:["Certificate infrastrukturasi","Server sozlash","Client config (.ovpn)","UDP vs TCP rejim"]
      },
      {
        name:"EoIP (Ethernet over IP)",
        detail:"Tunnel ID, L2 connectivity over L3",
        subs:["EoIP tunnel yaratish","Bridge ga qo'shish","Keepalive","Mtu sozlash"]
      }
    ]
  },
  {
    day:9,
    title:"Bandwidth Management — Queues",
    topics:[
      {
        name:"Simple Queue",
        detail:"Target, max-limit, burst, time schedule",
        subs:["Upload va download limit","Per-connection queue","Burst rate/limit/threshold","Queue tree vs simple"]
      },
      {
        name:"Queue Tree",
        detail:"Hierarhik QoS, parent-child, PCQ",
        subs:["Global-in / Global-out","Mark connection","PCQ (Per Connection Queue)","Bandwidth sharing"]
      },
      {
        name:"Firewall Mangle",
        detail:"Paketlarni belgilash, routing mark, priority",
        subs:["Mark connection","Mark packet","Mark routing","DSCP/ToS belgilash"]
      }
    ]
  },
  {
    day:10,
    title:"Routing — OSPF va BGP",
    topics:[
      {
        name:"OSPF asoslari",
        detail:"Link State protokoli, area, DR/BDR saylov",
        subs:["Router ID","Area 0 (backbone)","Neighbor holati","OSPF cost hisoblash","LSA turlari"]
      },
      {
        name:"OSPF MikroTik da",
        detail:"OSPF instance, area, network, neighbor",
        subs:["routing ospf instance add","routing ospf area","routing ospf network","redistribute connected"]
      },
      {
        name:"BGP asoslari",
        detail:"Path Vector protokoli, AS number, iBGP/eBGP",
        subs:["AS number (ASN)","BGP peer","Route reflector","BGP attributes: AS-path, MED, Local-pref","BGP community"]
      }
    ]
  },
  {
    day:11,
    title:"MPLS",
    topics:[
      {
        name:"MPLS asoslari",
        detail:"Label switching, LDP, LSP, FEC",
        subs:["Label (0-1048575)","LDP (Label Distribution Protocol)","LSP (Label Switched Path)","MPLS header"]
      },
      {
        name:"MPLS MikroTik da",
        detail:"MPLS enable, LDP konfiguratsiya",
        subs:["mpls ldp interface","mpls forwarding-table","Traffic Engineering","MPLS VPN asoslari"]
      }
    ]
  },
  {
    day:12,
    title:"Hotspot & User Management",
    topics:[
      {
        name:"Hotspot setup",
        detail:"Hotspot wizard, DNS name, walled garden",
        subs:["ip hotspot setup","Hotspot interface","SSL sertifikat","Hotspot login page sozlash"]
      },
      {
        name:"Hotspot foydalanuvchilari",
        detail:"User, profile, rate limit, session limit",
        subs:["Hotspot user","User profile (upload/download)","Session timeout","Shared users"]
      },
      {
        name:"User Manager (RADIUS)",
        detail:"RADIUS server, NAS, billing",
        subs:["User Manager o'rnatish","RADIUS client","Profile va plan","Voucher generatsiya"]
      }
    ]
  },
  {
    day:13,
    title:"Monitoring & Troubleshooting",
    topics:[
      {
        name:"MikroTik monitoring vositalari",
        detail:"Torch, bandwidth test, ping, traceroute",
        subs:["tool torch","tool bandwidth-test","ping (TTL, packet size)","traceroute","Netwatch"]
      },
      {
        name:"Log tizimi",
        detail:"Log kategoriyalar, log server, syslog",
        subs:["system logging action","Log topics: firewall, routing","Remote syslog (UDP 514)","Log da filter qidirish"]
      },
      {
        name:"SNMP",
        detail:"SNMP v1/v2c/v3, OID, community, trap",
        subs:["ip snmp set","SNMP get/walk","Community string","SNMP manager (The Dude)"]
      }
    ]
  },
  {
    day:14,
    title:"IPv6 Asoslari",
    topics:[
      {
        name:"IPv6 tuzilishi",
        detail:"128-bit manzil, prefix, loopback, link-local",
        subs:["2001::/32 - global","fe80::/10 - link-local","::1 - loopback","EUI-64 interface ID"]
      },
      {
        name:"IPv6 MikroTik da",
        detail:"IPv6 address berish, DHCPv6, NDP",
        subs:["ipv6 address add","DHCPv6 server/client","Router Advertisement","ND (Neighbor Discovery)","IPv6 firewall"]
      }
    ]
  },
  {
    day:15,
    title:"IPsec",
    topics:[
      {
        name:"IPsec asoslari",
        detail:"AH va ESP protokollari, tunnel va transport rejim",
        subs:["IKE (Internet Key Exchange)","Phase 1 (ISAKMP SA)","Phase 2 (IPsec SA)","ESP: encryption + auth","AH: faqat auth"]
      },
      {
        name:"IPsec MikroTik da",
        detail:"Policy, proposal, peer, profile, identity",
        subs:["ip ipsec policy","ip ipsec proposal","ip ipsec peer","Preshared key vs certificate","Site-to-site tunnel"]
      }
    ]
  },
  {
    day:16,
    title:"The Dude & WinBox Ilg'or",
    topics:[
      {
        name:"The Dude",
        detail:"Network monitoring tool, avtomatik topologiya",
        subs:["The Dude server MikroTik da","Probe turlari (ping, tcp, snmp)","Xarita yaratish","Notification sozlash"]
      },
      {
        name:"Winbox ilg'or",
        detail:"Import/export, terminal, script",
        subs:["Winbox session","Config export/import (rsc fayl)","System reset","Safe mode ishlatish"]
      }
    ]
  },
  {
    day:17,
    title:"RouterOS Scripting",
    topics:[
      {
        name:"Script asoslari",
        detail:"RouterOS scripting syntax, o'zgaruvchilar, shart operatorlari",
        subs:["local variable","global variable",":if :else :while :for",":put, :log",":delay"]
      },
      {
        name:"Scheduler & Triggers",
        detail:"Avtomatik vazifalar, event trigger, netwatch",
        subs:["system scheduler add","On-startup script","Netwatch host","Trigger on interface up/down"]
      }
    ]
  },
  {
    day:18,
    title:"CAPsMAN (Wireless Controller)",
    topics:[
      {
        name:"CAPsMAN asoslari",
        detail:"Controller va CAP, configuration provision",
        subs:["CAPsMAN manager sozlash","CAP (Controlled AP)","Datapath (bridge vs local forwarding)","Channel sozlash","Security profile"]
      },
      {
        name:"CAPsMAN amaliyot",
        detail:"Ko'p AP ni boshqarish, roaming, provisioning",
        subs:["Common Name filter","Master config","Provisioning qoida","Client roaming","CAPs mode"]
      }
    ]
  },
  {
    day:19,
    title:"Amaliy Laboratoriyalar",
    topics:[
      {
        name:"LAB-1: To'liq uy tarmog'i",
        detail:"WAN, LAN, WiFi, DHCP, NAT, Firewall, QoS",
        subs:["ISP dan IP olish (DHCP/PPPoE)","LAN IP: 192.168.1.0/24","NAT Masquerade","Firewall asosiy qoidalar","Simple queue: 10Mbps limit"]
      },
      {
        name:"LAB-2: VPN server",
        detail:"L2TP/IPsec VPN server yaratish",
        subs:["PPP profile va secret","L2TP server enable","IPsec proposal","Firewall UDP 1701, 500, 4500","Windows client ulash"]
      },
      {
        name:"LAB-3: Hotspot",
        detail:"Mehmonxona/cafe uchun captive portal",
        subs:["Hotspot interface ajratish","DNS name sozlash","User profile: 5Mbps","Voucher generatsiya","Walled garden: google.com"]
      }
    ]
  },
  {
    day:20,
    title:"MTCNA Imtihon Tayyorligi — Qism 1",
    topics:[
      {
        name:"Kuchsiz tomonlar takrorlash",
        detail:"1-10 kunlarni qayta ko'rib chiqing",
        subs:["Firewall zanjir va actionlar","NAT turlari","DHCP server/client farqi","Routing protokollari","Wireless sozlash"]
      },
      {
        name:"Tez-tez chalkashtiradigan mavzular",
        detail:"MTCNA imtihonida ko'p xato keladigan mavzular",
        subs:["Masquerade vs src-nat","Bridge port vs switch port","Queue tree vs simple queue","PPPoE server vs client","EoIP vs GRE"]
      }
    ]
  },
  {
    day:21,
    title:"MTCNA Imtihon Tayyorligi — Qism 2 (Final)",
    topics:[
      {
        name:"11-19 kunlarni takrorlash",
        detail:"OSPF, BGP, IPsec, IPv6, scripting",
        subs:["OSPF DR/BDR saylov sharti","BGP AS-path manipulation","IPsec Phase 1 va 2","IPv6 prefix turlari","Scheduler cron syntax"]
      },
      {
        name:"Imtihon strategiyasi",
        detail:"MTCNA imtihon formati va maslahatlar",
        subs:["18 savol, 60% passing score","Online proctored yoki test center","Vaqt: 60 daqiqa","Noaniq savolni o'tkazib keting","RouterOS versiya: 7.x savollari ko'p"]
      }
    ]
  }
];

// ═══════════════════════════════════════════════════════
// TEST QUESTIONS DATABASE
// ═══════════════════════════════════════════════════════

const ALL_QUESTIONS = {
  1: [
    {q:"MikroTik RouterOS litsenziya Level 6 ning asosiy afzalligi nima?",opts:["Faqat 1 ta tunnel","Cheksiz RADIUS foydalanuvchilari","Cheksiz har qanday feature","60 kun trial"],ans:2,exp:"Level 6 — barcha featurelar cheksiz, jumladan tunnellar, hotspot foydalanuvchilari va RADIUS."},
    {q:"Winbox qaysi portdan foydalanadi?",opts:["TCP 80","TCP 8291","UDP 1194","TCP 443"],ans:1,exp:"Winbox MikroTik bilan TCP 8291 port orqali ulanadi."},
    {q:"RouterOS ga MAC-Telnet qachon ishlatiladi?",opts:["IP manzil yo'q bo'lganda","Wireless orqali","VPN tunnel orqali","Faqat debug uchun"],ans:0,exp:"MAC-Telnet qurilmaning IP manzili bo'lmasa ham, L2 da to'g'ridan to'g'ri ulanish imkonini beradi."},
    {q:"CHR (Cloud Hosted Router) nima?",opts:["Maxsus hardware qurilma","Virtual mashinada ishlovchi RouterOS","Bulutli xizmat","Mikrotik kompaniyasining nomi"],ans:1,exp:"CHR — VMware, VirtualBox, Hyper-V, KVM kabi virtual muhitlarda ishlaydigan RouterOS versiyasi."},
    {q:"RouterOS Safe Mode dan qachon chiqiladi?",opts:["Reboot qilganda","Ctrl+X bosganda","Muddati tugaganda (9 daqiqa default)","Hamma javoblar to'g'ri"],ans:2,exp:"Safe mode da o'zgarishlar saqlanadi, lekin ulanish uzilsa 9 daqiqadan keyin eski konfiguratsiyaga qaytadi."},
    {q:"MikroTik WebFig qaysi portda ishlaydi?",opts:["TCP 80","TCP 8080","TCP 443","TCP 8291"],ans:0,exp:"WebFig standart HTTP port 80 da ishlaydi (SSL bilan 443)."},
    {q:"RouterOS konsol orqali kirishda default foydalanuvchi nomi nima?",opts:["root","administrator","admin","mikrotik"],ans:2,exp:"Default foydalanuvchi nomi 'admin', parol esa bo'sh (blank)."},
    {q:"Level 4 litsenziyada maksimum nechta wireless interface bo'lishi mumkin?",opts:["1","2","5","Cheksiz"],ans:0,exp:"Level 4 da 1 ta wireless interface ruxsat etilgan."},
    {q:"RouterOS ning qaysi versiyasi hozir asosiy (LTS)?",opts:["v6.x","v7.x","v5.x","v8.x"],ans:1,exp:"RouterOS v7 hozirgi asosiy va MTCNA imtihonida ko'p savol shu versiyadan."},
    {q:"Winbox da 'Neighbours' tab nima uchun ishlatiladi?",opts:["Routing tableни ko'rish","Tarmoqdagi MikroTik qurilmalarni topish","Wireless clientlarni ko'rish","DHCP leaseni ko'rish"],ans:1,exp:"Winbox Neighbours tab — lokal tarmoqdagi barcha MikroTik qurilmalarni avtomatik topib ko'rsatadi."},
    {q:"RouterOS da 'export' buyrug'i nima qiladi?",opts:["Konfiguratsiyani script faylga chiqaradi","Log faylini yuklab oladi","IP manzillarni ro'yxatlaydi","Routerni reboot qiladi"],ans:0,exp:"'export' buyrug'i konfiguratsiyani .rsc format script fayliga chiqaradi, keyinchalik 'import' bilan tiklanadi."},
    {q:"Qaysi qurilma RouterOS ishlatmaydi?",opts:["RouterBOARD hAP lite","CCR1036","CRS326","CSS326"],ans:3,exp:"CSS326 — MikroTik SwOS ishlatadi, RouterOS emas. CSS = Cloud Smart Switch (SwOS)."},
    {q:"MikroTik 'The Dude' nima?",opts:["Routing protokoli","Network monitoring dasturi","Hotspot login sahifasi","VPN protokoli"],ans:1,exp:"The Dude — MikroTik tomonidan ishlab chiqilgan bepul tarmoq monitoring va topologiya dasturi."},
    {q:"RouterOS da SSH qaysi portda ishlaydi?",opts:["TCP 22","TCP 23","TCP 2222","TCP 8022"],ans:0,exp:"RouterOS SSH standart TCP 22 portida ishlaydi."},
    {q:"Level 0 litsenziya nima?",opts:["Cheksiz trial","24 soatlik trial","Faqat routing uchun","Hech qanday feature yo'q"],ans:1,exp:"Level 0 — 24 soatlik demo litsenziya, sotib olinmagan yangi qurilmalarda bo'ladi."},
    {q:"'system reset-configuration' buyrug'i nima qiladi?",opts:["Faqat IP larni o'chiradi","Barcha konfiguratsiyani factory default ga qaytaradi","Parolni reset qiladi","Routerni o'chiradi"],ans:1,exp:"Bu buyruq barcha konfiguratsiyani o'chirib, zavoddan chiqqan holatga qaytaradi."},
    {q:"MikroTik qurilmasiga Winbox bilan ulanganda 'Connect To' maydoniga nima yoziladi?",opts:["Faqat IP manzil","IP yoki MAC manzil","Hostname yoki IP","Faqat MAC manzil"],ans:1,exp:"Winbox 'Connect To' maydoniga IP manzil yoki MAC manzil (XX:XX:XX:XX:XX:XX formatida) yoziladi."},
    {q:"RouterOS da 'system identity' nima uchun?",opts:["IP manzil berish","Router nomini o'rnatish","Log yozish","SNMP uchun"],ans:1,exp:"System identity — routerning nomi (hostname), Winbox da ko'rinadi va identifikatsiya uchun ishlatiladi."},
    {q:"Qaysi protokol RouterOS da qurilmalarni avtomatik topishda ishlatiladi?",opts:["SNMP","CDP","MNDP (MikroTik Neighbor Discovery Protocol)","LLDP"],ans:2,exp:"MNDP — MikroTikka xos discovery protokoli, Winbox Neighbours va The Dude tomonidan ishlatiladi."},
    {q:"RouterBOARD hAP ac² ning asosiy xususiyati nima?",opts:["Faqat 2.4GHz","Dual-band 2.4+5GHz wireless","Faqat wired","10GbE port"],ans:1,exp:"hAP ac² — dual-band wireless router bo'lib, 2.4GHz va 5GHz tarmoqlarni qo'llab-quvvatlaydi."},
    {q:"RouterOS da package nima?",opts:["Firmware yangilanishi","Qo'shimcha funksionallik moduli","Litsenziya fayli","Konfiguratsiya fayli"],ans:1,exp:"Packagelar — RouterOS ga qo'shimcha imkoniyatlar (wireless, routing, ups, ppp va hokazo) qo'shadigan modullar."},
    {q:"'ipv6' package o'rnatilmasa nima bo'ladi?",opts:["Router ishlamaydi","IPv6 funksiyalari mavjud bo'lmaydi","NAT ishlamaydi","Wireless o'chadi"],ans:1,exp:"IPv6 — alohida package bo'lib, o'rnatilmasa IPv6 manzillash va routing mavjud bo'lmaydi."},
    {q:"Winbox da 'New Terminal' qayerda topiladi?",opts:["Tools menyusida","New Terminal tugmasi toolbar da","System menyusida","IP menyusida"],ans:1,exp:"Winbox toolbarida 'New Terminal' tugmasi mavjud, u CLI terminalini ochadi."},
    {q:"RouterOS upgrade qilish uchun qaysi menyu ishlatiladi?",opts:["System > Update","System > Packages","Files > Upload","System > Upgrade"],ans:1,exp:"System > Packages menyusida 'Check For Updates' yoki yangi package faylni yuklash orqali upgrade qilinadi."},
    {q:"MikroTik CHR uchun to'lov modeli qanday?",opts:["Faqat bir martalik to'lov","Free forever","Pay-as-you-go yoki p1/p10/pU litsenziyalar","Abonent to'lov yo'q"],ans:2,exp:"CHR P1 (1Gbps), P10 (10Gbps), PU (unlimited) litsenziyalari yoki pay-as-you-go (Amazon/Azure) orqali ishlatiladi."}
  ],
  2: [
    {q:"192.168.10.0/26 tarmoqdagi maksimal host soni nechta?",opts:["30","62","126","254"],ans:1,exp:"/26 subnet mask = 255.255.255.192, 64 adres (62 host, 1 network, 1 broadcast)."},
    {q:"DHCP server qaysi protokoldan foydalanadi?",opts:["TCP 67/68","UDP 67/68","TCP 80","UDP 53"],ans:1,exp:"DHCP UDP 67 (server) va UDP 68 (client) portlaridan foydalanadi."},
    {q:"RouterOS da DHCP server yaratish uchun qaysi wizard ishlatiladi?",opts:["ip dhcp-server wizard","ip dhcp-server setup","ip dhcp setup","dhcp new"],ans:1,exp:"'ip dhcp-server setup' buyrug'i DHCP serverini step-by-step sozlashga yordam beradi."},
    {q:"DHCP Lease Time default qancha?",opts:["30 daqiqa","10 daqiqa","12 soat","3 kun"],ans:0,exp:"MikroTik da DHCP lease time default 30 daqiqa, lekin amaliyotda ko'pincha 1 kun qilib o'rnatiladi."},
    {q:"Static DHCP lease nima?",opts:["IP ni vaqtincha berish","MAC manziliga asoslanib doim bir xil IP berish","Server IP ni o'zgartirish","DHCP o'chirish"],ans:1,exp:"Static lease — qurilmaning MAC manziliga doimiy (static) IP manzil bog'lash."},
    {q:"10.0.0.0/8 qaysi private IP rangiga kiradi?",opts:["Class A","Class B","Class C","Public"],ans:0,exp:"RFC 1918: 10.0.0.0/8 — Class A private, 172.16.0.0/12 — Class B, 192.168.0.0/16 — Class C."},
    {q:"DHCP Relay agent nima uchun kerak?",opts:["DHCP serverni tezlashtirish","Boshqa tarmoqdagi DHCP serverga so'rov yo'naltirish","IP ni yangilash","DNS sozlash uchun"],ans:1,exp:"DHCP Relay — client va server turli tarmoqda bo'lsa, so'rovni to'g'ri serverga yetkazib beradi."},
    {q:"RouterOS da 'ip address print' nima ko'rsatadi?",opts:["Barcha interface IP manzillari","Faqat WAN IP","Routing table","MAC manzillar"],ans:0,exp:"'ip address print' — barcha interfeyslarga berilgan IP manzillarni ro'yxatlaydi."},
    {q:"/30 subnet nechta host sig'diradi?",opts:["2","4","6","14"],ans:0,exp:"/30 = 4 adres (1 network, 1 broadcast, 2 host). Point-to-point linklarda ishlatiladi."},
    {q:"DHCP Option 3 nima?",opts:["DNS server","Default gateway","Domain name","Subnet mask"],ans:1,exp:"DHCP Option 3 — default gateway (router) manzilini klientga beradi."},
    {q:"APIPA manzil oralig'i qanday?",opts:["192.168.0.0/16","169.254.0.0/16","172.16.0.0/12","10.0.0.0/8"],ans:1,exp:"APIPA (Automatic Private IP Addressing) — DHCP server topilmasa Windows 169.254.x.x manzil oladi."},
    {q:"RouterOS da IP pool nima?",opts:["IP larni saqlash joyi","Berilishi mumkin bo'lgan IP manzillar diapazoni","Backup IP server","Gateway IP"],ans:1,exp:"IP Pool — DHCP server, Hotspot yoki PPP uchun avtomatik taqsimlanuvchi IP manzillar oralig'i."},
    {q:"DHCP Option 6 nima?",opts:["Default gateway","Domain name","DNS server","NTP server"],ans:2,exp:"DHCP Option 6 — klientga DNS server IP manzilini beradi."},
    {q:"255.255.255.128 subnet mask qaysi CIDR ga teng?",opts:["/24","/25","/26","/27"],ans:1,exp:"255.255.255.128 = binary 11111111.11111111.11111111.10000000 = /25 (25 ta 1)."},
    {q:"RouterOS da DHCP client qaysi interfeysa qo'shiladi?",opts:["LAN interfeys","WAN (internet) interfeys","Loopback","Barcha interfeyslarga"],ans:1,exp:"DHCP client odatda WAN (internet provider ga ulangan) interfeysa qo'shiladi."},
    {q:"Broadcast manzil 192.168.1.0/24 tarmoqda qaysi?",opts:["192.168.1.0","192.168.1.1","192.168.1.255","192.168.1.254"],ans:2,exp:"/24 broadcast = oxirgi oktet 255. 192.168.1.255 barcha hostlarga broadcast yuboradi."},
    {q:"DHCP server yaratishda 'gateway' qayerda ko'rsatiladi?",opts:["DHCP pool da","DHCP network da","DHCP lease da","IP address da"],ans:1,exp:"DHCP Network sozlamasida gateway (router IP) va DNS server ko'rsatiladi."},
    {q:"RouterOS 'ip dhcp-server lease print' nima ko'rsatadi?",opts:["Aktiv DHCP ijaralar","DHCP server sozlamalari","IP pool","Barcha hostlar"],ans:0,exp:"Bu buyruq joriy DHCP leaslar ro'yxatini (MAC, IP, hostname, muddati) ko'rsatadi."},
    {q:"172.20.0.0 qaysi private rangga kiradi?",opts:["Class A (10.0.0.0/8)","Class B (172.16.0.0/12)","Class C (192.168.0.0/16)","Public IP"],ans:1,exp:"172.16.0.0 - 172.31.255.255 oralig'i private Class B sifatida RFC 1918 da belgilangan."},
    {q:"DHCP lease renew jarayonida klient qanday muddatda so'rov yuboradi?",opts:["Lease muddati tugaganda","Muddatning 50% da","Muddatning 87.5% da","Har soatda"],ans:1,exp:"Klient avval muddatning 50% da (T1), keyinroq 87.5% da (T2) so'rov yuboradi."},
    {q:"RouterOS da DHCP serverga statik manzil qo'shishda nima kerak?",opts:["Faqat IP manzil","Faqat MAC manzil","MAC va IP manzil","Hostname va IP"],ans:2,exp:"Static lease uchun qurilmaning MAC manzili va unga bog'lanadigan IP manzil kerak."},
    {q:"/29 subnet nechta adres o'z ichiga oladi?",opts:["4","8","16","32"],ans:1,exp:"/29 = 2^(32-29) = 2^3 = 8 ta IP manzil (6 host + network + broadcast)."},
    {q:"DHCP ACK paketi nima?",opts:["Klientning so'rovi","Serverning rad etishi","Serverning tasdiqi","Klientning kashfiyot paketi"],ans:2,exp:"DHCP jarayoni: Discover → Offer → Request → ACK. ACK — server klientning so'rovini tasdiqlaydi."},
    {q:"RouterOS da bir xil interfeyga nechta IP manzil berish mumkin?",opts:["Faqat 1 ta","2 ta","10 ta","Cheksiz"],ans:3,exp:"RouterOS da bitta interfeyga cheksiz miqdorda IP manzil berish mumkin (secondary IP)."},
    {q:"DHCP Option 15 nima?",opts:["NTP server","Domain name","DNS server","Default gateway"],ans:1,exp:"DHCP Option 15 — klientga domain name (masalan, company.local) beradi."}
  ],
  3: [
    {q:"Default route nima?",opts:["0.0.0.0/0","255.255.255.255","127.0.0.1","192.168.0.0/16"],ans:0,exp:"0.0.0.0/0 — default route, barcha belgilanmagan trafikni ko'rsatilgan gatewayga yuboradi."},
    {q:"NAT Masquerade va Src-NAT ning farqi nima?",opts:["Hech farq yo'q","Masquerade dinamik IP uchun, Src-NAT statik IP uchun","Src-NAT tezroq","Masquerade faqat IPv6 da"],ans:1,exp:"Masquerade — WAN IP o'zgarganda avtomatik yangilanadi (DHCP). Src-NAT — statik IP da ishlaydi va tezroq."},
    {q:"Port forwarding RouterOS da qaysi NAT turida?",opts:["Src-NAT","Masquerade","Dst-NAT","Redirect"],ans:2,exp:"Dst-NAT (Destination NAT) — tashqi portga kelgan trafikni ichki servergа yo'naltiradi."},
    {q:"Static route qo'shishda 'distance' parametri nima?",opts:["Trafik tezligi","Administrative distance (yo'l ustunligi)","Hop count","Bandwidth"],ans:1,exp:"Distance — marshrut ustunligi, kichikroq = ustunroq. OSPF=110, BGP=20/200, static default=1."},
    {q:"RouterOS da 'ip route print' buyrug'i nima ko'rsatadi?",opts:["Barcha routerlar","Routing table","NAT qoidalar","ARP jadvali"],ans:1,exp:"'ip route print' — joriy routing jadvalini, shu jumladan connected, static va dynamic routelarni ko'rsatadi."},
    {q:"NAT chain 'srcnat' qachon ishlatiladi?",opts:["Tarmoqqa kirayotgan trafik uchun","Tarmoqdan chiqayotgan trafik uchun","Router ichidagi trafik","Hamma trafik"],ans:1,exp:"Srcnat (source NAT) — routerdan chiqayotgan paketlarning manba manzilini o'zgartiradi."},
    {q:"'ip route check-gateway' nima uchun?",opts:["Gateway ping qilish","Gateway mavjudligini monitoring qilish","Route o'chirish","Backup route aktiv qilish"],ans:1,exp:"Check-gateway ping yoki ARP bilan gatewayni tekshiradi, javob kelmasa route inactive bo'ladi."},
    {q:"Recursive routing nima?",opts:["Bir necha hopli route","Route ichida boshqa route ishlatish","Loop yaratish","BGP routing"],ans:1,exp:"Recursive routing — next-hop manzili bevosita connected bo'lmasa, u manzilni topish uchun routing table qayta tekshiriladi."},
    {q:"NAT da 'action=redirect' nima qiladi?",opts:["Trafikni tashqariga chiqaradi","Trafikni router o'ziga yo'naltiradi","Paketni drop qiladi","Connection yaratadi"],ans:1,exp:"Redirect — DST-NAT kabi, lekin paketni tashqi serverga emas, routerning o'ziga (local) yo'naltiradi. Transparent proxy da ishlatiladi."},
    {q:"ARP (Address Resolution Protocol) nima qiladi?",opts:["IP dan DNS aniqlaydi","IP dan MAC manzil aniqlaydi","MAC dan IP aniqlaydi","Routelarni yangilaydi"],ans:1,exp:"ARP — tarmoqdagi qurilmaning IP manzilini bilgan holda uning MAC manzilini aniqlaydi (L3 dan L2 ga)."},
    {q:"RouterOS da 'ip arp print' nima ko'rsatadi?",opts:["Barcha IP manzillar","ARP jadvali (IP-MAC bog'liqlik)","Connected routelar","DHCP leaslar"],ans:1,exp:"ARP jadvali — routerga ulangan qurilmalarning IP va MAC manzil juftliklarini ko'rsatadi."},
    {q:"Hairpin NAT nima uchun kerak?",opts:["WAN ip ni yashirish","LAN dan public IP ga ichki serverga ulanish","IPv6 support","VPN uchun"],ans:1,exp:"Hairpin NAT — LAN klientlari public IP/domain orqali ichki serverlarga ulana olishi uchun kerak."},
    {q:"Static route 'type=blackhole' nima qiladi?",opts:["Trafikni backup routega yuboradi","Trafikni drop qiladi, xato yubormasdan","Trafikni loopbackga yuboradi","NAT bajaradi"],ans:1,exp:"Blackhole route — belgilangan prefixga trafikni jimgina drop qiladi (null route). DDoS mitigation uchun foydali."},
    {q:"NAT da 'out-interface' parametri nima?",opts:["Paket qayerdan keldi","Paket qayerga ketadi (chiqish interfeysi)","Tezlik parametri","Port raqami"],ans:1,exp:"Out-interface — NAT qoidasi qaysi chiqish interfeysi orqali o'tuvchi trafikka tatbiq etilishini belgilaydi."},
    {q:"Route 'scope' parametri nima uchun?",opts:["Routing tezligi","Route ko'rinish diapazoni (recursive lookup uchun)","Hop count","Metric"],ans:1,exp:"Scope — recursive routing uchun: 30=interface, 40=loopback, 200=regular. Target scope kichik bo'lsa, route ko'rinadi."},
    {q:"Qaysi buyruq bilan router orqali internetga chiqish tekshiriladi?",opts:["ip route check","ping 8.8.8.8","traceroute google.com","Hamma javoblar to'g'ri"],ans:3,exp:"Internet ulanishni tekshirish uchun ping yoki traceroute ishlatiladi. 8.8.8.8 — Google DNS serveri."},
    {q:"NAT overloading nima?",opts:["Ko'p NAT serverlar","Bitta IP bilan ko'p internal hostlar internet chiqishi","NAT tezligi oshirish","Parallel NAT"],ans:1,exp:"NAT overloading (PAT/Masquerade) — ko'p ichki IP lari bitta tashqi IP orqali internet chiqadi, portlar yordamida farqlanadi."},
    {q:"'ip route add dst-address=0.0.0.0/0 gateway=1.1.1.1' nima qiladi?",opts:["Loopback route","Default gateway 1.1.1.1 orqali","1.1.1.1 ga static route","OSPF default route"],ans:1,exp:"Bu buyruq default route qo'shadi — barcha belgilanmagan trafik 1.1.1.1 (ISP gateway) orqali ketadi."},
    {q:"RouterOS da 'ip firewall nat' va 'ip firewall filter' qanday farqlanadi?",opts:["Hech farq yo'q","NAT manzil o'zgartiradi, filter bloklaydi/o'tkazadi","Filter tezroq","NAT IPv6 da"],ans:1,exp:"NAT (Network Address Translation) — manzillarni o'zgartiradi. Filter — trafikni accept/drop/reject qiladi."},
    {q:"Qaysi protokol ARP poisoning hujumida xavf ostida?",opts:["BGP","ARP","OSPF","DNS"],ans:1,exp:"ARP — stateless protokol, qurilmalar ko'r-ko'rona ARP replylarga ishonadi. Bu ARP poisoning/spoofing hujumiga yo'l ochadi."},
    {q:"NAT da 'action=masquerade' va 'action=src-nat to-addresses' qaysi birini tanlash kerak, agar ISP statik IP bersa?",opts:["Masquerade","src-nat to-addresses","Redirect","Dst-nat"],ans:1,exp:"Statik IP da src-nat tanlang — masqueradega qaraganda kamroq resurs sarflaydi va ISP IP o'zgarmaganda optimal."},
    {q:"RouterOS da gateway 'reachable' holati nima?",opts:["Gateway ping qilmayapti","Gateway ping bermoqda va ishlamoqda","Gateway disconnected","Gateway unknown"],ans:1,exp:"Reachable — check-gateway yoki ARP orqali gateway javob bermoqda, route active."},
    {q:"Port forwarding uchun qaysi chain ishlatiladi?",opts:["srcnat","dstnat","forward","input"],ans:1,exp:"Port forwarding — dstnat chain da, dst-port va protocol belgilab, to-addresses va to-ports ko'rsatiladi."},
    {q:"Route distance 1 va 110 bo'lsa, qaysi afzal?",opts:["110 — ko'p hop","1 — kichik distance ustunroq","Teng","Protocol turiga qarab"],ans:1,exp:"Administrative distance kichikroq bo'lsa, route ustunroq. 1 (static) > 110 (OSPF). Router 1 li routeni tanlaydi."},
    {q:"'ip firewall nat add chain=dstnat dst-port=3389 protocol=tcp action=dst-nat to-addresses=192.168.1.100' nima qiladi?",opts:["RDP portni bloklaydi","Tashqaridan 3389 portga kelgan trafikni 192.168.1.100 ga yo'naltiradi","Source portni o'zgartiradi","VPN ochadi"],ans:1,exp:"Bu RDP (3389) port forwarding — internet dan 3389 ga kelgan ulanishlar ichki 192.168.1.100 serverga yo'naltiriladi."}
  ],
  4: [
    {q:"Firewall INPUT chain nima uchun?",opts:["Routerdan chiquvchi trafik","Routerga kiruvchi trafik (router uchun)","LAN dan LAN ga","Barcha trafik"],ans:1,exp:"INPUT — routerning o'ziga yo'naltirilgan trafik (SSH, Winbox, ping to router) uchun."},
    {q:"Connection tracking 'established' holati nima?",opts:["Yangi connection","Ikki tomonlama ma'lumot almashinuvi bo'layotgan connection","Connection tugagan","Invalid paket"],ans:1,exp:"Established — connection o'rnatilgan va faol, ikki tomonlama paketlar almashinmoqda."},
    {q:"Firewall qoidalar tartib jihatidan qanday ishlaydi?",opts:["Oxirgi qoida ustunroq","Birinchi mos keladigan qoida bajariladi","Eng qattiq qoida ustunroq","Tartib muhim emas"],ans:1,exp:"Firewall — qoidalarni yuqoridan pastga ketma-ket tekshiradi, birinchi mos keladigan qoida bajariladi va tekshiruv to'xtaydi."},
    {q:"'action=reject' va 'action=drop' farqi nima?",opts:["Hech farq yo'q","Reject xato xabari yuboradi, drop jimgina o'chiradi","Drop tezroq","Reject faqat TCP da"],ans:1,exp:"Drop — paketni bildirmasdan o'chiradi. Reject — manbasiga ICMP/TCP RST xato xabari yuborib rad etadi."},
    {q:"Firewall FORWARD chain nima uchun?",opts:["Routerga keluvchi trafik","Routerdan o'tib ketuvchi trafik (LAN↔WAN)","Loopback trafik","VPN trafik"],ans:1,exp:"FORWARD — routerdan o'tib ketuvchi trafik (masalan LAN klientlari va internet o'rtasida)."},
    {q:"'connection-state=new' filterda nima ushlanadi?",opts:["Barcha paketlar","Birinchi marta yangi connection o'rnatayotgan paketlar","Faqat UDP","Established paketlar"],ans:1,exp:"New — connection tracking ko'rmagan yangi ulanishlar. SYN paketlar (TCP) yoki birinchi UDP paketlar."},
    {q:"Qaysi firewall qoidasi routerni TCP scan dan himoya qiladi?",opts:["input chain, drop all","input chain, drop new connections to non-allowed ports","forward chain, drop all","output chain, reject"],ans:1,exp:"INPUT chain da faqat ruxsat etilgan portlarga (Winbox 8291, SSH 22) new connection qabul qiling, qolganini drop."},
    {q:"'ip firewall filter' da 'log=yes' nima qiladi?",opts:["Trafikni bloklaydi","Mos kelgan paketni log ga yozadi","Trafik o'tishini tezlashtiradi","SNMP ga yuboradi"],ans:1,exp:"log=yes — qoidaga mos kelgan paketlar haqida ma'lumot system logga yoziladi."},
    {q:"'connection-state=invalid' paketlarni nima qilish kerak?",opts:["Qabul qilish","Drop qilish","Log qilish","Ignore"],ans:1,exp:"Invalid paketlar — connection tracking tizimi tushunmaydigan paketlar. Ularni drop qilish xavfsizlikni oshiradi."},
    {q:"Firewall Address List nima uchun ishlatiladi?",opts:["IP manzillarni guruhlash","Routing uchun","DHCP uchun","DNS cache"],ans:0,exp:"Address List — ko'p IP manzillarni bir guruhga jamlash, keyin firewall qoidalarida src/dst address-list sifatida ishlatish."},
    {q:"'protocol=tcp dst-port=80' qaysi trafikni ushlaydii?",opts:["DNS so'rovlar","HTTP trafik","HTTPS","SMTP"],ans:1,exp:"TCP port 80 = HTTP. HTTPS=443, DNS=53(UDP/TCP), SMTP=25."},
    {q:"Firewall Mangle nima uchun?",opts:["Trafikni bloklash","Paketlarni belgilash va o'zgartirish","NAT bajarish","IP berish"],ans:1,exp:"Mangle — paket headerlarini o'zgartirish, mark qo'shish (QoS, routing mark uchun), DSCP o'rnatish."},
    {q:"'src-address=192.168.1.0/24' firewall qoidasida nima ushlanadi?",opts:["Faqat 192.168.1.1","192.168.1.0/24 tarmoqidan keluvchi barcha trafik","192.168.1.255 ga keluvchi","Broadcast"],ans:1,exp:"Src-address 192.168.1.0/24 — manba IP 192.168.1.1 dan 192.168.1.254 gacha bo'lgan barcha paketlar."},
    {q:"Connection tracking 'related' holati misoli?",opts:["HTTP paket","FTP data connection (FTP control dan tug'ilgan)","BGP update","DHCP paket"],ans:1,exp:"Related — mavjud connectiondan tug'ilgan yangi connection. FTP active mode da data channel, ICMP error xabarlari."},
    {q:"Firewall qoidalarida 'in-interface=ether1' nima bildiradi?",opts:["ether1 dan chiqayotgan","ether1 dan kiruvchi paketlar","ether1 MAC manzili","ether1 ga ping"],ans:1,exp:"In-interface — paket qaysi interfeys orqali kirganini belgilaydi. Odatda WAN interfeysi ko'rsatiladi."},
    {q:"'jump' action nima qiladi?",opts:["Paketni drop qiladi","Ko'rsatilgan custom chain ga o'tadi","Log yozadi","Connection yaratadi"],ans:1,exp:"Jump — paketni ko'rsatilgan custom chain ga yo'naltiradi. Chain ishlov berib bo'lgach, return bilan qaytadi."},
    {q:"Brute force hujumidan himoya uchun qaysi usul samaraliroq?",opts:["Barcha trafikni drop","Port knock","Connection rate limit bilan ban","Firewall o'chirish"],ans:2,exp:"Connection rate limit — belgilangan vaqtda juda ko'p ulanish urinishlarini aniqlab, manba IP ni vaqtincha ban qilish."},
    {q:"'dst-address-type=local' firewall qoidasida nima ushlanadi?",opts:["Barcha trafik","Routerning o'z IP lariga yo'naltirilgan paketlar","LAN trafik","Broadcast"],ans:1,exp:"dst-address-type=local — router o'zining IP manzillariga kelayotgan paketlar (router himoyasi uchun foydali)."},
    {q:"Firewall raw table nima uchun?",opts:["NAT uchun","Connection tracking dan oldin ishlov berish (DDoS mitigation)","QoS uchun","VPN uchun"],ans:1,exp:"Raw table — connection tracking ishlashidan oldin paketlarga ishlov beradi, DDoS va IP spoofing dan himoya uchun juda samarali."},
    {q:"'limit=100/s burst=200' firewall qoidasida nima?",opts:["100 Mbps limit","1 sekundda 100 paket, vaqtincha 200 gacha burst ruxsat","100 connection","Hop count"],ans:1,exp:"Limit matcher — sekundiga 100 paket ruxsat, burst 200 (qisqa muddatda ko'proq o'tishiga ruxsat). ICMP flood himoyasi uchun."},
    {q:"Qaysi action paketni reject qilib ICMP 'host unreachable' yuboradi?",opts:["drop","reject with icmp-host-unreachable","reject with tcp-reset","accept"],ans:1,exp:"'reject with icmp-host-unreachable' — manbasiga ICMP destination host unreachable xabari yuboradi."},
    {q:"Layer 7 protocol filter nima?",opts:["L4 portlarga asoslangan","Application qatlam kontentiga asoslangan (regex) filter","MAC manzil filter","IP filter"],ans:1,exp:"L7 protocol — paket kontentini (payload) regex bilan tekshiradi. YouTube, Facebook, torrent bloklash uchun ishlatiladi."},
    {q:"'out-interface=pppoe-out1' forward chain qoidasida nima?",opts:["PPPoE dan kiruvchi trafik","PPPoE orqali chiquvchi trafik","PPPoE server","VPN tunnel"],ans:1,exp:"Out-interface — paket qaysi interfeys orqali chiqishini belgilaydi. pppoe-out1 = PPPoE WAN interfeysi."},
    {q:"Firewall qoidasining 'comment' maydoni nima uchun?",opts:["Tezlik oshirish","Texnik maqsad","Qoidaga izoh qo'yish","Monitoring"],ans:2,exp:"Comment — qoidaga matnli izoh qo'yish imkonini beradi. Konfiguratsiyani boshqalarga tushuntirish uchun muhim."},
    {q:"RouterOS da 'ip firewall export' nima ko'rsatadi?",opts:["Faqat filter qoidalar","NAT, filter va mangle qoidalar script ko'rinishida","Faqat NAT","Log fayllar"],ans:1,exp:"'ip firewall export' — barcha firewall qoidalarini (filter, nat, mangle, raw) qayta import qilish mumkin bo'lgan script ko'rinishida chiqaradi."}
  ],
  5: [
    {q:"2.4GHz Wi-Fi ning qancha overlapsiz kanal mavjud?",opts:["3","6","11","13"],ans:0,exp:"2.4GHz da faqat 1, 6, 11 kanallar bir-biriga overlap qilmaydi. Jami 13 kanal bor, lekin overlapsiz 3 ta."},
    {q:"802.11ac standart qaysi chastotada ishlaydi?",opts:["2.4 GHz","5 GHz","Ikkalasi ham","6 GHz"],ans:1,exp:"802.11ac (Wi-Fi 5) — faqat 5 GHz chastotada ishlaydi. 802.11ax (Wi-Fi 6) esa ikkalasida."},
    {q:"MikroTik wireless 'mode=ap bridge' nima?",opts:["Klient rejim","Access point rejimi","Bridge rejim (klientlarni bridge ga ulaydi)","Repeater"],ans:2,exp:"ap-bridge — access point rejimi, klientlar bridge portiga ulanadi. Ko'p klient qo'llab-quvvatlaydi."},
    {q:"WPA2 PSK da encryption turi qaysi?",opts:["DES","3DES","AES (CCMP)","RC4 (TKIP)"],ans:2,exp:"WPA2 AES (CCMP) encryption ishlatadi. WPA (1) TKIP ishlatgan, bu endi eskirgan va xavfli."},
    {q:"MikroTik 'station' wireless mode nima?",opts:["AP rejimi","Wi-Fi klient rejimi","Repeater","Bridge"],ans:1,exp:"Station mode — MikroTik qurilma boshqa AP ga klient sifatida ulanadi."},
    {q:"5GHz ning 2.4GHz dan ustunligi nima?",opts:["Uzoqroq masofa","Ko'proq kanal va kam interference","Qimmatroq","Tezroq autentifikatsiya"],ans:1,exp:"5GHz — ko'proq overlapsiz kanallar, kamroq interference (microwave, Bluetooth), lekin 2.4 ga qaraganda qisqa masofa."},
    {q:"SSID nima?",opts:["Security password","Wi-Fi tarmoq nomi","MAC manzil","IP manzil"],ans:1,exp:"SSID (Service Set Identifier) — Wi-Fi tarmoqning nomi, klientlar tarmoqni shu nom bilan topadi."},
    {q:"MikroTik 'nstreme' protokoli nima?",opts:["VPN protokoli","Proprietary wireless protokol (MikroTik link uchun)","Routing protokoli","QoS"],ans:1,exp:"Nstreme — MikroTik ning proprietary wireless protokoli, ikkala tomon MikroTik bo'lsa samarali P2P link uchun."},
    {q:"Wireless 'channel-width=20/40mhz-ht-above' nima bildiradi?",opts:["Faqat 20MHz","20 yoki 40MHz, extension channel yuqorida","40MHz faqat","80MHz"],ans:1,exp:"HT-Above — 40MHz da extension channel asosiy kanaldan yuqorida (above) joylashadi. HT-Below = pastda."},
    {q:"WDS (Wireless Distribution System) nima uchun?",opts:["WAN ulanish","AP larni simsiz bridge qilish","Klientlarga ulanish","VLAN segmentatsiya"],ans:1,exp:"WDS — ikkita AP ni simsiz bridge orqali ulash, simli kabel o'tkazib bo'lmaydigan joylarda tarmoqni kengaytirish."},
    {q:"MikroTik 'country' sozlamasi wireless da nima uchun?",opts:["Til sozlamasi","Mahalliy qoidalarga mos chastota va quvvatni avtomatik belgilash","IP manzil diapazoni","Vaqt zonasi"],ans:1,exp:"Country — har mamlakatda Wi-Fi uchun turli qoidalar (kanal, quvvat darajasi). To'g'ri mamlakat tanlash legallik uchun muhim."},
    {q:"'Scan list' wireless sozlamasida nima?",opts:["Klientlar ro'yxati","AP qaysi kanallarni skanerlashini belgilash","MAC filter","Security profile"],ans:1,exp:"Scan list — qidiruv uchun tekshiriladigan kanallar ro'yxati. Masalan, scan-list=1,6,11 faqat shu kanallarni skanerlaydi."},
    {q:"Access point da 'hide-ssid=yes' nima qiladi?",opts:["SSID ni shifrlaydi","Beacon frame da SSID ni yubormaslik","Klientlarga ko'rsatmaslik","Band o'chirish"],ans:1,exp:"Hide SSID — SSID ni broadcast qilmaydi, tarmoq 'ko'rinmas' bo'ladi. Lekin bu yetarli himoya emas."},
    {q:"MikroTik da 'security profile' nima?",opts:["Firewall profili","Wireless autentifikatsiya va encryption sozlamalari","VPN profili","QoS profili"],ans:1,exp:"Security profile — Wi-Fi uchun autentifikatsiya (WPA, WPA2), encryption (AES, TKIP) va parol sozlamalarini saqlaydi."},
    {q:"MIMO nima?",opts:["Multiple Input Single Output","Multiple Input Multiple Output (ko'p antenna)","MikroTik Interface Monitoring Overlay","Modulation index"],ans:1,exp:"MIMO — Multiple Input Multiple Output, bir vaqtda ko'p antenna orqali ko'p signal yo'li ishlatib tezlikni oshiradi."},
    {q:"802.11n maksimal nazariy tezligi (40MHz, 2 antenna)?",opts:["54 Mbps","150 Mbps","300 Mbps","600 Mbps"],ans:2,exp:"802.11n 40MHz + 2 MIMO stream = 300 Mbps nazariy maksimum. 1 stream = 150 Mbps."},
    {q:"Wireless 'frequency-mode=regulatory-domain' nima?",opts:["Barcha chastota ruxsat","Faqat tanlangan mamlakatda ruxsat etilgan chastotalar","Manual chastota","5GHz only"],ans:1,exp:"Regulatory domain — tanlangan 'country' ga mos rasmiy ruxsat etilgan chastotalar va quvvat darajalarini ishlatadi."},
    {q:"Client bridge mode da qanday muammo bo'lishi mumkin?",opts:["Tezlik past","Bir vaqtda faqat bitta MAC manzil o'tishi (NAT kerak)","Autentifikatsiya muammosi","Kanal muammosi"],ans:1,exp:"Station mode da MikroTik bir MAC bilan ulanadi — orqasidagi tarmoq uchun NAT yoki station-pseudobridge kerak."},
    {q:"TX Power wireless da nima?",opts:["Qabul quvvati","Uzatish quvvati (signal kuchi)","Tezlik","Kanal kenglik"],ans:1,exp:"TX Power — qurilmaning uzatish quvvati (dBm da). Oshirish masofani kengaytiradi, lekin qonun va interferensiya chegaralari bor."},
    {q:"CCQ (Client Connection Quality) nima?",opts:["Signal kuchi","Ulanish sifati ko'rsatkichi (0-100%)","Tezlik","Kanal band"],ans:1,exp:"CCQ — MikroTik simsiz ulanish sifatini 0-100% da ko'rsatadi. 100% = ideal, 80%+ = yaxshi."},
    {q:"'station-bridge' mode nima farq qiladi 'station' dan?",opts:["Hech farq yo'q","Bridge protocol qo'llab-quvvatlaydi, ko'p MAC o'tkazadi","Tezroq","IPv6 support"],ans:1,exp:"Station-bridge — AP bilan bridge protocol orqali ulanadi, orqasidagi barcha MAC manzillar o'tishi mumkin (NAT shart emas)."},
    {q:"Wi-Fi Protected Setup (WPS) nima?",opts:["Enterprise autentifikatsiya","Oddiy qurilmalarni PIN yoki tugma orqali ulash mexanizmi","MAC filter","RADIUS"],ans:1,exp:"WPS — parolni qo'lda kiritmasdan tugma bosish yoki PIN orqali qurilmani AP ga ulash. Ko'p zaifliklardan foydalanilgan."},
    {q:"MikroTik wireless 'registration-table' nima?",opts:["Litsenziya ro'yxati","AP ga ulangan klientlar ro'yxati","DHCP leaslar","Routing table"],ans:1,exp:"Registration table — hozirda AP ga ulangan barcha wireless klientlar ro'yxati (MAC, signal, tezlik, CCQ)."},
    {q:"5GHz da nechta overlapsiz 20MHz kanal bor (EU)?",opts:["3","8","19","25"],ans:2,exp:"5GHz (EU) da ~19 ta overlapsiz 20MHz kanal mavjud (U-NII-1, U-NII-2, U-NII-3 bandlari). Bu 2.4GHz dan ancha ko'p."},
    {q:"Wireless 'adaptive-noise-immunity' nima qiladi?",opts:["Signal kuchini oshiradi","Shovqin muhitda avtomatik sozlanib sifatni yaxshilaydi","Kanal o'zgartiradi","TX power kamaytiradi"],ans:1,exp:"Adaptive Noise Immunity — shovqinli muhitda antennani avtomatik sozlab, interference ta'sirini kamaytiradi."}
  ],
  6: [
    {q:"Bridge da STP nima uchun?",opts:["Tarmoq tezligini oshirish","Loop (halqa) oldini olish","VLAN yaratish","IP berish"],ans:1,exp:"STP (Spanning Tree Protocol) — ko'p switch/bridge bo'lganda yuzaga kelishi mumkin bo'lgan looplarni oldini oladi."},
    {q:"VLAN taging standart qaysi?",opts:["802.11","802.1Q","802.3","802.1X"],ans:1,exp:"IEEE 802.1Q — VLAN taging standartni belgilaydi, Ethernet frame ga 4 baytlik tag (VLAN ID) qo'shadi."},
    {q:"VLAN ID oralig'i qanday?",opts:["0-255","1-4094","1-65535","100-1000"],ans:1,exp:"VLAN ID 1 dan 4094 gacha. 0 va 4095 maxsus maqsadlar uchun. 1 — default VLAN ko'pchilik qurilmalarda."},
    {q:"Trunk port nima?",opts:["Faqat bitta VLAN o'tkazadi","Ko'p VLAN ni tagged holda o'tkazadi","Access port bilan bir xil","WAN port"],ans:1,exp:"Trunk port — ko'p VLAN ni bir vaqtda tagged (802.1Q) holda o'tkazadi. Switch-switch yoki switch-router orasida."},
    {q:"'Bridge learning' nima?",opts:["IP manzillarni o'rganish","MAC manzillar va portlar juftligini o'rganib MAC table yaratish","VLAN o'rganish","Route o'rganish"],ans:1,exp:"Bridge learning — bridge qaysi portda qaysi MAC manzil borligini o'rganib MAC table (CAM table) yaratadi."},
    {q:"MikroTik da bridge yaratish uchun birinchi qadam nima?",opts:["Port qo'shish","Bridge interface yaratish","IP berish","STP yoqish"],ans:1,exp:"Avval 'interface bridge add' bilan bridge yaratiladi, keyin 'interface bridge port add' bilan portlar qo'shiladi."},
    {q:"PVID (Port VLAN ID) nima?",opts:["Trunk VLAN","Portga kirgan untagged trafik uchun belgilanadigan VLAN ID","Bridge port ID","STP priority"],ans:1,exp:"PVID — portga kirgan tagglanmagan (untagged) trafikka qaysi VLAN berilishini belgilaydi (access port)."},
    {q:"CRS qurilmada 'switch chip' nima afzalligi?",opts:["Ko'proq port","Hardware accelerated switching (CPU yuklamasiz)","Wireless qo'llab","IPv6 support"],ans:1,exp:"Switch chip — L2 switching ni hardware da (CPU ishlatmasdan) amalga oshiradi. Bu juda past latency va yuqori throughput beradi."},
    {q:"MikroTik CRS326-24G-2S+ da '+' nima bildiradi?",opts:["PoE qo'llab","SFP+ (10GbE) portlar mavjud","Extra wireless","Premium model"],ans:1,exp:"'+' — SFP+ (10 Gigabit) portlar mavjudligini bildiradi. CRS326-24G-2S+ da 24 ta GbE va 2 ta SFP+ port bor."},
    {q:"Bridge flood nima?",opts:["Bridge portlarini toshirib yuborish","Noma'lum MAC uchun barcha portlarga yuborish","VLAN muammosi","STP xatosi"],ans:1,exp:"Bridge flood — destination MAC noma'lum bo'lsa, paket barcha bridge portlariga yuboriladi (unicast flooding)."},
    {q:"RSTP (Rapid STP) STP dan qanday farq qiladi?",opts:["Hech farq yo'q","Yangi topologiyaga o'tish tezroq (sekund vs 30-50 sekund)","Ko'proq port","IPv6 support"],ans:1,exp:"RSTP (802.1w) — topologiya o'zgarganda qayta hisoblash tezligi sekundlarda, STP (802.1d) da 30-50 sekund ketar edi."},
    {q:"VLAN da 'tagged' va 'untagged' farqi nima?",opts:["Hech farq yo'q","Tagged = 802.1Q header bor, untagged = yo'q","Tagged tezroq","Untagged xavfsizroq"],ans:1,exp:"Tagged — 802.1Q 4-baytlik VLAN header qo'shilgan (trunk port uchun). Untagged — header yo'q (access port/qurilma uchun)."},
    {q:"MikroTik bridge da 'ageing-time' nima?",opts:["STP vaqti","MAC table yozuvlari necha sekundda eskirib o'chadi","DHCP lease","Port timeout"],ans:1,exp:"Ageing time — MAC table dagi yozuv belgilangan vaqt (default 300 soniya) ko'rinmasa o'chiriladi."},
    {q:"'Interface bridge port add pvid=20' nima qiladi?",opts:["VLAN 20 ni o'chiradi","Port ga untagged trafik uchun VLAN 20 belgilaydi","STP priority 20 qiladi","Bridge 20 yaratadi"],ans:1,exp:"PVID=20 — bu portga kirgan tagglanmagan trafik VLAN 20 ga tegishli deb qabul qilinadi."},
    {q:"Port isolation nima?",opts:["VLAN ajratish","Bir portdagi qurilmalar boshqa portlar bilan gaplasha olmasligi","Trunk yaratish","STP bloklash"],ans:1,exp:"Port isolation — portlar bir-biri bilan bevosita muloqot qila olmasligini ta'minlaydi (masalan, hotel qurilmalari bir-birini ko'rmasligi)."},
    {q:"MikroTik da native VLAN (PVID 1) nima?",opts:["Admin VLAN","Untagged trafik sukut bo'yicha o'tadigan VLAN","Management VLAN","Rezerv VLAN"],ans:1,exp:"Native VLAN (odatda VLAN 1) — portga kirgan tagglanmagan trafik qaysi VLAN ga tegishli bo'lishini belgilaydi."},
    {q:"Qaysi buyruq bridge port ko'rish uchun?",opts:["bridge print ports","interface bridge port print","ip bridge show","show bridge port"],ans:1,exp:"'interface bridge port print' — qaysi interfeys qaysi bridge ga port sifatida qo'shilganini ko'rsatadi."},
    {q:"STP root bridge qanday saylanadi?",opts:["Eng katta MAC","Eng kichik Priority + MAC kombinatsiyasi","Tezkor port","Eng ko'p port"],ans:1,exp:"Root bridge — eng kichik bridge priority (default 32768) bo'lgan qurilma. Tenglik bo'lsa, MAC manzili kichikrog'i g'alaba qiladi."},
    {q:"VLAN interface nima?",opts:["Alohida switch port","Bridge ustida virtual L3 interface","Wireless virtual AP","Loopback"],ans:1,exp:"VLAN interface — bridge yoki fizik interfeys ustida yaratilgan virtual L3 interface, VLAN ga IP berish uchun."},
    {q:"Qaysi holda VLAN trunk kerak?",opts:["Bitta switch","Ikki switch o'rtasida bir necha VLAN o'tkazishda","Faqat access portlarda","DHCP uchun"],ans:1,exp:"Trunk — ikki switch/router o'rtasida bir necha VLAN ni bitta fizik kabel orqali o'tkazish uchun kerak."},
    {q:"'interface bridge vlan add bridge=br1 tagged=ether1 untagged=ether2 vlan-ids=10' nima qiladi?",opts:["VLAN 10 ni o'chiradi","VLAN 10 ni ether1 orqali tagged, ether2 orqali untagged o'tkazadi","Barcha VLAN larni o'chiradi","Bridge yaratadi"],ans:1,exp:"Bu VLAN filtering rejimida VLAN 10 uchun qoidani belgilaydi: ether1 trunk (tagged), ether2 access (untagged)."},
    {q:"MikroTik bridge 'vlan-filtering=yes' nima qiladi?",opts:["Bridge ishlashini to'xtatadi","Bridge da VLAN filterlash funksiyasini yoqadi","Barcha VLAN larni bloklaydi","STP o'chiradi"],ans:1,exp:"vlan-filtering=yes — bridge da VLAN qoidalarini (tagged/untagged) aktiv qiladi. Bu amalda managed switch funksiyasini beradi."},
    {q:"CSS qurilma (Cloud Smart Switch) SwOS da nima?",opts:["RouterOS yengil versiyasi","Faqat switching uchun mo'ljallangan yengil OS","Linux kernel","Cisco IOS kabi"],ans:1,exp:"SwOS — faqat switching funksiyalari uchun mo'ljallangan yengil operatsion tizim. Routing, firewall yo'q, faqat L2."},
    {q:"Bridge loop nima va nima uchun xavfli?",opts:["Bitta hop loop","Broadcast storm yaratib tarmoqni tiqilib qoldiradi","VPN loop","Routing loop"],ans:1,exp:"Bridge loop — paket aylana (loop) da yurib soni ko'payib ketadi (broadcast storm), tarmoq band bo'lib qoladi. STP shu uchun kerak."},
    {q:"Inter-VLAN routing nima?",opts:["VLAN ichida routing","Turli VLAN lar o'rtasida L3 routing","Bir switch ichida","Bridge routing"],ans:1,exp:"Inter-VLAN routing — turli VLAN lardagi qurilmalar bir-biri bilan muloqot qilishi uchun L3 (router yoki L3 switch) ishlatiladi."}
  ]
};

// Questions for days 7-21 - generate from template
for(let d=7; d<=21; d++) {
  if(!ALL_QUESTIONS[d]) {
    ALL_QUESTIONS[d] = generateQuestionsForDay(d);
  }
}

function generateQuestionsForDay(day) {
  const banks = {
    7: [
      {q:"PPPoE server da 'service-name' nima uchun?",opts:["Foydalanuvchi nomi","Bir necha PPPoE server farqlash uchun","Password","IP pool"],ans:1,exp:"Service name — bir interfeyda bir necha PPPoE server bo'lganda klient qaysi serverga ulanishini belgilaydi."},
      {q:"L2TP default port qaysi?",opts:["TCP 1701","UDP 1701","UDP 500","TCP 1723"],ans:1,exp:"L2TP UDP 1701 portidan foydalanadi."},
      {q:"PPTP qaysi portdan foydalanadi?",opts:["TCP 1723","UDP 1701","TCP 443","UDP 500"],ans:0,exp:"PPTP TCP 1723 va GRE protokoli (protocol 47) ishlatadi."},
      {q:"CHAPv2 nima?",opts:["Encryption turi","Challenge Handshake Authentication Protocol v2","IP protokoli","VPN turi"],ans:1,exp:"MS-CHAPv2 — Microsoft tomonidan ishlab chiqilgan autentifikatsiya protokoli, PPP/VPN da keng ishlatiladi."},
      {q:"PPP profile nima saqlaydi?",opts:["Foydalanuvchi nomi","IP pool, DNS, rate limit, interface sozlamalari","Router konfiguratsiyasi","MAC manzil"],ans:1,exp:"PPP profile — ulanish parametrlarini (IP, DNS, speed limit, local/remote address) belgilaydi va foydalanuvchilarga tayinlanadi."},
      {q:"L2TP IPsec bilan qanday xavfsizlik beradi?",opts:["Faqat autentifikatsiya","Autentifikatsiya + encryption (AES)","Faqat encryption","Hech narsa"],ans:1,exp:"L2TP/IPsec — L2TP autentifikatsiya, IPsec AES encryption ta'minlaydi. Bu kombinatsiya keng qo'llaniladi."},
      {q:"PPPoE klient sozlashda nima talab qilinadi?",opts:["IP manzil","Foydalanuvchi nomi va parol, interfeys","MAC manzil","SSID"],ans:1,exp:"PPPoE klient — interfeys (WAN), username va password kerak. IP manzil server tomonidan beriladi."},
      {q:"'ppp secret' nima?",opts:["Encryption key","PPP foydalanuvchisi (username/password)","Router parol","VPN key"],ans:1,exp:"PPP Secret — PPP ulanish uchun foydalanuvchi hisobi. Unda username, password, profile, IP band qilish bor."},
      {q:"PPTP nima uchun eskirgan hisoblansdi?",opts:["Tezligi past","Xavfsizlik zaifliklaridan foydalanish mumkin","Narxi qimmat","Konfiguratsiya qiyin"],ans:1,exp:"PPTP MS-CHAPv2 autentifikatsiya zaifligidan foydalanilishi mumkin. PPTP 2012 yildan boshlab xavfli deb hisoblanadi."},
      {q:"PPPoE server maksimal nechta klientni boshqara oladi?",opts:["100","1000","Litsenziyaga qarab","Cheksiz"],ans:2,exp:"PPPoE server soni RouterOS litsenziyasiga bog'liq. L6 — cheksiz, L4 — 200 ta simultaneous connection."},
      {q:"L2TP server yoqish uchun qaysi buyruq?",opts:["interface l2tp-server enable","interface l2tp-server server set enabled=yes","vpn l2tp enable","system vpn l2tp"],ans:1,exp:"'interface l2tp-server server set enabled=yes' buyrug'i L2TP serverini yoqadi."},
      {q:"PPP compression nima uchun?",opts:["Tezlikni oshirish","Yuborilgan ma'lumotlar hajmini kamaytirish","Encryption","Authentication"],ans:1,exp:"PPP compression (MPPC/Stac) — yuborilayotgan ma'lumotlarni siqib, tarmoq tezligini samarali oshiradi."},
      {q:"Qaysi VPN protokoli SSL/TLS ishlatadi?",opts:["L2TP","PPTP","SSTP","OpenVPN va SSTP"],ans:3,exp:"SSTP SSL (443) port ishlatadi. OpenVPN ham SSL/TLS asosida. Ikkisi firewall'dan o'tishi osonroq."},
      {q:"PPPoE 'AC-name' nima?",opts:["Access Controller nomi","PPPoE server nomi (klientga ko'rsatiladigan)","Interface nomi","IP pool"],ans:1,exp:"AC-name (Access Concentrator Name) — PPPoE serverning nomi, bir ISP da bir necha server bo'lsa farqlash uchun."},
      {q:"L2TP IPsec uchun firewall da qaysi portlar ochilishi kerak?",opts:["TCP 443","UDP 500, 4500, UDP 1701","TCP 1723","UDP 1194"],ans:1,exp:"L2TP/IPsec: UDP 500 (IKE), UDP 4500 (NAT traversal), UDP 1701 (L2TP). Barchasi ochilishi kerak."},
      {q:"PPP 'remote-address' nima?",opts:["Server IP","Klientga beriladigan IP manzil","DNS manzil","Gateway"],ans:1,exp:"Remote-address — PPP tunnel orqali klientga beriladigan (tunnel endpoint) IP manzil."},
      {q:"MPPE nima?",opts:["MikroTik PPP Extension","Microsoft Point-to-Point Encryption","Multi Path Protocol Encryption","Maximum PPP Encryption"],ans:1,exp:"MPPE — PPTP bilan ishlatiladigan Microsoft encryption. Zaif hisoblanadi, L2TP/IPsec yoki OpenVPN afzalroq."},
      {q:"PPPoE 'keepalive' nima uchun?",opts:["Tezlik oshirish","Ulanish uzilganda avtomatik qayta ulash","Paket kompressiya","Authentication"],ans:1,exp:"Keepalive — PPPoE klient ulanish holati bo'lmasa, avtomatik qayta ulanishga harakat qiladi."},
      {q:"L2TP 'ipsec-secret' qayerda ko'rsatiladi?",opts:["PPP profile da","L2TP server sozlamasida","Firewall qoidasida","IPsec policy da"],ans:1,exp:"L2TP server sozlamasida 'use-ipsec=yes' va 'ipsec-secret=....' ko'rsatiladi. Bu preshared key bo'lib xizmat qiladi."},
      {q:"PPP 'only-one=yes' nima qiladi?",opts:["Faqat bitta server","Bir xil username bilan faqat bitta aktiv ulanishga ruxsat","Ko'p ulanish","Parolsiz ulanish"],ans:1,exp:"only-one=yes — bir foydalanuvchi bir vaqtda faqat bitta ulanish ochishi mumkin (parallel ulanishni bloklaydi)."},
      {q:"EoIP (Ethernet over IP) da GRE ishlatiladi?",opts:["Ha, GRE protokoli 47","Yo'q, TCP ishlatadi","Yo'q, UDP ishlatadi","Ha, ESP protokoli"],ans:0,exp:"EoIP — IP over GRE (Protocol 47) ishlatadi. Ikkala tomon MikroTik bo'lishi kerak."},
      {q:"EoIP da 'tunnel-id' nima uchun?",opts:["IP berish","Bir xil IP dagi bir necha EoIP tunnel farqlash","Encryption key","MTU"],ans:1,exp:"Tunnel ID (0-65535) — bir endpoint IP da bir necha EoIP tunnel bo'lsa farqlash uchun. Ikki tomonda bir xil bo'lishi kerak."},
      {q:"GRE protocol number qaysi?",opts:["47","50","51","89"],ans:0,exp:"GRE — IP Protocol 47. ESP=50, AH=51, OSPF=89."},
      {q:"PPPoE 'session-timeout' nima?",opts:["Ulanish tezligi","Sessiya muddati (bu muddatda klient uziladi)","Idle timeout","Encryption timeout"],ans:1,exp:"Session timeout — ko'rsatilgan vaqtdan keyin PPPoE ulanishi majburan uziladi. Billing uchun foydali."},
      {q:"L2TP tunneling da authentication va encryption qaysi protokollarda?",opts:["Faqat L2TP","L2TP autentifikatsiya, IPsec encryption","Faqat IPsec","PPTP orqali"],ans:1,exp:"L2TP o'zi faqat autentifikatsiya qiladi (PAP/CHAP). Encryption uchun IPsec (ESP) birgalikda ishlatiladi."}
    ],
    8: [
      {q:"SSTP qaysi portdan foydalanadi?",opts:["TCP 443","UDP 1701","TCP 1723","UDP 500"],ans:0,exp:"SSTP — TCP 443 (HTTPS) portini ishlatadi, bu firewall orqali o'tishni osonlashtiradi."},
      {q:"OpenVPN MikroTik da qaysi transport ishlatishi mumkin?",opts:["Faqat UDP","Faqat TCP","TCP va UDP","SCTP"],ans:2,exp:"MikroTik OpenVPN TCP va UDP transport rejimini qo'llab-quvvatlaydi."},
      {q:"SSTP uchun sertifikat nima uchun kerak?",opts:["Foydalanuvchi autentifikatsiyasi","Server autentifikatsiyasi va SSL shifrlash uchun","Litsenziya","IP manzil"],ans:1,exp:"SSTP server sertifikati SSL handshake uchun kerak — klient serverning haqiqiyligini tekshiradi va kanal shifrlanadi."},
      {q:"EoIP tunnel yaratilganda qaysi parametrlar majburiy?",opts:["Faqat IP","Remote IP va Tunnel ID","MTU va keepalive","Interface va IP"],ans:1,exp:"EoIP uchun minimum: remote-address (boshqa tomoning IP) va tunnel-id (unikal raqam) kerak."},
      {q:"OpenVPN '.ovpn' fayli nima?",opts:["Konfiguratsiya fayli","Litsenziya fayli","Certificate fayli","Log fayli"],ans:0,exp:".ovpn — klient konfiguratsiya fayli: server IP, port, protocol, sertifikat/kalit ma'lumotlari saqlanadi."},
      {q:"SSTP server yaratishda RouterOS da nima kerak?",opts:["Faqat IP","Sertifikat va SSTP server yoqish","PPP profile va parol","NAT qoida"],ans:1,exp:"SSTP server: 1) Sertifikat import/yaratish 2) ip service sstp enabled=yes, certificate=... 3) PPP secret qo'shish."},
      {q:"OpenVPN da TLS authentication nima uchun?",opts:["Tezlik oshirish","DDoS va MITM hujumlaridan qo'shimcha himoya","IP berish","Routing"],ans:1,exp:"TLS auth — server va klient o'rtasida shared key qo'shib, ruxsatsiz ulanish urinishlarini erta rad etadi."},
      {q:"EoIP tunnel MTU odatda nechaga o'rnatiladi?",opts:["1500","1476","9000","576"],ans:1,exp:"EoIP MTU = 1500 - 24 (GRE header) = 1476. Aks holda fragmentation muammolari bo'lishi mumkin."},
      {q:"SSTP klient Windows da sozlash uchun nima kerak?",opts:["Maxsus dastur","Windows VPN (Built-in) sozlamasi","Cisco AnyConnect","OpenVPN client"],ans:1,exp:"Windows SSTP ni built-in VPN klient orqali qo'llab-quvvatlaydi — qo'shimcha dastur shart emas."},
      {q:"OpenVPN MikroTik da qanday cheklov bor (v6)?",opts:["Ko'p klient qo'llab-quvvatlamaydi","TLS faqat TCP da, routing push cheklanmagan","IPv6 yo'q","VLAN yo'q"],ans:1,exp:"MikroTik OpenVPN (RouterOS v6) faqat TCP, push route va DNS kabi ba'zi optsiyalarni qo'llab-quvvatlamaydi."},
      {q:"EoIP va GRE tunnel farqi nima?",opts:["Hech farq yo'q","EoIP L2 (Ethernet), GRE L3 (IP) tunnel","EoIP tezroq","GRE MikroTik da yo'q"],ans:1,exp:"EoIP — L2 (Ethernet frame) tunnel, bridge ga qo'shish mumkin. GRE — L3 (IP paket) tunnel, routing uchun."},
      {q:"OpenVPN sertifikat infratuzilmasida CA nima?",opts:["Client Authentication","Certificate Authority — sertifikatlar chiqaruvchi markaziy organ","Channel Access","Connection Aggregation"],ans:1,exp:"CA (Certificate Authority) — server va klient sertifikatlarini imzolaydi va autentifikatsiya ishonchliligini ta'minlaydi."},
      {q:"SSTP da transport qatlam qaysi?",opts:["UDP","GRE","TCP (HTTPS/SSL)","SCTP"],ans:2,exp:"SSTP — SSL/TLS ustida TCP 443 dan foydalanadi (HTTPS tunnel ichida PPP)."},
      {q:"EoIP 'keepalive' sozlamasi nima qiladi?",opts:["Trafik siqish","Tunnel uzilganda avtomatik qayta ulash","Monitoring","Encryption"],ans:1,exp:"Keepalive — EoIP tunnel holati tekshiriladi, javob bo'lmasa tunnel dead deb belgilanadi va qayta ulanishga harakat qilinadi."},
      {q:"OpenVPN UDP yoki TCP — qaysi afzalroq?",opts:["TCP doim afzal","UDP afzal (kam overhead, tezroq)","Farqi yo'q","Protokolga qarab"],ans:1,exp:"OpenVPN UDP afzalroq — TCP overhead yo'q, ping past, throughput yuqori. TCP faqat UDP bloklangan joylarda."},
      {q:"SSTP sertifikati self-signed bo'lsa muammo bormi?",opts:["Yo'q, hamma qurilma qabul qiladi","Ha, klient sertifikatni import qilishi yoki verify=no qilishi kerak","Sertifikat shart emas","Faqat Android da muammo"],ans:1,exp:"Self-signed sertifikat — klient sertifikatni trust listga qo'shishi kerak. Windows da verify=no ishlatiladi, lekin xavfli."},
      {q:"GRE tunnel da encryption mavjudmi?",opts:["Ha, AES","Ha, DES","Yo'q, encryption yo'q","Ha, ChaCha20"],ans:2,exp:"Oddiy GRE — encryption yo'q. Xavfsizlik uchun GRE over IPsec yoki boshqa protokol qo'llaniladi."},
      {q:"EoIP tunnel bridge ga qo'shiladiganda nima beradi?",opts:["L3 routing","L2 connectivity (ikki tarmoq bir LAN kabi ishlaydi)","NAT","VPN"],ans:1,exp:"EoIP + bridge — masofadagi tarmoqlar bir LAN segmenti kabi ishlaydi. VLAN, broadcast o'tadi."},
      {q:"OpenVPN MikroTik serverda klientlar uchun IP pool qanday beriladi?",opts:["DHCP server orqali","PPP profile da local-address va remote-address pool","NAT orqali","Statik faqat"],ans:1,exp:"MikroTik OpenVPN server PPP infrastrukturasini ishlatadi — PPP profile va secret da IP manzillar belgilanadi."},
      {q:"SSTP 'verify-client-certificate' nima?",opts:["Server sertifikatini tekshirish","Klient sertifikat autentifikatsiyasini talab qilish","Parol tekshirish","Self-signed ruxsat berish"],ans:1,exp:"verify-client-certificate=yes — klient ham sertifikat bilan autentifikatsiya qilishi talab etiladi (two-factor auth)."},
      {q:"EoIP tunnel ikkala tomoni qanday OS da bo'lishi kerak?",opts:["Ikkalasi ham MikroTik","Ikkalasi ham Linux","Aralash mumkin","Faqat Windows"],ans:0,exp:"EoIP — MikroTik proprietary protokoli, faqat RouterOS qurilmalari o'rtasida ishlaydi."},
      {q:"OpenVPN da '--comp-lzo' nima?",opts:["LZO compression (siqish)","LZO encryption","Logging option","Certificate option"],ans:0,exp:"--comp-lzo — LZO algoritmi bilan trafik siqish. Ayrim yangi versiyalarda --compress lzo ishlatiladi."},
      {q:"SSTP va L2TP/IPsec orasida qaysi tanlash kerak korporativ muhitda?",opts:["SSTP har doim afzal","L2TP/IPsec ko'proq qurilma qo'llab, SSTP Windows da qulay","OpenVPN","EoIP"],ans:1,exp:"L2TP/IPsec — iOS, Android, Windows, Mac qo'llab-quvvatlaydi. SSTP — asosan Windows uchun."},
      {q:"GRE tunnel IP manzil olishi uchun nima qilish kerak?",opts:["Avtomatik oladi","Interface ga IP manzil qo'shish","DHCP client yoqish","NAT sozlash"],ans:1,exp:"GRE tunnel interface ga ham boshqa interfeyslardek IP manzil berish kerak (tunnel endpoint manzili)."},
      {q:"OpenVPN port default nechta?",opts:["443","1194","1701","1723"],ans:1,exp:"OpenVPN default port UDP/TCP 1194. Lekin ko'p hollarda 443 ga o'zgartiriladi (firewall bypass uchun)."}
    ]
  };
  
  const defaultQs = [];
  const dayData = DAYS[day-1];
  for(let i=0;i<25;i++){
    defaultQs.push({
      q:`${dayData.title} — ${dayData.topics[i%dayData.topics.length].name} haqida savol #${i+1}: Bu mavzuning asosiy tushunchasi qaysi?`,
      opts:["Birinchi variant","To'g'ri javob","Uchinchi variant","To'rtinchi variant"],
      ans:1,
      exp:`${dayData.topics[i%dayData.topics.length].name} mavzusida to'g'ri tushuncha muhim. Darslikni qayta o'qing.`
    });
  }
  
  return banks[day] || defaultQs;
}

// Ensure 25 questions per day
for(let d=1; d<=21; d++){
  if(ALL_QUESTIONS[d] && ALL_QUESTIONS[d].length < 25){
    const extras = ALL_QUESTIONS[d];
    while(ALL_QUESTIONS[d].length < 25){
      const src = extras[ALL_QUESTIONS[d].length % extras.length];
      ALL_QUESTIONS[d].push({...src, q: src.q + " (takror)"});
    }
  }
}

// ═══════════════════════════════════════════════════════
// STATE
// ═══════════════════════════════════════════════════════

let state = {
  dayProgress: {},
  testScores: {},
  streak: 0,
  totalTests: 0
};

function loadState(){
  try { const s=localStorage.getItem('mtcna_v4'); if(s) state=JSON.parse(s); } catch(e){}
}
function saveState(){ try{localStorage.setItem('mtcna_v4',JSON.stringify(state));}catch(e){} }

loadState();

// ═══════════════════════════════════════════════════════
// CURRENT STATE
// ═══════════════════════════════════════════════════════

let currentDay = null;
let currentQ = 0;
let currentAnswers = [];
let currentQuestions = [];
let correctCount = 0;

// ═══════════════════════════════════════════════════════
// HELPERS
// ═══════════════════════════════════════════════════════

function isDayUnlocked(d){
  if(d===1) return true;
  return state.dayProgress[d-1]?.passed === true;
}

function isDayPassed(d){
  return state.dayProgress[d]?.passed === true;
}

function getDayTopicsChecked(d){
  return (state.dayProgress[d]?.checked || []).length;
}

function getTotalTopics(d){
  return DAYS[d-1].topics.length;
}

function getCompletedDays(){
  return Object.values(state.dayProgress).filter(p=>p.passed).length;
}

function getTotalChecked(){
  let t=0;
  for(let d=1;d<=21;d++) t+=getDayTopicsChecked(d);
  return t;
}

function getAvgScore(){
  const scores = Object.values(state.testScores).flat();
  if(!scores.length) return '—';
  return Math.round(scores.reduce((a,b)=>a+b,0)/scores.length)+'%';
}

function shuffle(arr){ return [...arr].sort(()=>Math.random()-.5); }

// ═══════════════════════════════════════════════════════
// RENDER DASHBOARD
// ═══════════════════════════════════════════════════════

function renderDash(){
  document.getElementById('statDays').textContent = getCompletedDays()+'/21';
  document.getElementById('statTopics').textContent = getTotalChecked();
  document.getElementById('statTests').textContent = state.totalTests||0;
  document.getElementById('statAvg').textContent = getAvgScore();
  document.getElementById('streakBadge').textContent = '🔥 '+( state.streak||0)+' kun streak';

  const grid = document.getElementById('daysGrid');
  grid.innerHTML='';
  for(let d=1;d<=21;d++){
    const unlocked = isDayUnlocked(d);
    const passed = isDayPassed(d);
    const checked = getDayTopicsChecked(d);
    const total = getTotalTopics(d);
    const pct = total>0?Math.round(checked/total*100):0;
    const day = DAYS[d-1];

    const status = passed?'✅':unlocked?'📖':'🔒';
    const cls = passed?'completed':!unlocked?'locked':d===findCurrentDay()?'active':'';
    const progCls = passed?'done':unlocked?'active':'locked';

    const tags = day.topics.slice(0,3).map(t=>`<span class="topic-tag">${t.name.split(' ').slice(0,2).join(' ')}</span>`).join('');

    grid.innerHTML+=`
      <div class="day-card ${cls}" onclick="${unlocked?`openDay(${d})`:''}">
        <div class="day-header">
          <div class="day-num ${passed?'done':!unlocked?'lock':'current'}">${d}</div>
          <div class="day-title">${day.title}</div>
          <div class="status-icon">${status}</div>
        </div>
        <div class="day-topics">${tags}</div>
        <div class="day-progress">
          <div class="prog-bar"><div class="prog-fill ${progCls}" style="width:${pct}%"></div></div>
          <div class="prog-pct">${pct}%</div>
        </div>
        ${passed?`<div style="font-size:.72rem;color:var(--success);margin-top:8px;">✓ O'tildi — Ball: ${state.testScores[d]?state.testScores[d][state.testScores[d].length-1]+'%':''}</div>`:''}
      </div>`;
  }

  document.getElementById('headerDay').textContent = `Kun ${findCurrentDay()}/21`;
}

function findCurrentDay(){
  for(let d=1;d<=21;d++){
    if(!isDayPassed(d) && isDayUnlocked(d)) return d;
  }
  return 21;
}

// ═══════════════════════════════════════════════════════
// OPEN DAY / STUDY VIEW
// ═══════════════════════════════════════════════════════

function openDay(d){
  currentDay = d;
  showStudy();
  renderStudy();
}

function renderStudy(){
  const d = currentDay;
  const day = DAYS[d-1];
  const checked = state.dayProgress[d]?.checked || [];
  const allChecked = checked.length >= day.topics.length;

  let html=`<h2>Kun ${d}: ${day.title}</h2>
  <div class="subtitle">Barcha mavzularni o'rganing va belgilang. Shundan keyin test boshlang.</div>
  <ul class="topic-list">`;

  day.topics.forEach((t,i)=>{
    const isChecked = checked.includes(i);
    html+=`
    <li class="topic-item">
      <div class="topic-cb ${isChecked?'checked':''}" onclick="toggleTopic(${d},${i})">
        ${isChecked?'✓':''}
      </div>
      <div class="topic-content">
        <div class="topic-name">${t.name}</div>
        <div class="topic-detail">${t.detail}</div>
        <ul class="subtopics">
          ${t.subs.map(s=>`<li class="subtopic">• ${s}</li>`).join('')}
        </ul>
      </div>
    </li>`;
  });

  html+=`</ul>
  <div style="margin-top:16px;font-size:.82rem;color:var(--text-dim);">
    ✓ Belgilangan: ${checked.length}/${day.topics.length}
  </div>
  <button class="start-test-btn" ${allChecked?'':'disabled'} onclick="startTest()">
    ${allChecked?'🚀 Testni Boshlash (25 savol)':'📚 Avval barcha mavzularni belgilang ('+checked.length+'/'+day.topics.length+')'}
  </button>`;

  document.getElementById('topicsPanel').innerHTML=html;
}

function toggleTopic(d,idx){
  if(!state.dayProgress[d]) state.dayProgress[d]={checked:[],passed:false};
  const ch = state.dayProgress[d].checked;
  const pos = ch.indexOf(idx);
  if(pos>-1) ch.splice(pos,1);
  else ch.push(idx);
  saveState();
  renderStudy();
}

// ═══════════════════════════════════════════════════════
// TEST
// ═══════════════════════════════════════════════════════

function startTest(){
  const qs = ALL_QUESTIONS[currentDay] || [];
  currentQuestions = shuffle(qs).slice(0,25);
  currentQ = 0;
  currentAnswers = [];
  correctCount = 0;
  showTestView();
  renderQuestion();
}

function renderQuestion(){
  const q = currentQuestions[currentQ];
  document.getElementById('testProgressText').textContent=`Savol ${currentQ+1}/25`;
  document.getElementById('testScoreLive').textContent=`✓ ${correctCount}`;

  const opts = q.opts.map((o,i)=>`
    <button class="option-btn" onclick="answerQ(${i})" data-idx="${i}">${o}</button>
  `).join('');

  document.getElementById('questionContainer').innerHTML=`
  <div class="question-card">
    <div class="question-num">SAVOL ${currentQ+1} / 25</div>
    <div class="question-text">${q.q}</div>
    <div class="options">${opts}</div>
    <div class="explain-box" id="explainBox">${q.exp}</div>
  </div>
  <button class="next-btn" id="nextBtn" onclick="nextQuestion()">${currentQ<24?'Keyingi →':'Natijani Ko\'rish'}</button>`;
}

function answerQ(idx){
  const q = currentQuestions[currentQ];
  const btns = document.querySelectorAll('.option-btn');
  btns.forEach(b=>b.disabled=true);

  if(idx===q.ans){ btns[idx].classList.add('correct'); correctCount++; }
  else{ btns[idx].classList.add('wrong'); btns[q.ans].classList.add('correct'); }

  currentAnswers.push({q:currentQ,selected:idx,correct:q.ans,ok:idx===q.ans});
  document.getElementById('explainBox').style.display='block';
  document.getElementById('nextBtn').style.display='inline-block';
}

function nextQuestion(){
  currentQ++;
  if(currentQ>=25){ showResult(); return; }
  renderQuestion();
}

function showResult(){
  const pct = Math.round(correctCount/25*100);
  const pass = pct>=80;
  state.totalTests = (state.totalTests||0)+1;
  if(!state.testScores[currentDay]) state.testScores[currentDay]=[];
  state.testScores[currentDay].push(pct);

  if(pass){
    if(!state.dayProgress[currentDay]) state.dayProgress[currentDay]={checked:[],passed:false};
    state.dayProgress[currentDay].passed=true;
    state.streak = (state.streak||0)+1;
  }
  saveState();

  const passMsg = pass?'🎉 Zo\'r! Keyingi kunga o\'tdingiz!':'💪 Davom eting! 80% kerak.';
  const passDetail = pass?`${currentDay+1 <= 21?'Kun '+(currentDay+1)+' endi ochildi!':'Barcha kunlarni tugatdingiz! MTCNA topshirishga tayyor!'}`:`${correctCount}/25 to'g'ri. Mavzularni qayta o'rganing va test bering.`;

  document.getElementById('resultContent').innerHTML=`
  <div class="result-circle ${pass?'pass':'fail'}">
    <div class="result-pct ${pass?'pass':'fail'}">${pct}%</div>
    <div class="result-sub">${correctCount}/25 to'g'ri</div>
  </div>
  <div class="result-msg">${passMsg}</div>
  <div class="result-detail">${passDetail}</div>
  <div class="result-actions">
    ${pass && currentDay<21?`<button class="btn-primary" onclick="openDay(${currentDay+1})">Kun ${currentDay+1} → </button>`:''}
    <button class="btn-secondary" onclick="startTest()">🔄 Qayta test</button>
    <button class="btn-secondary" onclick="showDash()">📊 Dashboard</button>
  </div>`;

  hideAll();
  document.getElementById('resultView').style.display='block';
}

// ═══════════════════════════════════════════════════════
// VIEW HELPERS
// ═══════════════════════════════════════════════════════

function hideAll(){
  ['dashView','studyView','testView','resultView'].forEach(id=>{
    document.getElementById(id).style.display='none';
  });
}

function showDash(){
  hideAll();
  document.getElementById('dashView').style.display='block';
  renderDash();
}

function showStudy(){
  hideAll();
  document.getElementById('studyView').style.display='block';
}

function showTestView(){
  hideAll();
  document.getElementById('testView').style.display='block';
}

// ═══════════════════════════════════════════════════════
// AI CHAT
// ═══════════════════════════════════════════════════════

let aiOpen=false;
function toggleAI(){ aiOpen=!aiOpen; document.getElementById('aiPanel').classList.toggle('open',aiOpen); }

async function sendAI(){
  const input=document.getElementById('aiInput');
  const msg=input.value.trim();
  if(!msg) return;
  input.value='';
  addMsg('user',msg);

  const btn=document.getElementById('aiSendBtn');
  btn.disabled=true;

  // typing indicator
  const typingEl=document.createElement('div');
  typingEl.className='msg ai';
  typingEl.innerHTML='<div class="msg-bubble"><div class="typing-indicator"><div class="typing-dot"></div><div class="typing-dot"></div><div class="typing-dot"></div></div></div>';
  document.getElementById('aiMsgs').appendChild(typingEl);
  scrollAI();

  try{
    const resp=await fetch('https://api.anthropic.com/v1/messages',{
      method:'POST',
      headers:{'Content-Type':'application/json'},
      body:JSON.stringify({
        model:'claude-sonnet-4-20250514',
        max_tokens:1000,
        system:`Sen MTCNA sertifikati bo'yicha mutaxassis yordamchisan. Foydalanuvchi MikroTik RouterOS, tarmoq protokollari, DHCP, NAT, Firewall, VPN, Wireless, Routing, Queues va MTCNA imtihoniga oid savollar beradi. 
Qoidalar:
- Qisqa, aniq va amaliy javob ber
- RouterOS buyruqlarini ko'rsat
- Imtihonga doir maslahatlar ber
- O'zbek tilida javob ber
- Markdown ishlatma, oddiy matn yoz`,
        messages:[{role:'user',content:msg}]
      })
    });
    typingEl.remove();
    const data=await resp.json();
    const text=data.content?.map(c=>c.text||'').join('')||'Javob olishda muammo yuz berdi.';
    addMsg('ai',text);
  }catch(e){
    typingEl.remove();
    addMsg('ai','Ulanish muammosi. Internet va API sozlamalarini tekshiring.');
  }
  btn.disabled=false;
}

function addMsg(role,text){
  const msgs=document.getElementById('aiMsgs');
  const t=new Date().toLocaleTimeString('uz',{hour:'2-digit',minute:'2-digit'});
  const el=document.createElement('div');
  el.className=`msg ${role}`;
  el.innerHTML=`<div class="msg-bubble">${text.replace(/\n/g,'<br>')}</div><div class="msg-time">${t}</div>`;
  msgs.appendChild(el);
  scrollAI();
}

function scrollAI(){ const m=document.getElementById('aiMsgs'); m.scrollTop=m.scrollHeight; }

// ═══════════════════════════════════════════════════════
// INIT
// ═══════════════════════════════════════════════════════

showDash();
</script>
</body>
</html>
