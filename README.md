<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Tuhin Dey — AI Automation Specialist</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet" />
<style>
  :root {
    --bg: #080808;
    --bg-2: #0e0e0e;
    --bg-card: rgba(255,255,255,0.03);
    --bg-card-hover: rgba(255,255,255,0.06);
    --border: rgba(255,255,255,0.07);
    --border-hover: rgba(255,255,255,0.14);
    --text: #f5f5f7;
    --text-muted: rgba(245,245,247,0.5);
    --text-subtle: rgba(245,245,247,0.3);
    --accent: #6e9eff;
    --accent-2: #a78bfa;
    --accent-3: #34d399;
    --glow: rgba(110,158,255,0.15);
    --radius: 16px;
    --radius-sm: 10px;
  }
  [data-theme="light"] {
    --bg: #f5f5f7;
    --bg-2: #ffffff;
    --bg-card: rgba(0,0,0,0.03);
    --bg-card-hover: rgba(0,0,0,0.06);
    --border: rgba(0,0,0,0.08);
    --border-hover: rgba(0,0,0,0.16);
    --text: #1d1d1f;
    --text-muted: rgba(29,29,31,0.55);
    --text-subtle: rgba(29,29,31,0.35);
    --glow: rgba(110,158,255,0.08);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.6;
    overflow-x: hidden;
    transition: background 0.4s ease, color 0.4s ease;
  }

  /* ─── NAV ─────────────────────────────────────── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 40px;
    height: 64px;
    background: rgba(8,8,8,0.7);
    backdrop-filter: blur(20px) saturate(180%);
    -webkit-backdrop-filter: blur(20px) saturate(180%);
    border-bottom: 1px solid var(--border);
    transition: background 0.4s;
  }
  [data-theme="light"] nav { background: rgba(245,245,247,0.7); }

  .nav-logo {
    font-family: 'Sora', sans-serif;
    font-weight: 600;
    font-size: 16px;
    letter-spacing: -0.3px;
    color: var(--text);
    text-decoration: none;
  }
  .nav-logo span { color: var(--accent); }

  .nav-links {
    display: flex; gap: 32px; list-style: none;
  }
  .nav-links a {
    font-size: 14px;
    font-weight: 400;
    color: var(--text-muted);
    text-decoration: none;
    transition: color 0.2s;
    letter-spacing: 0.1px;
  }
  .nav-links a:hover { color: var(--text); }

  .nav-right { display: flex; align-items: center; gap: 16px; }

  .theme-toggle {
    width: 36px; height: 36px;
    border-radius: 50%;
    border: 1px solid var(--border);
    background: var(--bg-card);
    color: var(--text-muted);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
    font-size: 15px;
  }
  .theme-toggle:hover { border-color: var(--border-hover); color: var(--text); }

  /* ─── BUTTONS ─────────────────────────────────── */
  .btn {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 12px 24px;
    border-radius: 980px;
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 500;
    text-decoration: none;
    cursor: pointer;
    transition: all 0.25s cubic-bezier(0.4,0,0.2,1);
    letter-spacing: -0.1px;
    border: none;
  }
  .btn-primary {
    background: var(--text);
    color: var(--bg);
  }
  .btn-primary:hover {
    background: var(--accent);
    color: #fff;
    transform: translateY(-1px);
    box-shadow: 0 8px 24px rgba(110,158,255,0.3);
  }
  .btn-secondary {
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border-hover);
  }
  .btn-secondary:hover {
    border-color: var(--accent);
    color: var(--accent);
    transform: translateY(-1px);
  }

  /* ─── SECTION COMMON ──────────────────────────── */
  section { padding: 120px 40px; }

  .container { max-width: 960px; margin: 0 auto; }

  .section-label {
    font-size: 11px;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--accent);
    margin-bottom: 16px;
  }

  .section-title {
    font-family: 'Sora', sans-serif;
    font-size: clamp(28px, 4vw, 40px);
    font-weight: 600;
    line-height: 1.2;
    letter-spacing: -0.8px;
    margin-bottom: 16px;
    color: var(--text);
  }

  .section-sub {
    font-size: 17px;
    color: var(--text-muted);
    line-height: 1.65;
    max-width: 560px;
  }

  /* ─── HERO ────────────────────────────────────── */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    text-align: center;
    padding: 0 24px;
    position: relative;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 80% 50% at 50% -10%, rgba(110,158,255,0.12) 0%, transparent 60%),
      radial-gradient(ellipse 50% 40% at 80% 80%, rgba(167,139,250,0.07) 0%, transparent 50%),
      radial-gradient(ellipse 40% 30% at 20% 70%, rgba(52,211,153,0.05) 0%, transparent 50%);
    pointer-events: none;
  }

  .hero-orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    pointer-events: none;
    animation: float 8s ease-in-out infinite;
  }
  .hero-orb-1 {
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(110,158,255,0.08) 0%, transparent 70%);
    top: 10%; left: 50%; transform: translateX(-50%);
  }
  .hero-orb-2 {
    width: 300px; height: 300px;
    background: radial-gradient(circle, rgba(167,139,250,0.06) 0%, transparent 70%);
    bottom: 20%; right: 10%;
    animation-delay: -3s;
  }

  @keyframes float {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(-20px); }
  }

  .hero-content { position: relative; z-index: 1; }

  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 6px 14px;
    border-radius: 980px;
    border: 1px solid var(--border-hover);
    background: var(--bg-card);
    font-size: 12px;
    font-weight: 500;
    color: var(--text-muted);
    letter-spacing: 0.5px;
    margin-bottom: 32px;
    backdrop-filter: blur(8px);
  }
  .hero-badge-dot {
    width: 6px; height: 6px;
    background: var(--accent-3);
    border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }

  .hero-name {
    font-family: 'Sora', sans-serif;
    font-size: clamp(52px, 9vw, 96px);
    font-weight: 700;
    letter-spacing: -3px;
    line-height: 1.0;
    margin-bottom: 12px;
    background: linear-gradient(135deg, var(--text) 0%, var(--text-muted) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-role {
    font-family: 'Sora', sans-serif;
    font-size: clamp(18px, 3vw, 28px);
    font-weight: 400;
    color: var(--accent);
    letter-spacing: -0.5px;
    margin-bottom: 20px;
  }

  .hero-tagline {
    font-size: clamp(15px, 2vw, 19px);
    color: var(--text-muted);
    line-height: 1.6;
    max-width: 480px;
    margin: 0 auto 40px;
    font-weight: 300;
  }

  .hero-cta {
    display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;
  }

  .hero-scroll {
    position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%);
    display: flex; flex-direction: column; align-items: center; gap: 8px;
    color: var(--text-subtle); font-size: 11px; letter-spacing: 1.5px;
    text-transform: uppercase; animation: bounce 2s ease-in-out infinite;
  }
  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(6px); }
  }
  .scroll-line {
    width: 1px; height: 32px;
    background: linear-gradient(to bottom, var(--text-subtle), transparent);
  }

  /* ─── ABOUT ───────────────────────────────────── */
  .about { background: var(--bg); }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }

  .about-focus-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 24px;
  }
  .about-focus-list li {
    display: flex; align-items: center; gap: 12px;
    font-size: 15px;
    color: var(--text-muted);
  }
  .about-focus-list li::before {
    content: '';
    width: 5px; height: 5px;
    border-radius: 50%;
    background: var(--accent);
    flex-shrink: 0;
  }

  .about-stat-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 16px;
  }
  .about-stat {
    padding: 24px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
  }
  .about-stat-num {
    font-family: 'Sora', sans-serif;
    font-size: 36px;
    font-weight: 700;
    letter-spacing: -1.5px;
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1.1;
  }
  .about-stat-label {
    font-size: 13px;
    color: var(--text-muted);
    margin-top: 6px;
  }

  /* ─── SKILLS ──────────────────────────────────── */
  .skills { background: var(--bg-2); }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 16px;
    margin-top: 48px;
  }

  .skill-card {
    padding: 28px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
    transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
    position: relative;
    overflow: hidden;
  }
  .skill-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--accent), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .skill-card:hover {
    border-color: var(--border-hover);
    background: var(--bg-card-hover);
    transform: translateY(-3px);
  }
  .skill-card:hover::before { opacity: 1; }

  .skill-icon {
    width: 40px; height: 40px;
    border-radius: 10px;
    background: linear-gradient(135deg, rgba(110,158,255,0.15), rgba(167,139,250,0.1));
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
    margin-bottom: 16px;
  }
  .skill-name {
    font-family: 'Sora', sans-serif;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: -0.3px;
    margin-bottom: 6px;
  }
  .skill-desc { font-size: 13px; color: var(--text-muted); line-height: 1.5; }

  .skills-note {
    text-align: center;
    margin-top: 32px;
    font-size: 14px;
    color: var(--text-subtle);
    font-style: italic;
  }

  /* ─── SERVICES ────────────────────────────────── */
  .services { background: var(--bg); }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
    margin-top: 48px;
  }

  .service-card {
    padding: 32px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
    transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
    cursor: default;
    position: relative;
    overflow: hidden;
  }
  .service-card::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at 50% 0%, rgba(110,158,255,0.06) 0%, transparent 60%);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .service-card:hover {
    border-color: rgba(110,158,255,0.3);
    transform: translateY(-4px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.4);
  }
  .service-card:hover::after { opacity: 1; }

  .service-num {
    font-family: 'Sora', sans-serif;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 2px;
    color: var(--accent);
    margin-bottom: 16px;
    opacity: 0.7;
  }
  .service-title {
    font-family: 'Sora', sans-serif;
    font-size: 17px;
    font-weight: 600;
    letter-spacing: -0.4px;
    margin-bottom: 10px;
    line-height: 1.3;
  }
  .service-desc {
    font-size: 14px;
    color: var(--text-muted);
    line-height: 1.6;
    margin-bottom: 16px;
  }
  .service-tags {
    display: flex; flex-wrap: wrap; gap: 6px;
  }
  .service-tag {
    font-size: 11px;
    font-weight: 500;
    padding: 4px 10px;
    border-radius: 980px;
    background: rgba(110,158,255,0.1);
    color: var(--accent);
    letter-spacing: 0.3px;
  }

  /* ─── PROJECTS ────────────────────────────────── */
  .projects { background: var(--bg-2); }

  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
    margin-top: 48px;
  }

  .project-card {
    padding: 32px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
    transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
    display: flex; flex-direction: column; gap: 12px;
  }
  .project-card:hover {
    border-color: var(--border-hover);
    background: var(--bg-card-hover);
    transform: translateY(-3px);
    box-shadow: 0 16px 40px rgba(0,0,0,0.3);
  }

  .project-label {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--text-subtle);
  }
  .project-title {
    font-family: 'Sora', sans-serif;
    font-size: 18px;
    font-weight: 600;
    letter-spacing: -0.4px;
    line-height: 1.3;
  }
  .project-desc {
    font-size: 14px;
    color: var(--text-muted);
    line-height: 1.6;
    flex: 1;
  }
  .project-impact {
    display: inline-flex; align-items: center; gap: 6px;
    font-size: 13px;
    font-weight: 500;
    color: var(--accent-3);
    padding: 6px 12px;
    border-radius: var(--radius-sm);
    background: rgba(52,211,153,0.08);
    border: 1px solid rgba(52,211,153,0.15);
    align-self: flex-start;
  }
  .project-impact::before { content: '↑'; font-size: 11px; }

  /* ─── PROCESS ─────────────────────────────────── */
  .process { background: var(--bg); }

  .process-steps {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    margin-top: 56px;
    position: relative;
  }
  .process-steps::before {
    content: '';
    position: absolute;
    top: 28px; left: 12.5%; right: 12.5%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border-hover), var(--accent), var(--border-hover), transparent);
  }

  .process-step {
    display: flex; flex-direction: column; align-items: center;
    text-align: center;
    padding: 0 16px;
    position: relative;
  }
  .process-num {
    width: 56px; height: 56px;
    border-radius: 50%;
    border: 1px solid var(--border-hover);
    background: var(--bg-2);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: var(--accent);
    margin-bottom: 20px;
    position: relative; z-index: 1;
    transition: all 0.3s;
  }
  .process-step:hover .process-num {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent);
    box-shadow: 0 0 24px rgba(110,158,255,0.4);
  }
  .process-step-title {
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    letter-spacing: -0.2px;
    margin-bottom: 6px;
  }
  .process-step-desc {
    font-size: 12px;
    color: var(--text-muted);
    line-height: 1.5;
  }

  /* ─── CONTACT ─────────────────────────────────── */
  .contact { background: var(--bg-2); }

  .contact-inner {
    display: grid;
    grid-template-columns: 1fr 1.4fr;
    gap: 80px;
    align-items: start;
  }

  .contact-info { display: flex; flex-direction: column; gap: 8px; }

  .contact-detail {
    display: flex; align-items: center; gap: 12px;
    padding: 16px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border);
    background: var(--bg-card);
    text-decoration: none;
    color: var(--text);
    font-size: 14px;
    transition: all 0.2s;
    margin-top: 8px;
  }
  .contact-detail:hover {
    border-color: var(--border-hover);
    background: var(--bg-card-hover);
    color: var(--accent);
  }
  .contact-detail-icon {
    width: 32px; height: 32px;
    border-radius: 8px;
    background: rgba(110,158,255,0.1);
    display: flex; align-items: center; justify-content: center;
    font-size: 14px;
    flex-shrink: 0;
  }
  .contact-detail-text { font-size: 13px; color: var(--text-muted); margin-top: 2px; }

  /* Form */
  .contact-form {
    display: flex; flex-direction: column; gap: 14px;
  }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-label {
    font-size: 12px;
    font-weight: 500;
    color: var(--text-muted);
    letter-spacing: 0.5px;
  }
  .form-input, .form-textarea {
    width: 100%;
    padding: 12px 16px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border);
    background: var(--bg-card);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    outline: none;
    transition: all 0.2s;
    resize: none;
  }
  .form-input::placeholder, .form-textarea::placeholder { color: var(--text-subtle); }
  .form-input:focus, .form-textarea:focus {
    border-color: var(--accent);
    background: var(--bg-card-hover);
    box-shadow: 0 0 0 3px rgba(110,158,255,0.1);
  }
  .form-textarea { height: 120px; }

  .form-submit {
    width: 100%;
    padding: 14px;
    border-radius: var(--radius-sm);
    border: none;
    background: var(--text);
    color: var(--bg);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.25s;
    letter-spacing: -0.2px;
  }
  .form-submit:hover {
    background: var(--accent);
    color: #fff;
    box-shadow: 0 8px 24px rgba(110,158,255,0.3);
    transform: translateY(-1px);
  }
  .form-submit:active { transform: translateY(0); }

  .form-success {
    display: none;
    padding: 16px;
    border-radius: var(--radius-sm);
    border: 1px solid rgba(52,211,153,0.3);
    background: rgba(52,211,153,0.08);
    color: var(--accent-3);
    font-size: 14px;
    font-weight: 500;
    text-align: center;
    animation: fadeIn 0.4s ease;
  }
  .form-success.show { display: block; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ─── FOOTER ──────────────────────────────────── */
  footer {
    padding: 40px;
    border-top: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
  }
  .footer-name {
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: var(--text);
  }
  .footer-copy { font-size: 12px; color: var(--text-subtle); }

  /* ─── REVEAL ANIMATION ────────────────────────── */
  .reveal {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s cubic-bezier(0.4,0,0.2,1), transform 0.7s cubic-bezier(0.4,0,0.2,1);
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }

  /* ─── DIVIDER ─────────────────────────────────── */
  .divider {
    width: 40px; height: 1px;
    background: linear-gradient(90deg, var(--accent), transparent);
    margin-bottom: 24px;
  }

  /* ─── RESPONSIVE ──────────────────────────────── */
  @media (max-width: 768px) {
    section { padding: 80px 24px; }
    nav { padding: 0 24px; }
    .nav-links { display: none; }
    .about-grid { grid-template-columns: 1fr; gap: 40px; }
    .contact-inner { grid-template-colu<!DOCTYPE html>
<html lang="en" data-theme="dark">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Tuhin Dey — AI Automation Specialist</title>
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@300;400;500;600;700&family=DM+Sans:ital,wght@0,300;0,400;0,500;1,300&display=swap" rel="stylesheet" />
<style>
  :root {
    --bg: #080808;
    --bg-2: #0e0e0e;
    --bg-card: rgba(255,255,255,0.03);
    --bg-card-hover: rgba(255,255,255,0.06);
    --border: rgba(255,255,255,0.07);
    --border-hover: rgba(255,255,255,0.14);
    --text: #f5f5f7;
    --text-muted: rgba(245,245,247,0.5);
    --text-subtle: rgba(245,245,247,0.3);
    --accent: #6e9eff;
    --accent-2: #a78bfa;
    --accent-3: #34d399;
    --glow: rgba(110,158,255,0.15);
    --radius: 16px;
    --radius-sm: 10px;
  }
  [data-theme="light"] {
    --bg: #f5f5f7;
    --bg-2: #ffffff;
    --bg-card: rgba(0,0,0,0.03);
    --bg-card-hover: rgba(0,0,0,0.06);
    --border: rgba(0,0,0,0.08);
    --border-hover: rgba(0,0,0,0.16);
    --text: #1d1d1f;
    --text-muted: rgba(29,29,31,0.55);
    --text-subtle: rgba(29,29,31,0.35);
    --glow: rgba(110,158,255,0.08);
  }

  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

  html { scroll-behavior: smooth; }

  body {
    font-family: 'DM Sans', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.6;
    overflow-x: hidden;
    transition: background 0.4s ease, color 0.4s ease;
  }

  /* ─── NAV ─────────────────────────────────────── */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 40px;
    height: 64px;
    background: rgba(8,8,8,0.7);
    backdrop-filter: blur(20px) saturate(180%);
    -webkit-backdrop-filter: blur(20px) saturate(180%);
    border-bottom: 1px solid var(--border);
    transition: background 0.4s;
  }
  [data-theme="light"] nav { background: rgba(245,245,247,0.7); }

  .nav-logo {
    font-family: 'Sora', sans-serif;
    font-weight: 600;
    font-size: 16px;
    letter-spacing: -0.3px;
    color: var(--text);
    text-decoration: none;
  }
  .nav-logo span { color: var(--accent); }

  .nav-links {
    display: flex; gap: 32px; list-style: none;
  }
  .nav-links a {
    font-size: 14px;
    font-weight: 400;
    color: var(--text-muted);
    text-decoration: none;
    transition: color 0.2s;
    letter-spacing: 0.1px;
  }
  .nav-links a:hover { color: var(--text); }

  .nav-right { display: flex; align-items: center; gap: 16px; }

  .theme-toggle {
    width: 36px; height: 36px;
    border-radius: 50%;
    border: 1px solid var(--border);
    background: var(--bg-card);
    color: var(--text-muted);
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
    font-size: 15px;
  }
  .theme-toggle:hover { border-color: var(--border-hover); color: var(--text); }

  /* ─── BUTTONS ─────────────────────────────────── */
  .btn {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 12px 24px;
    border-radius: 980px;
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 500;
    text-decoration: none;
    cursor: pointer;
    transition: all 0.25s cubic-bezier(0.4,0,0.2,1);
    letter-spacing: -0.1px;
    border: none;
  }
  .btn-primary {
    background: var(--text);
    color: var(--bg);
  }
  .btn-primary:hover {
    background: var(--accent);
    color: #fff;
    transform: translateY(-1px);
    box-shadow: 0 8px 24px rgba(110,158,255,0.3);
  }
  .btn-secondary {
    background: transparent;
    color: var(--text);
    border: 1px solid var(--border-hover);
  }
  .btn-secondary:hover {
    border-color: var(--accent);
    color: var(--accent);
    transform: translateY(-1px);
  }

  /* ─── SECTION COMMON ──────────────────────────── */
  section { padding: 120px 40px; }

  .container { max-width: 960px; margin: 0 auto; }

  .section-label {
    font-size: 11px;
    font-weight: 500;
    text-transform: uppercase;
    letter-spacing: 2px;
    color: var(--accent);
    margin-bottom: 16px;
  }

  .section-title {
    font-family: 'Sora', sans-serif;
    font-size: clamp(28px, 4vw, 40px);
    font-weight: 600;
    line-height: 1.2;
    letter-spacing: -0.8px;
    margin-bottom: 16px;
    color: var(--text);
  }

  .section-sub {
    font-size: 17px;
    color: var(--text-muted);
    line-height: 1.65;
    max-width: 560px;
  }

  /* ─── HERO ────────────────────────────────────── */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center; justify-content: center;
    text-align: center;
    padding: 0 24px;
    position: relative;
    overflow: hidden;
  }

  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 80% 50% at 50% -10%, rgba(110,158,255,0.12) 0%, transparent 60%),
      radial-gradient(ellipse 50% 40% at 80% 80%, rgba(167,139,250,0.07) 0%, transparent 50%),
      radial-gradient(ellipse 40% 30% at 20% 70%, rgba(52,211,153,0.05) 0%, transparent 50%);
    pointer-events: none;
  }

  .hero-orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    pointer-events: none;
    animation: float 8s ease-in-out infinite;
  }
  .hero-orb-1 {
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(110,158,255,0.08) 0%, transparent 70%);
    top: 10%; left: 50%; transform: translateX(-50%);
  }
  .hero-orb-2 {
    width: 300px; height: 300px;
    background: radial-gradient(circle, rgba(167,139,250,0.06) 0%, transparent 70%);
    bottom: 20%; right: 10%;
    animation-delay: -3s;
  }

  @keyframes float {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(-20px); }
  }

  .hero-content { position: relative; z-index: 1; }

  .hero-badge {
    display: inline-flex; align-items: center; gap: 8px;
    padding: 6px 14px;
    border-radius: 980px;
    border: 1px solid var(--border-hover);
    background: var(--bg-card);
    font-size: 12px;
    font-weight: 500;
    color: var(--text-muted);
    letter-spacing: 0.5px;
    margin-bottom: 32px;
    backdrop-filter: blur(8px);
  }
  .hero-badge-dot {
    width: 6px; height: 6px;
    background: var(--accent-3);
    border-radius: 50%;
    animation: pulse 2s ease-in-out infinite;
  }
  @keyframes pulse {
    0%, 100% { opacity: 1; transform: scale(1); }
    50% { opacity: 0.5; transform: scale(0.8); }
  }

  .hero-name {
    font-family: 'Sora', sans-serif;
    font-size: clamp(52px, 9vw, 96px);
    font-weight: 700;
    letter-spacing: -3px;
    line-height: 1.0;
    margin-bottom: 12px;
    background: linear-gradient(135deg, var(--text) 0%, var(--text-muted) 100%);
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }

  .hero-role {
    font-family: 'Sora', sans-serif;
    font-size: clamp(18px, 3vw, 28px);
    font-weight: 400;
    color: var(--accent);
    letter-spacing: -0.5px;
    margin-bottom: 20px;
  }

  .hero-tagline {
    font-size: clamp(15px, 2vw, 19px);
    color: var(--text-muted);
    line-height: 1.6;
    max-width: 480px;
    margin: 0 auto 40px;
    font-weight: 300;
  }

  .hero-cta {
    display: flex; gap: 12px; justify-content: center; flex-wrap: wrap;
  }

  .hero-scroll {
    position: absolute; bottom: 40px; left: 50%; transform: translateX(-50%);
    display: flex; flex-direction: column; align-items: center; gap: 8px;
    color: var(--text-subtle); font-size: 11px; letter-spacing: 1.5px;
    text-transform: uppercase; animation: bounce 2s ease-in-out infinite;
  }
  @keyframes bounce {
    0%, 100% { transform: translateX(-50%) translateY(0); }
    50% { transform: translateX(-50%) translateY(6px); }
  }
  .scroll-line {
    width: 1px; height: 32px;
    background: linear-gradient(to bottom, var(--text-subtle), transparent);
  }

  /* ─── ABOUT ───────────────────────────────────── */
  .about { background: var(--bg); }

  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 80px;
    align-items: center;
  }

  .about-focus-list {
    list-style: none;
    display: flex;
    flex-direction: column;
    gap: 12px;
    margin-top: 24px;
  }
  .about-focus-list li {
    display: flex; align-items: center; gap: 12px;
    font-size: 15px;
    color: var(--text-muted);
  }
  .about-focus-list li::before {
    content: '';
    width: 5px; height: 5px;
    border-radius: 50%;
    background: var(--accent);
    flex-shrink: 0;
  }

  .about-stat-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 16px;
  }
  .about-stat {
    padding: 24px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
  }
  .about-stat-num {
    font-family: 'Sora', sans-serif;
    font-size: 36px;
    font-weight: 700;
    letter-spacing: -1.5px;
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
    line-height: 1.1;
  }
  .about-stat-label {
    font-size: 13px;
    color: var(--text-muted);
    margin-top: 6px;
  }

  /* ─── SKILLS ──────────────────────────────────── */
  .skills { background: var(--bg-2); }

  .skills-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(260px, 1fr));
    gap: 16px;
    margin-top: 48px;
  }

  .skill-card {
    padding: 28px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
    transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
    position: relative;
    overflow: hidden;
  }
  .skill-card::before {
    content: '';
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--accent), transparent);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .skill-card:hover {
    border-color: var(--border-hover);
    background: var(--bg-card-hover);
    transform: translateY(-3px);
  }
  .skill-card:hover::before { opacity: 1; }

  .skill-icon {
    width: 40px; height: 40px;
    border-radius: 10px;
    background: linear-gradient(135deg, rgba(110,158,255,0.15), rgba(167,139,250,0.1));
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
    margin-bottom: 16px;
  }
  .skill-name {
    font-family: 'Sora', sans-serif;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: -0.3px;
    margin-bottom: 6px;
  }
  .skill-desc { font-size: 13px; color: var(--text-muted); line-height: 1.5; }

  .skills-note {
    text-align: center;
    margin-top: 32px;
    font-size: 14px;
    color: var(--text-subtle);
    font-style: italic;
  }

  /* ─── SERVICES ────────────────────────────────── */
  .services { background: var(--bg); }

  .services-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
    margin-top: 48px;
  }

  .service-card {
    padding: 32px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
    transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
    cursor: default;
    position: relative;
    overflow: hidden;
  }
  .service-card::after {
    content: '';
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at 50% 0%, rgba(110,158,255,0.06) 0%, transparent 60%);
    opacity: 0;
    transition: opacity 0.3s;
  }
  .service-card:hover {
    border-color: rgba(110,158,255,0.3);
    transform: translateY(-4px);
    box-shadow: 0 20px 40px rgba(0,0,0,0.4);
  }
  .service-card:hover::after { opacity: 1; }

  .service-num {
    font-family: 'Sora', sans-serif;
    font-size: 11px;
    font-weight: 600;
    letter-spacing: 2px;
    color: var(--accent);
    margin-bottom: 16px;
    opacity: 0.7;
  }
  .service-title {
    font-family: 'Sora', sans-serif;
    font-size: 17px;
    font-weight: 600;
    letter-spacing: -0.4px;
    margin-bottom: 10px;
    line-height: 1.3;
  }
  .service-desc {
    font-size: 14px;
    color: var(--text-muted);
    line-height: 1.6;
    margin-bottom: 16px;
  }
  .service-tags {
    display: flex; flex-wrap: wrap; gap: 6px;
  }
  .service-tag {
    font-size: 11px;
    font-weight: 500;
    padding: 4px 10px;
    border-radius: 980px;
    background: rgba(110,158,255,0.1);
    color: var(--accent);
    letter-spacing: 0.3px;
  }

  /* ─── PROJECTS ────────────────────────────────── */
  .projects { background: var(--bg-2); }

  .projects-grid {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: 20px;
    margin-top: 48px;
  }

  .project-card {
    padding: 32px;
    border-radius: var(--radius);
    border: 1px solid var(--border);
    background: var(--bg-card);
    transition: all 0.3s cubic-bezier(0.4,0,0.2,1);
    display: flex; flex-direction: column; gap: 12px;
  }
  .project-card:hover {
    border-color: var(--border-hover);
    background: var(--bg-card-hover);
    transform: translateY(-3px);
    box-shadow: 0 16px 40px rgba(0,0,0,0.3);
  }

  .project-label {
    font-size: 11px;
    font-weight: 500;
    letter-spacing: 1.5px;
    text-transform: uppercase;
    color: var(--text-subtle);
  }
  .project-title {
    font-family: 'Sora', sans-serif;
    font-size: 18px;
    font-weight: 600;
    letter-spacing: -0.4px;
    line-height: 1.3;
  }
  .project-desc {
    font-size: 14px;
    color: var(--text-muted);
    line-height: 1.6;
    flex: 1;
  }
  .project-impact {
    display: inline-flex; align-items: center; gap: 6px;
    font-size: 13px;
    font-weight: 500;
    color: var(--accent-3);
    padding: 6px 12px;
    border-radius: var(--radius-sm);
    background: rgba(52,211,153,0.08);
    border: 1px solid rgba(52,211,153,0.15);
    align-self: flex-start;
  }
  .project-impact::before { content: '↑'; font-size: 11px; }

  /* ─── PROCESS ─────────────────────────────────── */
  .process { background: var(--bg); }

  .process-steps {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 0;
    margin-top: 56px;
    position: relative;
  }
  .process-steps::before {
    content: '';
    position: absolute;
    top: 28px; left: 12.5%; right: 12.5%;
    height: 1px;
    background: linear-gradient(90deg, transparent, var(--border-hover), var(--accent), var(--border-hover), transparent);
  }

  .process-step {
    display: flex; flex-direction: column; align-items: center;
    text-align: center;
    padding: 0 16px;
    position: relative;
  }
  .process-num {
    width: 56px; height: 56px;
    border-radius: 50%;
    border: 1px solid var(--border-hover);
    background: var(--bg-2);
    display: flex; align-items: center; justify-content: center;
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: var(--accent);
    margin-bottom: 20px;
    position: relative; z-index: 1;
    transition: all 0.3s;
  }
  .process-step:hover .process-num {
    background: var(--accent);
    color: #fff;
    border-color: var(--accent);
    box-shadow: 0 0 24px rgba(110,158,255,0.4);
  }
  .process-step-title {
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    letter-spacing: -0.2px;
    margin-bottom: 6px;
  }
  .process-step-desc {
    font-size: 12px;
    color: var(--text-muted);
    line-height: 1.5;
  }

  /* ─── CONTACT ─────────────────────────────────── */
  .contact { background: var(--bg-2); }

  .contact-inner {
    display: grid;
    grid-template-columns: 1fr 1.4fr;
    gap: 80px;
    align-items: start;
  }

  .contact-info { display: flex; flex-direction: column; gap: 8px; }

  .contact-detail {
    display: flex; align-items: center; gap: 12px;
    padding: 16px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border);
    background: var(--bg-card);
    text-decoration: none;
    color: var(--text);
    font-size: 14px;
    transition: all 0.2s;
    margin-top: 8px;
  }
  .contact-detail:hover {
    border-color: var(--border-hover);
    background: var(--bg-card-hover);
    color: var(--accent);
  }
  .contact-detail-icon {
    width: 32px; height: 32px;
    border-radius: 8px;
    background: rgba(110,158,255,0.1);
    display: flex; align-items: center; justify-content: center;
    font-size: 14px;
    flex-shrink: 0;
  }
  .contact-detail-text { font-size: 13px; color: var(--text-muted); margin-top: 2px; }

  /* Form */
  .contact-form {
    display: flex; flex-direction: column; gap: 14px;
  }
  .form-group { display: flex; flex-direction: column; gap: 6px; }
  .form-label {
    font-size: 12px;
    font-weight: 500;
    color: var(--text-muted);
    letter-spacing: 0.5px;
  }
  .form-input, .form-textarea {
    width: 100%;
    padding: 12px 16px;
    border-radius: var(--radius-sm);
    border: 1px solid var(--border);
    background: var(--bg-card);
    color: var(--text);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    outline: none;
    transition: all 0.2s;
    resize: none;
  }
  .form-input::placeholder, .form-textarea::placeholder { color: var(--text-subtle); }
  .form-input:focus, .form-textarea:focus {
    border-color: var(--accent);
    background: var(--bg-card-hover);
    box-shadow: 0 0 0 3px rgba(110,158,255,0.1);
  }
  .form-textarea { height: 120px; }

  .form-submit {
    width: 100%;
    padding: 14px;
    border-radius: var(--radius-sm);
    border: none;
    background: var(--text);
    color: var(--bg);
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 500;
    cursor: pointer;
    transition: all 0.25s;
    letter-spacing: -0.2px;
  }
  .form-submit:hover {
    background: var(--accent);
    color: #fff;
    box-shadow: 0 8px 24px rgba(110,158,255,0.3);
    transform: translateY(-1px);
  }
  .form-submit:active { transform: translateY(0); }

  .form-success {
    display: none;
    padding: 16px;
    border-radius: var(--radius-sm);
    border: 1px solid rgba(52,211,153,0.3);
    background: rgba(52,211,153,0.08);
    color: var(--accent-3);
    font-size: 14px;
    font-weight: 500;
    text-align: center;
    animation: fadeIn 0.4s ease;
  }
  .form-success.show { display: block; }
  @keyframes fadeIn {
    from { opacity: 0; transform: translateY(6px); }
    to { opacity: 1; transform: translateY(0); }
  }

  /* ─── FOOTER ──────────────────────────────────── */
  footer {
    padding: 40px;
    border-top: 1px solid var(--border);
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    flex-wrap: wrap;
  }
  .footer-name {
    font-family: 'Sora', sans-serif;
    font-size: 14px;
    font-weight: 600;
    color: var(--text);
  }
  .footer-copy { font-size: 12px; color: var(--text-subtle); }

  /* ─── REVEAL ANIMATION ────────────────────────── */
  .reveal {
    opacity: 0;
    transform: translateY(24px);
    transition: opacity 0.7s cubic-bezier(0.4,0,0.2,1), transform 0.7s cubic-bezier(0.4,0,0.2,1);
  }
  .reveal.visible {
    opacity: 1;
    transform: translateY(0);
  }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }
  .reveal-delay-4 { transition-delay: 0.4s; }

  /* ─── DIVIDER ─────────────────────────────────── */
  .divider {
    width: 40px; height: 1px;
    background: linear-gradient(90deg, var(--accent), transparent);
    margin-bottom: 24px;
  }

  /* ─── RESPONSIVE ──────────────────────────────── */
  @media (max-width: 768px) {
    section { padding: 80px 24px; }
    nav { padding: 0 24px; }
    .nav-links { display: none; }
    .about-grid { grid-template-columns: 1fr; gap: 40px; }
    .contact-inner { grid-template-colu
