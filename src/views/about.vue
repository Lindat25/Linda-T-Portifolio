<template>
  <main class="about-page">
    <div class="ambient-glow" aria-hidden="true"></div>

    <div class="about-container">
      <!-- Section Header -->
      <header class="about-header">
        <div class="badge-pill">
          <span class="badge-dot"></span>
          <span>Get To Know Me</span>
        </div>
        <h1 class="header-title">
          Driven by curiosity, <span class="gradient-text">built on code.</span>
        </h1>
        <p class="header-subtitle">
          Web Developer and IT Support Specialist dedicated to crafting responsive digital experiences and dependable systems.
        </p>
      </header>

      <!-- Main Profile & Bio Grid -->
      <div class="profile-grid">
        <!-- Story / Background Card -->
        <div class="story-card">
          <span class="card-overline">My Story & Mission</span>
          <h2 class="card-headline">Building solutions where development meets technical reliability.</h2>

          <p class="bio-paragraph">
            I am a Computer Science graduate from the <strong>University of Zimbabwe</strong> with a strong foundation in modern web development and system support. My journey in tech began with a curiosity about how software works under the hood, evolving into a career focused on turning complex technical challenges into clean, accessible web solutions.
          </p>

          <p class="bio-paragraph">
            My sweet spot lies in the intersection between <strong>full-stack development and operational support</strong>. Having worked with frontend frameworks like <strong>Vue.js</strong> and backend stacks like <strong>Laravel and PHP</strong>, alongside content systems like <strong>WordPress</strong>, I focus on building software that doesn't just look great, but is scalable, secure, and intuitive for end users.
          </p>

          <p class="bio-paragraph">
            Beyond everyday web stacks, I actively explore <strong>data analytics using Python</strong> and ongoing training in <strong>cybersecurity</strong>. I believe modern software should be guided by actionable data insights and built with security in mind from day one.
          </p>

          <div class="quote-callout">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="currentColor" class="quote-icon">
              <path d="M14.017 21v-7.391c0-5.704 3.731-9.57 8.983-10.609l.995 2.151c-2.432.917-3.995 3.638-3.995 5.849h4v10h-9.983zm-14.017 0v-7.391c0-5.704 3.748-9.57 9-10.609l.996 2.151c-2.433.917-3.996 3.638-3.996 5.849h3.983v10h-9.983z"/>
            </svg>
            <p>I build applications that prioritize clean architecture, smooth user journeys, and robust infrastructure behind the scenes.</p>
          </div>
        </div>

        <!-- Snapshot / Fast Details Card -->
        <aside class="snapshot-card">
          <h3 class="snapshot-title">Professional Snapshot</h3>
          
          <ul class="snapshot-list">
            <li class="snapshot-item">
              <div class="snapshot-icon">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <path d="M22 10v6M2 10l10-5 10 5-10 5z"></path>
                  <path d="M6 12v5c3 3 9 3 12 0v-5"></path>
                </svg>
              </div>
              <div class="snapshot-details">
                <span class="item-label">Degree</span>
                <span class="item-value">BSc (Hons) Computer Science</span>
                <span class="item-sub">University of Zimbabwe</span>
              </div>
            </li>

            <li class="snapshot-item">
              <div class="snapshot-icon">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <rect x="2" y="3" width="20" height="14" rx="2" ry="2"></rect>
                  <line x1="8" y1="21" x2="16" y2="21"></line>
                  <line x1="12" y1="17" x2="12" y2="21"></line>
                </svg>
              </div>
              <div class="snapshot-details">
                <span class="item-label">Specialization</span>
                <span class="item-value">Full-Stack Web & IT Support</span>
                <span class="item-sub">Frontend, Backend, Server Maintenance</span>
              </div>
            </li>

            <li class="snapshot-item">
              <div class="snapshot-icon">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <polygon points="12 2 2 7 12 12 22 7 12 2"></polygon>
                  <polyline points="2 17 12 22 22 17"></polyline>
                  <polyline points="2 12 12 17 22 12"></polyline>
                </svg>
              </div>
              <div class="snapshot-details">
                <span class="item-label">Primary Stack</span>
                <span class="item-value">Vue.js, PHP, Laravel, Python</span>
                <span class="item-sub">WordPress, MySQL, REST APIs</span>
              </div>
            </li>

            <li class="snapshot-item">
              <div class="snapshot-icon">
                <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                  <circle cx="12" cy="12" r="10"></circle>
                  <polyline points="12 6 12 12 14 14"></polyline>
                </svg>
              </div>
              <div class="snapshot-details">
                <span class="item-label">Hands-on Experience</span>
                <span class="item-value">5+ Years Practical Work</span>
                <span class="item-sub">Building, Troubleshooting, Maintaining</span>
              </div>
            </li>
          </ul>

          <div class="snapshot-cta">
            <router-link to="/contact" class="snapshot-btn">
              <span>Work With Me</span>
              <svg viewBox="0 0 24 24" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                <line x1="5" y1="12" x2="19" y2="12"></line>
                <polyline points="12 5 19 12 12 19"></polyline>
              </svg>
            </router-link>
          </div>
        </aside>
      </div>

      <!-- Core Pillars / How I Work -->
      <section class="pillars-section">
        <h2 class="pillars-heading">How I Deliver Value</h2>

        <div class="pillars-grid">
          <div class="pillar-card">
            <div class="pillar-icon">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <polyline points="16 18 22 12 16 6"></polyline>
                <polyline points="8 6 2 12 8 18"></polyline>
              </svg>
            </div>
            <h3>Full-Cycle Web Development</h3>
            <p>
              From database architecture and API integrations to sleek UI design, I craft fluid, responsive web apps using Vue.js, Laravel, and WordPress with clean code standards.
            </p>
          </div>

          <div class="pillar-card">
            <div class="pillar-icon">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="2" y="7" width="20" height="14" rx="2" ry="2"></rect>
                <path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"></path>
              </svg>
            </div>
            <h3>Proactive IT Support</h3>
            <p>
              I solve technical friction quickly—diagnosing network issues, handling system configurations, managing workstations, and maintaining uninterrupted digital infrastructure.
            </p>
          </div>

          <div class="pillar-card">
            <div class="pillar-icon">
              <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <line x1="18" y1="20" x2="18" y2="10"></line>
                <line x1="12" y1="20" x2="12" y2="4"></line>
                <line x1="6" y1="20" x2="6" y2="14"></line>
              </svg>
            </div>
            <h3>Analytical & Security Focus</h3>
            <p>
              Trained in Python data analysis and pursuing cybersecurity certifications, I make evidence-backed engineering choices to protect and optimize user systems.
            </p>
          </div>
        </div>
      </section>
    </div>
  </main>
