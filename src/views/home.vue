<template>
  <main class="home-page">
    <!-- Ambient Gradient Glow Background -->
    <div class="ambient-glow" aria-hidden="true"></div>

    <div class="home-content">
      <!-- Hero Section -->
      <section class="hero-section">
        <div class="hero-badge">
          <span class="badge-dot"></span>
          <span>Web Developer & IT Support</span>
        </div>

        <h1 class="hero-title">
          Hello, I'm <span class="gradient-text">Linda Takuva</span>
        </h1>

        <p class="hero-description">
          Passionate developer with experience in modern web technologies and software development.
          I create efficient, scalable solutions and love turning ideas into reality.
        </p>

        <div class="hero-actions">
          <router-link to="/projects" class="btn btn-primary">
            <span>View My Work</span>
            <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <line x1="5" y1="12" x2="19" y2="12"></line>
              <polyline points="12 5 19 12 12 19"></polyline>
            </svg>
          </router-link>

          <router-link to="/contact" class="btn btn-secondary">
            <span>Get In Touch</span>
            <svg viewBox="0 0 24 24" width="18" height="18" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
              <path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"></path>
              <polyline points="22,6 12,13 2,6"></polyline>
            </svg>
          </router-link>
        </div>
      </section>

      <!-- 3-Column Balanced Stats Section -->
      <section class="stats-section">
        <div class="stat-card">
          <div class="stat-icon-wrap">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <polyline points="16 18 22 12 16 6"></polyline>
              <polyline points="8 6 2 12 8 18"></polyline>
            </svg>
          </div>
          <div class="stat-meta">
            <h3 class="stat-number">{{ projectCount }}+</h3>
            <p class="stat-label">Projects Completed</p>
          </div>
        </div>

        <div class="stat-card">
          <div class="stat-icon-wrap">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <rect x="2" y="7" width="20" height="14" rx="2" ry="2"></rect>
              <path d="M16 21V5a2 2 0 0 0-2-2h-4a2 2 0 0 0-2 2v16"></path>
            </svg>
          </div>
          <div class="stat-meta">
            <h3 class="stat-number">{{ yearsExperience }}+</h3>
            <p class="stat-label">Years Experience</p>
          </div>
        </div>

        <div class="stat-card">
          <div class="stat-icon-wrap">
            <svg viewBox="0 0 24 24" width="22" height="22" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
              <polygon points="12 2 2 7 12 12 22 7 12 2"></polygon>
              <polyline points="2 17 12 22 22 17"></polyline>
              <polyline points="2 12 12 17 22 12"></polyline>
            </svg>
          </div>
          <div class="stat-meta">
            <h3 class="stat-number">{{ techStack.length }}</h3>
            <p class="stat-label">Technologies Mastered</p>
          </div>
        </div>
      </section>

      <!-- Active Tech Stack Showcase -->
      <section class="tech-section">
        <span class="tech-headline">Core Technologies & Tools</span>
        <div class="tech-tags">
          <span v-for="tech in techStack" :key="tech" class="tech-badge">
            {{ tech }}
          </span>
        </div>
      </section>
    </div>
  </main>
</template>

<script setup>
import { ref } from 'vue'

const projectCount = ref(10)
const yearsExperience = ref(5)
const techStack = ref(['JavaScript', 'Python', 'Vue.js', 'PHP', 'Laravel', 'WordPress'])
</script>

<style scoped>
/* ==========================================================
   PAGE CONTAINER & AMBIENT EFFECTS
   ========================================================== */
.home-page {
  position: relative;
  min-height: 100vh;
  width: 100%;
  padding: 3.5rem 2rem;
  background-color: #f5f5f5;
  color: #1e293b;
  display: flex;
  justify-content: center;
  align-items: center;
  overflow: hidden;
  box-sizing: border-box;
}

/* Subtle violet mesh glow behind content to pair with sidebar */
.ambient-glow {
  position: absolute;
  top: -15%;
  left: 50%;
  transform: translateX(-50%);
  width: 800px;
  height: 500px;
  background: radial-gradient(circle, rgba(124, 58, 237, 0.09) 0%, rgba(99, 102, 241, 0.04) 50%, transparent 70%);
  filter: blur(80px);
  pointer-events: none;
  z-index: 0;
}

.home-content {
  position: relative;
  z-index: 1;
  max-width: 960px;
  width: 100%;
  margin: 0 auto;
  display: flex;
  flex-direction: column;
  gap: 3.5rem;
}

/* ==========================================================
   HERO SECTION
   ========================================================== */
.hero-section {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 0.5rem;
  padding: 0.4rem 1rem;
  background: rgba(99, 102, 241, 0.08);
  border: 1px solid rgba(99, 102, 241, 0.2);
  border-radius: 999px;
  font-size: 0.85rem;
  font-weight: 600;
  color: #4f46e5;
  margin-bottom: 1.25rem;
}

.badge-dot {
  width: 7px;
  height: 7px;
  background: #4f46e5;
  border-radius: 50%;
}

.hero-title {
  font-size: clamp(2.4rem, 5vw, 3.8rem);
  font-weight: 800;
  color: #0f172a;
  letter-spacing: -0.03em;
  line-height: 1.15;
  margin: 0 0 1.2rem;
}

