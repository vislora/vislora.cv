<!DOCTYPE html>
<html lang="en" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>VisLora — Lightweight LoRA Fine-Tuning for Computer Vision</title>
  <meta name="description" content="Open-source parameter-efficient fine-tuning and fast inference for Computer Vision models." />
  <style>
    :root {
      --bg: #090b10;
      --surface: #111520;
      --surface-hover: #171c2b;
      --border: rgba(255, 255, 255, 0.08);
      --text: #f3f4f6;
      --muted: #9ca3af;
      --accent: #38bdf8;
      --accent-2: #818cf8;
      --glow: rgba(56, 189, 248, 0.16);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    .bg-glow {
      position: fixed;
      top: -180px;
      left: 50%;
      transform: translateX(-50%);
      width: 760px;
      height: 420px;
      background: radial-gradient(circle, var(--glow) 0%, rgba(129, 140, 248, 0.08) 45%, transparent 72%);
      pointer-events: none;
      z-index: 0;
    }

    .container {
      position: relative;
      z-index: 1;
      max-width: 1080px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Navbar */
    header {
      border-bottom: 1px solid var(--border);
      backdrop-filter: blur(10px);
      position: sticky;
      top: 0;
      z-index: 20;
      background: rgba(9, 11, 16, 0.78);
    }

    .nav {
      height: 64px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 700;
      font-size: 1.1rem;
      letter-spacing: -0.02em;
      color: var(--text);
      text-decoration: none;
    }

    .brand-badge {
      font-size: 0.72rem;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      padding: 2px 7px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.14);
      color: var(--accent);
      border: 1px solid rgba(56, 189, 248, 0.3);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 24px;
      font-size: 0.92rem;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--text);
    }

    /* Hero */
    .hero {
      padding: 88px 0 64px;
      text-align: center;
    }

    .pill {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 14px;
      border-radius: 999px;
      background: var(--surface);
      border: 1px solid var(--border);
      color: var(--muted);
      font-size: 0.85rem;
      margin-bottom: 24px;
    }

    .pill-dot {
      width: 7px;
      height: 7px;
      border-radius: 50%;
      background: #34d399;
    }

    h1 {
      font-size: clamp(2.2rem, 5vw, 3.6rem);
      line-height: 1.12;
      letter-spacing: -0.03em;
      font-weight: 800;
      max-width: 820px;
      margin: 0 auto 20px;
      background: linear-gradient(135deg, #ffffff 30%, #93c5fd 75%, #a5b4fc 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .subtitle {
      max-width: 640px;
      margin: 0 auto 36px;
      color: var(--muted);
      font-size: 1.08rem;
    }

    .cta-group {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 14px;
      margin-bottom: 40px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 12px 22px;
      border-radius: 10px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      cursor: pointer;
      border: 1px solid transparent;
      transition: all 0.2s ease;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #06080d;
    }

    .btn-primary:hover {
      filter: brightness(1.08);
      transform: translateY(-1px);
    }

    .btn-secondary {
      background: var(--surface);
      color: var(--text);
      border-color: var(--border);
    }

    .btn-secondary:hover {
      background: var(--surface-hover);
      border-color: rgba(255, 255, 255, 0.18);
    }

    /* Install Box */
    .install-box {
      max-width: 520px;
      margin: 0 auto;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 12px;
      padding: 12px 16px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.9rem;
    }

    .install-cmd {
      color: #e5e7eb;
      overflow-x: auto;
      white-space: nowrap;
    }

    .install-cmd span {
      color: var(--accent);
      user-select: none;
    }

    .copy-btn {
      background: rgba(255, 255, 255, 0.06);
      color: var(--text);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 6px 12px;
      font-size: 0.8rem;
      cursor: pointer;
      flex-shrink: 0;
      transition: background 0.2s;
    }

    .copy-btn:hover {
      background: rgba(255, 255, 255, 0.12);
    }

    /* Features */
    section {
      padding: 56px 0;
    }

    .section-title {
      font-size: 1.5rem;
      font-weight: 700;
      letter-spacing: -0.02em;
      margin-bottom: 24px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 18px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 24px;
      transition: border-color 0.2s, transform 0.2s;
    }

    .card:hover {
      border-color: rgba(56, 189, 248, 0.35);
      transform: translateY(-2px);
    }

    .card h3 {
      font-size: 1.05rem;
      margin-bottom: 10px;
      color: var(--text);
    }

    .card p {
      color: var(--muted);
      font-size: 0.94rem;
    }

    /* Code Preview */
    .code-panel {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      overflow: hidden;
    }

    .code-header {
      padding: 12px 18px;
      border-bottom: 1px solid var(--border);
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.82rem;
      color: var(--muted);
      background: rgba(255, 255, 255, 0.02);
    }

    pre {
      padding: 20px;
      overflow-x: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 0.88rem;
      line-height: 1.65;
      color: #dbeafe;
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--border);
      padding: 32px 0;
      margin-top: 40px;
      color: var(--muted);
      font-size: 0.88rem;
      display: flex;
      flex-wrap: wrap;
      justify-content: space-between;
      gap: 16px;
    }

    footer a {
      color: var(--muted);
      text-decoration: none;
    }

    footer a:hover {
      color: var(--text);
    }

    @media (max-width: 640px) {
      .nav-links {
        gap: 14px;
        font-size: 0.85rem;
      }
      .hero {
        padding: 64px 0 48px;
      }
    }
  </style>
</head>
<body>
  <div class="bg-glow"></div>

  <header>
    <div class="container nav">
      <a href="#" class="brand">
        <span>VisLora</span>
        <span class="brand-badge">.cv</span>
      </a>
      <nav class="nav-links">
        <a href="#features">Features</a>
        <a href="#quickstart">Quickstart</a>
        <a href="https://github.com" target="_blank" rel="noopener">GitHub</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero">
      <div class="container">
        <div class="pill">
          <span class="pill-dot"></span>
          <span>Open-Source Computer Vision Toolkit</span>
        </div>
        <h1>Lightweight LoRA Fine-Tuning for Computer Vision</h1>
        <p class="subtitle">
          Train, adapt, and deploy compact visual adapters with minimal compute overhead.
          Built for fast experimentation, clean PyTorch workflows, and edge-ready inference.
        </p>

        <div class="cta-group">
          <a href="#quickstart" class="btn btn-primary">Get Started</a>
          <a href="https://github.com" target="_blank" rel="noopener" class="btn btn-secondary">
            Star on GitHub
          </a>
        </div>

        <div class="install-box">
          <code class="install-cmd"><span>$</span> pip install vislora</code>
          <button class="copy-btn" id="copyBtn" type="button" onclick="copyInstall()">Copy</button>
        </div>
      </div>
    </section>

    <section id="features">
      <div class="container">
        <h2 class="section-title">Why VisLora</h2>
        <div class="grid">
          <div class="card">
            <h3>Parameter-Efficient</h3>
            <p>Update only lightweight low-rank adapters instead of full backbone weights, cutting VRAM usage and training time.</p>
          </div>
          <div class="card">
            <h3>Vision-First API</h3>
            <p>Designed around vision backbones, detection/segmentation pipelines, and visual generation workflows.</p>
          </div>
          <div class="card">
            <h3>Easy Export &amp; Serving</h3>
            <p>Merge adapters cleanly into base weights or swap lightweight checkpoints dynamically at inference time.</p>
          </div>
        </div>
      </div>
    </section>

    <section id="quickstart">
      <div class="container">
        <h2 class="section-title">Quickstart</h2>
        <div class="code-panel">
          <div class="code-header">train_adapter.py</div>