</template>

<script setup>
// Script setup for modern Vue 3 performance
</script>

<style scoped>
.about-page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  padding: 3.5rem 2rem 5rem;
  background-color: #f5f5f5;
  color: #1e293b;
  display: flex;
  justify-content: center;
  box-sizing: border-box;
  overflow: hidden;
}

.ambient-glow {
  position: absolute;
  top: -12%;
  left: 50%;
  transform: translateX(-50%);
  width: 900px;
  height: 500px;
  background: radial-gradient(circle, rgba(124, 58, 237, 0.08) 0%, rgba(99, 102, 241, 0.03) 50%, transparent 70%);
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}

.about-container {
  position: relative;
  z-index: 1;
  max-width: 980px;
  width: 100%;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 3.2rem;
}

/* Header */
.about-header {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.badge-pill {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.35rem 0.95rem;
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 999px;
  font-size: 0.82rem;
  font-weight: 600;
  color: #4f46e5;
  margin-bottom: 1.1rem;
}

.badge-dot {
  width: 7px;
  height: 7px;
  background: #4f46e5;
  border-radius: 50%;
}

.header-title {
  font-size: clamp(2.1rem, 4.2vw, 3.2rem);
  font-weight: 800;
  color: #0f172a;
  letter-spacing: -0.03em;
  margin: 0 0 0.8rem;
  line-height: 1.2;
}

.gradient-text {
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.header-subtitle {
  font-size: 1.05rem;
  color: #64748b;
  max-width: 620px;
  margin: 0;
  line-height: 1.6;
}

/* Grid Layout */
.profile-grid {
  display: grid;
  grid-template-columns: 1.35fr 1fr;
  gap: 1.8rem;
  align-items: stretch;
}

/* Story Card */
.story-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 2.2rem;
  box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.04);
  display: flex;
  flex-direction: column;
}

.card-overline {
  font-size: 0.75rem;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  font-weight: 700;
  color: #7c3aed;
  margin-bottom: 0.6rem;
}

.card-headline {
  font-size: 1.35rem;
  font-weight: 700;
  color: #0f172a;
  line-height: 1.35;
  margin: 0 0 1.2rem;
}

.bio-paragraph {
  font-size: 0.96rem;
  line-height: 1.75;
  color: #475569;
  margin: 0 0 1.1rem;
}

