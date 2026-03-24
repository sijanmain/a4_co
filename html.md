<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Sijan Gupta | Portfolio</title>
  <meta
    name="description"
    content="Portfolio of Sijan Gupta, Full Stack student at ISMT College."
  />
  <link rel="stylesheet" href="{{ "css/style.css" | relURL }}" />
</head>
<body>
  <header class="header">
    <div class="container nav">
      <a href="#home" class="logo">Sijan<span>Gupta</span></a>

      <button class="menu-toggle" id="menuToggle" aria-label="Toggle menu">
        ☰
      </button>

      <nav class="nav-links" id="navLinks">
        <a href="#home">Home</a>
        <a href="#about">About</a>
        <a href="#skills">Skills</a>
        <a href="#projects">Projects</a>
        <a href="#education">Education</a>
        <a href="#contact">Contact</a>
      </nav>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-content">
        <div class="hero-text">
          <p class="eyebrow">Hello, I’m</p>
          <h1>Sijan Gupta</h1>
          <h2>Full Stack Student</h2>
          <p class="hero-description">
            I am currently studying at ISMT College and building my skills in
            full stack development, creating modern, responsive, and user-friendly web applications.
          </p>

          <div class="hero-buttons">
            <a href="#projects" class="btn btn-primary">View My Work</a>
            <a href="#contact" class="btn btn-secondary">Contact Me</a>
          </div>
        </div>

        <div class="hero-card">
          <div class="profile-card">
            <div class="profile-circle">SG</div>
            <h3>Sijan Gupta</h3>
            <p>Full Stack Student</p>
            <ul>
              <li>📍 Based in Nepal</li>
              <li>🎓 ISMT College</li>
              <li>💻 Learning Full Stack Development</li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="about">
      <div class="container">
        <div class="section-heading">
          <p class="section-tag">About Me</p>
          <h2>Building my future in web development</h2>
        </div>

        <div class="about-grid">
          <div class="about-card">
            <h3>Who I Am</h3>
            <p>
              I am Sijan Gupta, a passionate student currently studying at
              ISMT College. I am focused on becoming a skilled full stack developer
              by learning both frontend and backend technologies.
            </p>
          </div>

          <div class="about-card">
            <h3>What I Do</h3>
            <p>
              I enjoy designing websites, writing clean code, and developing
              projects that are responsive, functional, and visually appealing.
            </p>
          </div>

          <div class="about-card">
            <h3>My Goal</h3>
            <p>
              My goal is to grow as a professional developer, work on real-world
              projects, and build digital solutions that create a positive impact.
            </p>
          </div>
        </div>
      </div>
    </section>

    <section class="section alt-bg" id="skills">
      <div class="container">
        <div class="section-heading">
          <p class="section-tag">Skills</p>
          <h2>Technologies I am learning</h2>
        </div>

        <div class="skills-grid">
          <div class="skill-card">
            <h3>Frontend</h3>
            <div class="skill-items">
              <span>HTML</span>
              <span>CSS</span>
              <span>JavaScript</span>
              <span>Responsive Design</span>
            </div>
          </div>

          <div class="skill-card">
            <h3>Backend</h3>
            <div class="skill-items">
              <span>Node.js</span>
              <span>Express</span>
              <span>PHP</span>
              <span>Basic APIs</span>
            </div>
          </div>

          <div class="skill-card">
            <h3>Database & Tools</h3>
            <div class="skill-items">
              <span>MySQL</span>
              <span>Git</span>
              <span>GitHub</span>
              <span>VSCodium</span>
            </div>
          </div>

          <div class="skill-card">
            <h3>Soft Skills</h3>
            <div class="skill-items">
              <span>Problem Solving</span>
              <span>Teamwork</span>
              <span>Communication</span>
              <span>Time Management</span>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="projects">
      <div class="container">
        <div class="section-heading">
          <p class="section-tag">Projects</p>
          <h2>Some projects and practice work</h2>
        </div>

        <div class="projects-grid">
          <article class="project-card">
            <div class="project-top">
              <span class="project-label">Project 01</span>
              <h3>Portfolio Website</h3>
            </div>
            <p>
              A personal portfolio website built with HTML, CSS, and JavaScript
              to showcase my profile, skills, and projects.
            </p>
            <div class="project-tech">
              <span>HTML</span>
              <span>CSS</span>
              <span>JavaScript</span>
            </div>
          </article>

          <article class="project-card">
            <div class="project-top">
              <span class="project-label">Project 02</span>
              <h3>Student Management System</h3>
            </div>
            <p>
              A practice full stack project for managing student records with
              frontend forms and backend database operations.
            </p>
            <div class="project-tech">
              <span>PHP</span>
              <span>MySQL</span>
              <span>Bootstrap</span>
            </div>
          </article>

          <article class="project-card">
            <div class="project-top">
              <span class="project-label">Project 03</span>
              <h3>Task Tracker App</h3>
            </div>
            <p>
              A responsive web application concept for managing daily tasks,
              improving productivity, and practicing JavaScript logic.
            </p>
            <div class="project-tech">
              <span>JavaScript</span>
              <span>CSS</span>
              <span>Local Storage</span>
            </div>
          </article>
        </div>
      </div>
    </section>

    <section class="section alt-bg" id="education">
      <div class="container">
        <div class="section-heading">
          <p class="section-tag">Education</p>
          <h2>My academic background</h2>
        </div>

        <div class="timeline">
          <div class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <h3>ISMT College</h3>
              <p class="timeline-subtitle">Full Stack / Computing Student</p>
              <p>
                Currently studying at ISMT College and developing knowledge in
                web development, programming, database systems, and software concepts.
              </p>
            </div>
          </div>

          <div class="timeline-item">
            <div class="timeline-dot"></div>
            <div class="timeline-content">
              <h3>Career Focus</h3>
              <p class="timeline-subtitle">Aspiring Full Stack Developer</p>
              <p>
                Continuously improving my practical skills through coursework,
                projects, and hands-on coding practice.
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="container">
        <div class="section-heading">
          <p class="section-tag">Contact</p>
          <h2>Let’s connect</h2>
        </div>

        <div class="contact-grid">
          <div class="contact-info">
            <h3>Get in touch</h3>
            <p>
              I am always interested in learning opportunities, collaboration,
              and new projects related to web development and technology.
            </p>

            <div class="contact-item">
              <strong>Name:</strong> Sijan Gupta
            </div>
            <div class="contact-item">
              <strong>College:</strong> ISMT College
            </div>
            <div class="contact-item">
              <strong>Role:</strong> Full Stack Student
            </div>
          </div>

          <form class="contact-form" id="contactForm">
            <input type="text" id="name" placeholder="Your Name" required />
            <input type="email" id="email" placeholder="Your Email" required />
            <textarea id="message" rows="5" placeholder="Your Message" required></textarea>
            <button type="submit" class="btn btn-primary">Send Message</button>
            <p class="form-message" id="formMessage"></p>
          </form>
        </div>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container footer-content">
      <p>© 2026 Sijan Gupta. All rights reserved.</p>
      <a href="#home" class="back-to-top">Back to top ↑</a>
    </div>
  </footer>

  <script src="{{ "js/script.js" | relURL }}"></script>
</body>
</html>