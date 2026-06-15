<!DOCTYPE html>
<html lang="nl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>JB-Karting — Alles over owner karting</title>
<meta name="description" content="De complete Nederlandse kennisbank voor owner karting. Van overstap uit huurkarts tot technische afstellingen, licenties en 80+ circuits.">
<style>
  :root {
    --red: #E8132A;
    --red-dark: #b50f20;
    --red-glow: rgba(232,19,42,0.15);
    --black: #0a0a0a;
    --dark: #111111;
    --dark2: #1a1a1a;
    --dark3: #242424;
    --dark4: #2e2e2e;
    --gray: #888888;
    --gray-light: #b0b0b0;
    --white: #f4f4f4;
    --white-pure: #ffffff;
    --font-display: 'Barlow Condensed', 'Arial Narrow', Arial, sans-serif;
    --font-body: 'Inter', 'Helvetica Neue', Helvetica, Arial, sans-serif;
  }
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; font-size: 16px; }
  body { background: var(--black); color: var(--white); font-family: var(--font-body); line-height: 1.6; overflow-x: hidden; }

  /* FONTS */
  @import url('https://fonts.googleapis.com/css2?family=Barlow+Condensed:wght@400;500;600;700;800;900&family=Inter:wght@300;400;500;600&display=swap');

  /* SCROLLBAR */
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: var(--dark); }
  ::-webkit-scrollbar-thumb { background: var(--red); border-radius: 2px; }

  /* ===== NAV ===== */
  nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
    background: rgba(10,10,10,0.95);
    border-bottom: 1px solid rgba(232,19,42,0.3);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
  }
  .nav-inner {
    max-width: 1280px; margin: 0 auto;
    display: flex; align-items: center; justify-content: space-between;
    padding: 0 2rem; height: 60px;
  }
  .nav-logo {
    font-family: var(--font-display); font-size: 1.5rem; font-weight: 900;
    color: var(--white-pure); text-decoration: none; letter-spacing: 0.05em;
  }
  .nav-logo span { color: var(--red); }
  .nav-links { display: flex; gap: 0; list-style: none; }
  .nav-links a {
    display: block; padding: 0.4rem 0.9rem; font-size: 0.78rem; font-weight: 500;
    color: var(--gray-light); text-decoration: none; text-transform: uppercase; letter-spacing: 0.08em;
    transition: color 0.2s;
  }
  .nav-links a:hover { color: var(--red); }
  .nav-cta {
    background: var(--red); color: var(--white-pure) !important;
    padding: 0.4rem 1rem !important; border-radius: 3px;
  }
  .nav-cta:hover { background: var(--red-dark); color: var(--white-pure) !important; }
  .nav-burger { display: none; flex-direction: column; gap: 5px; cursor: pointer; padding: 4px; }
  .nav-burger span { width: 22px; height: 2px; background: var(--white); display: block; transition: 0.3s; }

  /* ===== HERO ===== */
  .hero {
    min-height: 100vh;
    display: flex; align-items: center;
    position: relative; overflow: hidden;
    padding: 80px 2rem 4rem;
    background: var(--black);
  }
  .hero-bg {
    position: absolute; inset: 0;
    background:
      radial-gradient(ellipse 60% 50% at 70% 50%, rgba(232,19,42,0.08) 0%, transparent 70%),
      radial-gradient(ellipse 40% 60% at 20% 80%, rgba(232,19,42,0.05) 0%, transparent 60%);
  }
  .hero-lines {
    position: absolute; inset: 0; pointer-events: none;
  }
  .hero-lines svg { width: 100%; height: 100%; }
  .hero-content {
    max-width: 1280px; margin: 0 auto; position: relative; z-index: 2;
    display: grid; grid-template-columns: 1fr 420px; gap: 5rem; align-items: center;
    width: 100%;
  }
  .hero-eyebrow {
    display: inline-flex; align-items: center; gap: 8px;
    font-size: 0.7rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.15em;
    color: var(--red); margin-bottom: 1.5rem;
  }
  .hero-eyebrow::before { content: ''; width: 24px; height: 2px; background: var(--red); }
  .hero-title {
    font-family: var(--font-display); font-size: clamp(3.5rem, 8vw, 7rem); font-weight: 900;
    line-height: 0.9; text-transform: uppercase; letter-spacing: -0.01em;
    color: var(--white-pure); margin-bottom: 1.5rem;
  }
  .hero-title .accent { color: var(--red); }
  .hero-title .outline {
    -webkit-text-stroke: 1.5px var(--white-pure);
    color: transparent;
  }
  .hero-sub {
    font-size: 1rem; color: var(--gray-light); line-height: 1.7; margin-bottom: 2.5rem;
    max-width: 500px;
  }
  .hero-actions { display: flex; gap: 1rem; flex-wrap: wrap; }
  .btn-primary {
    display: inline-flex; align-items: center; gap: 8px;
    background: var(--red); color: var(--white-pure);
    padding: 0.85rem 2rem; border-radius: 3px; font-size: 0.85rem; font-weight: 600;
    text-decoration: none; text-transform: uppercase; letter-spacing: 0.08em;
    transition: background 0.2s, transform 0.15s;
  }
  .btn-primary:hover { background: var(--red-dark); transform: translateY(-1px); }
  .btn-outline {
    display: inline-flex; align-items: center; gap: 8px;
    border: 1px solid rgba(255,255,255,0.25); color: var(--white);
    padding: 0.85rem 2rem; border-radius: 3px; font-size: 0.85rem; font-weight: 500;
    text-decoration: none; text-transform: uppercase; letter-spacing: 0.08em;
    transition: border-color 0.2s, color 0.2s;
  }
  .btn-outline:hover { border-color: var(--red); color: var(--red); }
  .hero-stats {
    display: grid; grid-template-columns: 1fr 1fr; gap: 1px;
    border: 1px solid rgba(255,255,255,0.08); border-radius: 6px; overflow: hidden;
    background: rgba(255,255,255,0.04);
  }
  .hero-stat {
    padding: 1.75rem; background: var(--dark);
    border-right: 1px solid rgba(255,255,255,0.06);
    border-bottom: 1px solid rgba(255,255,255,0.06);
  }
  .hero-stat:nth-child(even) { border-right: none; }
  .hero-stat:nth-last-child(-n+2) { border-bottom: none; }
  .stat-num {
    font-family: var(--font-display); font-size: 3rem; font-weight: 900;
    color: var(--white-pure); line-height: 1; display: block;
  }
  .stat-num span { color: var(--red); }
  .stat-label { font-size: 0.72rem; color: var(--gray); text-transform: uppercase; letter-spacing: 0.12em; margin-top: 4px; display: block; }

  /* ===== SECTION DEFAULTS ===== */
  section { padding: 6rem 2rem; }
  .container { max-width: 1280px; margin: 0 auto; }
  .section-label {
    display: inline-flex; align-items: center; gap: 8px;
    font-size: 0.68rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.18em;
    color: var(--red); margin-bottom: 1rem;
  }
  .section-label::before { content: ''; width: 20px; height: 2px; background: var(--red); }
  .section-title {
    font-family: var(--font-display); font-size: clamp(2rem, 4vw, 3rem); font-weight: 800;
    text-transform: uppercase; line-height: 1; color: var(--white-pure); margin-bottom: 1rem;
  }
  .section-sub { color: var(--gray-light); font-size: 1rem; max-width: 560px; line-height: 1.7; margin-bottom: 3rem; }
  .divider { width: 100%; height: 1px; background: rgba(255,255,255,0.06); margin: 0; }

  /* ===== QUICK NAV CARDS ===== */
  .quicknav { background: var(--dark); }
  .quicknav-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 1px;
    border: 1px solid rgba(255,255,255,0.06);
    border-radius: 6px;
    overflow: hidden;
    background: rgba(255,255,255,0.04);
  }
  .qn-card {
    background: var(--dark2); padding: 1.75rem 1.5rem;
    text-decoration: none; display: block;
    border-right: 1px solid rgba(255,255,255,0.05);
    transition: background 0.2s;
    position: relative; overflow: hidden;
  }
  .qn-card::after {
    content: ''; position: absolute; bottom: 0; left: 0; right: 0;
    height: 2px; background: var(--red);
    transform: scaleX(0); transform-origin: left;
    transition: transform 0.3s ease;
  }
  .qn-card:hover { background: var(--dark3); }
  .qn-card:hover::after { transform: scaleX(1); }
  .qn-icon {
    width: 36px; height: 36px; border-radius: 6px;
    background: rgba(232,19,42,0.12);
    display: flex; align-items: center; justify-content: center;
    margin-bottom: 1rem;
  }
  .qn-icon svg { width: 18px; height: 18px; stroke: var(--red); fill: none; stroke-width: 1.75; stroke-linecap: round; stroke-linejoin: round; }
  .qn-title { font-size: 0.88rem; font-weight: 600; color: var(--white-pure); margin-bottom: 0.35rem; }
  .qn-desc { font-size: 0.75rem; color: var(--gray); line-height: 1.5; }
  .qn-arrow { display: inline-block; color: var(--red); margin-top: 0.75rem; font-size: 0.7rem; letter-spacing: 0.1em; text-transform: uppercase; font-weight: 600; }

  /* ===== SWITCH GUIDE ===== */
  .switch-section { background: var(--black); }
  .switch-grid {
    display: grid; grid-template-columns: 1fr 1fr; gap: 2px;
    border: 1px solid rgba(255,255,255,0.06); border-radius: 6px; overflow: hidden;
  }
  .switch-card {
    background: var(--dark2); padding: 2rem;
    border-right: 1px solid rgba(255,255,255,0.05);
    border-bottom: 1px solid rgba(255,255,255,0.05);
    cursor: pointer; transition: background 0.2s;
  }
  .switch-card:hover { background: var(--dark3); }
  .switch-num {
    font-family: var(--font-display); font-size: 3.5rem; font-weight: 900;
    color: rgba(255,255,255,0.04); line-height: 1; display: block; margin-bottom: 0.5rem;
  }
  .switch-card-title { font-size: 1rem; font-weight: 600; color: var(--white-pure); margin-bottom: 0.5rem; }
  .switch-card-text { font-size: 0.82rem; color: var(--gray); line-height: 1.6; }
  .switch-card-link { display: inline-block; margin-top: 1rem; font-size: 0.72rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.1em; color: var(--red); text-decoration: none; }

  /* ===== BUDGET TABLE ===== */
  .budget-section { background: var(--dark); }
  .budget-wrap { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }
  .budget-block { }
  .budget-heading {
    font-size: 0.7rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.14em;
    color: var(--red); padding-bottom: 0.75rem; border-bottom: 1px solid rgba(232,19,42,0.3);
    margin-bottom: 1.25rem;
  }
  .budget-row {
    display: flex; justify-content: space-between; align-items: baseline;
    padding: 0.65rem 0; border-bottom: 1px solid rgba(255,255,255,0.04);
    gap: 1rem;
  }
  .budget-item { font-size: 0.82rem; color: var(--gray-light); flex: 1; }
  .budget-amount { font-size: 0.82rem; font-weight: 600; color: var(--white-pure); white-space: nowrap; font-family: var(--font-display); letter-spacing: 0.02em; }
  .budget-total {
    display: flex; justify-content: space-between; padding: 1rem 0 0;
    margin-top: 0.5rem;
  }
  .budget-total-label { font-size: 0.78rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.1em; color: var(--white-pure); }
  .budget-total-amount { font-family: var(--font-display); font-size: 1.4rem; font-weight: 800; color: var(--red); }
  .budget-callout {
    grid-column: 1 / -1;
    background: rgba(232,19,42,0.06); border: 1px solid rgba(232,19,42,0.2);
    border-radius: 6px; padding: 1.5rem 2rem;
    display: flex; gap: 2rem; align-items: center; flex-wrap: wrap;
  }
  .budget-tip { font-size: 0.82rem; color: var(--gray-light); line-height: 1.6; flex: 1; }
  .budget-tip strong { color: var(--white-pure); font-weight: 600; }

  /* ===== MOTORS ===== */
  .motors-section { background: var(--black); }
  .motors-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 1px; border: 1px solid rgba(255,255,255,0.06); border-radius: 6px; overflow: hidden; background: rgba(255,255,255,0.03); }
  .motor-card {
    background: var(--dark2); padding: 2rem;
    border-right: 1px solid rgba(255,255,255,0.05);
    transition: background 0.2s;
  }
  .motor-card:hover { background: var(--dark3); }
  .motor-badge {
    display: inline-block; padding: 3px 10px; border-radius: 2px;
    font-size: 0.65rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.12em;
    margin-bottom: 1rem;
  }
  .badge-rotax { background: rgba(52,152,219,0.15); color: #5ba8d4; }
  .badge-iame { background: rgba(46,204,113,0.12); color: #4db87a; }
  .badge-tm { background: rgba(231,76,60,0.15); color: #e07060; }
  .badge-vortex { background: rgba(155,89,182,0.15); color: #a87bc0; }
  .motor-name { font-family: var(--font-display); font-size: 1.4rem; font-weight: 800; color: var(--white-pure); text-transform: uppercase; letter-spacing: 0.02em; margin-bottom: 0.35rem; }
  .motor-class { font-size: 0.72rem; color: var(--gray); text-transform: uppercase; letter-spacing: 0.1em; margin-bottom: 1.25rem; }
  .motor-specs { list-style: none; }
  .motor-specs li {
    display: flex; justify-content: space-between;
    padding: 0.5rem 0; border-bottom: 1px solid rgba(255,255,255,0.04);
    font-size: 0.78rem;
  }
  .spec-key { color: var(--gray); }
  .spec-val { color: var(--white-pure); font-weight: 500; }
  .motor-link { display: inline-block; margin-top: 1.25rem; font-size: 0.7rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.1em; color: var(--red); text-decoration: none; }

  /* ===== CIRCUITS ===== */
  .circuits-section { background: var(--dark); }
  .filter-bar { display: flex; gap: 0.5rem; flex-wrap: wrap; margin-bottom: 2rem; }
  .filter-btn {
    padding: 0.45rem 1.1rem; border-radius: 2px; font-size: 0.72rem;
    font-weight: 600; text-transform: uppercase; letter-spacing: 0.1em;
    cursor: pointer; transition: all 0.2s; border: 1px solid rgba(255,255,255,0.1);
    background: transparent; color: var(--gray-light);
  }
  .filter-btn:hover { border-color: var(--red); color: var(--red); }
  .filter-btn.active { background: var(--red); border-color: var(--red); color: var(--white-pure); }
  .circuits-table-wrap { overflow-x: auto; }
  .circuits-table {
    width: 100%; border-collapse: collapse; font-size: 0.82rem;
  }
  .circuits-table th {
    text-align: left; padding: 0.75rem 1rem;
    font-size: 0.65rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.12em;
    color: var(--gray); border-bottom: 1px solid rgba(255,255,255,0.06);
    white-space: nowrap;
  }
  .circuits-table td {
    padding: 0.85rem 1rem; border-bottom: 1px solid rgba(255,255,255,0.04);
    color: var(--gray-light); vertical-align: middle;
  }
  .circuits-table tr:hover td { background: rgba(255,255,255,0.02); }
  .circuit-name { color: var(--white-pure); font-weight: 500; }
  .circuit-flag { display: inline-block; width: 18px; text-align: center; margin-right: 6px; }
  .hom-badge {
    display: inline-block; padding: 2px 8px; border-radius: 2px;
    font-size: 0.63rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.08em;
  }
  .hom-cik { background: rgba(46,204,113,0.12); color: #4db87a; }
  .hom-nat { background: rgba(52,152,219,0.1); color: #5ba8d4; }
  .hom-club { background: rgba(255,255,255,0.06); color: var(--gray); }
  .circuits-more {
    text-align: center; padding: 1.5rem 0;
    font-size: 0.78rem; color: var(--gray);
  }
  .circuits-more a { color: var(--red); text-decoration: none; font-weight: 600; }

  /* ===== LICENCES ===== */
  .lic-section { background: var(--black); }
  .lic-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 1px; border: 1px solid rgba(255,255,255,0.06); border-radius: 6px; overflow: hidden; background: rgba(255,255,255,0.03); margin-bottom: 3rem; }
  .lic-card {
    background: var(--dark2); padding: 2rem 1.5rem;
    transition: background 0.2s;
  }
  .lic-card:hover { background: var(--dark3); }
  .lic-tier {
    font-family: var(--font-display); font-size: 0.65rem; font-weight: 700;
    text-transform: uppercase; letter-spacing: 0.16em; color: var(--red); margin-bottom: 0.5rem;
  }
  .lic-name { font-size: 1rem; font-weight: 600; color: var(--white-pure); margin-bottom: 0.35rem; }
  .lic-age { font-size: 0.75rem; color: var(--gray); margin-bottom: 1.25rem; }
  .lic-reqs { list-style: none; }
  .lic-reqs li { font-size: 0.75rem; color: var(--gray-light); padding: 0.35rem 0; display: flex; gap: 8px; align-items: flex-start; }
  .lic-reqs li::before { content: '✓'; color: var(--red); font-size: 0.65rem; flex-shrink: 0; margin-top: 2px; }
  .flags-info {
    display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 1rem;
  }
  .flag-card {
    display: flex; gap: 1rem; align-items: flex-start;
    padding: 1rem; border: 1px solid rgba(255,255,255,0.06); border-radius: 4px;
    background: var(--dark2);
  }
  .flag-color { width: 28px; height: 18px; border-radius: 2px; flex-shrink: 0; margin-top: 2px; }
  .flag-name { font-size: 0.78rem; font-weight: 600; color: var(--white-pure); margin-bottom: 2px; }
  .flag-desc { font-size: 0.7rem; color: var(--gray); line-height: 1.5; }

  /* ===== SETUP ===== */
  .setup-section { background: var(--dark); }
  .setup-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 2rem; }
  .setup-block {
    border: 1px solid rgba(255,255,255,0.06); border-radius: 6px;
    padding: 2rem; background: var(--dark2);
  }
  .setup-block-title {
    font-family: var(--font-display); font-size: 1.1rem; font-weight: 800;
    text-transform: uppercase; color: var(--white-pure); margin-bottom: 1.25rem;
    padding-bottom: 0.75rem; border-bottom: 1px solid rgba(232,19,42,0.25);
  }
  .setup-param { margin-bottom: 1.25rem; }
  .setup-param-name { font-size: 0.82rem; font-weight: 600; color: var(--white-pure); margin-bottom: 0.25rem; }
  .setup-param-range {
    display: flex; align-items: center; gap: 0.75rem; margin-bottom: 0.2rem;
  }
  .setup-bar-track {
    flex: 1; height: 3px; background: rgba(255,255,255,0.08); border-radius: 2px; position: relative;
  }
  .setup-bar-fill {
    position: absolute; left: 0; top: 0; height: 100%;
    background: var(--red); border-radius: 2px;
  }
  .setup-range-val { font-size: 0.72rem; color: var(--gray); white-space: nowrap; }
  .setup-param-note { font-size: 0.72rem; color: var(--gray); line-height: 1.5; }

  /* ===== SAFETY ===== */
  .safety-section { background: var(--black); }
  .safety-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1px; border: 1px solid rgba(255,255,255,0.06); border-radius: 6px; overflow: hidden; background: rgba(255,255,255,0.03); }
  .safety-card { background: var(--dark2); padding: 2rem 1.5rem; transition: background 0.2s; }
  .safety-card:hover { background: var(--dark3); }
  .safety-icon { width: 40px; height: 40px; margin-bottom: 1rem; }
  .safety-icon svg { width: 40px; height: 40px; stroke: var(--red); fill: none; stroke-width: 1.5; stroke-linecap: round; stroke-linejoin: round; }
  .safety-title { font-size: 0.95rem; font-weight: 600; color: var(--white-pure); margin-bottom: 0.5rem; }
  .safety-text { font-size: 0.78rem; color: var(--gray); line-height: 1.6; margin-bottom: 0.75rem; }
  .safety-norm { font-size: 0.68rem; font-weight: 600; text-transform: uppercase; letter-spacing: 0.1em; color: var(--red); }

  /* ===== FOOTER ===== */
  footer { background: var(--dark); border-top: 1px solid rgba(255,255,255,0.06); padding: 4rem 2rem 2rem; }
  .footer-inner { max-width: 1280px; margin: 0 auto; }
  .footer-top {
    display: grid; grid-template-columns: 2fr 1fr 1fr 1fr; gap: 3rem; margin-bottom: 3rem;
  }
  .footer-brand { }
  .footer-logo {
    font-family: var(--font-display); font-size: 1.6rem; font-weight: 900;
    color: var(--white-pure); letter-spacing: 0.05em; margin-bottom: 0.75rem; display: block;
  }
  .footer-logo span { color: var(--red); }
  .footer-desc { font-size: 0.8rem; color: var(--gray); line-height: 1.7; max-width: 280px; }
  .footer-col-title { font-size: 0.65rem; font-weight: 700; text-transform: uppercase; letter-spacing: 0.15em; color: var(--white-pure); margin-bottom: 1rem; }
  .footer-links { list-style: none; }
  .footer-links li { margin-bottom: 0.5rem; }
  .footer-links a { font-size: 0.78rem; color: var(--gray); text-decoration: none; transition: color 0.2s; }
  .footer-links a:hover { color: var(--red); }
  .footer-bottom { border-top: 1px solid rgba(255,255,255,0.06); padding-top: 1.5rem; display: flex; justify-content: space-between; align-items: center; flex-wrap: gap; }
  .footer-copy { font-size: 0.72rem; color: var(--gray); }
  .footer-copy span { color: var(--red); }

  /* ===== MOBILE NAV ===== */
  .mobile-menu { display: none; position: fixed; inset: 60px 0 0; background: var(--black); z-index: 999; overflow-y: auto; padding: 2rem; }
  .mobile-menu.open { display: block; }
  .mobile-menu a { display: block; padding: 0.85rem 0; font-size: 1rem; font-weight: 500; color: var(--gray-light); text-decoration: none; border-bottom: 1px solid rgba(255,255,255,0.05); text-transform: uppercase; letter-spacing: 0.08em; }
  .mobile-menu a:hover { color: var(--red); }

  /* ===== RESPONSIVE ===== */
  @media (max-width: 900px) {
    .hero-content { grid-template-columns: 1fr; gap: 3rem; }
    .hero-stats { grid-template-columns: 1fr 1fr; }
    .budget-wrap { grid-template-columns: 1fr; }
    .switch-grid { grid-template-columns: 1fr; }
    .setup-grid { grid-template-columns: 1fr; }
    .footer-top { grid-template-columns: 1fr 1fr; }
    .nav-links { display: none; }
    .nav-burger { display: flex; }
  }
  @media (max-width: 600px) {
    section { padding: 4rem 1.25rem; }
    .hero { padding: 80px 1.25rem 3rem; }
    .footer-top { grid-template-columns: 1fr; }
    .hero-title { font-size: 3rem; }
    .hero-stats { grid-template-columns: 1fr 1fr; }
    .budget-callout { flex-direction: column; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition-duration: 0.01ms !important; }
  }
</style>
</head>
<body>

<!-- NAV -->
<nav id="nav">
  <div class="nav-inner">
    <a href="#" class="nav-logo">JB<span>-</span>KARTING</a>
    <ul class="nav-links">
      <li><a href="#overstap">Overstap</a></li>
      <li><a href="#budget">Budget</a></li>
      <li><a href="#motoren">Motoren</a></li>
      <li><a href="#setup">Setup</a></li>
      <li><a href="#circuits">Circuits</a></li>
      <li><a href="#licenties">Licenties</a></li>
      <li><a href="#veiligheid" class="nav-cta">Veiligheid</a></li>
    </ul>
    <div class="nav-burger" id="burger" onclick="toggleMenu()">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- MOBILE MENU -->
<div class="mobile-menu" id="mobileMenu">
  <a href="#overstap" onclick="toggleMenu()">Overstap naar Owner</a>
  <a href="#budget" onclick="toggleMenu()">Budget & Kosten</a>
  <a href="#motoren" onclick="toggleMenu()">Motoren Database</a>
  <a href="#setup" onclick="toggleMenu()">Chassis & Setup</a>
  <a href="#circuits" onclick="toggleMenu()">Circuits</a>
  <a href="#licenties" onclick="toggleMenu()">Licenties</a>
  <a href="#veiligheid" onclick="toggleMenu()">Uitrusting & Veiligheid</a>
</div>

<!-- HERO -->
<section class="hero" id="home">
  <div class="hero-bg"></div>
  <div class="hero-lines">
    <svg viewBox="0 0 1440 800" preserveAspectRatio="xMidYMid slice" fill="none" xmlns="http://www.w3.org/2000/svg">
      <line x1="0" y1="400" x2="1440" y2="380" stroke="rgba(232,19,42,0.06)" stroke-width="1"/>
      <line x1="0" y1="420" x2="1440" y2="400" stroke="rgba(232,19,42,0.04)" stroke-width="1"/>
      <line x1="1200" y1="0" x2="900" y2="800" stroke="rgba(255,255,255,0.03)" stroke-width="1"/>
      <line x1="1240" y1="0" x2="940" y2="800" stroke="rgba(255,255,255,0.02)" stroke-width="1"/>
      <circle cx="1100" cy="400" r="300" stroke="rgba(232,19,42,0.04)" stroke-width="1" fill="none"/>
      <circle cx="1100" cy="400" r="200" stroke="rgba(232,19,42,0.04)" stroke-width="1" fill="none"/>
    </svg>
  </div>
  <div class="hero-content">
    <div>
      <span class="hero-eyebrow">Nederlandse Karting Kennisbank</span>
      <h1 class="hero-title">
        <span class="outline">Owner</span><br>
        <span class="accent">Karting</span><br>
        Database
      </h1>
      <p class="hero-sub">Van de overstap uit de huurkarts tot technische afstellingen en licentiestructuren. Volledig gedocumenteerd voor rijders en monteurs op elk niveau.</p>
      <div class="hero-actions">
        <a href="#overstap" class="btn-primary">
          <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
          Begin met lezen
        </a>
        <a href="#circuits" class="btn-outline">Zoek een circuit</a>
      </div>
    </div>
    <div class="hero-stats">
      <div class="hero-stat">
        <span class="stat-num">80<span>+</span></span>
        <span class="stat-label">Circuits</span>
      </div>
      <div class="hero-stat">
        <span class="stat-num">24</span>
        <span class="stat-label">Motortypen</span>
      </div>
      <div class="hero-stat">
        <span class="stat-num">35</span>
        <span class="stat-label">Chassismerken</span>
      </div>
      <div class="hero-stat">
        <span class="stat-num">6</span>
        <span class="stat-label">Landen</span>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- QUICK NAV -->
<section class="quicknav" style="padding: 3rem 2rem;">
  <div class="container">
    <div class="quicknav-grid">

      <a href="#overstap" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M13 17l5-5-5-5M6 17l5-5-5-5"/></svg>
        </div>
        <div class="qn-title">Overstap gids</div>
        <div class="qn-desc">Van huurkart naar wedstrijdkart</div>
        <div class="qn-arrow">Lees meer →</div>
      </a>

      <a href="#budget" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2v20M17 5H9.5a3.5 3.5 0 0 0 0 7h5a3.5 3.5 0 0 1 0 7H6"/></svg>
        </div>
        <div class="qn-title">Kosten & Budget</div>
        <div class="qn-desc">Transparante seizoensbudgetten</div>
        <div class="qn-arrow">Bekijk →</div>
      </a>

      <a href="#motoren" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M9 3H5a2 2 0 0 0-2 2v4m6-6h10a2 2 0 0 1 2 2v4M9 3v18m0 0h10a2 2 0 0 0 2-2V9M9 21H5a2 2 0 0 1-2-2V9m0 0h18"/></svg>
        </div>
        <div class="qn-title">Motoren</div>
        <div class="qn-desc">IAME, Rotax, TM en Vortex specs</div>
        <div class="qn-arrow">Database →</div>
      </a>

      <a href="#setup" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M12 15a3 3 0 1 0 0-6 3 3 0 0 0 0 6z"/><path d="M19.4 15a1.65 1.65 0 0 0 .33 1.82l.06.06a2 2 0 0 1-2.83 2.83l-.06-.06a1.65 1.65 0 0 0-1.82-.33 1.65 1.65 0 0 0-1 1.51V21a2 2 0 0 1-4 0v-.09A1.65 1.65 0 0 0 9 19.4a1.65 1.65 0 0 0-1.82.33l-.06.06a2 2 0 0 1-2.83-2.83l.06-.06A1.65 1.65 0 0 0 4.68 15a1.65 1.65 0 0 0-1.51-1H3a2 2 0 0 1 0-4h.09A1.65 1.65 0 0 0 4.6 9a1.65 1.65 0 0 0-.33-1.82l-.06-.06a2 2 0 0 1 2.83-2.83l.06.06A1.65 1.65 0 0 0 9 4.68a1.65 1.65 0 0 0 1-1.51V3a2 2 0 0 1 4 0v.09a1.65 1.65 0 0 0 1 1.51 1.65 1.65 0 0 0 1.82-.33l.06-.06a2 2 0 0 1 2.83 2.83l-.06.06A1.65 1.65 0 0 0 19.4 9a1.65 1.65 0 0 0 1.51 1H21a2 2 0 0 1 0 4h-.09a1.65 1.65 0 0 0-1.51 1z"/></svg>
        </div>
        <div class="qn-title">Chassis & Setup</div>
        <div class="qn-desc">Geometrie, caster en spoorbreedte</div>
        <div class="qn-arrow">Setupgids →</div>
      </a>

      <a href="#circuits" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg>
        </div>
        <div class="qn-title">Circuits</div>
        <div class="qn-desc">80+ banen in NL, BE, DE en Europa</div>
        <div class="qn-arrow">Zoek baan →</div>
      </a>

      <a href="#licenties" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M14 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V8z"/><polyline points="14 2 14 8 20 8"/><line x1="16" y1="13" x2="8" y2="13"/><line x1="16" y1="17" x2="8" y2="17"/><polyline points="10 9 9 9 8 9"/></svg>
        </div>
        <div class="qn-title">Licenties</div>
        <div class="qn-desc">KNAF / KNMV structuren</div>
        <div class="qn-arrow">Reglementen →</div>
      </a>

      <a href="#veiligheid" class="qn-card">
        <div class="qn-icon">
          <svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        </div>
        <div class="qn-title">Veiligheid & Uitrusting</div>
        <div class="qn-desc">CIK-FIA normen en helmeisen</div>
        <div class="qn-arrow">Bekijk normen →</div>
      </a>

    </div>
  </div>
</section>

<div class="divider"></div>

<!-- SWITCH GUIDE -->
<section class="switch-section" id="overstap">
  <div class="container">
    <span class="section-label">Overstap gids</span>
    <h2 class="section-title">Van huurkart<br>naar owner</h2>
    <p class="section-sub">De overstap naar een eigen kart vraagt om de juiste voorbereiding. Doorloop dit stappenplan om met vertrouwen te beginnen.</p>
    <div class="switch-grid">
      <div class="switch-card">
        <span class="switch-num">01</span>
        <div class="switch-card-title">Waarom de switch maken?</div>
        <p class="switch-card-text">Owner karting biedt volledige controle over technische afstelling, bandencompound en motoronderhoud. Rijdynamiek verschilt significant: minder massa, snellere stuurrespons en hogere G-krachten in bochten.</p>
        <a href="#" class="switch-card-link">Lees volledig dossier →</a>
      </div>
      <div class="switch-card">
        <span class="switch-num">02</span>
        <div class="switch-card-title">Het juiste instapmoment</div>
        <p class="switch-card-text">Richtlijn: consistent rondetijden rijden in een huurkart, basiscontrole over overstuur/onderstuur en fysieke conditie opgebouwd. Minimumleeftijd varieert per klasse (Micro ab 8 jaar, Senior ab 15 jaar).</p>
        <a href="#" class="switch-card-link">Lees volledig dossier →</a>
      </div>
      <div class="switch-card">
        <span class="switch-num">03</span>
        <div class="switch-card-title">Stap-voor-stap stappenplan</div>
        <p class="switch-card-text">Oriëntatiefase → klassenonderzoek → licentie aanvragen → materiaal zoeken → eerste trainingsdag → eerste clubrace. Doorlooptijd gemiddeld 3–6 maanden van beslissing tot startgrid.</p>
        <a href="#" class="switch-card-link">Lees volledig dossier →</a>
      </div>
      <div class="switch-card">
        <span class="switch-num">04</span>
        <div class="switch-card-title">Eerste kart kopen</div>
        <p class="switch-card-text">Tweedehands materiaal: controleer framebuizen op verstijving, meetstrip op zuigerplaatje, remschijf-dikte en motorhistorie. Nieuw of 1–2 jaar oud materiaal van merkimporteur biedt garantie op homolagatie.</p>
        <a href="#" class="switch-card-link">Lees volledig dossier →</a>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- BUDGET -->
<section class="budget-section" id="budget">
  <div class="container">
    <span class="section-label">Financieel overzicht</span>
    <h2 class="section-title">Kosten & Budget</h2>
    <p class="section-sub">Transparante marktgemiddelden voor aanschaf, exploitatie en een volledig race-seizoen. Gebaseerd op actuele cijfers uit de Nederlandse markt.</p>
    <div class="budget-wrap">
      <div class="budget-block">
        <div class="budget-heading">Aanschafkosten — Eenmalig / Start</div>
        <div class="budget-row">
          <span class="budget-item">Tweedehands chassis (2–4 jaar oud)</span>
          <span class="budget-amount">€1.200 – €2.500</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Nieuw FIA gehomologeerd chassis</span>
          <span class="budget-amount">€3.800 – €5.200</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Rotax Max / IAME X30 motor (nieuw)</span>
          <span class="budget-amount">€2.200 – €2.900</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Rijdersuitrusting (basis, gekeurd)</span>
          <span class="budget-amount">€650 – €1.200</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Gereedschap & kartwagen (start)</span>
          <span class="budget-amount">€300 – €600</span>
        </div>
        <div class="budget-total">
          <span class="budget-total-label">Startinvestering totaal</span>
          <span class="budget-total-amount">±€5.000 – €12.400</span>
        </div>
      </div>
      <div class="budget-block">
        <div class="budget-heading">Operationele kosten — Per 10 trainingsuren</div>
        <div class="budget-row">
          <span class="budget-item">Brandstof + 2-takt olie (98 Ron / XR)</span>
          <span class="budget-amount">€120 – €180</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Trainingsbanden (slicks, set)</span>
          <span class="budget-amount">€180 – €230</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Baanhuur / circuit tickets</span>
          <span class="budget-amount">€400 – €600</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Kleine slijtage (ketting, tandwiel, rem)</span>
          <span class="budget-amount">€100 – €150</span>
        </div>
        <div class="budget-row">
          <span class="budget-item">Zuigerwissel incl. honen & arbeid</span>
          <span class="budget-amount">€140 – €190</span>
        </div>
        <div class="budget-total">
          <span class="budget-total-label">Per 10 trainingsuren</span>
          <span class="budget-total-amount">±€940 – €1.350</span>
        </div>
      </div>
      <div class="budget-callout">
        <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="#E8132A" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round" style="flex-shrink:0"><circle cx="12" cy="12" r="10"/><line x1="12" y1="8" x2="12" y2="12"/><line x1="12" y1="16" x2="12.01" y2="16"/></svg>
        <p class="budget-tip"><strong>Seizoensraming recreatief:</strong> Reken op €6.000 – €9.000 per jaar bij 8–12 trainingsdagen en 4–6 clubraces. Clubniveau (15+ racedagen, competitiebanden) loopt op naar €12.000 – €18.000. Transportkosten (aanhanger, brandstof, overnachting) zijn hier niet in meegenomen.</p>
        <a href="#" class="btn-outline" style="white-space:nowrap">Volledig jaarbudget →</a>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- MOTORS -->
<section class="motors-section" id="motoren">
  <div class="container">
    <span class="section-label">Motoren database</span>
    <h2 class="section-title">Technische specs</h2>
    <p class="section-sub">Vermogenscurves, revisie-intervallen en technische parameters voor de meest gebruikte owner karting motoren in Nederland en Europa.</p>
    <div class="motors-grid">
      <div class="motor-card">
        <span class="motor-badge badge-rotax">Rotax</span>
        <div class="motor-name">Rotax Max FR125</div>
        <div class="motor-class">Senior — Direct Drive</div>
        <ul class="motor-specs">
          <li><span class="spec-key">Vermogen</span><span class="spec-val">~30 pk @ 11.000 t/m</span></li>
          <li><span class="spec-key">Slagvolume</span><span class="spec-val">125 cc</span></li>
          <li><span class="spec-key">Toerentallim.</span><span class="spec-val">13.000 t/m</span></li>
          <li><span class="spec-key">Zuigerwissel</span><span class="spec-val">iedere 7 uur</span></li>
          <li><span class="spec-key">Koppeling</span><span class="spec-val">Centrifugaal</span></li>
          <li><span class="spec-key">Gewicht motor</span><span class="spec-val">~21 kg incl. startmotor</span></li>
        </ul>
        <a href="#" class="motor-link">Volledig spec-blad →</a>
      </div>
      <div class="motor-card">
        <span class="motor-badge badge-iame">IAME</span>
        <div class="motor-name">IAME X30 125</div>
        <div class="motor-class">Senior — Direct Drive</div>
        <ul class="motor-specs">
          <li><span class="spec-key">Vermogen</span><span class="spec-val">~33 pk @ 14.500 t/m</span></li>
          <li><span class="spec-key">Slagvolume</span><span class="spec-val">125 cc</span></li>
          <li><span class="spec-key">Toerentallim.</span><span class="spec-val">16.000 t/m</span></li>
          <li><span class="spec-key">Zuigerwissel</span><span class="spec-val">iedere 5–6 uur</span></li>
          <li><span class="spec-key">Koppeling</span><span class="spec-val">Handmatig (klauwen)</span></li>
          <li><span class="spec-key">Gewicht motor</span><span class="spec-val">~17,5 kg</span></li>
        </ul>
        <a href="#" class="motor-link">Volledig spec-blad →</a>
      </div>
      <div class="motor-card">
        <span class="motor-badge badge-tm">TM Racing</span>
        <div class="motor-name">TM KZ-R1 Shifter</div>
        <div class="motor-class">KZ2 — 6-Versnellingsbak</div>
        <ul class="motor-specs">
          <li><span class="spec-key">Vermogen</span><span class="spec-val">~48 pk @ 15.000 t/m</span></li>
          <li><span class="spec-key">Slagvolume</span><span class="spec-val">125 cc</span></li>
          <li><span class="spec-key">Toerentallim.</span><span class="spec-val">16.000 t/m</span></li>
          <li><span class="spec-key">Zuigerwissel</span><span class="spec-val">iedere 3–4 uur</span></li>
          <li><span class="spec-key">Koppeling</span><span class="spec-val">6-bak handgeschakeld</span></li>
          <li><span class="spec-key">Eindsnelheid</span><span class="spec-val">~140 km/h</span></li>
        </ul>
        <a href="#" class="motor-link">Volledig spec-blad →</a>
      </div>
      <div class="motor-card">
        <span class="motor-badge badge-vortex">Vortex</span>
        <div class="motor-name">Vortex ROK GP</div>
        <div class="motor-class">Senior — Direct Drive</div>
        <ul class="motor-specs">
          <li><span class="spec-key">Vermogen</span><span class="spec-val">~28 pk @ 13.000 t/m</span></li>
          <li><span class="spec-key">Slagvolume</span><span class="spec-val">125 cc</span></li>
          <li><span class="spec-key">Toerentallim.</span><span class="spec-val">14.500 t/m</span></li>
          <li><span class="spec-key">Zuigerwissel</span><span class="spec-val">iedere 8 uur</span></li>
          <li><span class="spec-key">Koppeling</span><span class="spec-val">Centrifugaal</span></li>
          <li><span class="spec-key">Homologatie</span><span class="spec-val">CIK-FIA / WSK</span></li>
        </ul>
        <a href="#" class="motor-link">Volledig spec-blad →</a>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- CIRCUITS -->
<section class="circuits-section" id="circuits">
  <div class="container">
    <span class="section-label">Circuits & Locaties</span>
    <h2 class="section-title">80+ Kartbanen</h2>
    <p class="section-sub">Van Oldenzaal tot Singapore. Filter op land en homologatiegraad voor het circuit dat bij jouw level past.</p>
    <div class="filter-bar">
      <button class="filter-btn active" onclick="filterCircuits('all',this)">Alle banen</button>
      <button class="filter-btn" onclick="filterCircuits('nl',this)">🇳🇱 Nederland</button>
      <button class="filter-btn" onclick="filterCircuits('be',this)">🇧🇪 België</button>
      <button class="filter-btn" onclick="filterCircuits('de',this)">🇩🇪 Duitsland</button>
      <button class="filter-btn" onclick="filterCircuits('eu',this)">🌍 Europa</button>
    </div>
    <div class="circuits-table-wrap">
      <table class="circuits-table" id="circuitsTable">
        <thead>
          <tr>
            <th>Circuit</th>
            <th>Stad / Regio</th>
            <th>Land</th>
            <th>Lengte</th>
            <th>Homolagatie</th>
          </tr>
        </thead>
        <tbody id="circuitsTbody">
        </tbody>
      </table>
    </div>
    <div class="circuits-more">Toont 12 van 80+ banen. <a href="#">Bekijk de volledige database →</a></div>
  </div>
</section>

<div class="divider"></div>

<!-- SETUP -->
<section class="setup-section" id="setup">
  <div class="container">
    <span class="section-label">Chassisgeometrie & Setup</span>
    <h2 class="section-title">Technische afstelling</h2>
    <p class="section-sub">Handleiding voor mechanische afstelling van het kartchassis. Begrijp de relatie tussen geometrie en bandendynamica.</p>
    <div class="setup-grid">
      <div class="setup-block">
        <div class="setup-block-title">Voorkant afstelling</div>

        <div class="setup-param">
          <div class="setup-param-name">Spoorbreedte voor</div>
          <div class="setup-param-range">
            <span class="setup-range-val">100 cm</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:60%"></div></div>
            <span class="setup-range-val">130 cm</span>
          </div>
          <div class="setup-param-note">Brede voor spoorbreedte geeft meer mechanische grip aan de voorkant. Smal voor minder: meer overstuurgedrag in langzame bochten.</div>
        </div>

        <div class="setup-param">
          <div class="setup-param-name">Caster hoek</div>
          <div class="setup-param-range">
            <span class="setup-range-val">0°</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:50%"></div></div>
            <span class="setup-range-val">20°</span>
          </div>
          <div class="setup-param-note">Meer caster = meer zelfrrichtende werking + achterwiel-heffen in bochten (cruciaal voor gripniveau).</div>
        </div>

        <div class="setup-param">
          <div class="setup-param-name">Camber</div>
          <div class="setup-param-range">
            <span class="setup-range-val">-2°</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:55%"></div></div>
            <span class="setup-range-val">+0.5°</span>
          </div>
          <div class="setup-param-note">Standaard instelling: licht negatief (-0.5° tot -1°). Positieve camber verlaagt grip en is vrijwel nooit wenselijk.</div>
        </div>

        <div class="setup-param">
          <div class="setup-param-name">Toe (voor)</div>
          <div class="setup-param-range">
            <span class="setup-range-val">-3 mm</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:50%"></div></div>
            <span class="setup-range-val">+3 mm</span>
          </div>
          <div class="setup-param-note">Licht toe-out (0–1 mm) verhoogt stuurrespons. Meer toe-out geeft instabiliteit op rechtstukken.</div>
        </div>
      </div>

      <div class="setup-block">
        <div class="setup-block-title">Achteras & stijfheid</div>

        <div class="setup-param">
          <div class="setup-param-name">As-hardheid</div>
          <div class="setup-param-range">
            <span class="setup-range-val">Zacht</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:65%"></div></div>
            <span class="setup-range-val">Hard</span>
          </div>
          <div class="setup-param-note">Zachte as: meer buiging → los gripniveau. Harde as: meer directe krachtoverdracht → hoge grip circuits. Asfaltkarakter en temperatuur bepalen de keuze.</div>
        </div>

        <div class="setup-param">
          <div class="setup-param-name">Spoorbreedte achter</div>
          <div class="setup-param-range">
            <span class="setup-range-val">103 cm</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:70%"></div></div>
            <span class="setup-range-val">143 cm</span>
          </div>
          <div class="setup-param-note">Brede achterspoor: meer stabiliteit, minder overstuur. Smal: verhoogt achterwiel-heffen → lagere achtergrip in trage bochten.</div>
        </div>

        <div class="setup-param">
          <div class="setup-param-name">Lager (positie)</div>
          <div class="setup-param-range">
            <span class="setup-range-val">Binnen</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:40%"></div></div>
            <span class="setup-range-val">Buiten</span>
          </div>
          <div class="setup-param-note">Buitenste lagerpositie: meer chassis flex toegestaan. Binnenste: stijver chassis, hogere mechanische grip bij goed rubber.</div>
        </div>

        <div class="setup-param">
          <div class="setup-param-name">Bandenspanning achter</div>
          <div class="setup-param-range">
            <span class="setup-range-val">0.50 bar</span>
            <div class="setup-bar-track"><div class="setup-bar-fill" style="width:45%"></div></div>
            <span class="setup-range-val">1.10 bar</span>
          </div>
          <div class="setup-param-note">Startpunt: 0.75 bar koud. Rijden totdat de band op temperatuur is en druk aan te passen op basis van slijtagepatroon en rondetijden.</div>
        </div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- LICENTIES -->
<section class="lic-section" id="licenties">
  <div class="container">
    <span class="section-label">Licenties & Reglementen</span>
    <h2 class="section-title">KNAF Licentie­structuur</h2>
    <p class="section-sub">Van clublicentie tot nationale vergunning. Klasse-indeling op leeftijd en gewicht conform KNAF / KNMV reglementen.</p>
    <div class="lic-grid">
      <div class="lic-card">
        <div class="lic-tier">Instap</div>
        <div class="lic-name">Clublicentie</div>
        <div class="lic-age">Alle leeftijden — clubraces</div>
        <ul class="lic-reqs">
          <li>Schriftelijk verzoek bij KNAF</li>
          <li>Medische keuring (zelfverklaring)</li>
          <li>Betaling jaarcontributie</li>
          <li>Geldig voor clubkampioenschappen</li>
        </ul>
      </div>
      <div class="lic-card">
        <div class="lic-tier">Nationaal</div>
        <div class="lic-name">Nationale Vergunning B</div>
        <div class="lic-age">Junior ab 12 jaar, Senior ab 15 jaar</div>
        <ul class="lic-reqs">
          <li>Clublicentie minimaal 1 seizoen</li>
          <li>Medische keuring (arts)</li>
          <li>Theorieexamen KNAF</li>
          <li>Geldig voor nationale kampioenschappen</li>
        </ul>
      </div>
      <div class="lic-card">
        <div class="lic-tier">Nationaal</div>
        <div class="lic-name">Nationale Vergunning A</div>
        <div class="lic-age">Senior ab 15 jaar</div>
        <ul class="lic-reqs">
          <li>Vergunning B minimaal 1 seizoen</li>
          <li>Aangetoonde resultaten</li>
          <li>Uitgebreidere medische keuring</li>
          <li>CIK-FIA Europese races toegestaan</li>
        </ul>
      </div>
      <div class="lic-card">
        <div class="lic-tier">Internationaal</div>
        <div class="lic-name">FIA Superlicence</div>
        <div class="lic-age">Senior — internationale wedstrijden</div>
        <ul class="lic-reqs">
          <li>Nationale Vergunning A</li>
          <li>Aanvraag via nationale bond</li>
          <li>Vereist voor WK / EK deelname</li>
          <li>FIA medische keuring</li>
        </ul>
      </div>
    </div>

    <h3 style="font-family:var(--font-display);font-size:1.3rem;font-weight:800;text-transform:uppercase;color:var(--white-pure);margin-bottom:1.5rem;">Vlaggenreglement</h3>
    <div class="flags-info">
      <div class="flag-card">
        <div class="flag-color" style="background:#22c55e;"></div>
        <div><div class="flag-name">Groene vlag</div><div class="flag-desc">Race gestart of hervat. Normale rijomstandigheden.</div></div>
      </div>
      <div class="flag-card">
        <div class="flag-color" style="background:#eab308;"></div>
        <div><div class="flag-name">Gele vlag</div><div class="flag-desc">Gevaar op of naast de baan. Inhalen verboden, snelheid matigen.</div></div>
      </div>
      <div class="flag-card">
        <div class="flag-color" style="background:#ef4444;"></div>
        <div><div class="flag-name">Rode vlag</div><div class="flag-desc">Race gestopt. Terugkeren naar pitlane, geen inhalen.</div></div>
      </div>
      <div class="flag-card">
        <div class="flag-color" style="background:linear-gradient(to right, #000 50%, #fff 50%);border:1px solid rgba(255,255,255,0.1);"></div>
        <div><div class="flag-name">Geblokte vlag</div><div class="flag-desc">Finish. Race of sessie beëindigd.</div></div>
      </div>
      <div class="flag-card">
        <div class="flag-color" style="background:#3b82f6;"></div>
        <div><div class="flag-name">Blauwe vlag</div><div class="flag-desc">Snellere kart nadert. Baan vrijgeven, niet remmen.</div></div>
      </div>
      <div class="flag-card">
        <div class="flag-color" style="background:linear-gradient(to right, #ef4444, #f97316);"></div>
        <div><div class="flag-name">Rood-oranje vlag</div><div class="flag-desc">Mechanisch probleem bij jouw kart. Direct stoppen.</div></div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- SAFETY -->
<section class="safety-section" id="veiligheid">
  <div class="container">
    <span class="section-label">Uitrusting & Veiligheid</span>
    <h2 class="section-title">CIK-FIA Normen</h2>
    <p class="section-sub">Verplichte persoonlijke beschermingsmiddelen voor owner karting. Controleer altijd de geldigheidsdatum van je homologatie.</p>
    <div class="safety-grid">
      <div class="safety-card">
        <div class="safety-icon">
          <svg viewBox="0 0 24 24"><path d="M12 2a10 10 0 1 0 0 20 10 10 0 0 0 0-20z"/><path d="M12 6v6l4 2"/></svg>
        </div>
        <div class="safety-title">Helm</div>
        <p class="safety-text">Volledig gesloten integraalhelm met FIA of Snell goedkeuring. Ouder dan 5 jaar niet meer toegestaan in officiële wedstrijden.</p>
        <div class="safety-norm">CMR 2016 / Snell K2015 / FIA 8860</div>
      </div>
      <div class="safety-card">
        <div class="safety-icon">
          <svg viewBox="0 0 24 24"><path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"/><circle cx="12" cy="7" r="4"/></svg>
        </div>
        <div class="safety-title">Overall</div>
        <p class="safety-text">Eendelige kartoverall van CIK-FIA Level 2 materiaal. Ribprotector verplicht in Nederland bij officiële races.</p>
        <div class="safety-norm">CIK-FIA Level 2 / Level R</div>
      </div>
      <div class="safety-card">
        <div class="safety-icon">
          <svg viewBox="0 0 24 24"><path d="M18 8h1a4 4 0 0 1 0 8h-1"/><path d="M2 8h16v9a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4V8z"/><line x1="6" y1="1" x2="6" y2="4"/><line x1="10" y1="1" x2="10" y2="4"/><line x1="14" y1="1" x2="14" y2="4"/></svg>
        </div>
        <div class="safety-title">Ribprotector</div>
        <p class="safety-text">Harde schaal met schuimvulling. Verplicht bij alle nationale en CIK-FIA wedstrijden. Aanraden bij elke training.</p>
        <div class="safety-norm">CIK-FIA / SNELL Rib</div>
      </div>
      <div class="safety-card">
        <div class="safety-icon">
          <svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        </div>
        <div class="safety-title">Handschoenen</div>
        <p class="safety-text">Speciale karthandschoenen met leer of kunstleer. Verhogen grip op stuurwiel en beschermen bij grondcontact.</p>
        <div class="safety-norm">CIK-FIA aanbevolen</div>
      </div>
      <div class="safety-card">
        <div class="safety-icon">
          <svg viewBox="0 0 24 24"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        </div>
        <div class="safety-title">Schoenen</div>
        <p class="safety-text">Lage kartschoenen met dunne zool voor pedaalgevoel. Beschermen enkel en voet bij omdraaien.</p>
        <div class="safety-norm">CIK-FIA homologatie</div>
      </div>
      <div class="safety-card">
        <div class="safety-icon">
          <svg viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/><path d="M8 11l3 3 5-5"/></svg>
        </div>
        <div class="safety-title">Nekbescherming</div>
        <p class="safety-text">HANS-device of neckbrace verplicht in KZ2 en hogere klassen. Sterk aanbevolen in alle klassen voor bescherming van nekwervels.</p>
        <div class="safety-norm">FIA / Hybrid 2</div>
      </div>
    </div>
  </div>
</section>

<div class="divider"></div>

<!-- FOOTER -->
<footer>
  <div class="footer-inner">
    <div class="footer-top">
      <div class="footer-brand">
        <span class="footer-logo">JB<span>-</span>KARTING</span>
        <p class="footer-desc">De complete Nederlandse kennisbank voor owner karting. Onafhankelijk en volledig gedocumenteerd voor rijders en monteurs op elk niveau.</p>
      </div>
      <div>
        <div class="footer-col-title">Overstap</div>
        <ul class="footer-links">
          <li><a href="#">Waarom switchen?</a></li>
          <li><a href="#">Instapmoment</a></li>
          <li><a href="#">Stappenplan</a></li>
          <li><a href="#">Eerste kart kopen</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-col-title">Techniek</div>
        <ul class="footer-links">
          <li><a href="#">Motoren database</a></li>
          <li><a href="#">Chassis & setup</a></li>
          <li><a href="#">Onderhoudsgidsen</a></li>
          <li><a href="#">Bandenpatronen</a></li>
        </ul>
      </div>
      <div>
        <div class="footer-col-title">Reglementen</div>
        <ul class="footer-links">
          <li><a href="#">KNAF licenties</a></li>
          <li><a href="#">Klasse-indeling</a></li>
          <li><a href="#">Vlaggenreglement</a></li>
          <li><a href="#">CIK-FIA normen</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <span class="footer-copy">© 2025 <span>JB-Karting</span>. Onafhankelijke kennisbank. Geen commerciële belangen.</span>
      <span class="footer-copy" style="font-size:0.65rem;">Gegevens zijn indicatief. Raadpleeg altijd de officiële KNAF/CIK-FIA publicaties voor wedstrijden.</span>
    </div>
  </div>
</footer>

<script>
const circuits = [
  { name: 'CRG Karting Nederland', city: 'Oldenzaal', country: 'nl', flag: '🇳🇱', length: '1.050 m', hom: 'cik' },
  { name: 'TT Circuit Assen Kart', city: 'Assen', country: 'nl', flag: '🇳🇱', length: '1.270 m', hom: 'nat' },
  { name: 'RMC Karting Lelystad', city: 'Lelystad', country: 'nl', flag: '🇳🇱', length: '920 m', hom: 'club' },
  { name: 'Kart Center Roermond', city: 'Roermond', country: 'nl', flag: '🇳🇱', length: '1.100 m', hom: 'nat' },
  { name: 'Circuit Park Assen', city: 'Assen', country: 'nl', flag: '🇳🇱', length: '880 m', hom: 'club' },
  { name: 'Karting des Fagnes', city: 'Spa, Wallonië', country: 'be', flag: '🇧🇪', length: '1.350 m', hom: 'cik' },
  { name: 'CIK Genk Karting', city: 'Genk, Limburg', country: 'be', flag: '🇧🇪', length: '1.478 m', hom: 'cik' },
  { name: 'Karting Noord Brussel', city: 'Wemmel', country: 'be', flag: '🇧🇪', length: '1.050 m', hom: 'nat' },
  { name: 'ADAC Kart Masters Mülheim', city: 'Mülheim', country: 'de', flag: '🇩🇪', length: '1.200 m', hom: 'cik' },
  { name: 'KartArena München', city: 'München', country: 'de', flag: '🇩🇪', length: '1.040 m', hom: 'nat' },
  { name: 'Circuit de la Sarthe Kart', city: 'Le Mans, FR', country: 'eu', flag: '🇫🇷', length: '1.600 m', hom: 'cik' },
  { name: 'Circuito Internazionale', city: 'Sarno, Italië', country: 'eu', flag: '🇮🇹', length: '1.400 m', hom: 'cik' },
];

function homBadge(hom) {
  const map = { cik: ['cik', 'CIK-FIA'], nat: ['nat', 'Nationaal'], club: ['club', 'Clubniveau'] };
  const [cls, label] = map[hom] || ['club', 'Club'];
  return `<span class="hom-badge hom-${cls}">${label}</span>`;
}

function renderCircuits(filter) {
  const tbody = document.getElementById('circuitsTbody');
  const rows = circuits.filter(c => filter === 'all' || c.country === filter);
  tbody.innerHTML = rows.map(c => `
    <tr>
      <td class="circuit-name">${c.flag} ${c.name}</td>
      <td>${c.city}</td>
      <td>${c.flag}</td>
      <td style="font-family:var(--font-display);font-weight:700;color:var(--white-pure)">${c.length}</td>
      <td>${homBadge(c.hom)}</td>
    </tr>
  `).join('');
}

function filterCircuits(filter, btn) {
  document.querySelectorAll('.filter-btn').forEach(b => b.classList.remove('active'));
  btn.classList.add('active');
  renderCircuits(filter);
}

function toggleMenu() {
  const menu = document.getElementById('mobileMenu');
  menu.classList.toggle('open');
}

// Smooth nav scroll behavior
window.addEventListener('scroll', () => {
  const nav = document.getElementById('nav');
  if (window.scrollY > 80) nav.style.borderBottomColor = 'rgba(232,19,42,0.5)';
  else nav.style.borderBottomColor = 'rgba(232,19,42,0.3)';
});

renderCircuits('all');
</script>
</body>
</html>