.bio-paragraph strong {
  color: #0f172a;
  font-weight: 600;
}

.quote-callout {
  margin-top: auto;
  padding: 1.1rem 1.3rem;
  background: rgba(99, 102, 241, 0.05);
  border-left: 3px solid #6366f1;
  border-radius: 0 12px 12px 0;
  display: flex;
  gap: 0.9rem;
  align-items: flex-start;
}

.quote-icon {
  color: #6366f1;
  flex-shrink: 0;
  opacity: 0.8;
  margin-top: 0.15rem;
}

.quote-callout p {
  margin: 0;
  font-size: 0.88rem;
  font-style: italic;
  line-height: 1.6;
  color: #334155;
}

/* Snapshot Card */
.snapshot-card {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  border-radius: 18px;
  padding: 2rem;
  box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.04);
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.snapshot-title {
  margin: 0 0 1.4rem;
  font-size: 1.15rem;
  font-weight: 700;
  color: #0f172a;
}

.snapshot-list {
  list-style: none;
  padding: 0;
  margin: 0;
  display: flex;
  flex-direction: column;
  gap: 1.25rem;
}

.snapshot-item {
  display: flex;
  gap: 1rem;
  align-items: flex-start;
}

.snapshot-icon {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: rgba(99, 102, 241, 0.08);
  color: #4f46e5;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.snapshot-details {
  display: flex;
  flex-direction: column;
}

.item-label {
  font-size: 0.72rem;
  text-transform: uppercase;
  letter-spacing: 0.8px;
  font-weight: 700;
  color: #94a3b8;
}

.item-value {
  font-size: 0.94rem;
  font-weight: 600;
  color: #0f172a;
  margin: 0.15rem 0;
}

.item-sub {
  font-size: 0.82rem;
  color: #64748b;
}

.snapshot-cta {
  margin-top: 1.8rem;
  padding-top: 1.2rem;
  border-top: 1px solid #f1f5f9;
}

.snapshot-btn {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 0.5rem;
  width: 100%;
  padding: 0.75rem 1rem;
  border-radius: 10px;
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  color: #ffffff;
  font-size: 0.9rem;
  font-weight: 600;
  text-decoration: none;
  box-shadow: 0 6px 16px -3px rgba(79, 70, 229, 0.35);
  transition: all 0.2s ease;
}

.snapshot-btn:hover {
  transform: translateY(-2px);
  box-shadow: 0 10px 22px -4px rgba(79, 70, 229, 0.45);
}

.snapshot-btn svg {
  transition: transform 0.2s ease;
}

.snapshot-btn:hover svg {
  transform: translateX(3px);
}

/* Pillars Section */
.pillars-section {
  display: flex;
  flex-direction: column;
  gap: 1.3rem;
}

.pillars-heading {
  font-size: 1.35rem;
  font-weight: 700;
  color: #0f172a;
  margin: 0;
}

.pillars-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.25rem;
}

.pillar-card {
  background: #ffffff;
  border: 1px solid #f1f5f9;
  border-radius: 16px;
  padding: 1.6rem 1.4rem;
  box-shadow: 0 4px 14px rgba(15, 23, 42, 0.03);
  display: flex;
  flex-direction: column;
  gap: 0.75rem;
  transition: transform 0.2s ease, border-color 0.2s ease, box-shadow 0.2s ease;
}

.pillar-card:hover {
  transform: translateY(-3px);
  border-color: rgba(99, 102, 241, 0.3);
  box-shadow: 0 12px 24px -6px rgba(79, 70, 229, 0.08);
}

.pillar-icon {
  width: 42px;
  height: 42px;
  border-radius: 10px;
  background: rgba(99, 102, 241, 0.08);
  color: #4f46e5;
  display: flex;
  align-items: center;
  justify-content: center;
}

.pillar-card h3 {
  margin: 0;
  font-size: 1.05rem;
  font-weight: 700;
  color: #0f172a;
}

.pillar-card p {
  margin: 0;
  font-size: 0.88rem;
  line-height: 1.65;
  color: #64748b;
}

/* Responsive adjustments */
@media (max-width: 860px) {
  .profile-grid {
    grid-template-columns: 1fr;
  }

  .pillars-grid {
    grid-template-columns: 1fr;
  }
}

@media (max-width: 600px) {
  .about-page {
    padding: 2rem 1.2rem 5rem;
  }

  .story-card,
  .snapshot-card {
    padding: 1.5rem 1.2rem;
  }
}
</style>