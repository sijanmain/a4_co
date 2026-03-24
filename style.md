:root {
  --bg: #0b1120;
  --bg-soft: #111827;
  --card: rgba(255, 255, 255, 0.08);
  --card-solid: #ffffff;
  --text: #0f172a;
  --text-light: #e5e7eb;
  --muted: #94a3b8;
  --primary: #2563eb;
  --primary-dark: #1d4ed8;
  --accent: #38bdf8;
  --border: rgba(255, 255, 255, 0.12);
  --shadow: 0 10px 30px rgba(0, 0, 0, 0.18);
  --radius: 18px;
  --container: 1140px;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  font-family: Arial, Helvetica, sans-serif;
  background: #f8fafc;
  color: var(--text);
  line-height: 1.6;
}

img {
  max-width: 100%;
  display: block;
}

a {
  text-decoration: none;
}

.container {
  width: min(92%, var(--container));
  margin: 0 auto;
}

.header {
  position: sticky;
  top: 0;
  z-index: 1000;
  backdrop-filter: blur(14px);
  background: rgba(15, 23, 42, 0.88);
  border-bottom: 1px solid rgba(255, 255, 255, 0.08);
}

.nav {
  display: flex;
  align-items: center;
  justify-content: space-between;
  min-height: 74px;
}

.logo {
  color: white;
  font-size: 1.4rem;
  font-weight: 700;
  letter-spacing: 0.3px;
}

.logo span {
  color: var(--accent);
}

.nav-links {
  display: flex;
  gap: 1.4rem;
  align-items: center;
}

.nav-links a {
  color: #e2e8f0;
  font-size: 0.96rem;
  transition: color 0.3s ease;
}

.nav-links a:hover {
  color: var(--accent);
}

.menu-toggle {
  display: none;
  border: none;
  background: transparent;
  color: white;
  font-size: 1.7rem;
  cursor: pointer;
}

.hero {
  background:
    radial-gradient(circle at top left, rgba(56, 189, 248, 0.2), transparent 35%),
    radial-gradient(circle at bottom right, rgba(37, 99, 235, 0.2), transparent 35%),
    linear-gradient(135deg, #0f172a, #111827, #1e293b);
  color: white;
  padding: 90px 0 70px;
}

.hero-content {
  display: grid;
  grid-template-columns: 1.3fr 0.9fr;
  gap: 2rem;
  align-items: center;
}

.eyebrow {
  color: var(--accent);
  font-weight: 700;
  margin-bottom: 0.7rem;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  font-size: 0.9rem;
}

.hero-text h1 {
  font-size: clamp(2.5rem, 5vw, 4.4rem);
  line-height: 1.05;
  margin-bottom: 0.5rem;
}

.hero-text h2 {
  font-size: clamp(1.2rem, 2vw, 1.8rem);
  color: #cbd5e1;
  font-weight: 600;
  margin-bottom: 1rem;
}

.hero-description {
  color: #dbeafe;
  max-width: 650px;
  margin-bottom: 1.8rem;
  font-size: 1.05rem;
}

.hero-buttons {
  display: flex;
  gap: 1rem;
  flex-wrap: wrap;
}

.btn {
  display: inline-block;
  padding: 0.95rem 1.4rem;
  border-radius: 999px;
  font-weight: 700;
  transition: transform 0.25s ease, background 0.25s ease, color 0.25s ease;
}

.btn:hover {
  transform: translateY(-2px);
}

.btn-primary {
  background: var(--primary);
  color: white;
}

.btn-primary:hover {
  background: var(--primary-dark);
}

.btn-secondary {
  border: 1px solid rgba(255, 255, 255, 0.24);
  color: white;
  background: transparent;
}

.btn-secondary:hover {
  background: rgba(255, 255, 255, 0.08);
}

.hero-card {
  display: flex;
  justify-content: center;
}

.profile-card {
  width: 100%;
  max-width: 360px;
  background: rgba(255, 255, 255, 0.08);
  border: 1px solid var(--border);
  border-radius: 24px;
  padding: 2rem;
  box-shadow: var(--shadow);
  backdrop-filter: blur(10px);
}

.profile-circle {
  width: 90px;
  height: 90px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  font-size: 1.9rem;
  font-weight: 800;
  margin-bottom: 1rem;
  background: linear-gradient(135deg, var(--accent), var(--primary));
  color: white;
}

.profile-card h3 {
  font-size: 1.5rem;
  margin-bottom: 0.4rem;
}

.profile-card p {
  color: #cbd5e1;
  margin-bottom: 1rem;
}

.profile-card ul {
  list-style: none;
}

.profile-card li {
  color: #e2e8f0;
  margin-bottom: 0.7rem;
}

.section {
  padding: 90px 0;
}

.alt-bg {
  background: #eef4ff;
}

.section-heading {
  text-align: center;
  margin-bottom: 3rem;
}

.section-tag {
  color: var(--primary);
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 1px;
  margin-bottom: 0.5rem;
}

.section-heading h2 {
  font-size: clamp(1.8rem, 3vw, 2.8rem);
  line-height: 1.2;
}

.about-grid,
.skills-grid,
.projects-grid,
.contact-grid {
  display: grid;
  gap: 1.5rem;
}

.about-grid {
  grid-template-columns: repeat(3, 1fr);
}

.about-card,
.skill-card,
.project-card,
.contact-info,
.contact-form {
  background: white;
  border-radius: var(--radius);
  padding: 1.6rem;
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.06);
}

