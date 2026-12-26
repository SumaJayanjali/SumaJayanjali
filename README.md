<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Suma Jayanjali — AI &amp; ML Portfolio</title>
  <style>
    *,
    *::before,
    *::after {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    :root {
      --bg-page: #0b1120;
      --bg-canvas: #101827;
      --bg-card: #202e43;
      --bg-card-hover: #26364f;
      --bg-badge: #28303d;
      --border-divider: #34445b;
      --border-card: #2a3a52;
      --border-badge: #384457;
      --text-primary: #f8fafc;
      --text-secondary: #d1d9e6;
      --text-muted: #9cacc6;
      --accent-blue: #60a5fa;
      --accent-violet: #a78bfa;
      --accent-emerald: #34d399;
      --accent-amber: #fbbf24;
    }

    body {
      font-family: "Inter", "Segoe UI", -apple-system, BlinkMacSystemFont, Roboto,
        Helvetica, Arial, sans-serif;
      background-color: var(--bg-page);
      color: var(--text-primary);
      line-height: 1.5;
      min-height: 100vh;
      display: flex;
      justify-content: center;
      align-items: flex-start;
      padding: 24px 16px;
      -webkit-font-smoothing: antialiased;
    }

    .profile-card {
      width: 100%;
      max-width: 720px;
      background-color: var(--bg-canvas);
      border: 1px solid #1f2b3e;
      border-radius: 10px;
      padding: 24px 28px 28px;
      box-shadow: 0 20px 45px rgba(0, 0, 0, 0.45);
    }

    /* Header */
    .header {
      text-align: center;
      padding: 4px 0 20px;
    }

    .header h1 {
      font-size: clamp(1.35rem, 3.2vw, 1.75rem);
      font-weight: 800;
      letter-spacing: 0.04em;
      color: #ffffff;
      text-transform: uppercase;
      line-height: 1.2;
    }

    .header p {
      margin-top: 8px;
      font-size: clamp(0.65rem, 1.5vw, 0.78rem);
      font-weight: 500;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      text-transform: uppercase;
    }

    /* Dividers */
    .divider {
      border: 0;
      height: 1px;
      background-color: var(--border-divider);
      width: 100%;
    }

    /* Hero */
    .hero {
      padding: 22px 0 18px;
    }

    .hero h2 {
      font-size: clamp(1.1rem, 2.5vw, 1.38rem);
      font-weight: 700;
      color: var(--text-primary);
      line-height: 1.3;
    }

    .hero h2 .highlight {
      color: var(--accent-blue);
    }

    .hero p {
      margin-top: 10px;
      font-size: clamp(0.84rem, 1.7vw, 0.94rem);
      color: var(--text-secondary);
      line-height: 1.5;
    }

    /* 2x2 Feature Grid */
    .grid {
      display: grid;
      grid-template-columns: repeat(2, 1fr);
      gap: 12px;
      padding-bottom: 24px;
    }

    .card {
      background-color: var(--bg-card);
      border: 1px solid var(--border-card);
      border-radius: 10px;
      padding: 20px 16px;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      text-align: center;
      transition: background-color 0.2s ease, border-color 0.2s ease,
        transform 0.2s ease;
    }

    .card:hover {
      background-color: var(--bg-card-hover);
      border-color: #3f5575;
      transform: translateY(-2px);
    }

    .card-icon {
      width: 24px;
      height: 24px;
      margin-bottom: 10px;
      flex-shrink: 0;
    }

    .card-icon.ai {
      color: var(--accent-blue);
    }

    .card-icon.cv {
      color: var(--accent-violet);
    }

    .card-icon.dev {
      color: var(--accent-emerald);
    }

    .card-icon.ps {
      color: var(--accent-amber);
    }

    .card h3 {
      font-size: 0.98rem;
      font-weight: 700;
      color: #ffffff;
      line-height: 1.3;
    }

    .card p {
      margin-top: 4px;
      font-size: 0.84rem;
      color: #c2cde0;
    }

    /* Content Sections */
    .section {
      padding-top: 18px;
    }

    .section h2 {
      font-size: clamp(1rem, 2.2vw, 1.15rem);
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 10px;
    }

    .about p {
      font-size: clamp(0.84rem, 1.7vw, 0.93rem);
      color: var(--text-secondary);
      line-height: 1.6;
    }

    /* Tech Stack Badges */
    .badges {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .badge {
      display: inline-block;
      background-color: var(--bg-badge);
      border: 1px solid var(--border-badge);
      color: #e6edf7;
      font-size: 0.8rem;
      font-weight: 500;
      padding: 4px 12px;
      border-radius: 9999px;
      line-height: 1.4;
      transition: background-color 0.2s ease, border-color 0.2s ease;
    }

    .badge:hover {
      background-color: #323e4f;
      border-color: #4f627d;
    }

    /* Featured Projects */
    .projects-section {
      padding-bottom: 22px;
    }

    .project-list {
      list-style: disc;
      padding-left: 24px;
      display: flex;
      flex-direction: column;
      gap: 8px;
    }

    .project-list li {
      font-size: clamp(0.86rem, 1.8vw, 0.94rem);
      color: #e6edf7;
      padding-left: 6px;
    }

    .project-list li .emoji {
      margin-right: 6px;
    }

    /* Footer */
    .connect {
      text-align: center;
      padding-top: 22px;
    }

    .connect h2 {
      font-size: clamp(1rem, 2.2vw, 1.15rem);
      font-weight: 700;
      color: #ffffff;
      margin-bottom: 12px;
    }

    .connect-links {
      display: flex;
      justify-content: center;
      align-items: center;
      flex-wrap: wrap;
      gap: 8px;
      font-size: 0.92rem;
      font-weight: 600;
      color: var(--accent-blue);
    }

    .connect-links a {
      color: var(--accent-blue);
      text-decoration: none;
      transition: color 0.15s ease, text-decoration-color 0.15s ease;
    }

    .connect-links a:hover {
      color: #93c5fd;
      text-decoration: underline;
    }

    .connect-links .sep {
      color: var(--accent-blue);
      user-select: none;
    }

    @media (max-width: 480px) {
      .profile-card {
        padding: 18px 16px 22px;
      }

      .grid {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <main class="profile-card">
    <!-- Header -->
    <header class="header">
      <h1>SUMA JAYANJALI</h1>
      <p>ARTIFICIAL INTELLIGENCE &amp; MACHINE LEARNING</p>
    </header>

    <hr class="divider" />

    <!-- Hero -->
    <section class="hero">
      <h2>
        I don't just explore technology.
        <span class="highlight">I build intelligent solutions.</span>
      </h2>
      <p>
        Building practical applications through AI, machine learning, computer
        vision and automation.
      </p>
    </section>

    <!-- Focus Areas Grid -->
    <section class="grid" aria-label="Focus areas">
      <article class="card">
        <!-- Brain Circuit icon -->
        <svg
          class="card-icon ai"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.9"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M12 5a3 3 0 1 0-5.997.125 4 4 0 0 0-2.526 5.77 4 4 0 0 0 .556 6.588A4 4 0 1 0 12 18Z" />
          <path d="M9 13a4.5 4.5 0 0 0 3-4" />
          <path d="M6.003 5.125A3 3 0 0 0 6.401 6.5" />
          <path d="M3.477 10.896a4 4 0 0 1 .585-.396" />
          <path d="M6 18a4 4 0 0 1-1.967-.516" />
          <path d="M12 13h4" />
          <path d="M12 18h6a2 2 0 0 1 2 2v1" />
          <path d="M12 8h8" />
          <path d="M16 8V5a2 2 0 0 1 2-2" />
          <circle cx="16" cy="13" r=".5" fill="currentColor" />
          <circle cx="18" cy="3" r=".5" fill="currentColor" />
          <circle cx="20" cy="21" r=".5" fill="currentColor" />
          <circle cx="20" cy="8" r=".5" fill="currentColor" />
        </svg>
        <h3>AI &amp; ML</h3>
        <p>Intelligent solutions</p>
      </article>

      <article class="card">
        <!-- Scan Eye icon -->
        <svg
          class="card-icon cv"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.9"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M3 7V5a2 2 0 0 1 2-2h2" />
          <path d="M17 3h2a2 2 0 0 1 2 2v2" />
          <path d="M21 17v2a2 2 0 0 1-2 2h-2" />
          <path d="M7 21H5a2 2 0 0 1-2-2v-2" />
          <circle cx="12" cy="12" r="1.5" />
          <path d="M18.944 12.33a1 1 0 0 0 0-.66 7.5 7.5 0 0 0-13.888 0 1 1 0 0 0 0 .66 7.5 7.5 0 0 0 13.888 0" />
        </svg>
        <h3>Computer Vision</h3>
        <p>Visual intelligence</p>
      </article>

      <article class="card">
        <!-- Code icon -->
        <svg
          class="card-icon dev"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="m18 16 4-4-4-4" />
          <path d="m6 8-4 4 4 4" />
          <path d="m14.5 4-5 16" />
        </svg>
        <h3>Development</h3>
        <p>Java &amp; Python</p>
      </article>

      <article class="card">
        <!-- Lightbulb icon -->
        <svg
          class="card-icon ps"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.9"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M15 14c.2-1 .7-1.7 1.5-2.5 1-.9 1.5-2.2 1.5-3.5A6 6 0 0 0 6 8c0 1 .2 2.2 1.5 3.5.7.7 1.3 1.5 1.5 2.5" />
          <path d="M9 18h6" />
          <path d="M10 22h4" />
        </svg>
        <h3>Problem Solving</h3>
        <p>Real-world challenges</p>
      </article>
    </section>

    <hr class="divider" />

    <!-- About Me -->
    <section class="section about">
      <h2>About Me</h2>
      <p>
        An AI &amp; ML undergraduate passionate about developing intelligent
        applications and solving real-world problems through technology.
      </p>
    </section>

    <!-- Tech Stack -->
    <section class="section">
      <h2>Tech Stack</h2>
      <div class="badges">
        <span class="badge">Java</span>
        <span class="badge">Python</span>
        <span class="badge">SQL</span>
        <span class="badge">OpenCV</span>
        <span class="badge">YOLOv8</span>
        <span class="badge">Machine Learning</span>
        <span class="badge">Git</span>
        <span class="badge">GitHub</span>
      </div>
    </section>

    <!-- Featured Projects -->
    <section class="section projects-section">
      <h2>Featured Projects</h2>
      <ul class="project-list">
        <li><span class="emoji" aria-hidden="true">🚦</span>Smart Traffic Management System</li>
        <li><span class="emoji" aria-hidden="true">💡</span>Startup Idea Validator</li>
        <li><span class="emoji" aria-hidden="true">🍔</span>Crave – Food Delivery Application</li>
      </ul>
    </section>

    <hr class="divider" />

    <!-- Let's Connect -->
    <footer class="connect">
      <h2>Let's Connect</h2>
      <nav class="connect-links" aria-label="Social links">
        <a href="#portfolio">Portfolio</a>
        <span class="sep" aria-hidden="true">|</span>
        <a href="#linkedin">LinkedIn</a>
        <span class="sep" aria-hidden="true">|</span>
        <a href="#leetcode">LeetCode</a>
      </nav>
    </footer>
  </main>
</body>
</html>
