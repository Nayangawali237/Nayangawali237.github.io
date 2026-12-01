<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Living Identity README — @Nayangawali237</title>
  <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600;700&family=Outfit:wght@600;700;800;900&family=Space+Grotesk:wght@600;700&family=Syne:wght@700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-page: #ffffff;
      --bg-card: #f3f6ff;
      --bg-card-subtle: #f8faff;
      --border-card: #dbe4ff;
      --border-neutral: #d0d7de;
      --text-primary: #1f2328;
      --text-secondary: #59636e;
      --text-muted: #656d76;
      --accent-purple: #663399;
      --accent-blue: #0969da;
      --accent-periwinkle: #7c9dff;
      --accent-orange: #ff6a00;
      --accent-gold: #d99b38;
      --accent-yellow: #f1e05a;
      --font-display: 'Syne', 'Space Grotesk', 'Outfit', sans-serif;
      --font-sans: 'Space Grotesk', 'Inter', -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
      --font-mono: 'JetBrains Mono', ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, monospace;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: var(--font-sans);
      background-color: #050302;
      color: var(--text-primary);
    /* Interactive Three.js Background Canvas with Dynamic Obsidian, Bronze-Gold & Molten Orange Horizon Mix */
    #three-bg-canvas {
      --bg-glow-x: 84%;
      --bg-glow-y: 72%;
      --bg-gold-x: 12%;
      --bg-gold-y: 66%;
      position: fixed;
      top: 0;
      left: 0;
      width: 100vw;
      height: 100vh;
      z-index: 0;
      pointer-events: auto;
      display: block;
      background:
        radial-gradient(ellipse 88% 68% at var(--bg-glow-x) var(--bg-glow-y), rgba(255, 112, 0, 0.82) 0%, rgba(235, 92, 0, 0.42) 34%, transparent 72%),
        radial-gradient(ellipse 78% 64% at var(--bg-gold-x) var(--bg-gold-y), rgba(196, 134, 42, 0.64) 0%, rgba(122, 78, 20, 0.28) 45%, transparent 76%),
        radial-gradient(circle at 50% 22%, #090604 0%, #050302 64%, #180e06 100%);
      transition: background 0.12s ease-out;
    }

    /* Subtle tactile grain overlay matching the Gravity artwork */
    .grain-overlay {
      position: fixed;
      inset: 0;
      z-index: 1;
      pointer-events: none;
      opacity: 0.055;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='noiseFilter'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23noiseFilter)'/%3E%3C/svg%3E");
    }

    /* Ensure Studio & Window sit cleanly above the 3D background */
    .studio-bar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(12, 8, 5, 0.8);
      backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(255, 140, 36, 0.22);
      padding: 12px 24px;
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 12px;
    }

    .studio-brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 600;
      color: #f8efe6;
    }

    .status-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: #ff6a00;
      box-shadow: 0 0 12px rgba(255, 106, 0, 0.85);
      animation: pulse 2s infinite;
    }

    @keyframes pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.45; }
    }

    .studio-controls {
      display: flex;
      align-items: center;
      gap: 8px;
      flex-wrap: wrap;
    }

    .btn {
      font-family: var(--font-sans);
      font-size: 13px;
      font-weight: 500;
      padding: 6px 14px;
      border-radius: 6px;
      border: 1px solid var(--border-neutral);
      background: #ffffff;
      color: var(--text-primary);
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 6px;
      transition: all 0.15s ease;
    }

    .btn:hover {
      background: #f3f4f6;
      border-color: #afb8c1;
    }

    .btn-primary {
      background: #1f2328;
      color: #ffffff;
      border-color: #1f2328;
    }

    .btn-primary:hover {
      background: #32383f;
    }

    .btn-accent {
      background: #fff3e6;
      color: #c2410c;
      border-color: #fdba74;
    }

    .btn-accent:hover {
      background: #ffedd5;
    }

    /* Main Container */
    .wrapper {
      position: relative;
      z-index: 10;
      max-width: 960px;
      margin: 28px auto 64px;
      padding: 0 16px;
      pointer-events: none;
    }

    /* GitHub Chrome Simulation */
    .gh-window {
      pointer-events: auto;
      background: rgba(255, 255, 255, 0.94);
      backdrop-filter: blur(18px);
      border: 1px solid rgba(255, 162, 76, 0.35);
      border-radius: 14px;
      box-shadow: 0 24px 64px rgba(0, 0, 0, 0.72), 0 0 48px rgba(255, 106, 0, 0.22);
      overflow: hidden;
    }

    .gh-header {
      background: #f6f8fa;
      border-bottom: 1px solid var(--border-neutral);
      padding: 12px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 13px;
    }

    .gh-breadcrumb {
      display: flex;
      align-items: center;
      gap: 8px;
      font-family: var(--font-mono);
      color: var(--text-secondary);
    }

    .gh-breadcrumb strong {
      color: var(--text-primary);
      font-weight: 600;
    }

    .gh-tabs {
      display: flex;
      gap: 4px;
      background: #eaeef2;
      padding: 3px;
      border-radius: 6px;
    }

    .gh-tab {
      padding: 4px 12px;
      font-size: 12px;
      font-weight: 500;
      border-radius: 4px;
      border: none;
      background: transparent;
      color: var(--text-secondary);
      cursor: pointer;
    }

    .gh-tab.active {
      background: #ffffff;
      color: var(--text-primary);
      box-shadow: 0 1px 2px rgba(0,0,0,0.08);
    }

    /* Living Identity Hero Card with Interactive Obsidian + Bronze-Gold + Molten Orange Mix */
    .identity-card {
      --card-mx: 85%;
      --card-my: 78%;
      --card-gx: 10%;
      --card-gy: 74%;
      position: relative;
      background-color: #090604;
      background-image:
        radial-gradient(circle 340px at var(--card-mx) var(--card-my), rgba(255, 115, 0, 0.85) 0%, rgba(224, 82, 0, 0.42) 42%, transparent 76%),
        radial-gradient(circle 310px at var(--card-gx) var(--card-gy), rgba(196, 134, 42, 0.66) 0%, rgba(115, 74, 18, 0.28) 48%, transparent 78%),
        linear-gradient(to right, rgba(255, 179, 102, 0.08) 1px, transparent 1px),
        linear-gradient(to bottom, rgba(255, 179, 102, 0.08) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 32px 32px, 32px 32px;
      border: 1px solid rgba(255, 152, 56, 0.42);
      border-radius: 18px;
      padding: 28px 34px 24px;
      overflow: hidden;
      color: #ffffff;
      box-shadow: inset 0 0 60px rgba(0, 0, 0, 0.55), 0 16px 40px rgba(255, 106, 0, 0.18);
      cursor: crosshair;
      transition: border-color 0.2s ease, box-shadow 0.2s ease;
    }

    .identity-card:hover {
      border-color: rgba(255, 175, 85, 0.72);
      box-shadow: inset 0 0 50px rgba(0, 0, 0, 0.45), 0 20px 48px rgba(255, 115, 0, 0.3);
    }

    .card-top-meta {
      display: flex;
      justify-content: space-between;
      align-items: center;
      font-family: var(--font-mono);
      font-size: 11px;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: rgba(255, 224, 194, 0.72);
      margin-bottom: 26px;
    }

    .card-top-meta .handle {
      text-transform: none;
      letter-spacing: 0.02em;
      color: #ffbe78;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.25fr 0.95fr;
      align-items: center;
      gap: 20px;
      margin-bottom: 28px;
    }

    @media (max-width: 720px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }
    }

    /* Crisp White-to-Warm-Gold Display Typography on Dark Gravity Mix */
    .halftone-name {
      font-family: var(--font-display);
      font-size: clamp(40px, 5.8vw, 66px);
      font-weight: 800;
      line-height: 0.96;
      letter-spacing: -0.02em;
      text-transform: uppercase;
      color: #ffffff;
      background: linear-gradient(135deg, #ffffff 0%, #fff2e2 62%, #ffb366 100%);
      -webkit-background-clip: text;
      background-clip: text;
      -webkit-text-fill-color: transparent;
      margin-bottom: 18px;
      word-break: break-word;
      filter: drop-shadow(0 4px 18px rgba(0, 0, 0, 0.45));
    }

    .hero-stack {
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 600;
      letter-spacing: 0.08em;
      text-transform: uppercase;
      color: #ffe8d1;
      margin-bottom: 6px;
    }

    .hero-location {
      font-family: var(--font-mono);
      font-size: 12px;
      font-weight: 500;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      color: rgba(255, 214, 173, 0.75);
    }

    /* Right Orbital Avatar Emblem */
    .orbital-wrap {
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .orbital-ring {
      position: relative;
      width: 224px;
      height: 224px;
      border-radius: 50%;
      border: 1px solid rgba(255, 166, 77, 0.35);
      display: flex;
      align-items: center;
      justify-content: center;
      background: radial-gradient(circle, rgba(255, 119, 0, 0.16) 0%, rgba(10, 6, 3, 0.45) 70%);
      box-shadow: 0 0 36px rgba(255, 106, 0, 0.22);
    }

    .orbital-ring::before {
      content: "";
      position: absolute;
      inset: 10px;
      border-radius: 50%;
      border: 1.5px dashed rgba(255, 184, 108, 0.42);
      animation: spinSlow 45s linear infinite;
    }

    @keyframes spinSlow {
      from { transform: rotate(0deg); }
      to { transform: rotate(360deg); }
    }

    .profile-avatar {
      width: 176px;
      height: 176px;
      border-radius: 50%;
      object-fit: cover;
      border: 3px solid rgba(255, 232, 209, 0.9);
      box-shadow: 0 8px 28px rgba(0, 0, 0, 0.65);
      position: relative;
      z-index: 2;
      background: #1a1008;
    }

    /* Card Bottom Metrics Bar */
    .card-metrics {
      border-top: 1px solid rgba(255, 179, 102, 0.25);
      padding-top: 18px;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    @media (max-width: 600px) {
      .card-metrics {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .metric-item {
      position: relative;
    }

    .metric-label {
      font-family: var(--font-mono);
      font-size: 10px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: rgba(255, 224, 194, 0.72);
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding-right: 16px;
      margin-bottom: 4px;
    }

    .metric-label::after {
      content: "•";
      color: #ff8c24;
      font-size: 14px;
    }

    .metric-val {
      font-family: var(--font-mono);
      font-size: 22px;
      font-weight: 700;
      color: #ffffff;
    }

    .card-watermark {
      text-align: right;
      font-family: var(--font-mono);
      font-size: 10px;
      color: rgba(255, 224, 194, 0.6);
      margin-top: 8px;
    }

    .panel-card .card-watermark {
      color: var(--text-muted);
    }

    /* Centered Intro Tagline */
    .centered-intro {
      text-align: center;
      margin: 26px auto 10px;
    }

    .centered-intro .role-line {
      font-size: 15px;
      color: var(--text-primary);
      margin-bottom: 8px;
    }

    .centered-intro .bio-line {
      font-size: 15px;
      color: var(--text-secondary);
      margin-bottom: 12px;
    }

    .centered-intro .links-line a {
      color: #c2410c;
      text-decoration: none;
      font-size: 15px;
      font-weight: 600;
    }

    .centered-intro .links-line a:hover {
      text-decoration: underline;
    }

    /* Star Divider */
    .star-divider {
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 12px;
      margin: 30px auto;
      max-width: 460px;
      color: #9a3412;
      font-size: 12px;
    }

    .star-divider .line {
      flex: 1;
      height: 1px;
      background: #9a3412;
      opacity: 0.45;
    }

    /* Section Headings */
    .section-heading {
      font-family: var(--font-display);
      font-size: 26px;
      font-weight: 800;
      text-transform: uppercase;
      color: var(--text-primary);
      padding-bottom: 10px;
      border-bottom: 1px solid #d8dee4;
      margin-bottom: 20px;
      letter-spacing: -0.01em;
    }

    /* Identity Split Box */
    .signal-box {
      display: grid;
      grid-template-columns: 1.5fr 1fr;
      border: 1px solid #d0d7de;
      border-radius: 4px;
      background: #ffffff;
    }

    @media (max-width: 640px) {
      .signal-box {
        grid-template-columns: 1fr;
      }
    }

    .signal-left {
      padding: 20px 22px;
      border-right: 1px solid #d0d7de;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    @media (max-width: 640px) {
      .signal-left {
        border-right: none;
        border-bottom: 1px solid #d0d7de;
      }
    }

    .signal-left p {
      font-size: 15px;
      color: var(--text-primary);
    }

    .focus-pills code {
      font-family: var(--font-mono);
      font-size: 12.5px;
      background: #fff3e6;
      border: 1px solid #fed7aa;
      padding: 3px 7px;
      border-radius: 5px;
      color: #9a3412;
    }

    .signal-sub {
      font-size: 13.5px !important;
      color: var(--text-muted) !important;
    }

    .signal-right {
      padding: 20px 22px;
    }

    .live-badge {
      display: inline-block;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 600;
      letter-spacing: 0.08em;
      background: #fff3e6;
      color: #c2410c;
      padding: 3px 8px;
      border-radius: 4px;
      margin-bottom: 14px;
    }

    .signal-stat-list {
      list-style: none;
      font-size: 15px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .signal-stat-list strong {
      font-weight: 700;
      color: var(--text-primary);
    }

    /* Warm Amber-Tinted Feature Panels */
    .panel-card {
      background: linear-gradient(145deg, #fffaf5 0%, #fff4e8 100%);
      border: 1px solid #fed7aa;
      border-radius: 16px;
      padding: 26px 30px 20px;
    }

    .panel-eyebrow {
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: #9a3412;
      margin-bottom: 6px;
    }

    .panel-title {
      font-family: var(--font-display);
      font-size: 21px;
      font-weight: 800;
      text-transform: uppercase;
      letter-spacing: 0.01em;
      color: var(--text-primary);
      padding-bottom: 18px;
      border-bottom: 1px dashed rgba(234, 88, 12, 0.35);
      margin-bottom: 24px;
    }

    /* 01 02 03 Focus Grid */
    .focus-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 24px;
      padding-bottom: 12px;
    }

    @media (max-width: 600px) {
      .focus-grid {
        grid-template-columns: 1fr;
      }
    }

    .focus-num {
      font-family: var(--font-mono);
      font-size: 24px;
      font-weight: 700;
      color: #ea580c;
      margin-bottom: 14px;
    }

    .focus-lang {
      font-family: var(--font-mono);
      font-size: 14.5px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 4px;
    }

    .focus-note {
      font-family: var(--font-mono);
      font-size: 11.5px;
      color: var(--text-muted);
    }

    .section-caption {
      text-align: center;
      font-size: 14px;
      color: var(--text-secondary);
      margin-top: 18px;
    }

    /* Technology Spectrum */
    .tech-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 28px;
      padding-bottom: 18px;
    }

    @media (max-width: 600px) {
      .tech-grid {
        grid-template-columns: 1fr;
      }
    }

    .tech-badge {
      width: 28px;
      height: 28px;
      border-radius: 6px;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .tech-name {
      font-family: var(--font-mono);
      font-size: 14.5px;
      font-weight: 600;
      color: var(--text-primary);
      margin-bottom: 2px;
    }

    .tech-pct {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-muted);
      margin-bottom: 10px;
    }

    .tech-bar-track {
      height: 3px;
      background: rgba(234, 88, 12, 0.16);
      border-radius: 2px;
      overflow: hidden;
    }

    .tech-bar-fill {
      height: 100%;
      border-radius: 2px;
    }

    /* Project Constellation */
    .constellation-stage {
      position: relative;
      min-height: 230px;
      display: flex;
      align-items: center;
      justify-content: space-around;
      flex-wrap: wrap;
      gap: 20px;
      padding: 16px 8px;
    }

    .constellation-lines {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      pointer-events: none;
    }

    .orbit-node {
      position: relative;
      z-index: 2;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      text-decoration: none;
      transition: transform 0.2s ease;
    }

    .orbit-node:hover {
      transform: translateY(-3px);
    }

    .node-circle {
      width: 62px;
      height: 62px;
      border-radius: 50%;
      border: 1.5px dashed rgba(234, 88, 12, 0.55);
      display: flex;
      align-items: center;
      justify-content: center;
      background: rgba(255, 237, 213, 0.7);
      margin-bottom: 10px;
    }

    .node-circle.featured {
      width: 96px;
      height: 96px;
      border-color: rgba(234, 88, 12, 0.75);
      background: rgba(255, 106, 0, 0.18);
    }

    .node-pill {
      padding: 4px 7px;
      border-radius: 5px;
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 700;
      color: #fff;
      background: #d97706;
    }

    .node-circle.featured .node-pill {
      background: #ea580c;
      padding: 6px 9px;
      font-size: 11px;
    }

    .node-title {
      font-family: var(--font-mono);
      font-size: 13.5px;
      font-weight: 600;
      color: var(--text-primary);
    }

    .node-meta {
      font-family: var(--font-mono);
      font-size: 10.5px;
      color: var(--text-muted);
    }

    /* Project Launch Sequence Timeline */
    .timeline-wrap {
      position: relative;
      padding: 28px 10px 24px;
    }

    .timeline-axis {
      position: absolute;
      top: 50%;
      left: 6%;
      right: 6%;
      height: 1px;
      border-top: 1.5px dashed rgba(234, 88, 12, 0.5);
      transform: translateY(-50%);
    }

    .timeline-grid {
      position: relative;
      z-index: 2;
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 12px;
    }

    @media (max-width: 720px) {
      .timeline-grid {
        grid-template-columns: 1fr;
        gap: 20px;
      }
      .timeline-axis {
        display: none;
      }
    }

    .tl-item {
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      min-height: 185px;
      justify-content: center;
    }

    .tl-item.top {
      justify-content: flex-start;
    }

    .tl-item.bottom {
      justify-content: flex-end;
    }

    .tl-date {
      font-family: var(--font-mono);
      font-size: 10px;
      color: var(--text-muted);
      margin-bottom: 3px;
    }

    .tl-name {
      font-family: var(--font-mono);
      font-size: 13px;
      font-weight: 600;
      color: var(--text-primary);
    }

    .tl-desc {
      font-family: var(--font-mono);
      font-size: 10px;
      color: var(--text-muted);
      max-width: 170px;
      white-space: nowrap;
      overflow: hidden;
      text-overflow: ellipsis;
      margin: 2px 0;
    }

    .tl-stats {
      font-family: var(--font-mono);
      font-size: 10px;
      font-weight: 600;
      color: #c2410c;
    }

    .tl-dot {
      width: 38px;
      height: 38px;
      border-radius: 50%;
      background: #ffedd5;
      border: 1.5px dashed #ea580c;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-mono);
      font-size: 9px;
      font-weight: 700;
      color: #7c2d12;
      margin: 10px 0;
    }

    .timeline-footer {
      font-family: var(--font-mono);
      font-size: 11px;
      color: var(--text-muted);
      margin-top: 12px;
    }

    /* 4-Column Repository Table */
    .repo-table {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      border: 1px solid #d0d7de;
      border-radius: 4px;
      margin-top: 18px;
      background: #ffffff;
    }

    @media (max-width: 720px) {
      .repo-table {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    @media (max-width: 480px) {
      .repo-table {
        grid-template-columns: 1fr;
      }
    }

    .repo-col {
      padding: 18px 16px;
      border-right: 1px solid #d0d7de;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 14px;
    }

    .repo-col:last-child {
      border-right: none;
    }

    .repo-col a {
      font-size: 15px;
      font-weight: 600;
      color: #c2410c;
      text-decoration: none;
      word-break: break-word;
    }

    .repo-col a:hover {
      text-decoration: underline;
    }

    .repo-col p {
      font-size: 14px;
      color: var(--text-primary);
      line-height: 1.45;
    }

    .repo-col .repo-meta {
      font-size: 13px;
      color: var(--text-muted);
    }

    /* Momentum Grid */
    .momentum-grid {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 20px;
      padding: 12px 0 22px;
    }

    @media (max-width: 600px) {
      .momentum-grid {
        grid-template-columns: repeat(2, 1fr);
      }
    }

    .mom-val {
      font-family: var(--font-mono);
      font-size: 26px;
      font-weight: 700;
      color: var(--text-primary);
      margin-bottom: 4px;
    }

    .mom-lbl {
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-muted);
      margin-bottom: 18px;
    }

    .mom-track {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .mom-circle {
      width: 16px;
      height: 16px;
      border-radius: 50%;
      background: #ffedd5;
      border: 1px solid #ea580c;
      flex-shrink: 0;
    }

    .mom-dashes {
      flex: 1;
      height: 1px;
      border-top: 1px dashed rgba(234, 88, 12, 0.5);
    }

    /* Open Channel Card */
    .channel-body {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 24px;
      padding: 10px 0 18px;
    }

    .channel-rows {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }

    .channel-row {
      display: flex;
      align-items: center;
      gap: 14px;
    }

    .channel-icon {
      width: 24px;
      height: 24px;
      border-radius: 6px;
      background: #ffedd5;
      color: #c2410c;
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-mono);
      font-size: 11px;
      font-weight: 700;
    }

    .channel-lbl {
      font-family: var(--font-mono);
      font-size: 10.5px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--text-muted);
      width: 82px;
    }

    .channel-val {
      font-family: var(--font-mono);
      font-size: 14px;
      color: var(--text-primary);
      text-decoration: none;
    }

    .channel-val:hover {
      text-decoration: underline;
    }

    .channel-orb {
      width: 116px;
      height: 116px;
      border-radius: 50%;
      background: radial-gradient(circle at 35% 35%, #ffedd5 0%, #fdba74 65%, #ea580c 100%);
      border: 1px solid #fb923c;
      position: relative;
      flex-shrink: 0;
    }

    .channel-orb::after {
      content: "";
      position: absolute;
      inset: 14px;
      border-radius: 50%;
      border: 1px dashed #9a3412;
    }

    .footer-signoff {
      text-align: center;
      margin-top: 28px;
    }

    .footer-signoff .links {
      margin-bottom: 16px;
    }

    .footer-signoff .links a {
      color: #c2410c;
      text-decoration: none;
      font-size: 15px;
      font-weight: 600;
    }

    .footer-signoff .credit {
      font-size: 13.5px;
      color: var(--text-secondary);
    }

    .footer-signoff .credit a {
      color: #c2410c;
      text-decoration: none;
    }

    /* Code Export View */
    .code-view {
      display: none;
      padding: 24px;
      background: #0d1117;
      color: #e6edf3;
    }

    .code-view.active {
      display: block;
    }

    .readme-body.hidden {
      display: none;
    }

    .code-toolbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 14px;
      padding-bottom: 12px;
      border-bottom: 1px solid #30363d;
    }

    .code-toolbar span {
      font-family: var(--font-mono);
      font-size: 12.5px;
      color: #8b949e;
    }

    pre.markdown-output {
      font-family: var(--font-mono);
      font-size: 12.5px;
      line-height: 1.6;
      white-space: pre-wrap;
      word-break: break-word;
      color: #c9d1d9;
      max-height: 680px;
      overflow-y: auto;
    }

    /* Toast Notification */
    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: #1f2328;
      color: #ffffff;
      padding: 10px 16px;
      border-radius: 8px;
      font-size: 13px;
      font-weight: 500;
      box-shadow: 0 8px 20px rgba(0,0,0,0.2);
      opacity: 0;
      transform: translateY(10px);
      pointer-events: none;
      transition: all 0.2s ease;
      z-index: 200;
    }

    .toast.show {
      opacity: 1;
      transform: translateY(0);
    }
  </style>
</head>
<body>

  <!-- Interactive 3D Gravity Well & Magnet Field Background -->
  <canvas id="three-bg-canvas" title="Move cursor to bend gravity well · Click for magnetic pulse · Drag to orbit"></canvas>
  <div class="grain-overlay" aria-hidden="true"></div>

  <!-- Studio Toolbar -->
  <header class="studio-bar">
    <div class="studio-brand">
      <span class="status-dot" id="liveDot"></span>
      <span id="liveStatusText">LIVE GITHUB SYNC · @Nayangawali237</span>
    </div>
    <div class="studio-controls">
      <button class="btn" onclick="refreshGitHubData()">↻ Sync Live API</button>
      <button class="btn btn-accent" onclick="copyMarkdown()">Copy README.md</button>
      <button class="btn btn-primary" onclick="downloadMarkdown()">Download README.md</button>
    </div>
  </header>

  <main class="wrapper">
    <div class="gh-window">
      <!-- GitHub Repo Header Bar -->
      <div class="gh-header">
        <div class="gh-breadcrumb">
          <svg height="16" viewBox="0 0 16 16" width="16" fill="#1f2328">
            <path d="M8 0c4.42 0 8 3.58 8 8a8.013 8.013 0 0 1-5.45 7.59c-.4.08-.55-.17-.55-.38 0-.27.01-1.13.01-2.2 0-.75-.25-1.23-.54-1.48 1.78-.2 3.65-.88 3.65-3.95 0-.88-.31-1.59-.82-2.15.08-.2.36-1.02-.08-2.12 0 0-.67-.22-2.2.82-.64-.18-1.32-.27-2-.27-.68 0-1.36.09-2 .27-1.53-1.03-2.2-.82-2.2-.82-.44 1.1-.16 1.92-.08 2.12-.51.56-.82 1.28-.82 2.15 0 3.06 1.86 3.75 3.64 3.95-.23.2-.44.55-.51 1.07-.46.21-1.61.55-2.33-.66-.15-.24-.6-.83-1.23-.82-.67.01-.27.38.01.53.34.19.73.9.82 1.13.16.45.68 1.31 2.69.94 0 .67.01 1.3.01 1.49 0 .21-.15.45-.55.38A7.995 7.995 0 0 1 0 8c0-4.42 3.58-8 8-8Z"></path>
          </svg>
          <span>Nayangawali237</span> / <strong>README.md</strong>
        </div>
        <div class="gh-tabs">
          <button class="gh-tab active" id="tabPreview" onclick="switchTab('preview')">Preview</button>
          <button class="gh-tab" id="tabCode" onclick="switchTab('code')">Code</button>
        </div>
      </div>

      <!-- LIVE PREVIEW VIEW -->
      <div class="readme-body" id="previewContainer">

        <!-- 1. Living Identity Hero Card -->
        <section class="identity-card">
          <div class="card-top-meta">
            <span>///// LIVING IDENTITY \\\\\</span>
            <span class="handle" id="heroHandle">@Nayangawali237</span>
          </div>

          <div class="hero-grid">
            <div>
              <h1 class="halftone-name" id="heroName">NAYAN<br>GAWALI</h1>
              <div class="hero-stack" id="heroStack">JAVASCRIPT / PYTHON / HTML / CSS</div>
              <div class="hero-location" id="heroLocation">MAHARASHTRA, INDIA</div>
            </div>

            <div class="orbital-wrap">
              <div class="orbital-ring">
                <img
                  id="heroAvatar"
                  class="profile-avatar"
                  src="https://github.com/Nayangawali237.png?size=400"
                  onerror="this.onerror=null; this.src='https://placehold.co/400x400/1a1008/ffb366?text=NG';"
                  alt="@Nayangawali237 Profile Picture"
                />
              </div>
            </div>
          </div>

          <div class="card-metrics">
            <div class="metric-item">
              <div class="metric-label">REPOSITORIES</div>
              <div class="metric-val" id="statRepos">—</div>
            </div>
            <div class="metric-item">
              <div class="metric-label">CORE STACK</div>
              <div class="metric-val" id="statTopLang">JS / PY</div>
            </div>
            <div class="metric-item">
              <div class="metric-label">FOLLOWING</div>
              <div class="metric-val" id="statFollowing">—</div>
            </div>
            <div class="metric-item">
              <div class="metric-label">FOLLOWERS</div>
              <div class="metric-val" id="statFollowers">—</div>
            </div>
          </div>
          <div class="card-watermark">living-identity · @Nayangawali237</div>
        </section>

        <!-- Centered Sub-Hero Bio -->
        <div class="centered-intro">
          <p class="role-line"><strong id="roleTitle">Software Developer &amp; Cloud Builder</strong> · <span id="roleLocation">Maharashtra, India</span></p>
          <p class="bio-line" id="bioText">Building useful things and sharing the work in public.</p>
          <p class="links-line">
            <a href="https://github.com/Nayangawali237" target="_blank" rel="noopener">GitHub</a>
            &nbsp;·&nbsp;
            <a href="https://github.com/Nayangawali237?tab=repositories" target="_blank" rel="noopener" id="secondaryLink">Portfolio</a>
          </p>
        </div>

        <div class="star-divider">
          <span>✦</span><span class="line"></span><span>✦</span>
        </div>

        <!-- 2. Identity, with signal -->
        <h2 class="section-heading">Identity, with signal</h2>
        <div class="signal-box">
          <div class="signal-left">
            <p id="signalBio">Building useful things and sharing the work in public.</p>
            <p class="focus-pills"><strong>Focus:</strong> <span id="focusPillsHtml"><code>JavaScript</code> · <code>Python</code> · <code>HTML</code></span></p>
            <p class="signal-sub">Thoughtful collaboration, ambitious products, and useful open source.</p>
          </div>
          <div class="signal-right">
            <span class="live-badge">LIVE SIGNAL</span>
            <ul class="signal-stat-list">
              <li><strong id="sigRepos">—</strong> public repos</li>
              <li><strong id="sigTopLang">JavaScript</strong> primary stack</li>
              <li><strong id="sigFollowing">—</strong> following</li>
              <li><strong id="sigFollowers">—</strong> followers</li>
            </ul>
          </div>
        </div>

        <div class="star-divider">
          <span>✦</span><span class="line"></span><span>✦</span>
        </div>

        <!-- 3. What moves the work -->
        <h2 class="section-heading">What moves the work</h2>
        <div class="panel-card">
          <div class="panel-eyebrow">CURRENT FOCUS</div>
          <div class="panel-title">Ideas taking shape</div>
          <div class="focus-grid" id="focusGrid">
            <div>
              <div class="focus-num">01</div>
              <div class="focus-lang">JavaScript</div>
              <div class="focus-note">Current focus</div>
            </div>
            <div>
              <div class="focus-num">02</div>
              <div class="focus-lang">Python</div>
              <div class="focus-note">In the build queue</div>
            </div>
            <div>
              <div class="focus-num">03</div>
              <div class="focus-lang">HTML / CSS</div>
              <div class="focus-note">In the build queue</div>
            </div>
          </div>
          <div class="card-watermark">living-identity</div>
        </div>
        <p class="section-caption">Positioning is useful when the proof is close behind it.</p>

        <div class="star-divider">
          <span>✦</span><span class="line"></span><span>✦</span>
        </div>

        <!-- 4. The tools behind the signal -->
        <h2 class="section-heading">The tools behind the signal</h2>
        <div class="panel-card">
          <div class="panel-eyebrow">TECHNOLOGY SPECTRUM</div>
          <div class="panel-title">The tools behind the work</div>
          <div class="tech-grid" id="techGrid">
            <!-- Populated dynamically from public repos -->
          </div>
          <div class="card-watermark">living-identity</div>
        </div>
        <p class="section-caption" id="techCaption">JavaScript · Python · HTML · chosen for the work, not the trend</p>

        <div class="star-divider">
          <span>✦</span><span class="line"></span><span>✦</span>
        </div>

        <!-- 5. Built, shipped, shared -->
        <h2 class="section-heading">Built, shipped, shared</h2>
        <div class="panel-card" style="margin-bottom: 20px;">
          <div class="panel-eyebrow">PROJECT CONSTELLATION</div>
          <div class="panel-title">A universe of work</div>
          <div class="constellation-stage" id="constellationStage">
            <!-- Populated dynamically -->
          </div>
          <div class="card-watermark">living-identity</div>
        </div>

        <!-- 6. Project Launch Sequence -->
        <div class="panel-card">
          <div class="panel-eyebrow">PROJECT LAUNCH SEQUENCE</div>
          <div class="panel-title">Where the work went next</div>
          <div class="timeline-wrap">
            <div class="timeline-axis"></div>
            <div class="timeline-grid" id="timelineGrid">
              <!-- Populated dynamically -->
            </div>
          </div>
          <div class="timeline-footer" id="timelineFooter">4 featured repositories · follow the line from first signal to latest motion</div>
          <div class="card-watermark">living-identity</div>
        </div>

        <!-- 4-Column Repo Table -->
        <div class="repo-table" id="repoTable">
          <!-- Populated dynamically -->
        </div>

        <div class="star-divider">
          <span>✦</span><span class="line"></span><span>✦</span>
        </div>

        <!-- 7. Momentum, made visible -->
        <h2 class="section-heading">Momentum, made visible</h2>
        <div class="panel-card">
          <div class="panel-eyebrow">PROFILE SIGNAL</div>
          <div class="panel-title">Momentum, made visible</div>
          <div class="momentum-grid">
            <div>
              <div class="mom-val" id="momRepos">—</div>
              <div class="mom-lbl">REPOSITORIES</div>
              <div class="mom-track"><span class="mom-circle"></span><span class="mom-dashes"></span></div>
            </div>
            <div>
              <div class="mom-val" id="momTopLang">JS / PY</div>
              <div class="mom-lbl">PRIMARY FOCUS</div>
              <div class="mom-track"><span class="mom-circle"></span><span class="mom-dashes"></span></div>
            </div>
            <div>
              <div class="mom-val" id="momFollowing">—</div>
              <div class="mom-lbl">FOLLOWING</div>
              <div class="mom-track"><span class="mom-circle"></span><span class="mom-dashes"></span></div>
            </div>
            <div>
              <div class="mom-val" id="momFollowers">—</div>
              <div class="mom-lbl">FOLLOWERS</div>
              <div class="mom-track"><span class="mom-circle"></span><span class="mom-dashes"></span></div>
            </div>
          </div>
          <div class="card-watermark">living-identity</div>
        </div>

        <div class="star-divider">
          <span>✦</span><span class="line"></span><span>✦</span>
        </div>

        <!-- 8. Make something worth noticing -->
        <h2 class="section-heading">Make something worth noticing</h2>
        <p style="font-size: 15px; color: var(--text-primary); margin-bottom: 18px;">
          I like working with people who care about craft, context, and shipping the useful version.
        </p>

        <div class="panel-card">
          <div class="panel-eyebrow">OPEN CHANNEL</div>
          <div class="panel-title">Build the next chapter</div>
          <div class="channel-body">
            <div class="channel-rows">
              <div class="channel-row">
                <div class="channel-icon">GH</div>
                <div class="channel-lbl">GITHUB</div>
                <a class="channel-val" href="https://github.com/Nayangawali237" target="_blank" rel="noopener">@Nayangawali237</a>
              </div>
              <div class="channel-row">
                <div class="channel-icon">↗</div>
                <div class="channel-lbl">WEBSITE</div>
                <a class="channel-val" id="channelBlog" href="https://github.com/Nayangawali237" target="_blank" rel="noopener">github.com/Nayangawali237</a>
              </div>
            </div>
            <div class="channel-orb" aria-hidden="true"></div>
          </div>
          <div class="card-watermark">living-identity</div>
        </div>

        <div class="footer-signoff">
          <div class="links">
            <a href="https://github.com/Nayangawali237" target="_blank" rel="noopener">GitHub</a>
            &nbsp;·&nbsp;
            <a href="https://github.com/Nayangawali237?tab=repositories" target="_blank" rel="noopener" id="footerBlogLink">Repositories</a>
          </div>
          <div class="credit">
            <span id="footerName">Nayan Gawali</span> · Living Identity README
          </div>
        </div>

      </div>

      <!-- RAW MARKDOWN CODE VIEW -->
      <div class="code-view" id="codeContainer">
        <div class="code-toolbar">
          <span>Nayangawali237/README.md (GitHub-Flavored Markdown + Live Dynamic Cards)</span>
          <button class="btn btn-accent" onclick="copyMarkdown()">Copy Raw Markdown</button>
        </div>
        <pre class="markdown-output" id="markdownOutput"></pre>
      </div>
    </div>
  </main>

  <div class="toast" id="toast">Copied README.md to clipboard!</div>

  <script>
    const USERNAME = "Nayangawali237";

    const LANG_COLORS = {
      JavaScript: "#f1e05a",
      TypeScript: "#3178c6",
      Python: "#3572A5",
      HTML: "#e34c26",
      CSS: "#663399",
      Java: "#b07219",
      "C++": "#f34b7d",
      C: "#555555",
      Shell: "#89e051",
      Go: "#00ADD8",
      Rust: "#dea584",
      Jupyter: "#DA5B0B",
      Dart: "#00B4AB",
      Kotlin: "#A97BFF"
    };

    let state = {
      name: "Nayan Gawali",
      login: USERNAME,
      avatarUrl: `https://github.com/${USERNAME}.png?size=400`,
      bio: "Building useful things and sharing the work in public.",
      location: "Maharashtra, India",
      blog: "",
      publicRepos: 6,
      followers: 12,
      following: 15,
      totalStars: 8,
      topLanguages: [
        { name: "JavaScript", pct: 48, color: "#f1e05a" },
        { name: "Python", pct: 32, color: "#3572A5" },
        { name: "HTML", pct: 20, color: "#e34c26" }
      ],
      featuredRepos: [
        {
          name: "Nayangawali237",
          description: "Living identity profile repository and live telemetry.",
          language: "Markdown",
          stars: 1,
          updated: "01 / Dec 2026",
          url: `https://github.com/${USERNAME}`
        }
      ]
    };

    function formatDateShort(isoString) {
      if (!isoString) return "Recent";
      const d = new Date(isoString);
      const day = String(d.getDate()).padStart(2, "0");
      const months = ["Jan", "Feb", "Mar", "Apr", "May", "Jun", "Jul", "Aug", "Sep", "Oct", "Nov", "Dec"];
      return `${day} / ${months[d.getMonth()]} ${d.getFullYear()}`;
    }

    function escapeHtml(str) {
      if (!str) return "";
      return str.replace(/[&<>"']/g, (m) => ({
        "&": "&amp;",
        "<": "&lt;",
        ">": "&gt;",
        '"': "&quot;",
        "'": "&#39;"
      }[m]));
    }

    async function refreshGitHubData() {
      const statusText = document.getElementById("liveStatusText");
      const dot = document.getElementById("liveDot");
      statusText.textContent = `FETCHING LIVE GITHUB DATA · @${USERNAME}...`;
      dot.style.background = "#d97706";

      try {
        const [userRes, reposRes] = await Promise.all([
          fetch(`https://api.github.com/users/${USERNAME}`),
          fetch(`https://api.github.com/users/${USERNAME}/repos?per_page=100&sort=updated`)
        ]);

        if (!userRes.ok) throw new Error(`GitHub API HTTP ${userRes.status}`);

        const user = await userRes.json();
        const repos = reposRes.ok ? await reposRes.json() : [];

        let totalStars = 0;
        const langCounts = {};
        const nonForkRepos = Array.isArray(repos) ? repos.filter(r => !r.fork) : [];
        const pool = nonForkRepos.length > 0 ? nonForkRepos : (Array.isArray(repos) ? repos : []);

        pool.forEach(repo => {
          totalStars += (repo.stargazers_count || 0);
          if (repo.language) {
            langCounts[repo.language] = (langCounts[repo.language] || 0) + 1;
          }
        });

        const totalLangRepos = Object.values(langCounts).reduce((a, b) => a + b, 0);
        let topLanguages = Object.entries(langCounts)
          .sort((a, b) => b[1] - a[1])
          .slice(0, 3)
          .map(([name, count]) => ({
            name,
            pct: totalLangRepos > 0 ? Math.round((count / totalLangRepos) * 100) : 0,
            color: LANG_COLORS[name] || "#ea580c"
          }));

        if (topLanguages.length === 0) {
          topLanguages = [
            { name: "JavaScript", pct: 50, color: "#f1e05a" },
            { name: "HTML", pct: 30, color: "#e34c26" },
            { name: "CSS", pct: 20, color: "#663399" }
          ];
        }

        const sortedRepos = [...pool].sort((a, b) => {
          if ((b.stargazers_count || 0) !== (a.stargazers_count || 0)) {
            return (b.stargazers_count || 0) - (a.stargazers_count || 0);
          }
          return new Date(b.pushed_at || b.updated_at) - new Date(a.pushed_at || a.updated_at);
        });

        const featuredRepos = sortedRepos.slice(0, 4).map(r => ({
          name: r.name,
          description: r.description || "A selected project from this public body of work.",
          language: r.language || "Open source",
          stars: r.stargazers_count || 0,
          updated: formatDateShort(r.pushed_at || r.created_at),
          url: r.html_url
        }));

        state = {
          name: user.name || "Nayan Gawali",
          login: user.login || USERNAME,
          avatarUrl: user.avatar_url || `https://github.com/${USERNAME}.png?size=400`,
          bio: user.bio || "Building useful things and sharing the work in public.",
          location: user.location || "Maharashtra, India",
          blog: user.blog ? (user.blog.startsWith("http") ? user.blog : `https://${user.blog}`) : "",
          publicRepos: user.public_repos ?? pool.length,
          followers: user.followers ?? 0,
          following: user.following ?? 0,
          totalStars,
          topLanguages,
          featuredRepos: featuredRepos.length > 0 ? featuredRepos : state.featuredRepos
        };

        renderUI();
        statusText.textContent = `LIVE SYNCED · @${state.login} (${state.publicRepos} REPOS)`;
        dot.style.background = "#ff6a00";
      } catch (err) {
        console.warn("Live GitHub fetch fallback active:", err);
        renderUI();
        statusText.textContent = `READY · @${USERNAME} (EDITABLE TEMPLATE)`;
        dot.style.background = "#ff6a00";
      }
    }

    function renderUI() {
      const parts = state.name.toUpperCase().trim().split(/\s+/);
      const formattedName = parts.length > 1
        ? `${escapeHtml(parts[0])}<br>${escapeHtml(parts.slice(1).join(" "))}`
        : escapeHtml(state.name.toUpperCase());

      document.getElementById("heroHandle").textContent = `@${state.login}`;
      document.getElementById("heroAvatar").src = state.avatarUrl;
      document.getElementById("heroName").innerHTML = formattedName;
      document.getElementById("heroStack").textContent = state.topLanguages.map(l => l.name.toUpperCase()).join(" / ");
      document.getElementById("heroLocation").textContent = state.location.toUpperCase();

      const fmt = (n) => Number(n).toLocaleString();
      const primaryLang = state.topLanguages[0]?.name || "JavaScript";
      document.getElementById("statRepos").textContent = fmt(state.publicRepos);
      document.getElementById("statTopLang").textContent = primaryLang;
      document.getElementById("statFollowing").textContent = fmt(state.following);
      document.getElementById("statFollowers").textContent = fmt(state.followers);

      document.getElementById("sigRepos").textContent = fmt(state.publicRepos);
      document.getElementById("sigTopLang").textContent = primaryLang;
      document.getElementById("sigFollowing").textContent = fmt(state.following);
      document.getElementById("sigFollowers").textContent = fmt(state.followers);

      document.getElementById("momRepos").textContent = fmt(state.publicRepos);
      document.getElementById("momTopLang").textContent = primaryLang;
      document.getElementById("momFollowing").textContent = fmt(state.following);
      document.getElementById("momFollowers").textContent = fmt(state.followers);

      document.getElementById("roleLocation").textContent = state.location;
      document.getElementById("bioText").textContent = state.bio;
      document.getElementById("signalBio").textContent = state.bio;
      document.getElementById("footerName").textContent = state.name;

      const blogUrl = state.blog || `https://github.com/${state.login}?tab=repositories`;
      const blogLabel = state.blog ? state.blog.replace(/^https?:\/\//, "") : `github.com/${state.login}`;
      document.getElementById("secondaryLink").href = blogUrl;
      document.getElementById("secondaryLink").textContent = state.blog ? "Website" : "Repositories";
      document.getElementById("channelBlog").href = blogUrl;
      document.getElementById("channelBlog").textContent = blogLabel;
      document.getElementById("footerBlogLink").href = blogUrl;
      document.getElementById("footerBlogLink").textContent = state.blog ? "Website" : "Repositories";

      document.getElementById("focusPillsHtml").innerHTML = state.topLanguages
        .map(l => `<code>${escapeHtml(l.name)}</code>`)
        .join(" · ");

      document.getElementById("focusGrid").innerHTML = state.topLanguages.map((lang, idx) => `
        <div>
          <div class="focus-num">0${idx + 1}</div>
          <div class="focus-lang">${escapeHtml(lang.name)}</div>
          <div class="focus-note">${idx === 0 ? "Current focus" : "In the build queue"}</div>
        </div>
      `).join("");

      document.getElementById("techGrid").innerHTML = state.topLanguages.map(lang => {
        const shortTag = lang.name.slice(0, 3).toUpperCase();
        return `
          <div>
            <div class="tech-badge" style="background:${lang.color}; color:${lang.name === 'JavaScript' ? '#1f2328' : '#ffffff'}">${escapeHtml(shortTag)}</div>
            <div class="tech-name">${escapeHtml(lang.name)}</div>
            <div class="tech-pct">${lang.pct}% of public code</div>
            <div class="tech-bar-track">
              <div class="tech-bar-fill" style="width:${Math.max(lang.pct, 6)}%; background:${lang.color};"></div>
            </div>
          </div>
        `;
      }).join("");

      document.getElementById("techCaption").textContent =
        `${state.topLanguages.map(l => l.name).join(" · ")} · chosen for the work, not the trend`;

      const repos = state.featuredRepos;
      const featuredIdx = repos.length > 1 ? 1 : 0;
      document.getElementById("constellationStage").innerHTML = `
        <svg class="constellation-lines" viewBox="0 0 800 220" preserveAspectRatio="none">
          <path d="M 140 110 Q 270 120 400 110" fill="none" stroke="#fdba74" stroke-width="1.5" stroke-dasharray="4 4"/>
          <path d="M 400 110 Q 540 90 660 75" fill="none" stroke="#fdba74" stroke-width="1.5" stroke-dasharray="4 4"/>
          <path d="M 400 110 Q 530 135 640 165" fill="none" stroke="#fdba74" stroke-width="1.5" stroke-dasharray="4 4"/>
        </svg>
        ${repos.map((r, i) => {
          const isMain = i === featuredIdx;
          const badge = (r.language === "Open source" ? "OP" : r.language.slice(0, 3)).toUpperCase();
          return `
            <a class="orbit-node" href="${r.url}" target="_blank" rel="noopener">
              <div class="node-circle ${isMain ? "featured" : ""}">
                <span class="node-pill">${escapeHtml(badge)}</span>
              </div>
              <div class="node-title">${escapeHtml(r.name)}</div>
              <div class="node-meta">${escapeHtml(r.language)} · Active</div>
            </a>
          `;
        }).join("")}
      `;

      document.getElementById("timelineGrid").innerHTML = repos.map((r, i) => {
        const isTop = i % 2 === 0;
        const badge = (r.language === "Open source" ? "OP" : r.language.slice(0, 3)).toUpperCase();
        const metaBlock = `
          <div class="tl-date">${escapeHtml(r.updated)}</div>
          <div class="tl-name">${escapeHtml(r.name)}</div>
          <div class="tl-desc">${escapeHtml(r.description)}</div>
          <div class="tl-stats">${escapeHtml(r.language)} · Shipped</div>
        `;
        return `
          <div class="tl-item ${isTop ? "top" : "bottom"}">
            ${isTop ? metaBlock : ""}
            <div class="tl-dot">${escapeHtml(badge)}</div>
            ${!isTop ? metaBlock : ""}
          </div>
        `;
      }).join("");

      document.getElementById("timelineFooter").textContent =
        `${repos.length} featured repositories · follow the line from first signal to latest motion`;

      document.getElementById("repoTable").innerHTML = repos.map(r => `
        <div class="repo-col">
          <a href="${r.url}" target="_blank" rel="noopener">${escapeHtml(r.name)}</a>
          <p>${escapeHtml(r.description)}</p>
          <div class="repo-meta"><code>${escapeHtml(r.language)}</code> · ${escapeHtml(r.updated)}</div>
        </div>
      `).join("");

      document.getElementById("markdownOutput").textContent = buildGitHubMarkdown();
    }

    function buildGitHubMarkdown() {
      const u = state.login;
      const langs = state.topLanguages.map(l => `\`${l.name}\``).join(" · ");
      const blogHref = state.blog || `https://github.com/${u}?tab=repositories`;
      const blogText = state.blog ? "Website" : "Repositories";

      const repoCells = state.featuredRepos.map(r =>
        `<td width="25%" valign="top">\n\n**[${r.name}](${r.url})**\n\n${r.description}\n\n\`${r.language}\` · <sub>${r.updated}</sub>\n\n</td>`
      ).join("\n");

      return `<!-- LIVING IDENTITY PROFILE README FOR @${u} -->
<!-- Auto-updated via GitHub Actions (.github/workflows/update-readme.yml) -->

<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:9e6b21,45:090604,100:ff6a00&height=220&section=header&text=${encodeURIComponent(state.name.toUpperCase())}&fontSize=64&fontColor=ffffff&fontAlignY=52" alt="${state.name.toUpperCase()} Living Identity Banner" />

<p>
  <a href="https://github.com/${u}">
    <img src="https://images.weserv.nl/?url=github.com/${u}.png?size=300&w=150&h=150&fit=cover&mask=circle&maxage=7d" width="150" height="150" alt="@${u} Avatar" />
  </a>
</p>

<p>
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=15&duration=3200&pause=1000&color=ea580c&center=true&vCenter=true&width=640&lines=Software+Developer+%26+Open+Source+Builder;${encodeURIComponent(state.bio)};Based+in+${encodeURIComponent(state.location)}" alt="Live Typing Signal" />
</p>

<p>
  <strong>Software Developer &amp; Builder</strong> · ${state.location}
</p>

<p>
  ${state.bio}
</p>

<p>
  <a href="https://github.com/${u}">GitHub</a> · <a href="${blogHref}">${blogText}</a>
</p>

<p>✦ ────────────────────────────── ✦</p>

</div>

## Identity, with signal

<table>
  <tr>
    <td width="62%" valign="top">
      <p>${state.bio}</p>
      <p><strong>Focus:</strong> ${langs}</p>
      <p><sub>Thoughtful collaboration, ambitious products, and useful open source.</sub></p>
    </td>
    <td width="38%" valign="top">
      <p><code>LIVE SIGNAL</code></p>
      <img src="https://img.shields.io/github/followers/${u}?label=Followers&style=for-the-badge&color=ea580c&labelColor=fff4e8" alt="Followers" /><br/><br/>
      <img src="https://komarev.com/ghpvc/?username=${u}&label=Profile+Views&color=b45309&style=for-the-badge" alt="Profile Views" /><br/><br/>
      <img src="https://img.shields.io/badge/Status-Building%20in%20Public-1a7f37?style=for-the-badge&labelColor=fff4e8" alt="Status" />
    </td>
  </tr>
</table>

<p align="center">✦ ────────────────────────────── ✦</p>

## What moves the work

<table>
  <tr>
    <td width="33%" valign="top">
      <h3><code>01</code></h3>
      <strong>${state.topLanguages[0]?.name || "JavaScript"}</strong><br/>
      <sub>Current focus</sub>
    </td>
    <td width="33%" valign="top">
      <h3><code>02</code></h3>
      <strong>${state.topLanguages[1]?.name || "Python"}</strong><br/>
      <sub>In the build queue</sub>
    </td>
    <td width="33%" valign="top">
      <h3><code>03</code></h3>
      <strong>${state.topLanguages[2]?.name || "HTML / CSS"}</strong><br/>
      <sub>In the build queue</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>Positioning is useful when the proof is close behind it.</sub></p>

<p align="center">✦ ────────────────────────────── ✦</p>

## The tools behind the signal

<div align="center">
  <img height="175" src="https://github-readme-stats.vercel.app/api/top-langs/?username=${u}&layout=compact&hide_border=true&bg_color=fff4e8&title_color=1f2328&text_color=59636e&icon_color=ea580c" alt="Top Languages Spectrum" />
  <img height="175" src="https://github-readme-stats.vercel.app/api?username=${u}&show_icons=true&hide=stars&hide_border=true&bg_color=fff4e8&title_color=1f2328&text_color=59636e&icon_color=ea580c" alt="Live GitHub Signal" />
</div>

<p align="center"><sub>${state.topLanguages.map(l => l.name).join(" · ")} · chosen for the work, not the trend</sub></p>

<p align="center">✦ ────────────────────────────── ✦</p>

## Built, shipped, shared

<table>
  <tr>
${repoCells}
  </tr>
</table>

<p align="center">✦ ────────────────────────────── ✦</p>

## Momentum, made visible

<div align="center">
  <img src="https://github-readme-streak-stats.herokuapp.com/?user=${u}&hide_border=true&background=fff4e8&ring=ea580c&fire=b45309&currStreakLabel=1f2328&sideLabels=59636e&dates=656d76" alt="Contribution Momentum" />
  <br/><br/>
  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=${u}&bg_color=fff4e8&color=1f2328&line=ea580c&point=b45309&area=true&hide_border=true" alt="Activity Signal Graph" />
</div>

<p align="center">✦ ────────────────────────────── ✦</p>

## Make something worth noticing

I like working with people who care about craft, context, and shipping the useful version.

<table>
  <tr>
    <td><code>GITHUB</code></td>
    <td><a href="https://github.com/${u}">@${u}</a></td>
  </tr>
  <tr>
    <td><code>PORTFOLIO</code></td>
    <td><a href="${blogHref}">${blogHref.replace(/^https?:\/\//, "")}</a></td>
  </tr>
</table>

<div align="center">
  <br/>
  <a href="https://github.com/${u}">GitHub</a> · <a href="${blogHref}">${blogText}</a>
  <br/><br/>
  <sub>${state.name} · Living Identity Profile</sub>
</div>
`;
    }

    function switchTab(tab) {
      const preview = document.getElementById("previewContainer");
      const code = document.getElementById("codeContainer");
      const tabPreview = document.getElementById("tabPreview");
      const tabCode = document.getElementById("tabCode");

      if (tab === "code") {
        preview.classList.add("hidden");
        code.classList.add("active");
        tabCode.classList.add("active");
        tabPreview.classList.remove("active");
      } else {
        preview.classList.remove("hidden");
        code.classList.remove("active");
        tabPreview.classList.add("active");
        tabCode.classList.remove("active");
      }
    }

    function showToast(msg) {
      const toast = document.getElementById("toast");
      toast.textContent = msg;
      toast.classList.add("show");
      setTimeout(() => toast.classList.remove("show"), 2600);
    }

    function copyMarkdown() {
      const md = buildGitHubMarkdown();
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(md).then(() => {
          showToast("Copied live README.md to clipboard!");
        }).catch(() => fallbackCopy(md));
      } else {
        fallbackCopy(md);
      }
    }

    function fallbackCopy(text) {
      const ta = document.createElement("textarea");
      ta.value = text;
      document.body.appendChild(ta);
      ta.select();
      document.execCommand("copy");
      document.body.removeChild(ta);
      showToast("Copied live README.md to clipboard!");
    }

    function downloadMarkdown() {
      const md = buildGitHubMarkdown();
      const blob = new Blob([md], { type: "text/markdown;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "README.md";
      a.click();
      URL.revokeObjectURL(url);
      showToast("Downloaded README.md!");
    }

    // =========================================================================
    // INTERACTIVE THREE.JS GRAVITY SINGULARITY & MAGNETIC FIELD
    // Color Mix: Obsidian Black + Warm Bronze-Gold + Molten Orange Horizon
    // =========================================================================
    function initThreeBackground() {
      const canvas = document.getElementById("three-bg-canvas");
      if (!canvas || typeof THREE === "undefined") return;

      const scene = new THREE.Scene();
      scene.fog = new THREE.FogExp2(0x090502, 0.02);

      const camera = new THREE.PerspectiveCamera(
        52,
        window.innerWidth / window.innerHeight,
        0.1,
        1000
      );
      camera.position.set(0, 12, 26);
      camera.lookAt(0, -2, 0);

      const renderer = new THREE.WebGLRenderer({
        canvas,
        alpha: true,
        antialias: true
      });
      renderer.setSize(window.innerWidth, window.innerHeight);
      renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));

      const worldGroup = new THREE.Group();
      scene.add(worldGroup);

      // 1. Deformable Spacetime Gravity Mesh Grid (Warm Bronze-Gold Wireframe)
      const gridWidth = 72;
      const gridDepth = 72;
      const segX = 68;
      const segZ = 68;
      const planeGeo = new THREE.PlaneGeometry(gridWidth, gridDepth, segX, segZ);
      planeGeo.rotateX(-Math.PI / 2);

      const baseGridPositions = Float32Array.from(planeGeo.attributes.position.array);
      const gridMat = new THREE.MeshBasicMaterial({
        color: 0xb87628,
        wireframe: true,
        transparent: true,
        opacity: 0.28
      });
      const spacetimeGrid = new THREE.Mesh(planeGeo, gridMat);
      spacetimeGrid.position.y = -4.5;
      worldGroup.add(spacetimeGrid);

      // 2. Central Magnetic Singularity Core & Multi-Axis Accretion Rings
      const coreGroup = new THREE.Group();
      coreGroup.position.set(0, -1.5, -2);
      worldGroup.add(coreGroup);

      const coreSphere = new THREE.Mesh(
        new THREE.SphereGeometry(2.1, 32, 32),
        new THREE.MeshBasicMaterial({ color: 0x050302 })
      );
      coreGroup.add(coreSphere);

      const coreWireShell = new THREE.Mesh(
        new THREE.IcosahedronGeometry(2.25, 2),
        new THREE.MeshBasicMaterial({ color: 0xff6a00, wireframe: true, transparent: true, opacity: 0.35 })
      );
      coreGroup.add(coreWireShell);

      const haloRing1 = new THREE.Mesh(
        new THREE.TorusGeometry(2.85, 0.06, 16, 110),
        new THREE.MeshBasicMaterial({ color: 0xff7700, transparent: true, opacity: 0.92 })
      );
      haloRing1.rotation.x = Math.PI * 0.42;
      coreGroup.add(haloRing1);

      const haloRing2 = new THREE.Mesh(
        new THREE.TorusGeometry(4.25, 0.035, 16, 110),
        new THREE.MeshBasicMaterial({ color: 0xd99b38, transparent: true, opacity: 0.62 })
      );
      haloRing2.rotation.x = Math.PI * 0.48;
      haloRing2.rotation.y = 0.25;
      coreGroup.add(haloRing2);

      const haloRing3 = new THREE.Mesh(
        new THREE.TorusGeometry(5.6, 0.02, 12, 110),
        new THREE.MeshBasicMaterial({ color: 0xffbe78, transparent: true, opacity: 0.32 })
      );
      haloRing3.rotation.x = Math.PI * 0.36;
      haloRing3.rotation.y = -0.35;
      coreGroup.add(haloRing3);

      // Interactive shockwave ring triggered on click/tap
      const shockwaveMat = new THREE.MeshBasicMaterial({
        color: 0xff8c24,
        transparent: true,
        opacity: 0.0,
        side: THREE.DoubleSide
      });
      const shockwaveRing = new THREE.Mesh(
        new THREE.RingGeometry(2.4, 2.75, 64),
        shockwaveMat
      );
      shockwaveRing.rotation.x = -Math.PI / 2;
      shockwaveRing.position.y = -4.3;
      worldGroup.add(shockwaveRing);
      let shockwaveScale = 1;

      // 3. Orbital Magnetic Stream Particles (Molten Orange, Warm Amber & Bronze-Gold)
      const particleCount = 440;
      const pPositions = new Float32Array(particleCount * 3);
      const pColors = new Float32Array(particleCount * 3);
      const pData = [];

      const colorMoltenOrange = new THREE.Color(0xff6a00);
      const colorWarmAmber = new THREE.Color(0xffaa33);
      const colorBronzeGold = new THREE.Color(0xc88a2e);

      for (let i = 0; i < particleCount; i++) {
        const radius = 3.5 + Math.random() * 24;
        const angle = Math.random() * Math.PI * 2;
        const y = (Math.random() - 0.5) * 9;

        pPositions[i * 3] = Math.cos(angle) * radius;
        pPositions[i * 3 + 1] = y;
        pPositions[i * 3 + 2] = Math.sin(angle) * radius;

        pData.push({
          angle,
          radius,
          baseY: y,
          speed: (0.003 + Math.random() * 0.008) * (12 / Math.max(radius, 4))
        });

        const mix = Math.random();
        const chosen = mix < 0.45 ? colorMoltenOrange : mix < 0.78 ? colorWarmAmber : colorBronzeGold;
        pColors[i * 3] = chosen.r;
        pColors[i * 3 + 1] = chosen.g;
        pColors[i * 3 + 2] = chosen.b;
      }

      const particleGeo = new THREE.BufferGeometry();
      particleGeo.setAttribute("position", new THREE.BufferAttribute(pPositions, 3));
      particleGeo.setAttribute("color", new THREE.BufferAttribute(pColors, 3));

      const particleMat = new THREE.PointsMaterial({
        size: 0.25,
        vertexColors: true,
        transparent: true,
        opacity: 0.92,
        blending: THREE.AdditiveBlending
      });

      const magneticParticles = new THREE.Points(particleGeo, particleMat);
      worldGroup.add(magneticParticles);

      // 4. Raycaster & Interactive Gravity Well Tracking
      const raycaster = new THREE.Raycaster();
      const pointerNDC = new THREE.Vector2(0, 0);
      const interactionPlane = new THREE.Plane(new THREE.Vector3(0, 1, 0), 4.5);
      const attractorWorld = new THREE.Vector3(0, -4.5, -2);
      const smoothAttractor = new THREE.Vector3(0, -4.5, -2);

      let isDragging = false;
      let prevX = 0;
      let prevY = 0;
      let targetRotY = 0;
      let targetRotX = 0;
      let pulseForce = 0;

      const updatePointer = (clientX, clientY) => {
        const normX = (clientX / window.innerWidth) * 100;
        const normY = (clientY / window.innerHeight) * 100;
        canvas.style.setProperty("--bg-glow-x", `${normX.toFixed(1)}%`);
        canvas.style.setProperty("--bg-glow-y", `${normY.toFixed(1)}%`);
        canvas.style.setProperty("--bg-gold-x", `${(100 - normX * 0.7).toFixed(1)}%`);
        canvas.style.setProperty("--bg-gold-y", `${(100 - normY * 0.55).toFixed(1)}%`);

        const identityCard = document.querySelector(".identity-card");
        if (identityCard) {
          const rect = identityCard.getBoundingClientRect();
          const relX = Math.max(0, Math.min(100, ((clientX - rect.left) / rect.width) * 100));
          const relY = Math.max(0, Math.min(100, ((clientY - rect.top) / rect.height) * 100));
          identityCard.style.setProperty("--card-mx", `${relX.toFixed(1)}%`);
          identityCard.style.setProperty("--card-my", `${relY.toFixed(1)}%`);
          identityCard.style.setProperty("--card-gx", `${(100 - relX * 0.8).toFixed(1)}%`);
          identityCard.style.setProperty("--card-gy", `${(100 - relY * 0.65).toFixed(1)}%`);
        }

        pointerNDC.x = (clientX / window.innerWidth) * 2 - 1;
        pointerNDC.y = -(clientY / window.innerHeight) * 2 + 1;

        raycaster.setFromCamera(pointerNDC, camera);
        const hit = new THREE.Vector3();
        if (raycaster.ray.intersectPlane(interactionPlane, hit)) {
          attractorWorld.x = Math.max(-24, Math.min(24, hit.x));
          attractorWorld.z = Math.max(-24, Math.min(24, hit.z));
        }

        if (isDragging) {
          const dx = clientX - prevX;
          const dy = clientY - prevY;
          targetRotY += dx * 0.0045;
          targetRotX += dy * 0.003;
          targetRotX = Math.max(-0.35, Math.min(0.45, targetRotX));
          prevX = clientX;
          prevY = clientY;
        }
      };

      const triggerPulse = (clientX, clientY) => {
        updatePointer(clientX, clientY);
        shockwaveRing.position.x = smoothAttractor.x;
        shockwaveRing.position.z = smoothAttractor.z;
        shockwaveScale = 0.4;
        shockwaveMat.opacity = 0.88;
        pulseForce = 1.6;
      };

      window.addEventListener("mousedown", (e) => {
        isDragging = true;
        prevX = e.clientX;
        prevY = e.clientY;
        triggerPulse(e.clientX, e.clientY);
      });
      window.addEventListener("mousemove", (e) => updatePointer(e.clientX, e.clientY));
      window.addEventListener("mouseup", () => { isDragging = false; });

      window.addEventListener("touchstart", (e) => {
        if (e.touches.length > 0) {
          isDragging = true;
          prevX = e.touches[0].clientX;
          prevY = e.touches[0].clientY;
          triggerPulse(e.touches[0].clientX, e.touches[0].clientY);
        }
      }, { passive: true });

      window.addEventListener("touchmove", (e) => {
        if (e.touches.length > 0) {
          updatePointer(e.touches[0].clientX, e.touches[0].clientY);
        }
      }, { passive: true });

      window.addEventListener("touchend", () => { isDragging = false; });

      window.addEventListener("resize", () => {
        camera.aspect = window.innerWidth / window.innerHeight;
        camera.updateProjectionMatrix();
        renderer.setSize(window.innerWidth, window.innerHeight);
      });

      // 5. Real-Time Physics & Spacetime Curvature Loop
      let time = 0;
      function animate() {
        requestAnimationFrame(animate);
        time += 0.018;

        const desiredY = targetRotY + pointerNDC.x * 0.12;
        const desiredX = targetRotX - pointerNDC.y * 0.08;
        worldGroup.rotation.y += (desiredY - worldGroup.rotation.y) * 0.05;
        worldGroup.rotation.x += (desiredX - worldGroup.rotation.x) * 0.05;

        smoothAttractor.lerp(attractorWorld, 0.08);
        coreGroup.position.x += (smoothAttractor.x * 0.35 - coreGroup.position.x) * 0.05;
        coreGroup.position.z += (smoothAttractor.z * 0.35 - coreGroup.position.z) * 0.05;

        haloRing1.rotation.z += 0.012;
        haloRing2.rotation.z -= 0.008;
        haloRing3.rotation.z += 0.005;
        coreWireShell.rotation.y += 0.006;
        coreWireShell.rotation.x -= 0.004;

        if (shockwaveMat.opacity > 0.01) {
          shockwaveScale += 0.35;
          shockwaveRing.scale.set(shockwaveScale, shockwaveScale, 1);
          shockwaveMat.opacity *= 0.93;
        }
        pulseForce *= 0.92;

        const gridAttr = planeGeo.attributes.position.array;
        for (let i = 0; i < gridAttr.length; i += 3) {
          const gx = baseGridPositions[i];
          const gz = baseGridPositions[i + 2];

          const dxCursor = gx - smoothAttractor.x;
          const dzCursor = gz - smoothAttractor.z;
          const distCursorSq = dxCursor * dxCursor + dzCursor * dzCursor;
          const cursorDip = -4.2 * Math.exp(-distCursorSq / 42);

          const dxCore = gx - coreGroup.position.x;
          const dzCore = gz - coreGroup.position.z;
          const distCoreSq = dxCore * dxCore + dzCore * dzCore;
          const coreDip = -5.5 * Math.exp(-distCoreSq / 55);

          const ripple = Math.sin(Math.sqrt(distCursorSq) * 0.45 - time * 2.5) * 0.18 * Math.exp(-distCursorSq / 180);

          gridAttr[i + 1] = cursorDip + coreDip + ripple;
        }
        planeGeo.attributes.position.needsUpdate = true;

        const posArr = particleGeo.attributes.position.array;
        for (let i = 0; i < particleCount; i++) {
          const p = pData[i];
          p.angle += p.speed;

          const orbitX = Math.cos(p.angle) * p.radius;
          const orbitZ = Math.sin(p.angle) * p.radius;

          const dx = smoothAttractor.x - orbitX;
          const dz = smoothAttractor.z - orbitZ;
          const distSq = dx * dx + dz * dz + 8;
          const pullStrength = Math.min(2.8, 48 / distSq) - pulseForce * (28 / distSq);

          const targetX = orbitX + dx * pullStrength * 0.28;
          const targetZ = orbitZ + dz * pullStrength * 0.28;
          const targetY = p.baseY + Math.sin(time + p.angle * 2) * 0.6 - (18 / distSq) * 1.4;

          posArr[i * 3] += (targetX - posArr[i * 3]) * 0.08;
          posArr[i * 3 + 1] += (targetY - posArr[i * 3 + 1]) * 0.08;
          posArr[i * 3 + 2] += (targetZ - posArr[i * 3 + 2]) * 0.08;
        }
        particleGeo.attributes.position.needsUpdate = true;

        renderer.render(scene, camera);
      }

      animate();
    }

    window.onload = function () {
      initThreeBackground();
      refreshGitHubData();
    };
  </script>
</body>
</html>