.about-card h3,
.skill-card h3,
.project-card h3,
.contact-info h3 {
  margin-bottom: 0.9rem;
  color: #0f172a;
}

.skills-grid {
  grid-template-columns: repeat(4, 1fr);
}

.skill-items {
  display: flex;
  flex-wrap: wrap;
  gap: 0.7rem;
}

.skill-items span,
.project-tech span {
  display: inline-block;
  background: #dbeafe;
  color: #1e3a8a;
  padding: 0.48rem 0.8rem;
  border-radius: 999px;
  font-size: 0.9rem;
  font-weight: 600;
}

.projects-grid {
  grid-template-columns: repeat(3, 1fr);
}

.project-card {
  border: 1px solid #e2e8f0;
  transition: transform 0.25s ease, box-shadow 0.25s ease;
}

.project-card:hover {
  transform: translateY(-6px);
  box-shadow: 0 18px 30px rgba(15, 23, 42, 0.1);
}

.project-top {
  margin-bottom: 0.8rem;
}

.project-label {
  color: var(--primary);
  font-size: 0.86rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.8px;
}

.project-card p {
  margin-bottom: 1rem;
  color: #475569;
}

.project-tech {
  display: flex;
  flex-wrap: wrap;
  gap: 0.6rem;
}

.timeline {
  max-width: 850px;
  margin: 0 auto;
  position: relative;
}

.timeline::before {
  content: "";
  position: absolute;
  left: 19px;
  top: 0;
  width: 3px;
  height: 100%;
  background: #bfdbfe;
}

.timeline-item {
  position: relative;
  padding-left: 60px;
  margin-bottom: 2rem;
}

.timeline-dot {
  width: 16px;
  height: 16px;
  border-radius: 50%;
  background: var(--primary);
  position: absolute;
  left: 12px;
  top: 6px;
  border: 3px solid white;
}

.timeline-content {
  background: white;
  border-radius: var(--radius);
  padding: 1.4rem;
  box-shadow: 0 8px 22px rgba(15, 23, 42, 0.06);
}

.timeline-subtitle {
  color: var(--primary);
  font-weight: 700;
  margin-bottom: 0.5rem;
}

.contact-grid {
  grid-template-columns: 1fr 1fr;
}

.contact-info p {
  color: #475569;
  margin-bottom: 1rem;
}

.contact-item {
  margin-bottom: 0.8rem;
  color: #0f172a;
}

.contact-form {
  display: flex;
  flex-direction: column;
  gap: 1rem;
}

.contact-form input,
.contact-form textarea {
  width: 100%;
  border: 1px solid #cbd5e1;
  border-radius: 12px;
  padding: 1rem;
  font: inherit;
  outline: none;
  transition: border-color 0.25s ease, box-shadow 0.25s ease;
}

.contact-form input:focus,
.contact-form textarea:focus {
  border-color: var(--primary);
  box-shadow: 0 0 0 4px rgba(37, 99, 235, 0.12);
}

.form-message {
  font-size: 0.95rem;
  color: #15803d;
  min-height: 1.2rem;
}

.footer {
  background: #0f172a;
  color: #cbd5e1;
  padding: 1.2rem 0;
}

.footer-content {
  display: flex;
  justify-content: space-between;
  gap: 1rem;
  align-items: center;
  flex-wrap: wrap;
}

.back-to-top {
  color: var(--accent);
  font-weight: 700;
}

@media (max-width: 992px) {
  .hero-content,
  .about-grid,
  .skills-grid,
  .projects-grid,
  .contact-grid {
    grid-template-columns: 1fr 1fr;
  }

  .hero-card {
    justify-content: flex-start;
  }
}

@media (max-width: 768px) {
  .menu-toggle {
    display: block;
  }

  .nav-links {
    position: absolute;
    top: 74px;
    left: 0;
    right: 0;
    background: #0f172a;
    display: none;
    flex-direction: column;
    padding: 1rem 0;
    border-top: 1px solid rgba(255, 255, 255, 0.08);
  }

  .nav-links a {
    padding: 0.9rem 1.2rem;
    width: 100%;
  }

  .nav-links.show {
    display: flex;
  }

  .hero {
    padding-top: 60px;
  }

  .hero-content,
  .about-grid,
  .skills-grid,
  .projects-grid,
  .contact-grid {
    grid-template-columns: 1fr;
  }

  .hero-card {
    justify-content: center;
  }

  .hero-buttons {
    flex-direction: column;
    align-items: stretch;
  }

  .btn {
    text-align: center;
  }

  .section {
    padding: 70px 0;
  }

  .timeline-item {
    padding-left: 50px;
  }
}

@media (max-width: 480px) {
  .nav {
    min-height: 68px;
  }

  .logo {
    font-size: 1.2rem;
  }

  .hero-text h1 {
    font-size: 2.3rem;
  }

  .profile-card {
    padding: 1.4rem;
  }

  .about-card,
  .skill-card,
  .project-card,
  .contact-info,
  .contact-form,
  .timeline-content {
    padding: 1.2rem;
  }

  .timeline::before {
    left: 15px;
  }

  .timeline-dot {
    left: 8px;
  }
}