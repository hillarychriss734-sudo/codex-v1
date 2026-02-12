<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>Secret Bot Organization_V1 • WhatsApp Bot README</title>
  <meta name="description" content="README page for SECRET BOT ORGANIZATION_V1 WhatsApp bot by CŒDĒX TECH" />
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --bg: #0b0f14;
      --panel: #111827;
      --card: #0f172a;
      --text: #e5e7eb;
      --muted: #9ca3af;
      --brand: #22c55e;
      --brand-2: #10b981;
      --accent: #38bdf8;
      --border: #1f2937;
      --code: #0b1220;
    }
    * { box-sizing: border-box; }
    html, body {
      margin: 0; padding: 0;
      background: radial-gradient(1200px 800px at 20% -10%, rgba(34,197,94,.15), transparent 60%),
                  radial-gradient(1000px 600px at 120% 10%, rgba(56,189,248,.12), transparent 60%),
                  var(--bg);
      color: var(--text);
      font-family: "Inter", system-ui, -apple-system, Segoe UI, Roboto, Ubuntu, "Helvetica Neue", Arial, "Apple Color Emoji", "Segoe UI Emoji";
      line-height: 1.6;
    }
    .container {
      max-width: 980px; margin: 40px auto; padding: 0 20px;
    }
    .hero {
      background: linear-gradient(180deg, rgba(34,197,94,.12), rgba(34,197,94,0) 60%);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 28px;
      display: grid;
      grid-template-columns: 88px 1fr;
      gap: 20px;
      align-items: center;
      box-shadow: 0 20px 80px rgba(0,0,0,.35);
    }
    .logo {
      width: 88px; height: 88px;
      border-radius: 20px;
      background: #0d131f;
      border: 1px solid var(--border);
      display: grid; place-items: center;
      overflow: hidden;
    }
    .logo img {
      width: 100%; height: 100%; object-fit: cover;
      display: block;
    }
    .title h1 {
      margin: 0 0 6px 0; font-size: 34px; letter-spacing: .4px;
    }
    .title p { margin: 0; color: var(--muted); }
    .badges { margin-top: 14px; display: flex; gap: 10px; flex-wrap: wrap; }
    .badge {
      background: #111827; border: 1px solid var(--border);
      padding: 6px 10px; border-radius: 999px; font-size: 12px; color: #cbd5e1;
    }
    .grid { margin-top: 28px; display: grid; gap: 18px; grid-template-columns: 1fr; }
    @media (min-width: 880px){ .grid { grid-template-columns: 1fr 1fr; } }
    .card {
      background: linear-gradient(180deg, rgba(56,189,248,.04), rgba(56,189,248,0) 70%);
      border: 1px solid var(--border);
      border-radius: 18px; padding: 18px 18px 16px;
    }
    .card h2 {
      font-size: 18px; margin: 0 0 10px 0;
      display: flex; align-items: center; gap: 8px;
    }
    .card p { margin: 0 0 10px 0; color: #cbd5e1; }
    ul { margin: 0 0 10px 20px; padding: 0; }
    li { margin-bottom: 6px; }
    .code {
      background: var(--code);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 12px 14px;
      overflow: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace;
      font-size: 13px;
    }
    .cta {
      display: inline-flex; align-items: center; gap: 10px;
      background: linear-gradient(90deg, var(--brand), var(--brand-2));
      color: #06281a; font-weight: 700; letter-spacing: .3px;
      padding: 12px 16px; border-radius: 14px; text-decoration: none;
      border: 1px solid #0ea25a;
      box-shadow: 0 10px 30px rgba(16,185,129,.35), inset 0 1px 0 rgba(255,255,255,.2);
      transition: transform .08s ease;
    }
    .cta:hover{ transform: translateY(-1px); }
    .muted { color: var(--muted); }
    .footer {
      margin-top: 26px; padding: 16px; border-top: 1px dashed var(--border); color: #9aa3af;
      font-size: 13px; text-align: center;
    }
    .kicker {
      display:inline-block; font-size:12px; letter-spacing:.2em; text-transform:uppercase;
      color:#86efac; background:rgba(34,197,94,.08); border:1px solid rgba(34,197,94,.35);
      border-radius:999px; padding:4px 10px; margin-bottom:6px;
    }
    .section { margin-top: 26px; }
    .row { display:flex; gap:12px; flex-wrap:wrap; }
    .btn {
      display:inline-flex; align-items:center; gap:8px; padding:10px 12px;
      border-radius:12px; border:1px solid var(--border); background:#0e1523; color:#d1d5db; text-decoration:none;
    }
    .btn:hover { background:#0f172a; }
    .hl { color:#86efac; font-weight:700; }
    .warn { color:#fbbf24; font-weight:600; }
    .danger { color:#fb7185; font-weight:700; }
    .mono { font-family: ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace; }
  </style>
</head>
<body>
  <div class="container">
    <section class="hero">
      <a class="logo" href="https://ibb.co/RTGPkk9q" target="_blank" rel="noopener">
        <!-- Fallback glyph if the image host doesn't allow direct hotlinking -->
        <img src="https://ibb.co/RTGPkk9q" alt="CÓDÈX_V1 Logo" onerror="this.style.display='none'; this.parentElement.innerHTML='<span class=\'mono\'>CÓDÈX_V1</span>';" />
      </a>
      <div class="title">
        <span class="kicker">WhatsApp Automation</span>
        <h1>🤖 CÓDÈX_V1 <span class="hl">WhatsApp Bot</span></h1>
        <p>Built and maintained by <strong>CŒDĒX TECH</strong>. Supercharge your chats with automation, utilities, and smart tools.</p>
        <div class="badges">
          <span class="badge">Node.js</span>
          <span class="badge">Multi-Device</span>
          <span class="badge">Group Tools</span>
          <span class="badge">Education</span>
        </div>
      </div>
    </section>

    <section class="section">
      <a class="cta" href="https://whatsapp.com/channel/0029Vb7J9zAF1YlPSrPssl14" target="_blank" rel="noopener">📢 Join Official Channel</a>
      <div class="row" style="margin-top:10px;">
        <a class="btn" href="tel:263782747847">📞 +263 278 2747 847</a>
        <a class="btn" href="tel 263782747847">📞 +263 78 274 7847</a>
        <a class="btn" href="https://wa.me/263782747847" target="_blank" rel="noopener">💬 WhatsApp Dev</a>
      </div>
    </section>

    <div class="grid">
      <div class="card">
        <h2>✨ Features</h2>
        <ul>
          <li>Auto-reply and smart responses</li>
          <li>Group management (welcome, moderation, anti-spam)</li>
          <li>Utilities for productivity & education</li>
          <li>Fun commands and mini-games</li>
          <li>Customizable prefixes and permissions</li>
        </ul>
      </div>

      <div class="card">
        <h2>⚙️ Requirements</h2>
        <ul>
          <li>Node.js LTS & npm</li>
          <li>A WhatsApp account (Multi-Device enabled)</li>
          <li>Basic terminal knowledge</li>
        </ul>
      </div>

      <div class="card">
        <h2>🚀 Quick Start</h2>
        <div class="code"><pre><code># 1) Clone repository
git clone https://github.com/YourUsername/SECRET BOT ORGANIZATION.git
cd SECRET BOT ORGANIZATION 

# 2) Install dependencies
npm install

# 3) Start the bot
npm start

# 4) Pair your WhatsApp
# - Open WhatsApp &gt; Linked Devices
# - Scan the QR shown in your terminal
</code></pre></div>
      </div>

      <div class="card">
        <h2>🛠️ Configuration</h2>
        <p>Create a <span class="mono">.env</span> file in the project root to set tokens and options:</p>
        <div class="code"><pre><code># .env (example)
OWNER_NUMBER=263782747847
BOT_NAME=SECRET BOT ORGANIZATION_V1
PREFIX=!
ANTISPAM=true
CHANNEL_https://whatsapp.com/channel/0029Vb7J9zAF1YlPSrPssl14
</code></pre></div>
      </div>

      <div class="card">
        <h2>📚 Commands (Examples)</h2>
        <ul>
          <li><span class="mono">!help</span> – Show command list</li>
          <li><span class="mono">!menu</span> – Interactive menu</li>
          <li><span class="mono">!ping</span> – Check bot latency</li>
          <li><span class="mono">!group</span> – Group admin tools</li>
          <li><span class="mono">!setprefix</span> – Change command prefix</li>
        </ul>
      </div>

      <div class="card">
        <h2>👨‍💻 Developer</h2>
        <p><strong>CŒDĒX TECH</strong></p>
        <p>Contact: <a href="tel:+263782747847">+263782747847</a> &middot; <a href="tel:+263782747847">+263782747847</a></p>
        <p>Channel: <a href="https://whatsapp.com/channel/0029Vb7J9zAF1YlPSrPssl14" target="_blank" rel="noopener">Official WhatsApp Channel</a></p>
      </div>

      <div class="card" style="grid-column: 1 / -1;">
        <h2>⚠️ Disclaimer</h2>
        <p class="muted">
          This project is intended for <strong>educational and personal automation purposes only</strong>.
          Use responsibly and in accordance with your local laws and WhatsApp’s Terms of Service.
          The developers are <span class="warn">not responsible</span> for misuse or violations.
        </p>
      </div>
    </div>

    <p class="footer">© <span id="y"></span> CŒDĒX TECH · CÓDÈX_V1</p>
  </div>
  <script>
    // Year
    document.getElementById('y').textContent = new Date().getFullYear();
  </script>
</body>
</html>
