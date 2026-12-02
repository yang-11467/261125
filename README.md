<!DOCTYPE html>
<html lang="zh-Hant">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>偵探卷宗 Case 8-2：重力測站資料約化 · 作業 7</title>
<style>
  :root {
    --paper: #faf6ec;
    --paper-card: rgba(255, 253, 247, 0.78);
    --ink: #34332f;
    --ink-soft: #666158;
    --line: rgba(120, 110, 90, 0.16);
    --peach: #f6c9b4;
    --sky: #a8cbe0;
    --mint: #b9d8bd;
    --lilac: #cfc0e0;
    --ochre: #ecd9a0;
    --rose: #efc3c8;
    --accent: #9a5b3f;
    --accent-blue: #2f556e;
    --accent-green: #386448;
    --serif: "Noto Serif TC", "Source Han Serif TC", "Songti TC", "PMingLiU", Georgia, serif;
    --sans: "Noto Sans TC", "PingFang TC", "Microsoft JhengHei", system-ui, -apple-system, sans-serif;
    --mono: ui-monospace, "Cascadia Mono", "Consolas", monospace;
  }

  * { box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    margin: 0;
    background: var(--paper);
    color: var(--ink);
    font-family: var(--sans);
    font-size: 16px;
    line-height: 1.85;
    -webkit-font-smoothing: antialiased;
    overflow-x: hidden;
  }

  /* 紙張纖維紋理 */
  body::before {
    content: "";
    position: fixed;
    inset: 0;
    z-index: 2;
    pointer-events: none;
    opacity: 0.055;
    mix-blend-mode: multiply;
    background-image: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="180" height="180"><filter id="n"><feTurbulence type="fractalNoise" baseFrequency="0.85" numOctaves="2"/></filter><rect width="180" height="180" filter="url(%23n)" opacity="0.5"/></svg>');
  }

  /* 水彩暈染背景 */
  .bg {
    position: fixed;
    inset: 0;
    z-index: 0;
    overflow: hidden;
    pointer-events: none;
  }
  .blob {
    position: absolute;
    border-radius: 50%;
    filter: blur(58px);
    opacity: 0.62;
    mix-blend-mode: multiply;
    animation: drift 22s ease-in-out infinite;
  }
  .b1 { width: 560px; height: 560px; top: -180px; left: -160px;
        background: radial-gradient(circle at 40% 40%, var(--peach), rgba(246,201,180,0) 70%); }
  .b2 { width: 520px; height: 520px; top: -120px; right: -180px;
        background: radial-gradient(circle at 50% 45%, var(--sky), rgba(168,203,224,0) 70%);
        animation-delay: -6s; }
  .b3 { width: 480px; height: 480px; top: 38%; left: -220px;
        background: radial-gradient(circle at 50% 50%, var(--mint), rgba(185,216,189,0) 70%);
        animation-delay: -12s; }
  .b4 { width: 540px; height: 540px; top: 46%; right: -240px;
        background: radial-gradient(circle at 50% 50%, var(--lilac), rgba(207,192,224,0) 70%);
        animation-delay: -3s; }
  .b5 { width: 500px; height: 500px; bottom: -220px; left: 8%;
        background: radial-gradient(circle at 50% 50%, var(--ochre), rgba(236,217,160,0) 70%);
        animation-delay: -9s; }
  .b6 { width: 440px; height: 440px; bottom: -160px; right: 4%;
        background: radial-gradient(circle at 50% 50%, var(--rose), rgba(239,195,200,0) 70%);
        animation-delay: -15s; }

  @keyframes drift {
    0%, 100% { transform: translate(0, 0) scale(1); }
    50%      { transform: translate(14px, -20px) scale(1.05); }
  }

  .page {
    position: relative;
    z-index: 1;
    max-width: 1040px;
    margin: 0 auto;
    padding: 56px 28px 96px;
  }

  /* ---------- 頂部導覽目錄 ---------- */
  .toc {
    display: flex;
    flex-wrap: wrap;
    gap: 8px 10px;
    margin-bottom: 36px;
    padding: 12px 16px;
    border-radius: 16px;
    background: rgba(255, 253, 247, 0.72);
    border: 1px solid var(--line);
    backdrop-filter: blur(4px);
    font-size: 0.84rem;
  }
  .toc a {
    text-decoration: none;
    color: var(--ink-soft);
    padding: 3px 10px;
    border-radius: 999px;
    transition: background 0.2s, color 0.2s;
  }
  .toc a:hover {
    background: rgba(168, 203, 224, 0.3);
    color: var(--ink);
  }

  /* ---------- Hero ---------- */
  .hero { padding: 8px 0 6px; position: relative; }
  .case-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-size: 0.78rem;
    letter-spacing: 0.16em;
    text-transform: uppercase;
    padding: 4px 12px;
    border-radius: 999px;
    background: rgba(246, 201, 180, 0.45);
    border: 1px dashed rgba(154, 91, 63, 0.45);
    color: #7c4228;
    margin-bottom: 16px;
    font-weight: 600;
  }
  h1 {
    font-family: var(--serif);
    font-size: clamp(2rem, 4.8vw, 3.15rem);
    line-height: 1.32;
    letter-spacing: 0.02em;
    margin: 0 0 10px;
    font-weight: 600;
  }
  .mark {
    position: relative;
    display: inline-block;
    z-index: 0;
  }
  .mark::after {
    content: "";
    position: absolute;
    left: -2%;
    right: -2%;
    bottom: 4%;
    height: 44%;
    z-index: -1;
    background: linear-gradient(95deg, rgba(246,201,180,0.85), rgba(236,217,160,0.72) 60%, rgba(185,216,189,0.6));
    border-radius: 45% 55% 50% 50% / 60% 45% 55% 40%;
    filter: blur(1px);
    transform: rotate(-1.1deg);
  }
  .hero .en {
    font-family: var(--serif);
    font-style: italic;
    color: var(--ink-soft);
    letter-spacing: 0.04em;
    font-size: 1.02rem;
    margin: 0 0 18px;
  }
  .lead {
    font-size: 1.05rem;
    color: #4a463f;
    max-width: 48em;
    margin: 0;
  }

  /* ---------- Section ---------- */
  .section { margin-top: 64px; }
  .kicker {
    font-size: 0.75rem;
    letter-spacing: 0.22em;
    text-transform: uppercase;
    color: var(--ink-soft);
    margin: 0 0 4px;
  }
  h2 {
    font-family: var(--serif);
    font-size: clamp(1.42rem, 3vw, 1.92rem);
    font-weight: 600;
    margin: 0 0 18px;
    letter-spacing: 0.01em;
    display: inline-block;
  }
  h2::after {
    content: "";
    display: block;
    height: 11px;
    margin-top: 3px;
    background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 10" preserveAspectRatio="none"><path d="M3 6 C 30 2, 55 9, 85 6 S 140 2, 172 6 S 196 5, 197 5" fill="none" stroke="%23a8cbe0" stroke-width="5" stroke-linecap="round" opacity="0.6"/><path d="M6 8 C 40 5, 72 10, 106 7 S 162 4, 194 7" fill="none" stroke="%23ecd9a0" stroke-width="4" stroke-linecap="round" opacity="0.55"/></svg>') no-repeat;
    background-size: 100% 100%;
  }
  h3 {
    font-family: var(--serif);
    font-size: 1.12rem;
    font-weight: 600;
    margin: 0 0 8px;
  }
  p { margin: 0 0 12px; }
  .soft { color: var(--ink-soft); }

  /* ---------- Card ---------- */
  .card {
    background: var(--paper-card);
    border: 1px solid var(--line);
    border-radius: 22px 24px 20px 26px;
    box-shadow: 0 14px 36px rgba(90, 80, 60, 0.07);
    padding: 26px 28px;
    backdrop-filter: blur(4px);
  }
  .card + .card { margin-top: 18px; }

  /* ---------- 題目與證物 ---------- */
  .problem-en {
    font-family: var(--serif);
    font-size: 1rem;
    line-height: 1.85;
    margin: 0 0 6px;
  }
  .problem-zh { color: var(--ink-soft); font-size: 0.95rem; margin: 0 0 18px; }

  .stats {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 14px;
    margin-top: 18px;
  }
  .stat {
    padding: 16px 16px 14px;
    border-radius: 16px 18px 15px 19px;
    background: linear-gradient(180deg, rgba(255,255,255,0.78), rgba(255,255,255,0.36));
    border: 1px solid var(--line);
    position: relative;
  }
  .stat .tag-sm {
    display: inline-block;
    font-size: 0.68rem;
    letter-spacing: 0.1em;
    padding: 1px 8px;
    border-radius: 999px;
    background: rgba(168,203,224,0.35);
    color: var(--accent-blue);
    margin-bottom: 6px;
  }
  .stat.red-herring .tag-sm {
    background: rgba(207,192,224,0.45);
    color: #554769;
  }
  .stat.accent .tag-sm {
    background: rgba(154,91,63,0.18);
    color: #7c4228;
  }
  .stat .label {
    font-size: 0.74rem;
    letter-spacing: 0.08em;
    color: var(--ink-soft);
    margin-bottom: 3px;
  }
  .stat .value {
    font-family: var(--serif);
    font-size: 1.28rem;
    line-height: 1.35;
    font-variant-numeric: tabular-nums;
  }
  .stat .unit { font-size: 0.84rem; color: var(--ink-soft); }
  .stat .clue-note {
    margin-top: 6px;
    font-size: 0.78rem;
    color: var(--ink-soft);
    line-height: 1.5;
  }
  .stat.accent {
    background: linear-gradient(150deg, rgba(246,201,180,0.6), rgba(236,217,160,0.32));
    border-color: rgba(200, 150, 120, 0.28);
  }

  /* ---------- 偵探推理三嫌疑人 ---------- */
  .concepts {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 16px;
    margin-top: 20px;
  }
  .concept {
    padding: 20px;
    border-radius: 18px 20px 16px 22px;
    border: 1px solid var(--line);
    background: rgba(255, 253, 247, 0.68);
  }
  .concept .tag {
    display: inline-block;
    font-size: 0.72rem;
    letter-spacing: 0.12em;
    padding: 2px 10px;
    border-radius: 999px;
    margin-bottom: 10px;
    font-weight: 600;
  }
  .concept:nth-child(1) .tag { background: rgba(168,203,224,0.42); color: var(--accent-blue); }
  .concept:nth-child(2) .tag { background: rgba(185,216,189,0.48); color: var(--accent-green); }
  .concept:nth-child(3) .tag { background: rgba(236,217,160,0.58); color: #6c5722; }
  .concept .big {
    font-family: var(--serif);
    font-size: 1.06rem;
    margin-bottom: 6px;
    font-weight: 600;
  }
  .concept p { font-size: 0.9rem; color: var(--ink-soft); margin: 0; line-height: 1.75; }

  /* ---------- 偵探時間軸步驟 ---------- */
  .steps { margin-top: 26px; display: flex; flex-direction: column; gap: 26px; }
  .step {
    display: grid;
    grid-template-columns: 56px 1fr;
    gap: 20px;
    position: relative;
  }
  .step:not(:last-child)::before {
    content: "";
    position: absolute;
    left: 26px;
    top: 58px;
    bottom: -24px;
    border-left: 2px dashed rgba(120, 110, 90, 0.28);
  }
  .step .num {
    width: 52px;
    height: 52px;
    border-radius: 50%;
    display: grid;
    place-items: center;
    font-family: var(--serif);
    font-size: 1.05rem;
    font-weight: 600;
    color: #3a4750;
    background: radial-gradient(circle at 35% 30%, #ffffff, rgba(168,203,224,0.92));
    box-shadow: 0 8px 16px rgba(120, 160, 190, 0.24);
  }
  .step:nth-child(2) .num { background: radial-gradient(circle at 35% 30%, #ffffff, rgba(185,216,189,0.92)); box-shadow: 0 8px 16px rgba(120,170,130,0.24); }
  .step:nth-child(3) .num { background: radial-gradient(circle at 35% 30%, #ffffff, rgba(236,217,160,0.95)); box-shadow: 0 8px 16px rgba(190,170,110,0.24); }
  .step:nth-child(4) .num { background: radial-gradient(circle at 35% 30%, #ffffff, rgba(246,201,180,0.95)); box-shadow: 0 8px 16px rgba(200,150,120,0.24); }
  .step:nth-child(5) .num { background: radial-gradient(circle at 35% 30%, #ffffff, rgba(207,192,224,0.95)); box-shadow: 0 8px 16px rgba(160,140,190,0.24); }
  .step .body { padding-top: 2px; min-width: 0; }
  .step .clue-label {
    font-size: 0.74rem;
    letter-spacing: 0.14em;
    color: var(--accent);
    text-transform: uppercase;
    font-weight: 600;
    margin-bottom: 2px;
  }
  .step .body p { font-size: 0.94rem; color: #4c4841; margin: 0 0 10px; max-width: 48em; }

  .formula {
    font-family: var(--serif);
    font-size: 0.97rem;
    background: rgba(255, 255, 255, 0.65);
    border: 1px dashed rgba(120, 110, 90, 0.3);
    border-radius: 12px;
    padding: 11px 16px;
    overflow-x: auto;
    max-width: 100%;
    font-variant-numeric: tabular-nums;
    line-height: 1.75;
    margin-bottom: 10px;
  }
  .formula i { color: #2f4a5c; }
  .formula .res { color: #9a5b3f; font-weight: 700; }
  .formula .subnote { display: block; font-family: var(--sans); font-size: 0.82rem; color: var(--ink-soft); margin-top: 4px; }

  .detective-note {
    background: rgba(168, 203, 224, 0.15);
    border-left: 3px solid var(--sky);
    padding: 10px 14px;
    border-radius: 4px 12px 12px 4px;
    font-size: 0.89rem;
    color: #3d4850;
    margin-top: 8px;
  }
  .detective-note strong { color: var(--accent-blue); }

  /* ---------- SVG 模型圖說 ---------- */
  .diagram-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px;
    margin-top: 20px;
  }
  .diagram-card {
    background: rgba(255, 253, 247, 0.84);
    border: 1px solid var(--line);
    border-radius: 18px;
    padding: 18px 18px 14px;
  }
  .diagram-card h3 { font-size: 1rem; margin-bottom: 10px; }
  .diagram-card svg { width: 100%; height: auto; display: block; border-radius: 10px; background: #fdfbf4; }
  .diagram-card p { font-size: 0.85rem; color: var(--ink-soft); margin: 10px 0 0; line-height: 1.65; }

  /* ---------- 手稿插圖 ---------- */
  .figure {
    margin: 14px 0 4px;
    padding: 12px 12px 10px;
    background: #fffdf7;
    border: 1px solid var(--line);
    border-radius: 14px 16px 13px 17px;
    box-shadow: 0 10px 24px rgba(90, 80, 60, 0.08);
    max-width: 720px;
    transform: rotate(-0.3deg);
  }
  .figure img {
    display: block;
    width: 100%;
    height: auto;
    border-radius: 8px;
    background: #fff;
  }
  .figure figcaption {
    font-size: 0.84rem;
    color: var(--ink-soft);
    line-height: 1.7;
    padding: 8px 4px 0;
  }
  .figtag {
    display: inline-block;
    font-size: 0.7rem;
    letter-spacing: 0.12em;
    padding: 1px 8px;
    border-radius: 999px;
    background: rgba(168, 203, 224, 0.28);
    color: #3a4750;
    margin-right: 6px;
  }
  .split {
    display: grid;
    grid-template-columns: 0.95fr 1.05fr;
    gap: 26px;
    align-items: center;
    margin-top: 18px;
  }
  .split .figure { margin: 0; max-width: none; }
  .split p { font-size: 0.94rem; color: var(--ink-soft); }
  .split p strong { color: var(--ink); }

  /* ---------- 表格 ---------- */
  .table-wrap {
    margin-top: 18px;
    overflow-x: auto;
    border: 1px solid var(--line);
    border-radius: 16px;
    background: rgba(255, 253, 247, 0.72);
  }
  table { border-collapse: collapse; width: 100%; font-size: 0.92rem; }
  th, td {
    padding: 12px 15px;
    text-align: left;
    border-bottom: 1px solid rgba(120, 110, 90, 0.1);
    vertical-align: top;
  }
  .n { white-space: nowrap; font-variant-numeric: tabular-nums; }
  thead th {
    background: rgba(168, 203, 224, 0.2);
    font-weight: 600;
    font-size: 0.85rem;
    letter-spacing: 0.03em;
  }
  tbody tr:last-child td { border-bottom: none; }
  .hi td { background: rgba(246, 201, 180, 0.2); }
  .hi td:first-child { font-weight: 600; }

  /* ---------- 提示框 ---------- */
  .callout {
    border-left: 4px solid rgba(226, 160, 120, 0.82);
    background: rgba(246, 201, 180, 0.22);
    padding: 18px 22px;
    border-radius: 4px 16px 16px 4px;
    margin-top: 20px;
    font-size: 0.94rem;
  }
  .callout strong { color: #8a4f33; }

  .callout.info {
    border-left-color: rgba(100, 155, 188, 0.82);
    background: rgba(168, 203, 224, 0.2);
  }
  .callout.info strong { color: var(--accent-blue); }

  /* ---------- 互動偵探驗算實驗室 ---------- */
  .lab-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 18px;
    margin-top: 14px;
  }
  .lab-controls {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
  }
  .field { display: flex; flex-direction: column; gap: 4px; }
  .field label { font-size: 0.78rem; color: var(--ink-soft); font-weight: 600; }
  .field input, .field select {
    font-family: var(--mono);
    font-size: 0.9rem;
    padding: 8px 10px;
    border-radius: 10px;
    border: 1px solid rgba(120,110,90,0.28);
    background: rgba(255,255,255,0.85);
    color: var(--ink);
  }
  .lab-actions {
    grid-column: 1 / -1;
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-top: 4px;
  }
  .btn {
    cursor: pointer;
    border: 1px solid rgba(120,110,90,0.28);
    background: rgba(255,255,255,0.8);
    color: var(--ink);
    padding: 6px 14px;
    border-radius: 999px;
    font-size: 0.82rem;
    font-family: var(--sans);
    transition: background 0.2s, border-color 0.2s;
  }
  .btn:hover { background: rgba(168,203,224,0.3); }
  .btn.active {
    background: rgba(246,201,180,0.55);
    border-color: rgba(154,91,63,0.45);
    font-weight: 600;
  }
  .lab-results {
    background: rgba(255, 255, 255, 0.65);
    border: 1px dashed rgba(120,110,90,0.3);
    border-radius: 14px;
    padding: 16px 18px;
    font-size: 0.9rem;
  }
  .lab-row {
    display: flex;
    justify-content: space-between;
    gap: 12px;
    padding: 6px 0;
    border-bottom: 1px solid rgba(120,110,90,0.1);
    font-variant-numeric: tabular-nums;
  }
  .lab-row:last-child { border-bottom: none; }
  .lab-row strong { font-family: var(--serif); color: var(--accent); }

  /* ---------- 知識卡 ---------- */
  .knowledge {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
    gap: 16px;
    margin-top: 22px;
  }
  .kcard {
    padding: 20px 20px 18px;
    border-radius: 18px 20px 16px 22px;
    border: 1px solid var(--line);
    background: rgba(255, 253, 247, 0.68);
    transition: transform 0.25s ease, box-shadow 0.25s ease;
  }
  .kcard:hover { transform: translateY(-3px); box-shadow: 0 12px 26px rgba(90, 80, 60, 0.09); }
  .kcard .dot {
    width: 10px;
    height: 10px;
    border-radius: 50%;
    margin-bottom: 12px;
  }
  .kcard:nth-child(8n+1) .dot { background: var(--sky); }
  .kcard:nth-child(8n+2) .dot { background: var(--mint); }
  .kcard:nth-child(8n+3) .dot { background: var(--ochre); }
  .kcard:nth-child(8n+4) .dot { background: var(--peach); }
  .kcard:nth-child(8n+5) .dot { background: var(--lilac); }
  .kcard:nth-child(8n+6) .dot { background: var(--rose); }
  .kcard:nth-child(8n+7) .dot { background: #b9c9b0; }
  .kcard:nth-child(8n+8) .dot { background: #cbbfa2; }
  .kcard h3 { font-size: 1rem; }
  .kcard p { font-size: 0.88rem; color: var(--ink-soft); margin: 0; line-height: 1.72; }

  .takeaway {
    margin-top: 22px;
    padding: 20px 24px;
    border-radius: 18px;
    background: rgba(255, 253, 247, 0.72);
    border: 1px solid var(--line);
  }
  .takeaway ul { margin: 8px 0 0; padding-left: 1.2em; }
  .takeaway li { margin-bottom: 7px; font-size: 0.95rem; }

  .footer {
    margin-top: 68px;
    padding-top: 22px;
    border-top: 1px solid var(--line);
    font-size: 0.82rem;
    color: var(--ink-soft);
    display: flex;
    flex-wrap: wrap;
    gap: 8px 24px;
    justify-content: space-between;
  }

  /* ---------- 響應式 ---------- */
  @media (max-width: 860px) {
    .page { padding: 40px 18px 72px; }
    .stats { grid-template-columns: repeat(2, 1fr); }
    .concepts { grid-template-columns: 1fr; }
    .diagram-grid { grid-template-columns: 1fr; }
    .lab-grid { grid-template-columns: 1fr; }
    .split { grid-template-columns: 1fr; gap: 18px; }
    .step { grid-template-columns: 44px 1fr; gap: 15px; }
    .step .num { width: 42px; height: 42px; font-size: 0.95rem; }
    .step:not(:last-child)::before { left: 20px; top: 46px; }
    .card { padding: 22px 18px; }
    .formula { font-size: 0.88rem; }
  }
  @media (max-width: 480px) {
    .stats { grid-template-columns: 1fr; }
    .lab-controls { grid-template-columns: 1fr; }
    h1 { font-size: 1.9rem; }
    th, td { padding: 10px 10px; font-size: 0.84rem; }
  }

  @media (prefers-reduced-motion: reduce) {
    .blob { animation: none; }
    html { scroll-behavior: auto; }
    .kcard:hover { transform: none; }
  }

  @media print {
    .bg, body::before, .toc, .lab-actions { display: none; }
    body { background: #fff; }
    .page { padding: 0; }
    .card, .kcard, .concept, .stat, .diagram-card { box-shadow: none; background: #fff; }
  }
</style>
</head>
<body>

<div class="bg" aria-hidden="true">
  <span class="blob b1"></span>
  <span class="blob b2"></span>
  <span class="blob b3"></span>
  <span class="blob b4"></span>
  <span class="blob b5"></span>
  <span class="blob b6"></span>
</div>

<main class="page">

  <nav class="toc" aria-label="卷宗目錄">
    <a href="#dossier">① 現場卷宗</a>
    <a href="#suspects">② 嫌疑因子</a>
    <a href="#part-a">③ 陸地五步鑑識</a>
    <a href="#part-b">④ 海面現場反轉</a>
    <a href="#answers">⑤ 結案總表</a>
    <a href="#lab">⑥ 偵探驗算室</a>
    <a href="#knowledge">⑦ 原理補充庫</a>
  </nav>

  <header class="hero">
    <span class="case-badge">地球物理偵探檔案 · Case File #8-2 · Homework 7</span>
    <h1>失蹤的 <span class="mark">184 mGal</span> 去哪了？</h1>
    <p class="en">Gravity Station Data Reduction — 從海拔 487.9 m 追到海面下的重力現場鑑識</p>
    <p class="lead">
      重力儀在測站只吐出了一個冷冰冰的數字：<strong>980,717.39 mGal</strong>。
      查了緯度表，這個緯度的地球表面「應該」要有 <strong>980,901.78 mGal</strong>——整整少了 184.39 mGal！
      先別急著喊「地底有大空洞」。一個稱職的地球物理偵探知道，<strong>緯度、高度、腳下的岩板（甚至海水）</strong>都在現場動了手腳。
      讓我們拆開這份卷宗，一步步把偽裝剝掉，揪出真正藏在地下的構造訊號。
    </p>
  </header>

  <!-- ============ 1. 現場卷宗 ============ -->
  <section class="section" id="dossier">
    <p class="kicker">01 · The Case Dossier</p>
    <h2>案發現場卷宗與證物盤點</h2>

    <div class="card">
      <p class="problem-en">
        <strong>8-2</strong> Given the following data for a gravity station:
      </p>
      <p class="problem-zh">已知某重力測站的下列資料（原題來源：<code>作業7.png</code>，對應經典教材 Problem 8-2）：</p>

      <div class="stats">
        <div class="stat">
          <span class="tag-sm">證物 A · 關鍵座標</span>
          <div class="label">緯度 Latitude (φ)</div>
          <div class="value">48.1195° N</div>
          <div class="clue-note">決定「理論重力」的唯一座標。</div>
        </div>
        <div class="stat red-herring">
          <span class="tag-sm">證物 B · 干擾線索</span>
          <div class="label">經度 Longitude (λ)</div>
          <div class="value">12.1878° E</div>
          <div class="clue-note">公式不用它，但能鎖定真實地理現場！</div>
        </div>
        <div class="stat">
          <span class="tag-sm">證物 C · 高度落差</span>
          <div class="label">高程 Elevation (h)</div>
          <div class="value">487.9 <span class="unit">m</span></div>
          <div class="clue-note">測站不在海平面，得算高度與岩層效應。</div>
        </div>
        <div class="stat accent">
          <span class="tag-sm">證物 D · 現場讀數</span>
          <div class="label">觀測重力 Observed (g<sub>obs</sub>)</div>
          <div class="value">980,717.39 <span class="unit">mGal</span></div>
          <div class="clue-note">已被各種環境效應疊加後的實測值。</div>
        </div>
      </div>

      <div style="margin-top: 22px;">
        <p class="problem-en"><strong>a)</strong> Calculate the: <strong>i)</strong> theoretical gravity; <strong>ii)</strong> free air correction; <strong>iii)</strong> Bouguer correction; <strong>iv)</strong> free air gravity anomaly; and <strong>v)</strong> Bouguer gravity anomaly.</p>
        <p class="problem-zh">
          計算：(i) 理論重力；(ii) 自由空氣修正；(iii) 布蓋修正；(iv) 自由空氣重力異常；(v) 布蓋重力異常。
        </p>
        <p class="problem-en"><strong>b)</strong> Suppose that the gravity station in (a) had exactly the same latitude, longitude and observed gravity, but it was located on the surface of the ocean, over a water depth of 487.9 m. Recompute the free-air and Bouguer gravity anomalies.</p>
        <p class="problem-zh" style="margin-bottom:0;">
          假設 (a) 中的重力測站具有完全相同的緯度、經度與觀測重力，但改設於<strong>海面上</strong>、下方<strong>水深 487.9 m</strong>。試重新計算自由空氣重力異常與布蓋重力異常。
        </p>
      </div>
    </div>

    <div class="callout info">
      <strong>偵探的第一個直覺（補充線索）：</strong>
      為什麼題目給了「用不到的經度 12.1878° E」？
      因為參考橢球是旋轉對稱的，所有修正公式都不含經度 λ；但在真實地圖上，<strong>(48.1195° N, 12.1878° E, 海拔 487.9 m)</strong> 正好位於<strong>德國南部巴伐利亞的阿爾卑斯前緣摩拉斯盆地（Bavarian Molasse Basin）</strong>！記住這個地點——等一下我們算出布蓋異常時，可以拿它跟真實地質對質！
    </div>
  </section>

  <!-- ============ 2. 嫌疑因子與道具 ============ -->
  <section class="section" id="suspects">
    <p class="kicker">02 · Suspects &amp; Physical Assumptions</p>
    <h2>三個把數字弄亂的「嫌疑因子」</h2>
    <p style="max-width: 48em;">
      重力儀就像一個極度誠實的秤，它不管什麼「大地水準面」或「參考橢球」，只管把測站當下感受到的總垂直重力全部加起來。
      要做<strong>資料約化（Data Reduction）</strong>，就是替這筆讀數做「減法與還原」，把三個已知、算得出來的環境效應逐一剔除：
    </p>

    <div class="concepts">
      <div class="concept">
        <span class="tag">嫌疑人 1 · 緯度與自轉</span>
        <div class="big">理論重力 g<sub>th</sub>(φ)</div>
        <p>地球自轉產生離心力、赤道又比兩極胖一圈（扁率 ~ 1/298.257），所以赤道重力最小、兩極最大。先查出這個緯度的基準值，才知道讀數到底算偏高還是偏低。</p>
      </div>
      <div class="concept">
        <span class="tag">嫌疑人 2 · 離地心距離</span>
        <div class="big">自由空氣修正 FAC</div>
        <p>站上 487.9 m 的高台，離地心變遠了，引力依平方反比變小。自由空氣修正假設腳下只有空氣，純粹把「爬高造成的損失」補回來。</p>
      </div>
      <div class="concept">
        <span class="tag">嫌疑人 3 · 腳下的介質</span>
        <div class="big">布蓋修正 BC</div>
        <p>測站與海平面之間其實塞了一整層岩石（或水）！那層物質會額外往下拉重力儀。布蓋修正就是把它當作無限大水平板，把它的拉力算出來處理掉。</p>
      </div>
    </div>

    <div class="callout">
      <strong>本案採用的基準公式與物理假設（解題必寫）：</strong><br>
      ① 正常重力公式：<strong>GRS80（1980 IGF Somigliana 精確式）</strong>　
      ② 平均地殼岩石密度：<strong>ρ = 2.67 g/cm³</strong>　
      ③ 海水密度：<strong>ρ<sub>w</sub> = 1.03 g/cm³</strong>　
      ④ 萬有引力常數：<strong>G ≈ 6.674 × 10⁻¹¹ m³/(kg·s²)</strong>（對應板狀係數 <code>2πG ≈ 0.04193 mGal·cm³/(g·m)</code>）　
      ⑤ 單位換算：<code>1 Gal = 1 cm/s² = 10³ mGal</code>，<code>1 mGal = 10⁻⁵ m/s²</code>，地表平均重力約 <code>980,000 mGal</code>。
    </div>
  </section>

  <!-- ============ 3. Part (a) 五步鑑識 ============ -->
  <section class="section" id="part-a">
    <p class="kicker">03 · Investigation Part (a) — Land Station</p>
    <h2>陸地現場五步鑑識：把 184 mGal 的去向查清楚</h2>

    <div class="diagram-grid">
      <div class="diagram-card">
        <h3>案件 (a) 陸地測站物理模型</h3>
        <svg viewBox="0 0 420 210" role="img" aria-label="陸地重力測站剖面示意圖：測站位於海平面上方 487.9 公尺，其間為岩石平板">
          <defs>
            <linearGradient id="rockGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#ecd9a0" stop-opacity="0.72"/>
              <stop offset="100%" stop-color="#d5ba82" stop-opacity="0.78"/>
            </linearGradient>
          </defs>
          <rect x="24" y="72" width="372" height="62" fill="url(#rockGrad)" stroke="#a88e57" stroke-width="1.2"/>
          <line x1="24" y1="134" x2="396" y2="134" stroke="#2f556e" stroke-width="2" stroke-dasharray="6 4"/>
          <text x="30" y="152" font-size="11.5" fill="#2f556e" font-weight="600">海平面 / 基準面 Geoid (z = 0 m)</text>
          <text x="210" y="182" text-anchor="middle" font-size="11.5" fill="#666158">地下構造（布蓋異常 ΔgB = −88.45 mGal → 暗示低密度構造）</text>
          <rect x="195" y="48" width="30" height="24" rx="4" fill="#9a5b3f"/>
          <text x="210" y="38" text-anchor="middle" font-size="12" fill="#34332f" font-weight="600">重力測站 g_obs = 980,717.39 mGal</text>
          <line x1="72" y1="72" x2="72" y2="134" stroke="#34332f" stroke-width="1.3"/>
          <line x1="66" y1="72" x2="78" y2="72" stroke="#34332f" stroke-width="1.3"/>
          <line x1="66" y1="134" x2="78" y2="134" stroke="#34332f" stroke-width="1.3"/>
          <text x="80" y="107" font-size="11.5" fill="#34332f" font-weight="600">h = 487.9 m</text>
          <text x="290" y="100" text-anchor="middle" font-size="11.5" fill="#5e491c" font-weight="600">無限水平岩板 (ρ = 2.67 g/cm³)</text>
          <text x="290" y="117" text-anchor="middle" font-size="11" fill="#7c4228">FAC 補回 +150.57 · BC 扣除 54.62 mGal</text>
        </svg>
        <p>在陸地上，測站位於海平面上方 487.9 m。我們先「想像中間只有空氣」降回海平面（+FAC），再「剝除那層岩板」的額外引力（−BC）。</p>
      </div>

      <div class="diagram-card">
        <h3>案件 (b) 海面測站物理模型</h3>
        <svg viewBox="0 0 420 210" role="img" aria-label="海面重力測站剖面示意圖：測站位於海平面，下方為 487.9 公尺深海水">
          <defs>
            <linearGradient id="seaGrad" x1="0" y1="0" x2="0" y2="1">
              <stop offset="0%" stop-color="#a8cbe0" stop-opacity="0.65"/>
              <stop offset="100%" stop-color="#6fa6c7" stop-opacity="0.72"/>
            </linearGradient>
          </defs>
          <line x1="24" y1="72" x2="396" y2="72" stroke="#2f556e" stroke-width="2"/>
          <rect x="24" y="72" width="372" height="62" fill="url(#seaGrad)" stroke="#5b8ead" stroke-width="1.2"/>
          <line x1="24" y1="134" x2="396" y2="134" stroke="#5e491c" stroke-width="1.8"/>
          <text x="30" y="152" font-size="11.5" fill="#5e491c" font-weight="600">海床 Seafloor (z = −487.9 m)</text>
          <rect x="195" y="48" width="30" height="24" rx="4" fill="#2f556e"/>
          <text x="210" y="38" text-anchor="middle" font-size="12" fill="#34332f" font-weight="600">海面測站 (h = 0 m) · FAC = 0</text>
          <line x1="72" y1="72" x2="72" y2="134" stroke="#1e3c4f" stroke-width="1.3"/>
          <line x1="66" y1="72" x2="78" y2="72" stroke="#1e3c4f" stroke-width="1.3"/>
          <line x1="66" y1="134" x2="78" y2="134" stroke="#1e3c4f" stroke-width="1.3"/>
          <text x="80" y="107" font-size="11.5" fill="#1e3c4f" font-weight="600">d = 487.9 m</text>
          <text x="290" y="100" text-anchor="middle" font-size="11.5" fill="#1e3c4f" font-weight="600">海水層 (ρ_w = 1.03) 取代岩石 (2.67)</text>
          <text x="290" y="117" text-anchor="middle" font-size="11" fill="#1e3c4f">水換岩補償 +33.55 mGal (Δρ = 1.64 g/cm³)</text>
          <text x="210" y="182" text-anchor="middle" font-size="11.5" fill="#666158">ΔgFA = −184.39 mGal → 海洋布蓋異常 ΔgB = −150.84 mGal</text>
        </svg>
        <p>在海面上，測站本身就在基準面（h = 0），FAC = 0。但基準面下方是較輕的海水而非岩石，海洋布蓋修正必須把「水層質量虧損」補成岩石（+33.55 mGal）。</p>
      </div>
    </div>

    <div class="steps">

      <!-- Step 1 -->
      <div class="step">
        <div class="num">1</div>
        <div class="body">
          <div class="clue-label">Clue 01 · 對應題目 (a)-i</div>
          <h3>建立基準線：在北緯 48.1195°，地球「應該」有多重？</h3>
          <p>
            想判斷某人變胖還是變瘦，得先知道同年齡、同身高的標準體重。在重力探勘裡，這個標準就是<strong>理論重力（Theoretical / Normal Gravity）</strong>。
            因為地球自轉的離心力在赤道最強、兩極為零，加上地球是個赤道略鼓的旋轉橢球體，理論重力只取決於<strong>緯度 φ</strong>。
          </p>
          <div class="formula">
            <i>φ</i> = 48.1195° = 0.8398437 rad　⇒　sin <i>φ</i> ≈ 0.7445388　⇒　sin²<i>φ</i> ≈ 0.5543380<br>
            <i>g</i><sub>th</sub> (GRS80) = 978032.67715 × (1 + 0.00193185265241 sin²<i>φ</i>) / √(1 − 0.00669437999013 sin²<i>φ</i>)<br>
            = <span class="res">980,901.78 mGal</span>　（約 980,901.8 mGal）
            <span class="subnote">【公式對照補充】1980 IGF 近似式得 980,901.85 mGal；1967 IGF 公式得 980,900.90 mGal（差異約 0.88 mGal，答題標明 GRS80 即可）。</span>
          </div>
          <div class="detective-note">
            <strong>偵探現場比對：</strong> 實測 980,717.39 − 理論 980,901.78 = <strong>−184.39 mGal</strong>。
            這就是標題失蹤的 184 mGal！但測站明明站在海拔 487.9 m 的高處，這筆帳不能直接算到地底下頭上！
          </div>
        </div>
      </div>

      <!-- Step 2 -->
      <div class="step">
        <div class="num">2</div>
        <div class="body">
          <div class="clue-label">Clue 02 · 對應題目 (a)-ii</div>
          <h3>解除「身高差」偽裝：自由空氣修正（Free-Air Correction, FAC）</h3>
          <p>
            萬有引力與距離平方成反比：<i>g</i>(<i>r</i>) = <i>GM</i> / <i>r</i>²。對半徑 <i>R</i> 求導可得地表垂直重力梯度 d<i>g</i>/d<i>h</i> ≈ −2<i>g</i>/<i>R</i> ≈ −0.3086 mGal/m。
            也就是說，只要你離開大地水準面往上爬 1 m（就算腳下什麼岩石都沒有、只靠氣球飄在空中），重力就會自然減少約 <strong>0.3086 mGal</strong>。
            要把測站「放回」海平面基準面做公平比較，就必須把失去的高度效應<strong>加（補）回來</strong>！
          </p>
          <div class="formula">
            FAC = +0.3086 × <i>h</i> = 0.3086 × 487.9 = <span class="res">+150.57 mGal</span>　（精算 +150.5659 mGal）
            <span class="subnote">【補充精度】若採含緯度二階項 (0.3087691 − 0.0004398 sin²<i>φ</i>)<i>h</i> − 7.2125×10⁻⁸<i>h</i>²，得 +150.51 mGal；一般作業用 0.3086 即可。</span>
          </div>
          <figure class="figure">
            <img src="data:image/png;base64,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" alt="手稿：自由空氣修正示意圖，顯示測站高出基準面 100 公尺，每 1 公尺補回 0.308 mGal，100 公尺補回 30.8 mGal" loading="lazy">
            <figcaption>
              <span class="figtag">課堂手稿證物 1</span>
              自由空氣修正的線性比例：<strong>每上升 1 m，就要補回約 0.308 mGal</strong>。手稿以測站高出基準面 100 m 為例，修正量 30.8 mGal（g′₀ = 200 + 30.8 mGal）。數字是教學示意，核心觀念就是「高度越正，FAC 越正」。
            </figcaption>
          </figure>
        </div>
      </div>

      <!-- Step 3 -->
      <div class="step">
        <div class="num">3</div>
        <div class="body">
          <div class="clue-label">Clue 03 · 對應題目 (a)-iii</div>
          <h3>拆穿腳下的「岩板共犯」：布蓋修正（Bouguer Correction, BC）</h3>
          <p>
            剛才自由空氣修正假設測站跟海平面之間「只有空氣」，但現實中測站並非浮在空中——你腳下踩著整整 <strong>487.9 m 厚</strong>的地殼岩石！
            這層多出來的岩石一直在重力儀底下額外施加向下的引力，讓 <i>g</i><sub>obs</sub> 虛高了一截。
            地球物理學把它近似成一片厚度為 <i>h</i>、密度為 <i>ρ</i> = 2.67 g/cm³ 的<strong>無限水平平板（Infinite Horizontal Slab）</strong>，由高斯重力定律算出它的吸引力永遠是 2π<i>Gρh</i>：
          </p>
          <div class="formula">
            BC = 2π<i>Gρh</i> ≈ 0.04193 × <i>ρ</i> × <i>h</i> = 0.04193 × 2.67 × 487.9 = <span class="res">54.62 mGal</span>　（精算 54.6219 mGal）
            <span class="subnote">【公式推導補充】<i>G</i> = 6.6743×10⁻¹¹ m³/(kg·s²)，將 ρ (g/cm³ → 10³ kg/m³) 與 m/s² (→ 10⁵ mGal) 合併，得 2π<i>G</i>×10⁸ ≈ 0.041936（部分教材取 0.04192，算得 54.61 mGal）。</span>
          </div>
          <div class="detective-note">
            <strong>正負號關鍵：</strong> 因為這層岩板在測站<strong>下方</strong>把你往下拉、增加了觀測讀數，所以最後計算布蓋異常時，我們要把它<strong>減（扣）掉</strong>！
          </div>
        </div>
      </div>

      <!-- Step 4 -->
      <div class="step">
        <div class="num">4</div>
        <div class="body">
          <div class="clue-label">Clue 04 · 對應題目 (a)-iv</div>
          <h3>第一階段結算：自由空氣重力異常（Free-Air Gravity Anomaly）</h3>
          <p>
            先把觀測值跟理論值相減，再把步驟 2 的高度損失（+150.57 mGal）補回來，就得到<strong>自由空氣重力異常 Δg<sub>FA</sub></strong>（又稱 Faye anomaly）：
          </p>
          <div class="formula">
            Δ<i>g</i><sub>FA</sub> = <i>g</i><sub>obs</sub> − <i>g</i><sub>th</sub> + FAC<br>
            = 980,717.39 − 980,901.78 + 150.57 = <span class="res">−33.83 mGal</span>　（未進位精算 −33.8258 mGal，一位小數 −33.8 mGal）
          </div>
          <div class="detective-note">
            <strong>案情進展：</strong> 原本失蹤的 −184.39 mGal，一瞬間有 <strong>150.57 mGal</strong> 被證明只是「站太高」造成的錯覺！剩下的 −33.83 mGal 裡還混著腳下岩板的正貢獻，得繼續追查。
          </div>
        </div>
      </div>

      <!-- Step 5 -->
      <div class="step">
        <div class="num">5</div>
        <div class="body">
          <div class="clue-label">Clue 05 · 對應題目 (a)-v</div>
          <h3>揪出真正主謀：布蓋重力異常（Bouguer Gravity Anomaly）</h3>
          <p>
            把步驟 3 算出來的岩板引力（54.62 mGal）從自由空氣異常中扣掉，終於剝除所有「緯度、高度、多餘岩層」的偽裝！
            剩下的數字，就是純粹反映大地水準面以下真實質量分布的<strong>簡單布蓋重力異常 Δg<sub>B</sub></strong>（Simple Bouguer Anomaly，因未做地形起伏校正，若再加地形修正則為 Complete Bouguer Anomaly）：
          </p>
          <div class="formula">
            Δ<i>g</i><sub>B</sub> = Δ<i>g</i><sub>FA</sub> − BC = <i>g</i><sub>obs</sub> − <i>g</i><sub>th</sub> + FAC − BC<br>
            = −33.8258 − 54.6219 = <span class="res">−88.45 mGal</span>　（一位小數 −88.4 mGal）
          </div>
        </div>
      </div>

    </div>

    <!-- 正負號與實地對質 -->
    <div class="split" style="margin-top: 32px;">
      <div>
        <h3>結案鑑識：為什麼是「負」88.45 mGal？</h3>
        <p>
          重力異常永遠是<strong>「修正後的實測值 − 理論值」</strong>。
          正異常（+）代表地下藏著比標準地殼更重的高密度體（例如金屬礦床、基性岩漿）；
          負異常（−）則代表地下<strong>質量虧損</strong>（低密度沉積盆地、鹽丘、或較厚的地殼山根）。
        </p>
        <p>
          還記得一開始證物 B 的經緯度（<strong>48.1195° N, 12.1878° E</strong>）嗎？
          那裡正是德國南部巴伐利亞的<strong>摩拉斯盆地（Molasse Basin）</strong>，緊鄰阿爾卑斯山脈！
          盆地內堆積了較輕的新生代沉積物，加上阿爾卑斯造山帶深處有深入地函的輕質「地殼山根（Airy 均衡補償）」，
          該區實測布蓋異常本來就在 −80 到 −100 mGal 之間——我們算出的 <strong>−88.45 mGal</strong> 與真實地球物理現場完全吻合！
        </p>
      </div>
      <figure class="figure">
        <img src="data:image/png;base64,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" alt="手稿：重力異常正負號示意圖，緯度 30 度、理論重力 1000 mGal，觀測 1200 為正異常 +200，觀測 900 為負異常 −100，右側為測線異常曲線" loading="lazy">
        <figcaption>
          <span class="figtag">課堂手稿證物 2</span>
          正異常（g₀ − gₜ = +200）與負異常（−100）的意義比較，右側為測線上的重力異常剖面曲線（數字為教學示意）。
        </figcaption>
      </figure>
    </div>
  </section>

  <!-- ============ 4. Part (b) 海面反轉 ============ -->
  <section class="section" id="part-b">
    <p class="kicker">04 · The Ocean Twist — Part (b)</p>
    <h2>案情大反轉：同一個觀測值，搬到海面上！</h2>
    <p style="max-width: 48em;">
      題目 (b) 設下了一個絕妙的偵探考題：<strong>緯度不變、經度不變、儀器讀數依然是 980,717.39 mGal</strong>，
      但這回測站不是站在海拔 487.9 m 的陸地上，而是漂浮在<strong>海面上（海拔 h = 0 m）</strong>，腳下是 <strong>487.9 m 深的海水</strong>！
      數字一模一樣，真相卻會徹底改寫。為什麼？
    </p>

    <div class="card">
      <h3>第一步：海面上的自由空氣重力異常</h3>
      <p class="soft">
        既然測站就在海平面（即基準面本身），高度 <i>h</i> = 0 m，離基準面的距離為零，因此<strong>自由空氣修正 FAC = 0 mGal</strong>！
      </p>
      <div class="formula">
        FAC = 0.3086 × 0 = 0 mGal<br>
        Δ<i>g</i><sub>FA</sub> = <i>g</i><sub>obs</sub> − <i>g</i><sub>th</sub> + 0 = 980,717.39 − 980,901.78 = <span class="res">−184.39 mGal</span>　（一位小數 −184.4 mGal）
      </div>

      <h3 style="margin-top: 22px;">第二步：海洋布蓋重力異常（破除最常見的公式陷阱！）</h3>
      <p class="soft">
        布蓋異常的全球統一基準是：<strong>「海平面以下全由平均地殼岩石（ρ<sub>c</sub> = 2.67 g/cm³）填滿」</strong>。
        現在海平面到海床之間（厚度 <i>d</i> = 487.9 m）卻被較輕的海水（ρ<sub>w</sub> = 1.03 g/cm³）佔據，等於比標準岩石模型<strong>少了 Δρ = 2.67 − 1.03 = 1.64 g/cm³ 的質量</strong>！
        因此，標準的<strong>海洋布蓋修正（Marine Bouguer Correction / 水換岩模型）</strong>必須把這個缺少的質量<strong>補（加）回來</strong>：
      </p>
      <div class="formula">
        BC<sub>marine</sub> = +2π<i>G</i>(<i>ρ</i><sub>c</sub> − <i>ρ</i><sub>w</sub>)<i>d</i> = +0.04193 × (2.67 − 1.03) × 487.9 = <span class="res">+33.55 mGal</span><br>
        Δ<i>g</i><sub>B</sub> = Δ<i>g</i><sub>FA</sub> + BC<sub>marine</sub> = −184.39 + 33.55 = <span class="res">−150.84 mGal</span>　（一位小數 −150.8 mGal）
      </div>
    </div>

    <div class="callout">
      <strong>偵探防呆警報｜為什麼不能直接套陸地公式「減掉水層 21.07 mGal」？</strong><br>
      很多同學看到水密度 ρ<sub>w</sub> = 1.03 g/cm³，會直覺套用陸地減法：<code>BC<sub>w</sub> = 0.04193 × 1.03 × 487.9 = 21.07 mGal</code>，再算 <code>−184.39 − 21.07 = −205.46 mGal</code>。
      <br>請想一下物理意義：<strong>把海水減掉，等於把 487.9 m 深的海水「抽乾變成真空溝槽」，卻讓測站繼續飄在海平面高度！</strong>
      這樣基準面會變成「海平面下有個大空洞」，無法與陸地的布蓋異常放在同一個地質模型中比較。
      因此地球物理教科書（如 Lillie <em>Whole Earth Geophysics</em>）的標準定義是<strong>「水換岩（replace water with rock）」</strong>，把 (ρ<sub>c</sub> − ρ<sub>w</sub>) 的正修正 <strong>+33.55 mGal</strong> 加回去，得到 <strong>−150.84 mGal</strong>！
      （若你的課程特別要求「僅移除水層吸引力」而不做水換岩，才對應 −205.46 mGal；答題時把假設寫清楚就萬無一失！）
    </div>
  </section>

  <!-- ============ 5. 結案總表 ============ -->
  <section class="section" id="answers">
    <p class="kicker">05 · Case Closed Summary</p>
    <h2>結案證據總表（供作業書寫與驗算）</h2>

    <div class="table-wrap">
      <table>
        <thead>
          <tr>
            <th>計算項目 Item</th>
            <th>採用公式 Formula</th>
            <th class="n">(a) 陸地測站 (h = 487.9 m)</th>
            <th class="n">(b) 海面測站 (d = 487.9 m)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <td>i) 理論重力 <i>g</i><sub>th</sub></td>
            <td>GRS80 Somigliana (φ = 48.1195° N)</td>
            <td class="n"><strong>980,901.78 mGal</strong><br><span class="soft">(約 980,901.8)</span></td>
            <td class="n"><strong>980,901.78 mGal</strong><br><span class="soft">(同緯度)</span></td>
          </tr>
          <tr>
            <td>ii) 自由空氣修正 FAC</td>
            <td>0.3086 × <i>h</i></td>
            <td class="n"><strong>+150.57 mGal</strong><br><span class="soft">(約 +150.6)</span></td>
            <td class="n"><strong>0.00 mGal</strong><br><span class="soft">(測站於海面 h = 0)</span></td>
          </tr>
          <tr>
            <td>iii) 布蓋修正 BC</td>
            <td>(a) 0.04193 × 2.67 × <i>h</i> (扣除)<br>(b) 0.04193 × (2.67 − 1.03) × <i>d</i> (加回)</td>
            <td class="n"><strong>54.62 mGal</strong><br><span class="soft">(減項：−54.62)</span></td>
            <td class="n"><strong>+33.55 mGal</strong><br><span class="soft">(水換岩補回)</span></td>
          </tr>
          <tr class="hi">
            <td>iv) 自由空氣異常 Δ<i>g</i><sub>FA</sub></td>
            <td><i>g</i><sub>obs</sub> − <i>g</i><sub>th</sub> + FAC</td>
            <td class="n"><strong>−33.83 mGal</strong><br><span class="soft">(約 −33.8)</span></td>
            <td class="n"><strong>−184.39 mGal</strong><br><span class="soft">(約 −184.4)</span></td>
          </tr>
          <tr class="hi">
            <td>v) 布蓋異常 Δ<i>g</i><sub>B</sub></td>
            <td>(a) Δ<i>g</i><sub>FA</sub> − BC<br>(b) Δ<i>g</i><sub>FA</sub> + BC<sub>marine</sub></td>
            <td class="n"><strong>−88.45 mGal</strong><br><span class="soft">(約 −88.4)</span></td>
            <td class="n"><strong>−150.84 mGal</strong><br><span class="soft">(約 −150.8)</span></td>
          </tr>
        </tbody>
      </table>
    </div>
    <p class="soft" style="font-size: 0.85rem; margin-top: 10px;">
      註：若採課堂 Colab 實作係數（1967 IGF <code>Ge = 978031.85</code> 得 <code>980,900.91 mGal</code>、自由空氣梯度 <code>0.308</code>、岩石布蓋梯度 <code>0.112</code>、海水置換梯度 <code>0.0687</code>），則陸地結果為 Δg<sub>FA</sub> = <strong>−33.25 mGal</strong>、Δg<sub>B</sub> = <strong>−87.89 mGal</strong>；海面結果為 Δg<sub>FA</sub> = <strong>−183.52 mGal</strong>、Δg<sub>B</sub> = <strong>−150.00 mGal</strong>（見倉庫內 <code>hw7.ipynb</code>）。下方驗算實驗室可直接一鍵切換比較！
    </p>
  </section>

  <!-- ============ 6. 偵探驗算實驗室 ============ -->
  <section class="section" id="lab">
    <p class="kicker">06 · Interactive Detective Lab</p>
    <h2>偵探驗算實驗室（離線即時重算）</h2>
    <p style="max-width: 48em;">
      想確認換成 1967 IGF 公式會差多少？或者把海拔改高、海水換更深會怎麼影響異常？直接調整下方參數即可即時驗算（純本地計算，不發送任何網路請求）。
    </p>

    <div class="card">
      <div class="lab-grid">
        <div class="lab-controls">
          <div class="field">
            <label for="in-mode">情境模式</label>
            <select id="in-mode">
              <option value="land">(a) 陸地測站 Land</option>
              <option value="ocean">(b) 海面測站 Ocean (水換岩)</option>
              <option value="ocean-strip">(b) 對照：僅扣海水層</option>
            </select>
          </div>
          <div class="field">
            <label for="in-igf">理論重力公式</label>
            <select id="in-igf">
              <option value="grs80">GRS80 / 1980 IGF (精確)</option>
              <option value="igf80">1980 IGF (近似多項式)</option>
              <option value="igf67">1967 IGF (標準 978031.846)</option>
              <option value="colab67">1967 IGF + 課堂近似係數 (0.308 / 0.112 / 0.0687)</option>
            </select>
          </div>
          <div class="field">
            <label for="in-lat">緯度 φ (度)</label>
            <input id="in-lat" type="number" step="0.0001" value="48.1195">
          </div>
          <div class="field">
            <label for="in-h">高程 h 或水深 d (m)</label>
            <input id="in-h" type="number" step="0.1" value="487.9">
          </div>
          <div class="field">
            <label for="in-gobs">觀測重力 g<sub>obs</sub> (mGal)</label>
            <input id="in-gobs" type="number" step="0.01" value="980717.39">
          </div>
          <div class="field">
            <label for="in-rho">岩石 / 海水密度 (g/cm³)</label>
            <input id="in-rho" type="number" step="0.01" value="2.67">
          </div>
          <div class="lab-actions">
            <button type="button" class="btn active" id="btn-case-a">套用本題 (a) 陸地</button>
            <button type="button" class="btn" id="btn-case-b">套用本題 (b) 海面</button>
          </div>
        </div>

        <div class="lab-results" aria-live="polite">
          <div class="lab-row"><span>理論重力 <i>g</i><sub>th</sub></span><strong id="out-gth">980,901.78 mGal</strong></div>
          <div class="lab-row"><span>自由空氣修正 FAC</span><strong id="out-fac">+150.57 mGal</strong></div>
          <div class="lab-row"><span>布蓋修正量（含符號）</span><strong id="out-bc">−54.62 mGal</strong></div>
          <div class="lab-row"><span>自由空氣異常 Δ<i>g</i><sub>FA</sub></span><strong id="out-fa">−33.83 mGal</strong></div>
          <div class="lab-row"><span>布蓋重力異常 Δ<i>g</i><sub>B</sub></span><strong id="out-ba">−88.45 mGal</strong></div>
        </div>
      </div>
    </div>
  </section>

  <!-- ============ 7. 原理補充庫 ============ -->
  <section class="section" id="knowledge">
    <p class="kicker">07 · Geophysical Field Manual</p>
    <h2>偵探手冊：背後必備的八個地球物理原理</h2>

    <div class="knowledge">
      <div class="kcard">
        <div class="dot"></div>
        <h3>1. 重力單位與基準面</h3>
        <p>1 Gal = 1 cm/s² = 10³ mGal = 10⁻² m/s²；地表平均重力約 9.8 m/s² = 980,000 mGal。大地水準面（Geoid）為平均海平面延伸的等重力位面，是資料約化的高度起算面。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>2. 地球重力場與緯度效應</h3>
        <p>地球自轉離心力向外推、橢球扁率讓極區更靠近地心，兩者疊加使兩極重力（~983.2 Gal）比赤道（~978.0 Gal）高出約 5,186 mGal，故理論重力為緯度函數。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>3. 野外觀測前處理</h3>
        <p>實際野外拿到的讀數在算異常前，還需做儀器漂移修正（Drift，補償彈簧蠕變）與固體潮汐修正（Tidal，扣除日月引潮力），才能獲得可靠的 g<sub>obs</sub>。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>4. 高程修正與板狀近似</h3>
        <p>自由空氣係數 0.3086 mGal/m 來自球體重力梯度；布蓋板狀公式 2πGρh 假設測站下方岩石水平無限延伸，故在陡峭山地必須再加永遠為正的地形修正（Terrain Correction）。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>5. 自由空氣 vs. 布蓋異常</h3>
        <p>自由空氣異常仍保留高程與地形質量效應，常反映區域地殼均衡狀態（大範圍多趨近 0）；布蓋異常則移除地表岩石效應，更適合解讀地下深處的密度異常。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>6. 海洋重力與水換岩修正</h3>
        <p>船測與衛星測高多直接看海洋自由空氣異常（海面 h ≈ 0）；若要繪製跨海陸連續的布蓋異常圖，必須以 2πG(ρ<sub>c</sub> − ρ<sub>w</sub>)d 將低密度海水替換成岩石。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>7. 地殼均衡與負異常解讀</h3>
        <p>高山底下通常有低密度地殼向下延伸的「山根」（艾里均衡），因此山區與山前盆地常見 −50 至 −150 mGal 的負布蓋異常；而大洋海盆因薄地殼與高密度地函靠近地表，布蓋異常多為強正值。</p>
      </div>
      <div class="kcard">
        <div class="dot"></div>
        <h3>8. 數值精度與探勘整合</h3>
        <p>探勘重力儀解析度可達 0.01 mGal，但 1 m 的高程誤差就會帶來 ~0.2 mGal（FAC − BC ≈ 0.1967 mGal/m）的誤差，因此高精度 RTK/GPS 定高與多物理方法（震測、磁力）聯合反演極為重要。</p>
      </div>
    </div>

    <div class="takeaway">
      <h3>偵探結案筆記 · 帶走三句話</h3>
      <ul>
        <li><strong>一個核心減法：</strong>重力異常 = 觀測值 − 理論值 + 自由空氣補回（高度）− 布蓋扣除（多餘岩板）。</li>
        <li><strong>一個精準對質：</strong>經度雖不進公式，卻能帶我們回到巴伐利亞摩拉斯盆地，印證 −88.45 mGal 負異常的地質合理性。</li>
        <li><strong>一個觀念反轉：</strong>(b) 題把站搬到海面，考的是「相對於標準地殼岩石的質量差異」——海水比岩石輕，海洋布蓋修正反而要補回 +33.55 mGal！</li>
      </ul>
    </div>

    <footer class="footer">
      <span>資料來源：<code>作業7.png</code>（Problem 8-2）· 同步文件：<code>作業7.md</code></span>
      <span>單檔零依賴 · GRS80 / ρ = 2.67 g/cm³ / ρ<sub>w</sub> = 1.03 g/cm³</span>
    </footer>
  </section>

</main>

<script>
(function () {
  const elMode = document.getElementById('in-mode');
  const elIgf = document.getElementById('in-igf');
  const elLat = document.getElementById('in-lat');
  const elH = document.getElementById('in-h');
  const elGobs = document.getElementById('in-gobs');
  const elRho = document.getElementById('in-rho');

  const outGth = document.getElementById('out-gth');
  const outFac = document.getElementById('out-fac');
  const outBc = document.getElementById('out-bc');
  const outFa = document.getElementById('out-fa');
  const outBa = document.getElementById('out-ba');

  const btnA = document.getElementById('btn-case-a');
  const btnB = document.getElementById('btn-case-b');

  function fmt(v, signed) {
    const s = Math.abs(v).toLocaleString('en-US', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    if (v < 0) return '−' + s + ' mGal';
    return (signed && v > 0 ? '+' : '') + s + ' mGal';
  }

  function calc() {
    const mode = elMode.value;
    const igf = elIgf.value;
    const lat = parseFloat(elLat.value) || 0;
    const h = parseFloat(elH.value) || 0;
    const gobs = parseFloat(elGobs.value) || 0;
    const rho = parseFloat(elRho.value) || 0;

    const phi = lat * Math.PI / 180;
    const s2 = Math.sin(phi) ** 2;
    let gth = 0;
    if (igf === 'grs80') {
      gth = 978032.67715 * (1 + 0.00193185265241 * s2) / Math.sqrt(1 - 0.00669437999013 * s2);
    } else if (igf === 'igf80') {
      gth = 978032.7 * (1 + 0.0053024 * s2 - 0.0000058 * (Math.sin(2 * phi) ** 2));
    } else if (igf === 'colab67') {
      gth = 978031.85 * (1 + 0.005278895 * s2 + 0.000023462 * (s2 ** 2));
    } else {
      gth = 978031.846 * (1 + 0.005278895 * s2 + 0.000023462 * (s2 ** 2));
    }

    const fac = mode === 'land' ? (igf === 'colab67' ? 0.308 : 0.3086) * h : 0;
    let bcEffect = 0;
    if (mode === 'land') {
      bcEffect = igf === 'colab67' ? -0.112 * h : -0.04193 * rho * h;
    } else if (mode === 'ocean') {
      bcEffect = igf === 'colab67' ? +0.0687 * h : +0.04193 * (2.67 - rho) * h;
    } else {
      bcEffect = -0.04193 * rho * h;
    }

    const fa = gobs - gth + fac;
    const ba = fa + bcEffect;

    outGth.textContent = fmt(gth, false);
    outFac.textContent = fmt(fac, true);
    outBc.textContent = fmt(bcEffect, true);
    outFa.textContent = fmt(fa, true);
    outBa.textContent = fmt(ba, true);
  }

  [elMode, elIgf, elLat, elH, elGobs, elRho].forEach((el) => {
    el.addEventListener('input', () => {
      btnA.classList.remove('active');
      btnB.classList.remove('active');
      calc();
    });
  });

  btnA.addEventListener('click', () => {
    elMode.value = 'land';
    elIgf.value = 'grs80';
    elLat.value = '48.1195';
    elH.value = '487.9';
    elGobs.value = '980717.39';
    elRho.value = '2.67';
    btnA.classList.add('active');
    btnB.classList.remove('active');
    calc();
  });

  btnB.addEventListener('click', () => {
    elMode.value = 'ocean';
    elIgf.value = 'grs80';
    elLat.value = '48.1195';
    elH.value = '487.9';
    elGobs.value = '980717.39';
    elRho.value = '1.03';
    btnB.classList.add('active');
    btnA.classList.remove('active');
    calc();
  });

  calc();
})();
</script>
</body>
</html>