/* Deeper high-contrast purple-indigo gradient */
.gradient-text {
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 60%, #9333ea 100%);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
  background-clip: text;
}

.hero-description {
  font-size: clamp(1rem, 1.8vw, 1.15rem);
  color: #64748b;
  max-width: 620px;
  line-height: 1.7;
  margin: 0 0 2rem;
}

/* ==========================================================
   ACTION BUTTONS
   ========================================================== */
.hero-actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  flex-wrap: wrap;
}

.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 0.6rem;
  padding: 0.85rem 1.8rem;
  border-radius: 12px;
  font-size: 0.95rem;
  font-weight: 600;
  text-decoration: none;
  transition: all 0.25s cubic-bezier(0.16, 1, 0.3, 1);
}

.btn svg {
  transition: transform 0.2s ease;
}

/* Primary Button: Cohesive Purple Gradient */
.btn-primary {
  background: linear-gradient(135deg, #4f46e5 0%, #7c3aed 100%);
  color: #ffffff;
  box-shadow: 0 8px 20px -4px rgba(79, 70, 229, 0.38);
}

.btn-primary:hover {
  transform: translateY(-2px);
  box-shadow: 0 14px 28px -6px rgba(79, 70, 229, 0.45);
}

.btn-primary:hover svg {
  transform: translateX(4px);
}

/* Secondary Button: Clean Elevated Outline */
.btn-secondary {
  background: #ffffff;
  color: #334155;
  border: 1px solid #e2e8f0;
  box-shadow: 0 2px 6px rgba(0, 0, 0, 0.04);
}

.btn-secondary:hover {
  background: #f8fafc;
  color: #4f46e5;
  border-color: #cbd5e1;
  transform: translateY(-2px);
}

.btn-secondary:hover svg {
  transform: scale(1.1);
}

/* ==========================================================
   STATS SECTION (Guaranteed 3-Column Grid)
   ========================================================== */
.stats-section {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 1.5rem;
  width: 100%;
}

.stat-card {
  background: #ffffff;
  padding: 1.6rem 1.4rem;
  border-radius: 16px;
  border: 1px solid #f1f5f9;
  box-shadow: 0 10px 25px -5px rgba(15, 23, 42, 0.04), 0 4px 10px -2px rgba(15, 23, 42, 0.02);
  display: flex;
  align-items: center;
  gap: 1.2rem;
  transition: transform 0.25s ease, box-shadow 0.25s ease, border-color 0.25s ease;
}

.stat-card:hover {
  transform: translateY(-4px);
  border-color: rgba(99, 102, 241, 0.25);
  box-shadow: 0 20px 35px -8px rgba(79, 70, 229, 0.09);
}

.stat-icon-wrap {
  width: 50px;
  height: 50px;
  border-radius: 12px;
  background: rgba(99, 102, 241, 0.08);
  color: #4f46e5;
  display: flex;
  align-items: center;
  justify-content: center;
  flex-shrink: 0;
}

.stat-meta {
  display: flex;
  flex-direction: column;
}

.stat-number {
  font-size: 1.85rem;
  font-weight: 800;
  color: #0f172a;
  margin: 0;
  line-height: 1.1;
  letter-spacing: -0.02em;
}

.stat-label {
  font-size: 0.85rem;
  color: #64748b;
  margin: 0.35rem 0 0;
  font-weight: 500;
}

/* ==========================================================
   TECH BADGES DISPLAY
   ========================================================== */
.tech-section {
  text-align: center;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1rem;
}

.tech-headline {
  font-size: 0.78rem;
  text-transform: uppercase;
  letter-spacing: 1.2px;
  font-weight: 700;
  color: #94a3b8;
}

.tech-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 0.65rem;
  justify-content: center;
}

.tech-badge {
  background: #ffffff;
  border: 1px solid #e2e8f0;
  padding: 0.45rem 1rem;
  border-radius: 999px;
  font-size: 0.84rem;
  font-weight: 600;
  color: #334155;
  box-shadow: 0 1px 3px rgba(0, 0, 0, 0.03);
  transition: all 0.2s ease;
}

.tech-badge:hover {
  color: #4f46e5;
  border-color: rgba(99, 102, 241, 0.4);
  background: #fdfdfd;
  transform: translateY(-2px);
}

/* ==========================================================
   RESPONSIVENESS
   ========================================================== */
@media (max-width: 900px) {
  .stats-section {
    grid-template-columns: repeat(3, 1fr);
    gap: 1rem;
  }
  
  .stat-card {
    padding: 1.2rem 1rem;
    gap: 0.8rem;
  }
}

@media (max-width: 680px) {
  .home-page {
    padding: 2.5rem 1.25rem 5rem; /* extra bottom padding for mobile bar */
  }

  .home-content {
    gap: 2.5rem;
  }

  .hero-actions {
    width: 100%;
    flex-direction: column;
  }

  .btn {
    width: 100%;
  }

  .stats-section {
    grid-template-columns: 1fr;
    gap: 0.85rem;
  }

  .stat-card {
    padding: 1.2rem;
  }
}
</style>