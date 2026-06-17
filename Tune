<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>TunePak Music | Independent Sound Recording Rights Holder</title>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet" 
  <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
  <style>
    /
    :root {
      --gg-info-display: none !important;
      --bg: #050505;
      --card-bg: #0b0b0f;
      --text: #ffffff;
      --muted: #a0a0aa;
      --red: #c01c28;
      --red-hover: #a01520;
      --gold: #d8b46a;
      --border: rgba(255, 255, 255, 0.08);
    }

    .goog-inline-block, 
    [aria-label="Report abuse"], 
    [title="Report abuse"], 
    .gc-bubbledefault,
    div[id*="abuse"],
    a[href*="abuse"] { 
      display: none !important; 
      visibility: hidden !important;
      height: 0 !important;
      width: 0 !important;
      opacity: 0 !important;
      pointer-events: none !important;
    }
    
{ box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    
    body {
      font-family: 'Inter', sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.6;
      background-image: 
        radial-gradient(circle at top left, rgba(192, 28, 40, 0.15), transparent 35%),
        radial-gradient(circle at 80% 20%, rgba(216, 180, 106, 0.04), transparent 30%);
      background-attachment: fixed;
    }

    .container {
      max-width: 1280px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Navbar */
    .navbar {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 24px 0;
      border-bottom: 1px solid var(--border);
      position: sticky;
      top: 0;
      background: rgba(5, 5, 5, 0.85);
      backdrop-filter: blur(12px);
      z-index: 100;
    }
    .logo {
      font-size: 26px;
      font-weight: 800;
      letter-spacing: -0.5px;
      display: flex;
      flex-direction: column;
      line-height: 1;
    }
    .logo span {
      font-size: 9px;
      letter-spacing: 5px;
      color: var(--muted);
      margin-top: 5px;
      font-weight: 500;
    }
    .nav-links {
      display: flex;
      gap: 28px;
    }
    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 14px;
      font-weight: 500;
      transition: color 0.3s;
    }
    .nav-links a:hover { color: var(--text); }
    .nav-links a.active { color: var(--red); }
    
    /* Buttons */
    .btn {
      padding: 12px 24px;
      border-radius: 6px;
      font-size: 14px;
      font-weight: 600;
      text-decoration: none;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 10px;
      transition: all 0.3s ease;
      border: none;
    }
    .btn-red {
      background: linear-gradient(135deg, var(--red), #8f0f28);
      color: white;
    }
    .btn-red:hover {
      transform: translateY(-2px);
      box-shadow: 0 4px 15px rgba(192, 28, 40, 0.3);
    }
    .btn-outline-gold {
      background-color: transparent;
      color: var(--gold);
      border: 1px solid var(--gold);
    }
    .btn-outline-gold:hover {
      background-color: rgba(216, 180, 106, 0.08);
      transform: translateY(-2px);
    }

    /* Hero Section */
    .hero {
      display: grid;
      grid-template-columns: 1.1fr 0.9fr;
      gap: 40px;
      padding: 80px 0 60px 0;
      align-items: center;
    }
    .hero-content { max-width: 620px; }
    .eyebrow {
      font-size: 11px;
      text-transform: uppercase;
      letter-spacing: 2px;
      color: var(--gold);
      display: flex;
      align-items: center;
      gap: 12px;
      margin-bottom: 24px;
      font-weight: 600;
    }
    .eyebrow::before {
      content: ''; width: 30px; height: 1px; background-color: var(--gold);
    }
    .hero h1 {
      font-size: 54px;
      line-height: 1.15;
      margin-bottom: 24px;
      font-weight: 700;
      letter-spacing: -1px;
    }
    .hero h1 .text-red { color: var(--red); }
    .hero p {
      color: var(--muted);
      font-size: 16px;
      margin-bottom: 36px;
      line-height: 1.7;
    }
    .hero-actions { display: flex; gap: 16px; flex-wrap: wrap; }
    
    /* Studio Visual Box */
    .hero-image-container {
      position: relative;
      border-radius: 12px;
      overflow: hidden;
      border: 1px solid var(--border);
      box-shadow: 0 25px 60px rgba(0,0,0,0.6);
    }
    .hero-image-placeholder {
      width: 100%;
      height: 380px;
      background: linear-gradient(135deg, #0f0a0c 0%, #050505 100%);
      position: relative;
      display: flex;
      justify-content: center;
      align-items: center;
      background-image: radial-gradient(circle at center, rgba(192, 28, 40, 0.12) 0%, transparent 75%);
    }
    .studio-neon-line {
      position: absolute; top: 10%; bottom: 10%; width: 1px;
      background: linear-gradient(to bottom, transparent, var(--red), transparent);
      opacity: 0.6;
    }
    .studio-neon-line.left { left: 15%; }
    .studio-neon-line.right { right: 15%; }
    .inner-logo {
      font-size: 42px; font-weight: 800; letter-spacing: -1px; text-align: center; line-height: 1;
    }
    .inner-logo span {
      display: block; font-size: 11px; letter-spacing: 8px; color: var(--muted); margin-top: 6px;
    }
    
    /* Features Grid */
    .features {
      display: grid;
      grid-template-columns: repeat(4, 1fr);
      gap: 16px;
      padding: 40px 0 60px 0;
    }
    .feature-card {
      background-color: var(--card-bg);
      border: 1px solid var(--border);
      border-radius: 8px;
      padding: 24px 20px;
      display: flex;
      gap: 16px;
      align-items: flex-start;
    }
    .feature-icon {
      width: 40px; height: 40px;
      background-color: rgba(192, 28, 40, 0.1);
      border-radius: 50%;
      display: flex; justify-content: center; align-items: center;
      color: var(--red); font-size: 16px; flex-shrink: 0;
      border: 1px solid rgba(192, 28, 40, 0.25);
    }
    .feature-content h3 { font-size: 20px; margin-bottom: 4px; font-weight: 700; }
    .feature-content .sub-title { color: #ffffff; font-size: 14px; font-weight: 600; margin-bottom: 6px; }
    .feature-content p { font-size: 13px; color: var(--muted); line-height: 1.4; }

    /* Main Sections Layout */
    .section-block {
      padding: 60px 0;
      border-top: 1px solid var(--border);
    }
    .section-title {
      font-size: 28px;
      margin-bottom: 24px;
      font-weight: 700;
    }
    .section-title span { color: var(--red); }
    
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 40px;
    }
    
    .text-block p {
      color: var(--muted);
      font-size: 15px;
      margin-bottom: 18px;
      line-height: 1.75;
    }

    /* Compliance & Operations Card Grid */
    .ops-grid {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 20px;
    }
    .ops-card {
      background: var(--card-bg);
      border: 1px solid var(--border);
      padding: 24px;
      border-radius: 8px;
    }
    .ops-card h4 {
      font-size: 16px;
      color: var(--gold);
      margin-bottom: 10px;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .ops-card p {
      font-size: 13.5px;
      color: var(--muted);
      line-height: 1.6;
    }

    /* Contact channels block */
    .contact-list {
      display: flex;
      flex-direction: column;
      gap: 16px;
    }
    .contact-item {
      display: flex;
      align-items: center;
      gap: 16px;
    }
    .contact-info {
      display: flex;
      justify-content: space-between;
      width: 100%;
      border-bottom: 1px solid rgba(255,255,255,0.03);
      padding-bottom: 10px;
    }
    .contact-title { font-size: 14px; font-weight: 500; }
    .contact-email { font-size: 14px; color: var(--muted); font-family: monospace; }

    footer {
      padding: 30px 0;
      border-top: 1px solid var(--border);
      color: var(--muted);
      font-size: 13px;
      text-align: center;
    }

    @media (max-width: 1024px) {
      .hero, .grid-2, .ops-grid { grid-template-columns: 1fr; }
      .features { grid-template-columns: repeat(2, 1fr); }
    }
    @media (max-width: 640px) {
      .features { grid-template-columns: 1fr; }
      .nav-links { display: none; }
      .hero h1 { font-size: 36px; }
    }
  </style>
</head>
<body>

  <div class="container">
    <nav class="navbar">
      <div class="logo">
        TunePak
        <span>M U S I C</span>
      </div>
      <div class="nav-links">
        <a href="#about">About Us</a>
        <a href="#operations">Operations & Chain</a>
        <a href="#compliance">Compliance</a>
        <a href="#contact">Contact</a>
      </div>
      <a href="#contact" class="btn btn-red">Get in Touch</a>
    </nav>

    <section class="hero">
      <div class="hero-content">
        <div class="eyebrow">Independent Sound Recording Rights Holder</div>
        <h1>
          Preserving Legacy.<br/>
          <span class="text-red">Delivering Value.</span>
        </h1>
        <p>
          TunePak Music is an independent sound recording rights holder managing an extensive legacy catalog of over 10,000 master recordings. We protect sound recording copyrights, support long-term heritage administration, and streamline professional delivery across digital networks worldwide.
        </p>
        <div class="hero-actions">
          <a href="#about" class="btn btn-red">Explore Corporate Structure &nbsp;<i class="fa-solid fa-arrow-right"></i></a>
          <a href="#contact" class="btn btn-outline-gold">Licensing Inquiries &nbsp;<i class="fa-regular fa-file-lines"></i></a>
        </div>
      </div>
      
      <div class="hero-image-container">
        <div class="hero-image-placeholder">
          <div class="studio-neon-line left"></div>
          <div class="studio-neon-line right"></div>
          <div class="inner-logo">
            TunePak
            <span>M U S I C</span>
          </div>
        </div>
      </div>
    </section>

    <section class="features">
      <div class="feature-card">
        <div class="feature-icon"><i class="fa-solid fa-music"></i></div>
        <div class="feature-content">
          <h3>10,000+</h3>
          <div class="sub-title">Tracks in Catalog</div>
          <p>Diverse collection of traditional and master recordings.</p>
        </div>
      </div>
      <div class="feature-card">
        <div class="feature-icon"><i class="fa-solid fa-shield-halved"></i></div>
        <div class="feature-content">
          <h3>Rights Management</h3>
          <p>Ensuring copyright & neighboring rights are structurally safeguarded.</p>
        </div>
      </div>
      <div class="feature-card">
        <div class="feature-icon"><i class="fa-solid fa-globe"></i></div>
        <div class="feature-content">
          <h3>Global Delivery</h3>
          <p>Engineered to deliver High Fidelity ingestion across B2B platforms.</p>
        </div>
      </div>
      <div class="feature-card">
        <div class="feature-icon"><i class="fa-solid fa-users"></i></div>
        <div class="feature-content">
          <h3>Catalog Stewardship</h3>
          <p>Honoring legacy repertoire with administrative precision.</p>
        </div>
      </div>
    </section>

    <section class="section-block" id="about">
      <div class="grid-2">
        <div class="text-block">
          <h2 class="section-title">About <span>TunePak Music</span></h2>
          <p>
            TunePak Music, operating as an independent sound recording rights holder, is proud to manage and represent a vast, culturally significant, and diverse catalog of music. With over 10,000 tracks at our disposal, we have solidified our presence within the music industry and continue to contribute heavily to the ever evolving landscape of sound recording and preservation.
          </p>
          <p>
            Alongside serving as a structured catalog administrator, TunePak Music has invested and continues to invest substantial sums of money, as well as considerable time, effort, and creative talent, to structurally acquire, manage, and verify exclusive sound recording copyrights.
          </p>
          <p>
            Our commitment to our craft is evident as we diligently maintain our operational role in the recording industry ecosystem. At TunePak Music, we continually strive to expand catalog visibility and contribute cleanly to the global music community with an unwavering, professional tone of voice and strict corporate responsibility.
          </p>
          <p>
            We recognize the immense value and impact that master sound recordings hold globally. We are deeply committed to upholding the utmost standards of legal clarity, professional business practices, and delivery readiness expected by Major Licensing Networks and international distributors.
          </p>
        </div>
      </div>
    </section>

    <section class="section-block" id="operations">
      <h2 class="section-title">Digital <span>Supply Chain & B2B Operations</span></h2>
      <div class="ops-grid">
        <div class="ops-card">
          <h4><i class="fa-solid fa-database"></i> Metadata & Ingestion Readiness</h4>
          <p>We maintain standardized B2B metadata assets including strict verification of unique DDEX structures, UPC/EAN logistics, and explicit ISRC tracking across our entire 10,000+ track repertoire.</p>
        </div>
        <div class="ops-card">
          <h4><i class="fa-solid fa-network-wired"></i> Independent Distribution Model</h4>
          <p>Our infrastructure supports scalable delivery pipelines, processing audio masters in high fidelity formats ready for clean deployment to global DSPs and international digital networks.</p>
        </div>
      </div>
    </section>

    <section class="section-block" id="compliance">
      <div class="grid-2">
        <div class="text-block">
          <h2 class="section-title">Rights Governance & <span>Compliance</span></h2>
          <p>
            TunePak Music strictly operates on a robust internal architecture. We maintain full legal verification pipelines to establish undeniable provenance of ownership before catalog integration occurs.
          </p>
          <p>
            Our operational framework prioritizes the absolute minimization of ownership conflicts, providing clean governance, transparent Chain Of Title documentation, and professional corporate transparency across all licensing models.
          </p>
        </div>
        <div class="ops-grid" style="align-content: center;">
          <div class="ops-card">
            <h4><i class="fa-solid fa-circle-check"></i> Strict KYC Protocol</h4>
            <p>Comprehensive Know Your Customer processes ensure all represented entities and inherited rights pipelines are fully checked and validated before rights ingestion.</p>
          </div>
          <div class="ops-card">
            <h4><i class="fa-solid fa-scale-balanced"></i> Anti-Piracy Framework</h4>
            <p>Active auditing and scanning networks protect our core sound recording copyright catalog from unauthorized distribution and maintain platform wide content integrity.</p>
          </div>
        </div>
      </div>
    </section>

    <section class="section-block" id="contact">
      <div class="grid-2">
        <div class="text-block">
          <h2 class="section-title">Corporate <span>Contact Channels</span></h2>
          <p>
            For licensing inquiries, sound recording, or corporate partnerships, please reach out Directly through our dedicated communication channels below.
          </p>
        </div>
        
        <div class="contact-list">
          <div class="contact-item">
            <div class="contact-icon"><i class="fa-regular fa-envelope"></i></div>
            <div class="contact-info">
              <span class="contact-title">General Inquiries</span>
              <span class="contact-email">info@tunepak.com</span>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon"><i class="fa-regular fa-file-lines"></i></div>
            <div class="contact-info">
              <span class="contact-title">Licensing Inquiries </span>
              <span class="contact-email">licensing@tunepak.com</span>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon"><i class="fa-solid fa-scale-balanced"></i></div>
            <div class="contact-info">
              <span class="contact-title">Legal Affairs & Rights Protection</span>
              <span class="contact-email">legal@tunepak.com</span>
            </div>
          </div>
          <div class="contact-item">
            <div class="contact-icon"><i class="fa-solid fa-headset"></i></div>
            <div class="contact-info">
              <span class="contact-title">B2B Technical Support</span>
              <span class="contact-email">support@tunepak.com</span>
            </div>
          </div>
        </div>
      </div>
    </section>
  </div>

  <footer>
    <p>&copy; 2026 TunePak Music. All rights reserved. | Independent Sound Recording Rights Holder</p>
  </footer>

</body>
</html>
