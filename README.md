[index.html](https://github.com/user-attachments/files/27899500/index.html)
# anthropos.studio<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Anthropos Studio — Architecture d'Intérieur, Paris</title>
  <meta name="description" content="Anthropos Studio — Architecture d'intérieur à Paris. Damien Gasnier & Maxence Lecomte. Transformer les espaces industriels en lieux profondément humains." />
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,600;1,300;1,400&family=DM+Mono:ital,wght@0,300;0,400;1,300&family=Figtree:wght@300;400;500&display=swap" rel="stylesheet" />
  <style>
    *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

    :root {
      --cream: #F4F0E8;
      --ink: #1A1714;
      --rust: #8B3A2A;
      --steel: #4A4F56;
      --warm-gray: #9B9490;
      --light-line: rgba(26,23,20,0.12);
      --font-display: 'Cormorant Garamond', Georgia, serif;
      --font-mono: 'DM Mono', 'Courier New', monospace;
      --font-body: 'Figtree', sans-serif;
    }

    html { scroll-behavior: smooth; }

    body {
      background: var(--cream);
      color: var(--ink);
      font-family: var(--font-body);
      font-weight: 300;
      line-height: 1.7;
      overflow-x: hidden;
    }

    /* ── NOISE TEXTURE ── */
    body::before {
      content: '';
      position: fixed;
      inset: 0;
      background-image: url("data:image/svg+xml,%3Csvg viewBox='0 0 200 200' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.03'/%3E%3C/svg%3E");
      pointer-events: none;
      z-index: 9999;
      opacity: 0.4;
    }

    /* ── NAVIGATION ── */
    nav {
      position: fixed;
      top: 0; left: 0; right: 0;
      z-index: 100;
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 1.5rem 3rem;
      mix-blend-mode: multiply;
    }

    .nav-logo {
      font-family: var(--font-mono);
      font-size: 0.7rem;
      font-weight: 400;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--ink);
      text-decoration: none;
    }

    .nav-links {
      display: flex;
      gap: 2.5rem;
      list-style: none;
    }

    .nav-links a {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      font-weight: 400;
      letter-spacing: 0.12em;
      text-transform: uppercase;
      color: var(--steel);
      text-decoration: none;
      transition: color 0.2s;
    }

    .nav-links a:hover { color: var(--rust); }

    /* ── HERO ── */
    #hero {
      min-height: 100vh;
      display: grid;
      grid-template-columns: 1fr 1fr;
      position: relative;
      overflow: hidden;
    }

    .hero-left {
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      padding: 8rem 3rem 5rem 3rem;
      position: relative;
    }

    .hero-left::after {
      content: '';
      position: absolute;
      right: 0; top: 10%; bottom: 10%;
      width: 1px;
      background: var(--light-line);
    }

    .hero-tag {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      font-weight: 300;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--warm-gray);
      margin-bottom: 2rem;
    }

    .hero-title {
      font-family: var(--font-display);
      font-size: clamp(4rem, 7vw, 7.5rem);
      font-weight: 300;
      line-height: 0.92;
      letter-spacing: -0.02em;
      color: var(--ink);
      margin-bottom: 2.5rem;
    }

    .hero-title em {
      font-style: italic;
      color: var(--rust);
    }

    .hero-sub {
      font-family: var(--font-body);
      font-size: 0.9rem;
      font-weight: 300;
      color: var(--steel);
      max-width: 32ch;
      line-height: 1.8;
      margin-bottom: 3rem;
    }

    .hero-cta {
      display: inline-flex;
      align-items: center;
      gap: 0.75rem;
      font-family: var(--font-mono);
      font-size: 0.65rem;
      font-weight: 400;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--ink);
      text-decoration: none;
      border-bottom: 1px solid var(--ink);
      padding-bottom: 0.25rem;
      transition: color 0.2s, border-color 0.2s;
    }

    .hero-cta:hover { color: var(--rust); border-color: var(--rust); }

    .hero-cta svg { transition: transform 0.2s; }
    .hero-cta:hover svg { transform: translateX(4px); }

    .hero-right {
      position: relative;
      overflow: hidden;
    }

    .hero-right-content {
      position: absolute;
      inset: 0;
      display: flex;
      flex-direction: column;
      justify-content: center;
      align-items: center;
    }

    /* Industrial illustration */
    .hero-illustration {
      width: 100%;
      height: 100%;
      display: flex;
      align-items: center;
      justify-content: center;
      padding: 6rem 3rem;
    }

    .hero-illustration svg {
      width: 100%;
      max-width: 420px;
      opacity: 0.85;
    }

    .hero-scroll {
      position: absolute;
      bottom: 3rem;
      left: 3rem;
      font-family: var(--font-mono);
      font-size: 0.6rem;
      font-weight: 300;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--warm-gray);
      display: flex;
      align-items: center;
      gap: 1rem;
    }

    .hero-scroll::before {
      content: '';
      display: block;
      width: 2px;
      height: 40px;
      background: var(--warm-gray);
      animation: scrollline 2s ease-in-out infinite;
      transform-origin: top;
    }

    @keyframes scrollline {
      0%, 100% { transform: scaleY(1); opacity: 0.5; }
      50% { transform: scaleY(0.4); opacity: 1; }
    }

    /* ── MANIFESTO ── */
    #manifesto {
      padding: 8rem 3rem;
      max-width: 1200px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1fr 2fr;
      gap: 4rem;
      align-items: start;
      border-top: 1px solid var(--light-line);
    }

    .manifesto-label {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      font-weight: 300;
      letter-spacing: 0.2em;
      text-transform: uppercase;
      color: var(--warm-gray);
      padding-top: 0.5rem;
    }

    .manifesto-text {
      font-family: var(--font-display);
      font-size: clamp(1.6rem, 2.5vw, 2.4rem);
      font-weight: 300;
      line-height: 1.35;
      color: var(--ink);
    }

    .manifesto-text em {
      font-style: italic;
      color: var(--rust);
    }

    /* ── PROJECT SECTION ── */
    #projets {
      padding: 4rem 3rem 8rem;
      max-width: 1200px;
      margin: 0 auto;
    }

    .section-header {
      display: flex;
      align-items: baseline;
      justify-content: space-between;
      border-top: 1px solid var(--light-line);
      padding-top: 2rem;
      margin-bottom: 4rem;
    }

    .section-title {
      font-family: var(--font-display);
      font-size: clamp(2.5rem, 4vw, 4rem);
      font-weight: 300;
      color: var(--ink);
    }

    .section-count {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      font-weight: 300;
      letter-spacing: 0.15em;
      color: var(--warm-gray);
    }

    .project-card {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0;
      border: 1px solid var(--light-line);
      background: rgba(26,23,20,0.02);
      overflow: hidden;
      transition: background 0.3s;
    }

    .project-card:hover {
      background: rgba(26,23,20,0.04);
    }

    .project-visual {
      position: relative;
      background: #2A2520;
      min-height: 480px;
      display: flex;
      align-items: center;
      justify-content: center;
      overflow: hidden;
    }

    .project-visual svg {
      width: 100%;
      height: 100%;
      position: absolute;
      inset: 0;
    }

    .project-visual-label {
      position: absolute;
      bottom: 1.5rem;
      left: 1.5rem;
      font-family: var(--font-mono);
      font-size: 0.6rem;
      font-weight: 300;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: rgba(244,240,232,0.5);
    }

    .project-info {
      padding: 3.5rem;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
    }

    .project-index {
      font-family: var(--font-mono);
      font-size: 0.6rem;
      font-weight: 300;
      letter-spacing: 0.2em;
      color: var(--warm-gray);
      margin-bottom: 0.75rem;
    }

    .project-name {
      font-family: var(--font-display);
      font-size: clamp(2rem, 3vw, 3rem);
      font-weight: 300;
      line-height: 1.05;
      color: var(--ink);
      margin-bottom: 0.5rem;
    }

    .project-name em { font-style: italic; }

    .project-location {
      font-family: var(--font-mono);
      font-size: 0.65rem;
      font-weight: 300;
      letter-spacing: 0.1em;
      color: var(--warm-gray);
      margin-bottom: 2.5rem;
    }

    .project-description {
      font-size: 0.9rem;
      font-weight: 300;
      color: var(--steel);
      line-height: 1.85;
      margin-bottom: 2.5rem;
    }

    .project-meta {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 1.5rem;
      border-top: 1px solid var(--light-line);
      padding-top: 2rem;
    }

    .meta-item-label {
      font-family: var(--font-mono);
      font-size: 0.58rem;
      font-weight: 300;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--warm-gray);
      margin-bottom: 0.35rem;
    }

    .meta-item-value {
      font-family: var(--font-body);
      font-size: 0.85rem;
      font-weight: 400;
      color: var(--ink);
    }

    .project-tag {
      display: inline-block;
      font-family: var(--font-mono);
      font-size: 0.58rem;
      font-weight: 400;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      padding: 0.3rem 0.7rem;
      border: 1px solid var(--rust);
      color: var(--rust);
      margin-right: 0.5rem;
      margin-top: 0.4rem;
    }

    /* ── APPROACH ── */
    #approche {
      padding: 8rem 3rem;
      background: var(--ink);
      color: var(--cream);
    }

    .approach-inner {
      max-width: 1200px;
      margin: 0 auto;
    }

    .approach-header {
      border-top: 1px solid rgba(244,240,232,0.15);
      padding-top: 2rem;
      margin-bottom: 5rem;
      display: flex;
      align-items: baseline;
      justify-content: space-between;
    }

    .approach-title {
      font-family: var(--font-display);
      font-size: clamp(2.5rem, 4vw, 4rem);
      font-weight: 300;
      color: var(--cream);
    }

    .approach-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 0;
    }

    .approach-item {
      padding: 2.5rem;
      border: 1px solid rgba(244,240,232,0.1);
    }

    .approach-item:not(:first-child) {
      border-left: none;
    }

    .approach-num {
      font-family: var(--font-mono);
      font-size: 0.6rem;
      font-weight: 300;
      letter-spacing: 0.2em;
      color: var(--rust);
      margin-bottom: 1.5rem;
    }

    .approach-item-title {
      font-family: var(--font-display);
      font-size: 1.6rem;
      font-weight: 300;
      color: var(--cream);
      margin-bottom: 1rem;
      line-height: 1.15;
    }

    .approach-item-title em { font-style: italic; }

    .approach-item-text {
      font-size: 0.85rem;
      font-weight: 300;
      color: rgba(244,240,232,0.6);
      line-height: 1.85;
    }

    /* ── TEAM ── */
    #equipe {
      padding: 8rem 3rem;
      max-width: 1200px;
      margin: 0 auto;
    }

    .team-header {
      border-top: 1px solid var(--light-line);
      padding-top: 2rem;
      margin-bottom: 5rem;
    }

    .team-title {
      font-family: var(--font-display);
      font-size: clamp(2.5rem, 4vw, 4rem);
      font-weight: 300;
      color: var(--ink);
    }

    .team-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 0;
      border: 1px solid var(--light-line);
    }

    .team-member {
      padding: 3.5rem;
    }

    .team-member:first-child {
      border-right: 1px solid var(--light-line);
    }

    .member-initial {
      width: 64px;
      height: 64px;
      border: 1px solid var(--light-line);
      display: flex;
      align-items: center;
      justify-content: center;
      font-family: var(--font-display);
      font-size: 1.5rem;
      font-weight: 300;
      font-style: italic;
      color: var(--rust);
      margin-bottom: 2rem;
    }

    .member-name {
      font-family: var(--font-display);
      font-size: 2rem;
      font-weight: 300;
      color: var(--ink);
      margin-bottom: 0.25rem;
    }

    .member-role {
      font-family: var(--font-mono);
      font-size: 0.62rem;
      font-weight: 300;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: var(--warm-gray);
      margin-bottom: 2rem;
    }

    .member-bio {
      font-size: 0.9rem;
      font-weight: 300;
      color: var(--steel);
      line-height: 1.85;
    }

    /* ── CONTACT ── */
    #contact {
      padding: 8rem 3rem;
      background: var(--ink);
      color: var(--cream);
    }

    .contact-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6rem;
      align-items: end;
    }

    .contact-big {
      font-family: var(--font-display);
      font-size: clamp(3rem, 6vw, 6rem);
      font-weight: 300;
      line-height: 0.95;
      color: var(--cream);
    }

    .contact-big em { font-style: italic; color: var(--rust); }

    .contact-details {
      padding-top: 4rem;
    }

    .contact-line {
      border-top: 1px solid rgba(244,240,232,0.12);
      padding: 1.5rem 0;
      display: flex;
      justify-content: space-between;
      align-items: baseline;
    }

    .contact-line-label {
      font-family: var(--font-mono);
      font-size: 0.6rem;
      font-weight: 300;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: rgba(244,240,232,0.4);
    }

    .contact-line-value {
      font-family: var(--font-body);
      font-size: 0.9rem;
      font-weight: 300;
      color: var(--cream);
    }

    .contact-line-value a {
      color: var(--cream);
      text-decoration: none;
      border-bottom: 1px solid rgba(244,240,232,0.2);
      transition: border-color 0.2s;
    }

    .contact-line-value a:hover { border-color: var(--rust); color: #c4614f; }

    /* ── FOOTER ── */
    footer {
      background: var(--ink);
      border-top: 1px solid rgba(244,240,232,0.08);
      padding: 2rem 3rem;
      display: flex;
      align-items: center;
      justify-content: space-between;
      max-width: 100%;
    }

    .footer-logo {
      font-family: var(--font-mono);
      font-size: 0.62rem;
      font-weight: 300;
      letter-spacing: 0.15em;
      text-transform: uppercase;
      color: rgba(244,240,232,0.35);
    }

    .footer-copy {
      font-family: var(--font-mono);
      font-size: 0.58rem;
      font-weight: 300;
      letter-spacing: 0.1em;
      color: rgba(244,240,232,0.2);
    }

    /* ── ANIMATIONS ── */
    .reveal {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.8s ease, transform 0.8s ease;
    }

    .reveal.visible {
      opacity: 1;
      transform: none;
    }

    /* ── RESPONSIVE ── */
    @media (max-width: 900px) {
      nav { padding: 1.25rem 1.5rem; }
      .nav-links { gap: 1.5rem; }

      #hero { grid-template-columns: 1fr; min-height: auto; }
      .hero-left { padding: 7rem 1.5rem 3rem; }
      .hero-left::after { display: none; }
      .hero-right { min-height: 340px; }
      .hero-illustration { padding: 2rem 1.5rem; }

      #manifesto { grid-template-columns: 1fr; gap: 2rem; padding: 4rem 1.5rem; }

      #projets { padding: 4rem 1.5rem; }
      .project-card { grid-template-columns: 1fr; }
      .project-visual { min-height: 280px; }
      .project-info { padding: 2rem 1.5rem; }

      #approche { padding: 5rem 1.5rem; }
      .approach-grid { grid-template-columns: 1fr; }
      .approach-item:not(:first-child) { border-left: 1px solid rgba(244,240,232,0.1); border-top: none; }

      #equipe { padding: 5rem 1.5rem; }
      .team-grid { grid-template-columns: 1fr; }
      .team-member:first-child { border-right: none; border-bottom: 1px solid var(--light-line); }
      .team-member { padding: 2.5rem 1.5rem; }

      #contact { padding: 5rem 1.5rem; }
      .contact-inner { grid-template-columns: 1fr; gap: 3rem; }

      footer { padding: 1.5rem; flex-direction: column; gap: 0.75rem; text-align: center; }
    }
  </style>
</head>
<body>

<!-- NAVIGATION -->
<nav>
  <a href="#" class="nav-logo">Anthropos Studio</a>
  <ul class="nav-links">
    <li><a href="#projets">Projets</a></li>
    <li><a href="#approche">Approche</a></li>
    <li><a href="#equipe">Équipe</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-left">
    <p class="hero-tag">Paris — Architecture d'Intérieur</p>
    <h1 class="hero-title">
      Anthropos<br>
      <em>Studio</em>
    </h1>
    <p class="hero-sub">
      Rendre la machine humaine.<br>
      Transformer la structure en sensibilité,<br>
      l'industrie en intimité.
    </p>
    <a href="#projets" class="hero-cta">
      Voir les projets
      <svg width="16" height="10" viewBox="0 0 16 10" fill="none">
        <path d="M1 5h14M10 1l4 4-4 4" stroke="currentColor" stroke-width="1.2" stroke-linecap="round" stroke-linejoin="round"/>
      </svg>
    </a>
    <div class="hero-scroll">Défiler</div>
  </div>
  <div class="hero-right">
    <div class="hero-illustration">
      <!-- Industrial architectural illustration: sous-station facade -->
      <svg viewBox="0 0 400 480" fill="none" xmlns="http://www.w3.org/2000/svg">
        <!-- Sky / background -->
        <rect width="400" height="480" fill="#1A1714"/>

        <!-- Ground line -->
        <line x1="0" y1="420" x2="400" y2="420" stroke="#3A3530" stroke-width="1"/>

        <!-- Building body -->
        <rect x="50" y="120" width="300" height="300" fill="#2A2520"/>
        <rect x="50" y="120" width="300" height="300" stroke="#4A4540" stroke-width="1"/>

        <!-- Facade iron structure grid (vertical) -->
        <line x1="110" y1="120" x2="110" y2="420" stroke="#3A3530" stroke-width="0.8"/>
        <line x1="170" y1="120" x2="170" y2="420" stroke="#3A3530" stroke-width="0.8"/>
        <line x1="230" y1="120" x2="230" y2="420" stroke="#3A3530" stroke-width="0.8"/>
        <line x1="290" y1="120" x2="290" y2="420" stroke="#3A3530" stroke-width="0.8"/>

        <!-- Facade horizontal lines -->
        <line x1="50" y1="185" x2="350" y2="185" stroke="#3A3530" stroke-width="0.8"/>
        <line x1="50" y1="250" x2="350" y2="250" stroke="#3A3530" stroke-width="0.8"/>
        <line x1="50" y1="315" x2="350" y2="315" stroke="#3A3530" stroke-width="0.8"/>
        <line x1="50" y1="380" x2="350" y2="380" stroke="#3A3530" stroke-width="0.8"/>

        <!-- Large glazed panels (translucent iron facade - Paul Friesé style) -->
        <rect x="55" y="125" width="50" height="55" fill="#1E3040" opacity="0.7"/>
        <rect x="115" y="125" width="50" height="55" fill="#1E3040" opacity="0.7"/>
        <rect x="175" y="125" width="50" height="55" fill="#1E3040" opacity="0.7"/>
        <rect x="235" y="125" width="50" height="55" fill="#1E3040" opacity="0.7"/>
        <rect x="295" y="125" width="50" height="55" fill="#1E3040" opacity="0.7"/>

        <!-- Glass shine on top panels -->
        <rect x="55" y="125" width="50" height="55" fill="url(#glassGrad)" opacity="0.3"/>
        <rect x="115" y="125" width="50" height="55" fill="url(#glassGrad)" opacity="0.3"/>
        <rect x="175" y="125" width="50" height="55" fill="url(#glassGrad)" opacity="0.2"/>
        <rect x="235" y="125" width="50" height="55" fill="url(#glassGrad)" opacity="0.3"/>
        <rect x="295" y="125" width="50" height="55" fill="url(#glassGrad)" opacity="0.3"/>

        <!-- Mid panels -->
        <rect x="55" y="190" width="50" height="55" fill="#141E2A" opacity="0.6"/>
        <rect x="115" y="190" width="50" height="55" fill="#141E2A" opacity="0.6"/>
        <rect x="175" y="190" width="50" height="55" fill="#8B3A2A" opacity="0.12"/>
        <rect x="235" y="190" width="50" height="55" fill="#141E2A" opacity="0.6"/>
        <rect x="295" y="190" width="50" height="55" fill="#141E2A" opacity="0.6"/>

        <!-- Lower panels solid -->
        <rect x="55" y="255" width="50" height="55" fill="#1A1714" opacity="0.8"/>
        <rect x="115" y="255" width="50" height="55" fill="#1A1714" opacity="0.8"/>
        <rect x="175" y="255" width="50" height="55" fill="#1A1714" opacity="0.8"/>
        <rect x="235" y="255" width="50" height="55" fill="#1A1714" opacity="0.8"/>
        <rect x="295" y="255" width="50" height="55" fill="#1A1714" opacity="0.8"/>

        <!-- Entry portal (large door) -->
        <rect x="155" y="320" width="90" height="100" fill="#0E0C0A"/>
        <rect x="155" y="320" width="90" height="100" stroke="#3A3530" stroke-width="0.8"/>
        <!-- Door arch -->
        <path d="M155 340 Q200 310 245 340" stroke="#4A4540" stroke-width="0.8" fill="none"/>
        <!-- Door panels -->
        <line x1="200" y1="320" x2="200" y2="420" stroke="#2A2520" stroke-width="0.8"/>
        <rect x="162" y="355" width="32" height="45" fill="#161310" stroke="#2A2520" stroke-width="0.5"/>
        <rect x="206" y="355" width="32" height="45" fill="#161310" stroke="#2A2520" stroke-width="0.5"/>

        <!-- Roofline lanternaux (glazed skylights) -->
        <rect x="90" y="95" width="50" height="28" fill="#1E3040" stroke="#4A4540" stroke-width="0.8"/>
        <rect x="260" y="95" width="50" height="28" fill="#1E3040" stroke="#4A4540" stroke-width="0.8"/>
        <!-- Lanterneau details -->
        <line x1="115" y1="95" x2="115" y2="123" stroke="#3A3530" stroke-width="0.5"/>
        <line x1="285" y1="95" x2="285" y2="123" stroke="#3A3530" stroke-width="0.5"/>
        <!-- Lanterneau glow -->
        <rect x="91" y="96" width="48" height="26" fill="#8B3A2A" opacity="0.06"/>
        <rect x="261" y="96" width="48" height="26" fill="#8B3A2A" opacity="0.06"/>

        <!-- Cornice top -->
        <rect x="45" y="115" width="310" height="8" fill="#2A2520" stroke="#4A4540" stroke-width="0.8"/>

        <!-- Iron column capitals -->
        <rect x="48" y="113" width="8" height="312" fill="#1A1714"/>
        <rect x="344" y="113" width="8" height="312" fill="#1A1714"/>

        <!-- Small accent light (human warmth) -->
        <circle cx="200" cy="370" r="3" fill="#8B3A2A" opacity="0.6"/>
        <circle cx="200" cy="370" r="8" fill="#8B3A2A" opacity="0.08"/>

        <!-- Street level details -->
        <rect x="0" y="420" width="400" height="60" fill="#131110"/>
        <line x1="0" y1="420" x2="400" y2="420" stroke="#2A2520" stroke-width="1"/>

        <!-- Pavement lines -->
        <line x1="50" y1="435" x2="350" y2="435" stroke="#1E1B18" stroke-width="1"/>

        <!-- Text label on building -->
        <text x="200" y="78" font-family="'DM Mono', monospace" font-size="7" fill="#4A4540" text-anchor="middle" letter-spacing="3">14 AVENUE PARMENTIER · PARIS XIe</text>

        <defs>
          <linearGradient id="glassGrad" x1="0" y1="0" x2="0" y2="1">
            <stop offset="0%" stop-color="#B8D4E8" stop-opacity="0.4"/>
            <stop offset="100%" stop-color="#1E3040" stop-opacity="0"/>
          </linearGradient>
        </defs>
      </svg>
    </div>
  </div>
</section>

<!-- MANIFESTO -->
<section id="manifesto">
  <p class="manifesto-label reveal">Notre conviction</p>
  <blockquote class="manifesto-text reveal" style="transition-delay: 0.15s;">
    Les bâtiments industriels portent en eux une <em>mémoire du geste humain</em> — 
    la machine servait l'homme, nous la faisons parler à nouveau. 
    Chaque projet est une conversation entre la structure et la vie qui l'habite.
  </blockquote>
</section>

<!-- PROJETS -->
<section id="projets">
  <div class="section-header reveal">
    <h2 class="section-title">Projets</h2>
    <span class="section-count">01 / 01</span>
  </div>

  <div class="project-card reveal">
    <!-- Visual -->
    <div class="project-visual">
      <!-- Interior view illustration: la salle des machines reconvertie -->
      <svg viewBox="0 0 520 600" fill="none" xmlns="http://www.w3.org/2000/svg" preserveAspectRatio="xMidYMid slice">
        <rect width="520" height="600" fill="#1E1A17"/>

        <!-- Concrete floor -->
        <rect x="0" y="460" width="520" height="140" fill="#141210"/>
        <line x1="0" y1="460" x2="520" y2="460" stroke="#2A2520" stroke-width="1.5"/>
        <!-- Floor lines perspective -->
        <line x1="260" y1="460" x2="0" y2="600" stroke="#1E1B18" stroke-width="0.7"/>
        <line x1="260" y1="460" x2="520" y2="600" stroke="#1E1B18" stroke-width="0.7"/>
        <line x1="260" y1="460" x2="130" y2="600" stroke="#1E1B18" stroke-width="0.5"/>
        <line x1="260" y1="460" x2="390" y2="600" stroke="#1E1B18" stroke-width="0.5"/>

        <!-- Triple-height interior space -->
        <!-- Rear wall -->
        <rect x="60" y="60" width="400" height="400" fill="#181512"/>
        <!-- Ceiling structure -->
        <rect x="0" y="0" width="520" height="65" fill="#131110"/>

        <!-- Steel beams structure (triple height nave) -->
        <!-- Main horizontal beams -->
        <rect x="60" y="155" width="400" height="6" fill="#2A2520"/>
        <rect x="60" y="270" width="400" height="6" fill="#2A2520"/>
        <rect x="60" y="385" width="400" height="6" fill="#2A2520"/>

        <!-- Vertical columns -->
        <rect x="60" y="60" width="8" height="400" fill="#222018"/>
        <rect x="452" y="60" width="8" height="400" fill="#222018"/>
        <rect x="190" y="60" width="6" height="400" fill="#1E1C18"/>
        <rect x="324" y="60" width="6" height="400" fill="#1E1C18"/>

        <!-- Lanternaux skylights (top) letting in warm light -->
        <rect x="100" y="10" width="100" height="55" fill="#8B3A2A" opacity="0.15"/>
        <rect x="320" y="10" width="100" height="55" fill="#8B3A2A" opacity="0.15"/>
        <!-- Skylight grid pattern -->
        <line x1="150" y1="10" x2="150" y2="65" stroke="#3A3530" stroke-width="0.6"/>
        <line x1="370" y1="10" x2="370" y2="65" stroke="#3A3530" stroke-width="0.6"/>
        <line x1="100" y1="37" x2="200" y2="37" stroke="#3A3530" stroke-width="0.6"/>
        <line x1="320" y1="37" x2="420" y2="37" stroke="#3A3530" stroke-width="0.6"/>

        <!-- Warm light shafts from skylights -->
        <path d="M100 65 L60 460 L200 460 L200 65Z" fill="#8B3A2A" opacity="0.04"/>
        <path d="M320 65 L320 460 L460 460 L420 65Z" fill="#8B3A2A" opacity="0.04"/>

        <!-- Interior glazed facade panels -->
        <rect x="68" y="65" width="116" height="85" fill="#1E3040" opacity="0.4"/>
        <rect x="68" y="160" width="116" height="105" fill="#141E2A" opacity="0.3"/>
        <rect x="336" y="65" width="116" height="85" fill="#1E3040" opacity="0.4"/>
        <rect x="336" y="160" width="116" height="105" fill="#141E2A" opacity="0.3"/>

        <!-- Central open space (reconverted warm interior) -->
        <rect x="196" y="65" width="128" height="390" fill="#201C18"/>

        <!-- Human presence: a warm light source / lamp interior -->
        <rect x="220" y="310" width="80" height="2" fill="#8B3A2A" opacity="0.5"/>
        <rect x="256" y="230" width="8" height="82" fill="#5A3020" opacity="0.4"/>
        <!-- Pendant lamp glow -->
        <ellipse cx="260" cy="228" rx="16" ry="10" fill="#8B3A2A" opacity="0.25"/>
        <ellipse cx="260" cy="228" rx="8" ry="5" fill="#c4614f" opacity="0.3"/>

        <!-- Human silhouette (two people in conversation) -->
        <ellipse cx="230" cy="435" rx="9" ry="9" fill="#2A2218"/>
        <rect x="222" y="444" width="16" height="20" rx="2" fill="#2A2218"/>
        <ellipse cx="285" cy="432" rx="9" ry="9" fill="#2A2218"/>
        <rect x="277" y="441" width="16" height="22" rx="2" fill="#2A2218"/>

        <!-- Interior details: exposed concrete texture suggestion -->
        <line x1="68" y1="275" x2="190" y2="275" stroke="#1E1B18" stroke-width="0.5"/>
        <line x1="330" y1="275" x2="452" y2="275" stroke="#1E1B18" stroke-width="0.5"/>
        <line x1="68" y1="390" x2="190" y2="390" stroke="#1E1B18" stroke-width="0.5"/>
        <line x1="330" y1="390" x2="452" y2="390" stroke="#1E1B18" stroke-width="0.5"/>

        <!-- Accent: warm rust glow at ground level -->
        <rect x="0" y="440" width="520" height="20" fill="#8B3A2A" opacity="0.05"/>
      </svg>
      <span class="project-visual-label">Vue intérieure · Salle des machines</span>
    </div>

    <!-- Info -->
    <div class="project-info">
      <div>
        <p class="project-index">Projet 01</p>
        <h3 class="project-name">Sous-Station<br><em>Voltaire</em></h3>
        <p class="project-location">14, avenue Parmentier · Paris XIe</p>
        <p class="project-description">
          Construite en 1908 par l'architecte Paul Friesé, cette ancienne sous-station 
          électrique de la RATP porte en elle la mémoire des grandes heures industrielles 
          parisiennes. Sa structure en acier, sa triple hauteur — l'ancienne salle des machines — 
          et ses lanterneaux de toiture en font un espace d'une rare qualité spatiale.
        </p>
        <p class="project-description">
          Notre intervention part du côté machine du lieu pour le rendre plus humain. 
          Plutôt que d'effacer la structure, nous la révélons, la dialoguons avec des 
          matières chaudes — bois naturel, textile, lumière dorée — pour créer un 
          intérieur qui réconcilie l'échelle industrielle avec l'intime.
        </p>
        <div style="margin-top: 1.5rem;">
          <span class="project-tag">Rénovation</span>
          <span class="project-tag">Patrimoine industriel</span>
          <span class="project-tag">Paris XIe</span>
        </div>
      </div>

      <div class="project-meta">
        <div class="meta-item">
          <p class="meta-item-label">Localisation</p>
          <p class="meta-item-value">Paris, 11e arr.</p>
        </div>
        <div class="meta-item">
          <p class="meta-item-label">Programme</p>
          <p class="meta-item-value">Architecture d'intérieur</p>
        </div>
        <div class="meta-item">
          <p class="meta-item-label">Bâtiment</p>
          <p class="meta-item-value">Paul Friesé, 1908</p>
        </div>
        <div class="meta-item">
          <p class="meta-item-label">Statut</p>
          <p class="meta-item-value">En cours</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- APPROCHE -->
<section id="approche">
  <div class="approach-inner">
    <div class="approach-header reveal">
      <h2 class="approach-title">Notre approche</h2>
    </div>
    <div class="approach-grid">
      <div class="approach-item reveal">
        <p class="approach-num">01</p>
        <h3 class="approach-item-title">Écouter<br><em>la structure</em></h3>
        <p class="approach-item-text">
          Chaque espace a une logique, une mémoire. Avant de projeter, nous lisons 
          ce qui existe — matériaux, lumières, proportions — pour comprendre ce que 
          le bâtiment veut devenir.
        </p>
      </div>
      <div class="approach-item reveal" style="transition-delay: 0.12s;">
        <p class="approach-num">02</p>
        <h3 class="approach-item-title">Dialoguer<br><em>les contraires</em></h3>
        <p class="approach-item-text">
          Béton brut et textile doux. Acier et bois. Hauteur et intimité. 
          Nos projets naissent de ces tensions. L'anthropos — l'humain — 
          se révèle toujours dans la friction entre la machine et le vivant.
        </p>
      </div>
      <div class="approach-item reveal" style="transition-delay: 0.24s;">
        <p class="approach-num">03</p>
        <h3 class="approach-item-title">Habiter<br><em>le temps</em></h3>
        <p class="approach-item-text">
          Un espace réussi vieillit bien. Nous choisissons des matières durables, 
          évolutives, qui portent les traces du vécu sans s'user. 
          Le projet doit s'inscrire dans la durée de celui qui l'habite.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- EQUIPE -->
<section id="equipe">
  <div class="team-header reveal">
    <h2 class="team-title">L'équipe</h2>
  </div>
  <div class="team-grid reveal" style="transition-delay: 0.1s;">
    <div class="team-member">
      <div class="member-initial">D</div>
      <h3 class="member-name">Damien Gasnier</h3>
      <p class="member-role">Associé fondateur · Architecture d'intérieur</p>
      <p class="member-bio">
        Damien oriente la vision créative du studio, avec une sensibilité particulière 
        pour les espaces à forte charge patrimoniale. Il croit que la beauté d'un intérieur 
        réside dans sa capacité à révéler ce qui préexistait — la lumière, la structure, 
        la mémoire du lieu. Basé à Paris, il travaille à l'échelle de la ville autant 
        qu'à celle du détail.
      </p>
    </div>
    <div class="team-member">
      <div class="member-initial">M</div>
      <h3 class="member-name">Maxence Lecomte</h3>
      <p class="member-role">Associé fondateur · Architecture d'intérieur</p>
      <p class="member-bio">
        Maxence apporte au studio une expertise technique rigoureuse et un œil pour 
        les matériaux. Il conçoit chaque intervention comme un dialogue entre le 
        programme et le contexte, cherchant la juste mesure entre transformation et 
        respect de l'existant. Sa pratique est marquée par une attention au corps, 
        à la manière dont on habite physiquement un espace.
      </p>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="contact-inner">
    <div class="reveal">
      <h2 class="contact-big">
        Un projet<br>
        en <em>tête&nbsp;?</em>
      </h2>
    </div>
    <div class="contact-details reveal" style="transition-delay: 0.15s;">
      <div class="contact-line">
        <span class="contact-line-label">Studio</span>
        <span class="contact-line-value">Anthropos Studio</span>
      </div>
      <div class="contact-line">
        <span class="contact-line-label">Email</span>
        <span class="contact-line-value">
          <a href="mailto:contact@anthropos-studio.fr">contact@anthropos-studio.fr</a>
        </span>
      </div>
      <div class="contact-line">
        <span class="contact-line-label">Localisation</span>
        <span class="contact-line-value">Paris, France</span>
      </div>
      <div class="contact-line">
        <span class="contact-line-label">Instagram</span>
        <span class="contact-line-value">
          <a href="https://instagram.com/anthroposstudio" target="_blank" rel="noopener">@anthroposstudio</a>
        </span>
      </div>
    </div>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span class="footer-logo">Anthropos Studio — Paris</span>
  <span class="footer-copy">© 2025 Damien Gasnier & Maxence Lecomte</span>
</footer>

<script>
  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(e => {
      if (e.isIntersecting) {
        e.target.classList.add('visible');
        observer.unobserve(e.target);
      }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -40px 0px' });

  reveals.forEach(el => observer.observe(el));

  // Nav background on scroll
  const nav = document.querySelector('nav');
  window.addEventListener('scroll', () => {
    if (window.scrollY > 60) {
      nav.style.background = 'rgba(244,240,232,0.92)';
      nav.style.backdropFilter = 'blur(12px)';
      nav.style.mixBlendMode = 'normal';
      nav.style.borderBottom = '1px solid rgba(26,23,20,0.08)';
    } else {
      nav.style.background = '';
      nav.style.backdropFilter = '';
      nav.style.mixBlendMode = 'multiply';
      nav.style.borderBottom = '';
    }
  });
</script>
</body>
</html>
Premier commit — site Anthropos Studio
