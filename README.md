# alex-sadula-portfolio
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta name="theme-color" content="#7c3aed">
  <meta name="description" content="Alex Sadula — B.Tech CSE student, aspiring cybersecurity engineer.">
  <title>Alex Sadula | Portfolio</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <div class="ambient ambient-one"></div><div class="ambient ambient-two"></div>
  <header class="topbar glass">
    <a class="brand" href="#home"><span class="brand-mark">A</span> Alex<span class="accent">.</span></a>
    <button class="menu-toggle" aria-label="Toggle navigation" aria-expanded="false">☰</button>
    <nav id="nav">
      <a href="#about">About</a><a href="#education">Education</a><a href="#skills">Skills</a>
      <a href="#projects">Projects</a><a href="#goals">Goals</a><a href="#contact">Contact</a>
      <button id="themeToggle" class="theme-toggle" aria-label="Switch color theme" title="Toggle light/dark">☼</button>
    </nav>
  </header>

  <main>
    <section class="hero section" id="home">
      <div class="hero-copy">
        <p class="eyebrow"><span class="pulse"></span> OPEN TO LEARNING & OPPORTUNITIES</p>
        <h1>Hi, I'm <span class="gradient">Alex Sadula</span></h1>
        <h2><span id="typed"></span><span class="cursor">|</span></h2>
        <p class="lead">A first-year Computer Science student building strong foundations in web development and exploring the world of cybersecurity.</p>
        <div class="hero-actions"><a class="button primary" href="#projects">Explore my work <span>↗</span></a><a class="button secondary" href="#contact">Let's connect</a></div>
        <div class="mini-stats"><div><strong>01</strong><span>Year of B.Tech</span></div><div><strong>03</strong><span>Core web skills</span></div><div><strong>2030</strong><span>Expected graduation</span></div></div>
      </div>
      <div class="hero-visual">
        <div class="orbit orbit-a"></div><div class="orbit orbit-b"></div>
        <div class="profile-card glass">
          <div class="profile-placeholder" aria-label="Profile photo placeholder"><span>AS</span><small>ADD YOUR PHOTO</small></div>
          <div class="profile-meta"><div><strong>Alex Sadula</strong><span>Computer Science Student</span></div><span class="online-dot"></span></div>
          <div class="code-strip"><span>const</span> future = <b>"Cybersecurity Engineer"</b>;</div>
        </div>
        <span class="floating-tag tag-code">⌘ &nbsp; Code</span><span class="floating-tag tag-shield">◇ &nbsp; Security</span>
      </div>
    </section>

    <section class="section" id="about">
      <div class="section-heading"><p class="eyebrow">A LITTLE ABOUT ME</p><h2>Curious by nature.<br><span class="gradient">Builder by choice.</span></h2></div>
      <div class="about-grid"><article class="glass about-card"><span class="card-icon">✦</span><h3>My journey</h3><p>I'm Alex, a first-year B.Tech CSE student at DRK Institute of Science and Technology. I'm currently learning HTML, CSS, and JavaScript, and growing step by step through practice and projects.</p><p>My long-term direction is cybersecurity, with a goal of joining a leading technology company. I enjoy learning how things work and finding ways to make them safer.</p></article>
        <aside class="glass quick-card"><p><span>📍</span> Location <b>Not added yet</b></p><p><span>🎓</span> Degree <b>B.Tech · CSE</b></p><p><span>🗓</span> Graduation <b>2030</b></p><p><span>🎯</span> Focus <b>Cybersecurity</b></p></aside></div>
    </section>

    <section class="section" id="education">
      <div class="section-heading"><p class="eyebrow">LEARNING PATH</p><h2>Education<span class="gradient"> & growth.</span></h2><p class="section-sub">The foundations I'm building for the future.</p></div>
      <div class="timeline"><article class="glass timeline-item"><span class="timeline-dot"></span><span class="pill">2026 — 2030 · EXPECTED</span><h3>B.Tech — Computer Science & Engineering</h3><p>DRK Institute of Science and Technology</p><small>Currently in 1st Year</small></article><article class="glass timeline-item"><span class="timeline-dot"></span><span class="pill">PRE-UNIVERSITY</span><h3>Intermediate</h3><p>Institution details to be added</p><small>Update with your actual school/college name and years.</small></article><article class="glass timeline-item"><span class="timeline-dot"></span><span class="pill">SCHOOLING</span><h3>School Education</h3><p>School details to be added</p><small>Replace this placeholder with your school name.</small></article></div>
    </section>

    <section class="section" id="skills">
      <div class="section-heading"><p class="eyebrow">TOOLS IN MY TOOLKIT</p><h2>Skills I'm <span class="gradient">developing.</span></h2><p class="section-sub">Learning in progress—each concept becomes stronger with practice.</p></div>
      <div class="skills-grid"><article class="glass skill"><div class="skill-top"><span class="skill-symbol html">5</span><span class="pill">Learning</span></div><h3>HTML</h3><p>Semantic structure and accessible page foundations.</p><div class="skill-track"><span style="width:55%"></span></div></article><article class="glass skill"><div class="skill-top"><span class="skill-symbol css">✧</span><span class="pill">Learning</span></div><h3>CSS</h3><p>Layouts, responsive styling, and visual polish.</p><div class="skill-track"><span style="width:45%"></span></div></article><article class="glass skill"><div class="skill-top"><span class="skill-symbol js">JS</span><span class="pill">Learning</span></div><h3>JavaScript</h3><p>Interactive behavior and programming fundamentals.</p><div class="skill-track"><span style="width:30%"></span></div></article></div>
      <p class="note">Progress bars are illustrative placeholders, not measured proficiency ratings. Adjust them as your skills grow.</p>
    </section>

    <section class="section" id="projects">
      <div class="section-heading"><p class="eyebrow">BUILD • BREAK • LEARN</p><h2>Projects in <span class="gradient">progress.</span></h2><p class="section-sub">A place to showcase practical work as you create it.</p></div>
      <div class="projects-grid"><article class="glass project-card"><div class="project-art art-one"><span>01</span><div class="window"><i></i><i></i><i></i><b>&lt;/&gt;</b></div></div><div class="project-content"><span class="pill">STARTER PROJECT</span><h3>Personal Portfolio</h3><p>A responsive portfolio site made with HTML, CSS, and JavaScript to introduce my learning journey.</p><div class="tags"><span>HTML</span><span>CSS</span><span>JavaScript</span></div></div></article><article class="glass project-card"><div class="project-art art-two"><span>02</span><div class="shield">◇</div><b>SECURITY LAB</b></div><div class="project-content"><span class="pill">PLANNED</span><h3>Cybersecurity Learning Lab</h3><p>A future collection of safe beginner labs, notes, and defensive security experiments.</p><div class="tags"><span>Security</span><span>Linux</span><span>Learning</span></div></div></article></div>
      <p class="note">These are starter/placeholder entries. Replace them with real projects, repository links, screenshots, and outcomes when available.</p>
    </section>

    <section class="section" id="goals">
      <div class="section-heading"><p class="eyebrow">WHERE I'M HEADED</p><h2>Dream big. <span class="gradient">Learn daily.</span></h2></div>
      <div class="goals-grid"><article class="glass goal-card"><span class="goal-number">01</span><span class="card-icon">⌁</span><h3>Career direction</h3><p>Cybersecurity Engineer</p><small>Build knowledge in networking, operating systems, secure coding, and defensive security.</small></article><article class="glass goal-card"><span class="goal-number">02</span><span class="card-icon">↗</span><h3>Next milestone</h3><p>Full Stack Development</p><small>Strengthen frontend fundamentals, learn backend concepts, and ship complete projects.</small></article><article class="glass goal-card"><span class="goal-number">03</span><span class="card-icon">✧</span><h3>Big ambition</h3><p>Top technology company</p><small>Earn a strong placement through consistent practice, projects, collaboration, and interview preparation.</small></article></div>
    </section>

    <section class="section contact-section" id="contact">
      <div class="contact-panel glass"><div><p class="eyebrow">LET'S CONNECT</p><h2>Have an opportunity<br>or just want to <span class="gradient">say hi?</span></h2><p class="section-sub">I'm happy to connect, learn, and collaborate.</p></div><div class="contact-links"><a href="mailto:sadulaalex149@gmail.com"><span>✉</span><div><small>Email</small><b>sadulaalex149@gmail.com</b></div><span>↗</span></a><a href="https://github.com/saulaalex149_eng" target="_blank" rel="noopener"><span>⌘</span><div><small>GitHub</small><b>@saulaalex149_eng</b></div><span>↗</span></a><a href="https://www.instagram.com/sadulaalex368" target="_blank" rel="noopener"><span>◎</span><div><small>Instagram</small><b>@sadulaalex368</b></div><span>↗</span></a><a href="https://www.linkedin.com/search/results/people/?keywords=Sadula%20Alex" target="_blank" rel="noopener"><span>in</span><div><small>LinkedIn</small><b>Sadula Alex</b></div><span>↗</span></a><a href="tel:+918985608227"><span>☎</span><div><small>Phone</small><b>+91 89856 08227</b></div><span>↗</span></a></div></div>
    </section>
  </main>
  <footer><a class="brand" href="#home">Alex<span class="accent">.</span></a><p>Designed with curiosity & built with code.</p><span>© <span id="year"></span> Alex Sadula</span></footer>
  <button class="back-top" id="backTop" aria-label="Back to top">↑</button>
  <script src="script.js"></script>
</body>
</html>
